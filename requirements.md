# FireLip — 要件定義書

## 1. プロジェクト概要

### 1.1 プロダクト名
FireLip

### 1.2 概要
ライトニングトーク（LT）中の発話をリアルタイムに文字起こしし、事前に設定したトリガー条件に意味的に合致する発言を検出した際、X（Twitter）に事前設定したポストを自動投稿するデスクトップアプリケーション。

### 1.3 ユースケース
- 登壇者が15分間のLTを行う
- PCのマイクで音声を拾い、リアルタイムに文字起こしする
- 「AWSのエージェントについて話し始めた」「デモに入った」等の文脈をAIが検出する
- 検出時、事前に設定しておいたポスト（テキスト・画像URL等）をXに自動投稿する
- Streamlit UIでリアルタイムに状態を確認できる

### 1.4 動作環境
- macOS（メイン開発・実行環境）
- Python 3.11+
- ブラウザ（Streamlit UI表示用）

---

## 2. システムアーキテクチャ

```
┌─────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│   マイク     │────▶│  音声キャプチャ       │────▶│  OpenAI Realtime │
│ (PC内蔵/外部)│     │  (sounddevice/       │     │  API (WebSocket) │
│             │     │   PyAudio)           │     │  intent=         │
└─────────────┘     └──────────────────────┘     │  transcription   │
                                                  └────────┬────────┘
                                                           │
                                                    文字起こしテキスト
                                                           │
                                                           ▼
                                                  ┌─────────────────┐
                                                  │  テキストバッファ  │
                                                  │  (直近N秒分を保持) │
                                                  └────────┬────────┘
                                                           │
                                                    一定間隔で判定
                                                           │
                                                           ▼
                                                  ┌─────────────────┐
                                                  │  LLM トリガー判定 │
                                                  │  (Claude Haiku   │
                                                  │   or GPT-4o-mini)│
                                                  └────────┬────────┘
                                                           │
                                                     トリガー一致
                                                           │
                                                           ▼
                                                  ┌─────────────────┐
                                                  │  X API v2 投稿   │
                                                  │  (tweepy)        │
                                                  └────────┬────────┘
                                                           │
                                                           ▼
                                                  ┌─────────────────┐
                                                  │  Streamlit UI    │
                                                  │  状態表示         │
                                                  └─────────────────┘
```

---

## 3. 機能要件

### 3.1 音声キャプチャ（F-01）
- PCのマイクからリアルタイムに音声を取得する
- サンプルレート: 16kHz、モノラル、16bit PCM
- 15分間の連続入力に対応すること
- マイクデバイスの選択が可能であること（デフォルトデバイス使用可）

### 3.2 リアルタイム文字起こし（F-02）
- OpenAI Realtime API（WebSocket、`intent=transcription`）を使用する
- モデル: `gpt-4o-mini-transcribe`（コスト重視）または `gpt-4o-transcribe`（精度重視）を設定で切り替え可能
- 言語: 日本語（`ja`）を指定
- VAD（Voice Activity Detection）を有効化し、発話区間ごとにテキストを取得する
- 文字起こし結果はタイムスタンプ付きでバッファに蓄積する

### 3.3 トリガー判定（F-03）
- 事前にYAMLまたはJSON設定ファイルでトリガーを定義する
- トリガー定義の構造（YAML形式）:
  - `id`: トリガーの一意識別子（例: "trigger_01"）
  - `description`: LLMが判定に使う条件文（例: "AWSのエージェントサービスについて話し始めた"）
  - `post_text`: トリガー発火時にXに投稿するテキスト
  - `posted`: 実行時に管理する発火済みフラグ（一度発火したら再発火しない）
- 判定方式: **Strands AgentsによるLLM意味的判定 + Structured Output**
- 判定アーキテクチャ:
  - Strands Agentを1つ作成し、システムプロンプトでトリガー判定の役割を定義
  - `structured_output` でPydanticモデル（`TriggerResult`）を指定し、型安全なレスポンスを取得
  - X投稿処理を `@tool` デコレータでツール化し、エージェントのツールとして登録
