# Requirements Document

## Introduction
FireLipは、ライトニングトーク（LT）中の発話をリアルタイムに文字起こしし、事前設定したトリガー条件に意味的に合致する発言を検出した際にX（Twitter）へ自動投稿するデスクトップアプリケーションである。音声キャプチャ、OpenAI Transcription API（REST）によるSTT、Strands Agentsによるトリガー判定、tweepyによるX投稿、Streamlit UIを統合し、LT登壇者が発表中に自動でSNS投稿を行えるようにする。

## Requirements

### Requirement 1: 音声キャプチャ
**Objective:** As a LT登壇者, I want PCのマイクからリアルタイムに音声を取得したい, so that 発話内容を文字起こしパイプラインに送信できる

#### Acceptance Criteria
1. When アプリケーションが開始されたとき, the AudioCaptureモジュール shall PCのマイクから16kHz・モノラル・16bit PCM形式で音声データを取得する
2. While 音声キャプチャが動作中のあいだ, the AudioCaptureモジュール shall 最低15分間の連続入力を安定して処理し続ける
3. The AudioCaptureモジュール shall 利用可能なマイクデバイスの一覧を取得し、ユーザーが選択できるようにする（デフォルトデバイスも使用可能）
4. When 音声キャプチャが停止されたとき, the AudioCaptureモジュール shall マイクリソースを適切に解放する

### Requirement 2: リアルタイム文字起こし（STT）
**Objective:** As a LT登壇者, I want 発話内容をリアルタイムにテキスト化したい, so that トリガー判定エンジンが発話内容を分析できる

#### Acceptance Criteria
1. The STTクライアント shall OpenAI Transcription API（REST、POST /v1/audio/transcriptions）を使用して音声をテキストに変換する
2. The STTクライアント shall 文字起こし言語として日本語（ja）を指定する
3. The STTクライアント shall 一定間隔（設定で指定された秒数）ごとに蓄積した音声チャンクをAPIに送信し、テキストを取得する
4. When 文字起こしテキストが取得されたとき, the STTクライアント shall タイムスタンプ付きでテキストバッファに蓄積する
5. The STTクライアント shall STTモデルをgpt-4o-mini-transcribe（コスト重視）またはgpt-4o-transcribe（精度重視）から設定で切り替えられるようにする
6. If Transcription APIリクエストが失敗した場合, the STTクライアント shall リトライを行い、次のチャンク処理に影響を与えない

### Requirement 3: トリガー判定
**Objective:** As a LT登壇者, I want 発話内容が事前設定したトリガー条件に合致するかAIで判定したい, so that 適切なタイミングでX投稿を自動実行できる

#### Acceptance Criteria
1. The トリガー判定エージェント shall Strands Agents SDKを使用し、structured_outputでPydanticモデル（TriggerResult）による型安全なレスポンスを返す
2. When 文字起こしテキストが更新されたとき, the トリガー判定エージェント shall 直近のバッファ内テキスト（設定で指定された秒数分）を用いてトリガー判定を実行する
3. The トリガー判定エージェント shall 判定間隔を最短5秒とし、レート制限を設ける
4. The トリガー判定エージェント shall トリガー条件との完全一致ではなく意味的な合致で判定する
5. When 複数のトリガーが同時に合致した場合, the トリガー判定エージェント shall 合致したすべてのトリガーIDを返す
6. The トリガー判定エージェント shall 同一トリガーは1回のみ発火し、重複発火を防止する
7. The トリガー判定エージェント shall LLMプロバイダーをAnthropic / Bedrock / OpenAIから設定で切り替え可能にする
8. The トリガー判定エージェント shall 判定理由（reasoning）をデバッグ・ログ用に返す

### Requirement 4: X（Twitter）自動投稿
**Objective:** As a LT登壇者, I want トリガー発火時にXへ自動的にポストを投稿したい, so that LT中のキーモーメントをリアルタイムにSNSで共有できる

