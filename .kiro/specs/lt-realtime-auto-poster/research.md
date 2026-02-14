# Research & Design Decisions

## Summary
- **Feature**: `lt-realtime-auto-poster`
- **Discovery Scope**: New Feature（グリーンフィールド）
- **Key Findings**:
  - OpenAI Transcription API（REST）を採用 — Realtime API（WebSocket）からコスト・安定性を理由に変更
  - X API Free Tierのツイート作成制限は24時間あたり17リクエスト（要件定義の月1,500とは異なる）
  - Strands Agents SDKの`structured_output_model`パラメータはツールと併用可能だが、X投稿はアプリ側で制御する設計に決定

## Research Log

### OpenAI Realtime API — Transcription Mode
- **Context**: STTコンポーネントの設計に必要なAPI仕様の確認
- **Sources Consulted**:
  - [OpenAI Realtime API Guide](https://platform.openai.com/docs/guides/realtime)
  - [Realtime Transcription Guide](https://platform.openai.com/docs/guides/realtime-transcription)
  - [OpenAI Community: Transcription Issues](https://community.openai.com/t/realtime-transcription-issue/1150994)
- **Findings**:
  - WebSocket URL: `wss://api.openai.com/v1/realtime?intent=transcription`（`intent=transcription`パラメータが必須）
  - セッション設定イベント: `transcription_session.update`（`session.update`ではない）
  - 音声フォーマット: PCM16、**24kHz**（16kHzではない）
  - 対応モデル: `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`
  - VAD設定: `server_vad`（threshold, silence_duration_ms, prefix_padding_ms）または `semantic_vad`（eagerness: low/medium/high）
  - 言語指定: `input_audio_transcription.language: "ja"`
  - プロンプト指定: `input_audio_transcription.prompt`で補足指示が可能
  - イベント: `conversation.item.input_audio_transcription.delta`（ストリーミング）、`.completed`（確定テキスト）
  - 音声送信: `input_audio_buffer.append`イベントでbase64エンコードされたPCM16データを送信
  - 認証: APIキー直接指定またはエフェメラルトークン（POST `/v1/realtime/client_secrets`）
  - ヘッダー: `"OpenAI-Beta": "realtime=v1"`
  - コスト: Realtime APIでのトランスクリプション: 約$0.019/分（audio tokens）
  - 接続タイムアウト: 非アクティブ時5-10秒でkeepalive ping timeout、5-10分で切断報告あり
- **Implications**:
  - sounddeviceのサンプルレートを24kHzに変更する必要がある
  - 自動再接続メカニズムが必須（15分のLTに対応するため）
  - `semantic_vad`はtranscriptionモードで不安定な報告あり → `server_vad`を推奨
  - `silence_duration_ms`を800ms程度に設定して音声切断問題を回避

### Strands Agents SDK
- **Context**: トリガー判定エージェントの設計に必要なSDK仕様の確認
- **Sources Consulted**:
  - [Strands Agents Documentation](https://strandsagents.com/latest/documentation/docs/)
  - [Structured Output Guide](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/agents/structured-output/)
  - [Custom Tools](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/tools/custom-tools/)
  - [GitHub Issues](https://github.com/strands-agents/sdk-python/issues)
- **Findings**:
  - パッケージ: `strands-agents` v1.26.0（2026年2月時点最新）
  - Python要件: >=3.10
  - Structured Output: `agent("prompt", structured_output_model=MyModel)` → `result.structured_output`
  - ツールとの併用: `structured_output_model`パラメータ使用時のみ可能（deprecated APIでは不可）
  - `@tool`デコレータ: docstringと型ヒントからツール仕様を自動生成
  - モデルプロバイダー切り替え:
    - `AnthropicModel(model_id="claude-haiku-4-5-20251001")` → `pip install 'strands-agents[anthropic]'`
    - `BedrockModel(model_id="anthropic.claude-sonnet-4-20250514-v1:0")`
    - `OpenAIModel(model_id="gpt-4o-mini")` → `pip install 'strands-agents[openai]'`
  - リトライ: `ModelRetryStrategy(max_attempts=3, initial_delay=2, max_delay=60)`
  - 非同期: `agent.invoke_async()`, `agent.stream_async()`
  - 既知の問題: Pydantic validatorの再試行回数に上限なし（Issue #1108）
- **Implications**:
  - `strands-agents>=1.23.0`を使用（structured_output_prompt対応）
  - `structured_output_model`パラメータを使用し、deprecated APIは避ける
  - Pydantic validatorは防御的に実装（無限再試行を避ける）
  - トリガー判定と投稿を分離: structured_outputで判定結果を取得後、アプリケーション側でX投稿を実行

### tweepy — X API v2投稿
- **Context**: X自動投稿ツールの設計に必要なAPI仕様の確認
- **Sources Consulted**:
  - [X API Rate Limits](https://docs.x.com/x-api/fundamentals/rate-limits)
  - [X Developer Community](https://devcommunity.x.com/t/specifics-about-the-new-free-tier-rate-limits/229761)
- **Findings**:
  - tweepy `Client`クラスでX API v2を使用
  - 認証: OAuth 1.0a（`consumer_key`, `consumer_secret`, `access_token`, `access_token_secret`）
  - ツイート作成: `client.create_tweet(text="投稿テキスト")`
  - **Free Tier制限: POST /2/tweets — 17リクエスト/24時間（ユーザーあたり、アプリあたり）**
  - これは要件定義の「月1,500ポスト」と大きく異なる
  - LT1回で5-10トリガー想定なら問題ないが、テスト時に注意が必要
- **Implications**:
  - ドライランモードをデフォルトONにすることを推奨
  - Free Tier制限を考慮し、投稿前に残り回数をログに記録
  - テスト時はドライランモード必須

### Streamlitと非同期処理の共存
- **Context**: UIと音声パイプラインの並行動作設計
- **Sources Consulted**:
  - [Streamlit Fragments](https://docs.streamlit.io/develop/concepts/architecture/fragments)
  - [st.rerun API](https://docs.streamlit.io/develop/api-reference/execution-flow/st.rerun)
  - [Streamlit Community Discussions](https://discuss.streamlit.io/)
- **Findings**:
  - `@st.fragment(run_every="N s")`: N秒ごとにフラグメント関数だけを再実行（Streamlit 1.37+）
  - `st.rerun(scope="fragment")`: フラグメント内からフラグメントのみを再実行
  - バックグラウンドタスク: `threading.Thread` + `st.session_state` + `st.fragment`ポーリングが推奨パターン
  - WebSocket永続化: `st.session_state`にコネクションオブジェクトを保存
  - 制約: Streamlitはリレンダリングベース、ネイティブpush通知なし
- **Implications**:
  - 音声パイプライン（キャプチャ→STT→トリガー判定）を別スレッドで実行
  - `st.session_state`を介した状態共有（スレッドセーフなデータ構造を使用）
  - `@st.fragment(run_every="2s")`で文字起こしログ・トリガー状態を定期更新

### sounddevice — 音声キャプチャ
- **Context**: マイク入力の取得方式
- **Sources Consulted**:
  - [python-sounddevice Documentation](https://python-sounddevice.readthedocs.io/)
- **Findings**:
  - `sd.InputStream`でコールバックベースのリアルタイム入力が可能
  - コールバック: `callback(indata, frames, time, status)`
  - dtype: `'int16'`（PCM16に対応）
  - サンプルレート: 16kHz（Transcription APIはフォーマット制約なし、要件通り）
  - `queue.Queue`にデータをコピーして別スレッドに渡すパターン
  - デバイス選択: `sd.query_devices()`で一覧取得
- **Implications**:
  - `sd.InputStream(samplerate=16000, channels=1, dtype='int16', callback=callback)`
  - コールバック内でqueueにput → STTスレッドがqueueから取得してチャンクを蓄積、一定間隔でTranscription APIに送信

## Architecture Pattern Evaluation

| Option | Description | Strengths | Risks / Limitations | Notes |
|--------|-------------|-----------|---------------------|-------|
| パイプラインパターン | 音声→STT→バッファ→判定→投稿の直線的データフロー | シンプル、理解しやすい、デバッグしやすい | 各段階が密結合になりやすい | 本プロジェクトに最適 |
| イベント駆動 | 各コンポーネントがイベントを発行/購読 | 疎結合、拡張しやすい | オーバーエンジニアリング | 将来拡張時に検討 |
| マルチエージェント | Strands Agentsで判定と投稿を分離 | 並列処理可能 | 複雑性増大、コスト増 | 現時点では不要 |

## Design Decisions

### Decision: STT方式 — Transcription API（REST）採用
- **Context**: 当初Realtime API（WebSocket）を設計していたが、コスト・安定性の課題が判明
- **Alternatives Considered**:
  1. Realtime API（WebSocket、intent=transcription） — リアルタイムストリーミング
  2. Transcription API（REST、POST /v1/audio/transcriptions） — チャンク単位バッチ送信
- **Selected Approach**: Transcription API（REST）
- **Rationale**:
  - コスト約1/10（$0.29→$0.045〜0.09/15分）、$0.15目標達成可能
  - WebSocketセッション期限（15-30分）の問題が完全に解消
  - 再接続ロジック不要でアーキテクチャが大幅にシンプル化
  - トリガー判定が5秒間隔のため、ストリーミングの恩恵が限定的
- **Trade-offs**: UI上の文字起こし表示が数秒遅延するが、ユースケース上問題なし

### Decision: 音声サンプルレート — 16kHz維持
- **Context**: Transcription APIへの変更により、24kHz制約が解消
- **Selected Approach**: 要件定義通り16kHzで維持
- **Rationale**: Transcription APIはフォーマット制約が緩く、16kHzで十分な音声品質

### Decision: structured_output_modelとツールの分離
- **Context**: Strands Agentsでstructured_outputとtoolsを併用する設計
- **Alternatives Considered**:
  1. エージェントにX投稿ツールを渡し、エージェント自身がツール呼び出し + structured_output
  2. エージェントはstructured_outputで判定結果のみ返し、アプリケーション側で投稿実行
- **Selected Approach**: オプション2 — 判定と投稿の分離
- **Rationale**: structured_output_modelとツールの併用は可能だが、投稿の制御をアプリケーション側で管理する方がドライランモードの実装やエラーハンドリングが明確
- **Trade-offs**: エージェントの自律性は低下するが、制御性と信頼性が向上

### Decision: X投稿の制御方式 — アプリケーション側で実行
- **Context**: エージェントに@toolでX投稿を委任するか、アプリ側で制御するか
- **Alternatives Considered**:
  1. Strands Agentsの@toolデコレータでX投稿をツール化し、エージェントが呼び出し
  2. エージェントはstructured_outputで判定のみ、アプリケーション側でX投稿を実行
- **Selected Approach**: オプション2 — アプリ側で投稿制御
- **Rationale**: API呼び出しはAIに任せるよりアプリ側で制御した方が確実。ドライラン制御やエラーハンドリングが明確
- **Trade-offs**: エージェントの自律性は低下するが、制御性と信頼性が向上

## Risks & Mitigations
- **X API Free Tier制限** — 24時間で17ツイート → ドライランモードデフォルトON、投稿前の残数確認
- **Strands structured_output無限再試行** — Pydantic validator失敗時 → 防御的なvalidator設計、シンプルなモデル
- **Streamlitリレンダリング** — 状態消失リスク → `st.session_state`で全状態を管理
- **会場ノイズ** — STT精度低下 → 外部マイク推奨の案内
- **STTチャンク境界** — 発話がチャンク境界で分断されるリスク → チャンク間で若干のオーバーラップを持たせることで対処可能

## References
- [OpenAI Audio Transcription API](https://platform.openai.com/docs/guides/speech-to-text) — Transcription API
- [OpenAI Realtime API](https://platform.openai.com/docs/guides/realtime) — Realtime API（調査用、不採用）
- [Strands Agents SDK](https://github.com/strands-agents/sdk-python) — GitHub
- [Strands Agents Structured Output](https://strandsagents.com/latest/documentation/docs/user-guide/concepts/agents/structured-output/) — Structured Output
- [Streamlit Fragments](https://docs.streamlit.io/develop/concepts/architecture/fragments) — Fragment API
- [python-sounddevice](https://python-sounddevice.readthedocs.io/) — 音声キャプチャ
- [X API Rate Limits](https://docs.x.com/x-api/fundamentals/rate-limits) — レート制限