- 判定ロジック:
  1. 直近の文字起こしテキスト（バッファ内の直近30〜60秒分）をエージェントに送信
  2. 未発火のトリガー一覧と照合し、該当するトリガーIDをStructured Outputで返却
  3. 該当トリガーがあれば、エージェントがX投稿ツールを呼び出して自動投稿
- 判定間隔: 文字起こしテキストが更新されるたびに判定を実行（ただしレート制限あり、最短5秒間隔）
- 同一トリガーは1回のみ発火する（重複投稿防止）
- LLMプロバイダー: Strands Agentsのモデルプロバイダー切り替え機能で、Anthropic / Bedrock / OpenAI を設定で切り替え可能

### 3.4 X（Twitter）自動投稿（F-04）
- X API v2を使用してポストを投稿する
- 認証: OAuth 1.0a（User Context）
- ライブラリ: `tweepy`
- 投稿内容: トリガー定義内の `post_text` フィールド
- 投稿成功/失敗のログを記録する
- レート制限への対応（Free Tierは月1,500ポスト）
- ドライランモード: 実際にはX投稿せず、ログにのみ記録するモードを設ける

### 3.5 Streamlit UI（F-05）
- 以下の情報をリアルタイムに表示する:
  - **文字起こしログ**: リアルタイムに更新される文字起こしテキスト
  - **トリガー状態一覧**: 各トリガーの発火状況（未発火/発火済み + 発火時刻）
  - **投稿ログ**: X投稿の成否と投稿内容
  - **接続ステータス**: OpenAI WebSocket接続状態、X API接続状態
- 操作ボタン:
  - **開始/停止**: 音声キャプチャとトリガー判定の開始・停止
  - **リセット**: 全トリガーの発火状態をリセット
- サイドバー:
  - トリガー設定ファイルのパス指定またはアップロード
  - ドライランモードのON/OFF切り替え
  - STTモデル選択（gpt-4o-mini-transcribe / gpt-4o-transcribe）
  - LLM判定モデル選択（Claude Haiku / GPT-4o-mini）

---

## 4. 非機能要件

### 4.1 レイテンシ
- 発話からトリガー発火まで: 目標15秒以内（STT処理 + LLM判定 + X投稿の合計）
- 完全なリアルタイム性は不要（数秒〜十数秒の遅延は許容）

### 4.2 信頼性
- LT中の15分間、安定して動作し続けること
- WebSocket接続が切断された場合は自動再接続すること
- LLM APIエラー時はリトライし、UIにエラーを表示すること
- X API投稿失敗時もアプリ全体は停止しないこと

### 4.3 コスト
- 15分のLT1回あたりのAPI利用料: $0.15以下を目標
  - STT（GPT-4o Mini Transcribe）: 約$0.045
  - LLM判定: 約$0.01〜0.05
  - X API: 無料（Free Tier）

### 4.4 セキュリティ
- APIキー類は `.env` ファイルで管理し、リポジトリには含めない
- `.env.example` を用意し、必要なキーの一覧を記載する

---

## 5. 技術スタック

| レイヤー | 技術 |
|---------|------|
| 言語 | Python 3.11+ |
| 音声キャプチャ | `sounddevice` または `PyAudio` |
| STT | OpenAI Realtime API（WebSocket、`intent=transcription`） |
| AIエージェント | Strands Agents SDK（`strands-agents`） |
| LLMプロバイダー | Anthropic Claude（claude-haiku）/ Amazon Bedrock / OpenAI（設定で切替可能） |
| X投稿 | `tweepy`（X API v2、OAuth 1.0a） |
| UI | Streamlit |
| 設定管理 | YAML（`PyYAML`） |
| 環境変数 | `python-dotenv` |
| 非同期処理 | `asyncio` + `websockets` |

### 5.1 Strands Agents の採用理由と活用方針

本プロジェクトではトリガー判定にStrands Agents SDKを採用する。