#### Acceptance Criteria
1. The X投稿ツール shall X API v2とOAuth 1.0a認証を使用し、tweepyライブラリでポストを投稿する
2. When トリガーが発火したとき, the X投稿ツール shall トリガー定義内のpost_textフィールドの内容をXに投稿する
3. The X投稿モジュール shall トリガー判定結果に基づきアプリケーション側から呼び出され、投稿を実行する
4. When 投稿が完了したとき, the X投稿ツール shall 投稿成功/失敗のログを記録する
5. If X API投稿が失敗した場合, the X投稿ツール shall エラーをログに記録し、アプリケーション全体は停止しない
6. Where ドライランモードが有効な場合, the X投稿ツール shall 実際のX投稿を行わず、ログにのみ記録する

### Requirement 5: Streamlit UI
**Objective:** As a LT登壇者, I want リアルタイムに文字起こし・トリガー状態・投稿ログを確認したい, so that LT中のアプリケーション動作を監視できる

#### Acceptance Criteria
1. The Streamlit UI shall 文字起こしテキストをリアルタイムに更新・表示する
2. The Streamlit UI shall 各トリガーの発火状況（未発火/発火済み＋発火時刻）を一覧表示する
3. The Streamlit UI shall X投稿の成否と投稿内容をログとして表示する
4. The Streamlit UI shall STT処理状態（動作中/停止中/エラー）およびX API接続状態を表示する
5. When 開始ボタンが押されたとき, the Streamlit UI shall 音声キャプチャとトリガー判定を開始する
6. When 停止ボタンが押されたとき, the Streamlit UI shall 音声キャプチャとトリガー判定を停止する
7. When リセットボタンが押されたとき, the Streamlit UI shall 全トリガーの発火状態をリセットする
8. The Streamlit UI shall サイドバーにトリガー設定ファイルのパス指定またはアップロード機能を提供する
9. The Streamlit UI shall サイドバーにドライランモードのON/OFF切り替えを提供する
10. The Streamlit UI shall サイドバーにSTTモデル選択（gpt-4o-mini-transcribe / gpt-4o-transcribe）を提供する
11. The Streamlit UI shall サイドバーにLLM判定モデル選択を提供する

### Requirement 6: 設定管理
**Objective:** As a LT登壇者, I want トリガー条件やAPI設定をファイルで管理したい, so that LTごとに異なる設定で柔軟に運用できる

#### Acceptance Criteria
1. The 設定モジュール shall YAML形式のトリガー設定ファイル（triggers.yaml）を読み込む
2. The 設定モジュール shall トリガー定義としてid、description（判定条件文）、post_text（投稿テキスト）を持つ構造をサポートする
3. The 設定モジュール shall settingsセクションでSTTモデル、LLMプロバイダー、LLMモデル、言語、バッファ秒数、判定間隔、ドライランフラグを管理する
4. The 設定モジュール shall APIキー類を.envファイルから読み込み、リポジトリには含めない
5. The 設定モジュール shall .env.exampleファイルを用意し、必要なキーの一覧を記載する

### Requirement 7: 非機能要件
**Objective:** As a LT登壇者, I want アプリケーションが安定的かつ低コストで動作してほしい, so that LT本番中に安心して使用できる

#### Acceptance Criteria
1. The FireLip shall 発話からトリガー発火まで15秒以内で処理する（STT＋LLM判定＋X投稿の合計）
2. While LT実行中のあいだ, the FireLip shall 15分間安定して動作し続ける
3. If LLM APIエラーが発生した場合, the FireLip shall リトライを行い、UIにエラーを表示する
4. The FireLip shall 15分のLT1回あたりのAPI利用料を$0.15以下に抑える
5. The FireLip shall macOS上のPython 3.11+環境で動作する
6. The FireLip shall APIキー類を.envファイルで管理し、リポジトリにはコミットしない