**採用理由:**
- 軽量なエージェントループでオーバーヘッドが小さい
- `@tool` デコレータによるツール定義が簡潔
- `structured_output` でPydanticモデルによる型安全なレスポンスが取得可能
- モデルプロバイダーの切り替えが1行で可能（Anthropic / Bedrock / OpenAI）
- 将来的な機能拡張（スライド操作連携、動的投稿生成等）でマルチツール構成に発展しやすい

**活用範囲:**
- トリガー判定エージェント: 文字起こしテキストを受け取り、該当トリガーをStructured Outputで返却
- X投稿ツール: `@tool` デコレータでtweepy投稿をラップし、エージェントのツールとして登録
- 将来拡張: 必要に応じてスライド操作ツール、投稿文動的生成ツール等を追加可能

---

## 6. 設定ファイル

### 6.1 環境変数（.env）
以下のAPIキーを `.env` ファイルで管理する:
- `OPENAI_API_KEY`: OpenAI API キー（STTおよびLLM判定用）
- `ANTHROPIC_API_KEY`: Anthropic API キー（LLM判定にClaudeを使う場合）
- `X_API_KEY`: X API キー
- `X_API_SECRET`: X API シークレット
- `X_ACCESS_TOKEN`: X アクセストークン
- `X_ACCESS_TOKEN_SECRET`: X アクセストークンシークレット

### 6.2 トリガー設定（triggers.yaml）
YAML形式で以下の構造を持つ:

**settings セクション:**
- `stt_model`: STTモデル名（"gpt-4o-mini-transcribe" または "gpt-4o-transcribe"）
- `llm_provider`: LLMプロバイダー（"anthropic" / "bedrock" / "openai"、Strands Agentsのモデルプロバイダー）
- `llm_model`: プロバイダーに応じたモデルID
- `language`: 文字起こし言語（"ja"）
- `buffer_seconds`: LLM判定に送る直近の文字起こし秒数（推奨: 45秒）
- `check_interval_seconds`: 判定の最短間隔（推奨: 5秒）
- `dry_run`: ドライランモードフラグ

**triggers セクション:**
- 各トリガーは `id`、`description`（判定条件文）、`post_text`（投稿テキスト）を持つ
- 例として「自己紹介をしている」「デモンストレーションを始めた」「まとめに入った」等のトリガーを想定

---

## 7. プロジェクト構成

```
firelip/
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
├── triggers.yaml          # トリガー設定
├── app.py                 # Streamlit エントリーポイント
├── src/
│   ├── __init__.py
│   ├── audio_capture.py   # マイク音声キャプチャ
│   ├── stt_client.py      # OpenAI Realtime API WebSocketクライアント
│   ├── agent.py           # Strands Agents トリガー判定エージェント
│   ├── tools/
│   │   ├── __init__.py
│   │   └── x_poster.py   # @tool: X API投稿ツール
│   ├── config.py          # 設定読み込み
│   └── models.py          # Pydanticデータモデル（TriggerResult等）
└── tests/
    ├── test_agent.py
    └── test_x_poster.py
```

---

## 8. Strands Agents 実装設計

### 8.1 Structured Output（Pydantic モデル）
トリガー判定結果をPydanticモデルで定義し、Strands Agentsの `structured_output` 機能で型安全に取得する:
- `matched_trigger_ids`: 合致したトリガーIDのリスト（空リストなら該当なし）
- `reasoning`: 判定理由（デバッグ・ログ用）

### 8.2 X投稿ツール
Strands Agentsの `@tool` デコレータを使用してX投稿をツールとして定義する:
- 引数: `trigger_id`（発火したトリガーID）、`post_text`（投稿テキスト）
- 戻り値: 投稿結果メッセージ（成功/失敗）
- 内部でtweepyによるX API v2投稿処理を行う
- ドライランモードの場合はログのみ記録

### 8.3 トリガー判定エージェント
- Strands Agentsの `Agent` クラスでトリガー判定エージェントを作成
- モデルプロバイダーは設定ファイルに応じて動的に切り替え（AnthropicModel / BedrockModel / OpenAIModel）
- `structured_output` メソッドでトリガー判定を実行し、結果に基づきX投稿ツールを呼び出す
- 入力として「未発火トリガー一覧」と「直近の文字起こしテキスト」を渡す

### 8.4 システムプロンプト
エージェントに以下の役割とルールを与える:
- 役割: ライトニングトーク（LT）の発話内容を分析するアシスタント
- トリガー条件リストと直近の文字起こしテキストを受け取り、意味的に合致するトリガーを判定する
- 完全一致ではなく、意味的に近ければ合致と判定する
- 複数のトリガーが同時に合致する場合はすべて返す
- どのトリガーにも合致しない場合は空のリストを返す
- 判定は保守的に行い、明確に合致する場合のみ発火する（誤検出を避ける）

### 8.5 モデルプロバイダー切り替え
設定ファイルの `llm_provider` に応じて、Strands Agentsのモデルプロバイダーを動的に切り替える:
- `"anthropic"` → AnthropicModel
- `"bedrock"` → BedrockModel
- `"openai"` → OpenAIModel

### 8.6 将来の拡張ポイント
Strands Agentsのツール機構を活かし、以下のような拡張が容易に行える:
- 動的投稿生成ツール: 事前定義テキストではなく、LTの文脈に応じた投稿文をLLMが動的に生成
- スライド操作ツール: AppleScript等でKeynote/PowerPointのスライドを自動で切り替え
- 画像添付ツール: トリガーに応じた画像をX投稿に添付
- マルチエージェント構成: 判定エージェントと投稿エージェントを分離し、並列処理

---

## 9. Streamlit UI / 非同期処理に関する注意事項

### 9.1 Streamlitと非同期処理の共存
- Streamlitはリレンダリングベースのフレームワークであり、WebSocketの常時接続やasyncioイベントループとの共存に工夫が必要
- 推奨アプローチ:
  - 音声キャプチャ・STT・トリガー判定を別スレッド（`threading.Thread`）で動かす
  - Streamlit側は `st.session_state` 経由で状態を参照し、定期的に `st.rerun()` で画面を更新する
  - または `st.fragment` デコレータ（Streamlit 1.33+）を活用して部分的な再レンダリングを行う

### 9.2 状態管理
- `st.session_state` に以下を保持:
  - `transcription_log`: 文字起こしテキストのリスト
  - `trigger_states`: 各トリガーの発火状態
  - `post_log`: X投稿ログ
  - `is_running`: 実行中フラグ
  - `connection_status`: 各API接続状態

---

## 10. 開発フェーズ

### Phase 1: 最小動作確認
1. マイク音声キャプチャ → コンソールにPCMデータ確認
2. OpenAI Realtime API接続 → 文字起こしテキスト取得確認
3. 上記をStreamlitで表示

### Phase 2: トリガー判定
4. LLMトリガー判定エンジン実装
5. トリガー設定ファイル読み込み
6. 判定結果をStreamlitに表示

### Phase 3: X投稿連携
7. X API認証・投稿モジュール実装
8. ドライランモードでの動作確認
9. 実投稿テスト

### Phase 4: 統合・仕上げ
10. 全モジュール統合
11. エラーハンドリング・再接続処理
12. UI仕上げ（レイアウト・スタイリング）
13. README作成

---

## 11. 補足・制約事項

- OpenAI Realtime APIの `intent=transcription` モードは比較的新しい機能であり、APIの仕様変更に注意すること
- Strands Agents SDKのバージョンは 1.0 以上を使用すること（`structured_output` 対応）
- X API Free Tierの制限（月1,500ポスト）に留意すること。LT用途では問題ないが、テスト時に消費しすぎないよう注意
- LT本番では安定したネットワーク接続が必須（STTとLLM判定がクラウドAPI依存のため）
- 会場のノイズがSTT精度に影響する可能性がある。外部マイクの使用を推奨
