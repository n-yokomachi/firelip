# Design Document

## Overview
**Purpose**: FireLipは、LT（ライトニングトーク）登壇者が発表中に特定の文脈を発話した際、事前設定したポストをXに自動投稿する機能を提供する。

**Users**: LT登壇者が、発表のキーモーメントをリアルタイムにSNSで共有するワークフローで利用する。

**Impact**: 音声キャプチャ→STT（REST API）→AIトリガー判定→X投稿→UI監視の一連のパイプラインを新規構築する。

### Goals
- LT中の発話をリアルタイムに文字起こしし、トリガー条件への意味的合致を判定する
- 判定結果に基づきXへの自動投稿（またはドライラン記録）を行う
- Streamlit UIで全プロセスをリアルタイムに監視・制御する
- 15分間の安定動作と15秒以内のトリガー発火レイテンシを達成する

### Non-Goals
- モバイルアプリやネイティブデスクトップアプリの提供
- 画像・動画の自動生成・添付
- マルチユーザー対応やユーザー認証
- スライド操作との自動連携（将来拡張）
- 投稿テキストのLLMによる動的生成（将来拡張）

## Architecture

### Architecture Pattern & Boundary Map

```mermaid
graph TB
    subgraph UI Layer
        StreamlitApp[Streamlit App]
    end

    subgraph Pipeline Thread
        AudioCapture[AudioCapture]
        STTClient[STT Client]
        TextBuffer[Text Buffer]
        TriggerAgent[Trigger Agent]
        XPoster[X Poster]
    end

    subgraph External Services
        Microphone[Microphone]
        OpenAITR[OpenAI Transcription API]
        LLMProvider[LLM Provider]
        XAPI[X API v2]
    end

    subgraph Configuration
        ConfigModule[Config Module]
        TriggersYAML[triggers.yaml]
        EnvFile[.env]
    end

    Microphone --> AudioCapture
    AudioCapture --> STTClient
    STTClient --> OpenAITR
    OpenAITR --> STTClient
    STTClient --> TextBuffer
    TextBuffer --> TriggerAgent
    TriggerAgent --> LLMProvider
    TriggerAgent --> XPoster
    XPoster --> XAPI
    StreamlitApp --> AudioCapture
    StreamlitApp --> TextBuffer
    StreamlitApp --> TriggerAgent
    ConfigModule --> TriggersYAML
    ConfigModule --> EnvFile
```

**Architecture Integration**:
- Selected pattern: パイプラインパターン — 音声入力から投稿までの直線的なデータフロー。シンプルで理解しやすく、デバッグが容易
- Domain/feature boundaries: UIレイヤー（Streamlit）とパイプラインスレッド（音声処理）を`st.session_state`で疎結合に接続
- New components rationale: 各モジュールはパイプラインの1段階を担当し、単一責任原則に従う
- 並行処理: パイプラインは別スレッドで実行し、StreamlitのリレンダリングサイクルとSTT処理を分離

### Technology Stack

| Layer | Choice / Version | Role in Feature | Notes |
|-------|------------------|-----------------|-------|
| Language | Python 3.11+ | 全コンポーネント | — |
| Audio Capture | sounddevice 0.5+ | マイク音声取得 | InputStream + callback |
| STT | OpenAI Transcription API (REST) | チャンク単位の文字起こし | POST /v1/audio/transcriptions、16kHz PCM16 |
| OpenAI Client | openai >=1.0 | Transcription APIクライアント | Python SDK |
| AI Agent | strands-agents >=1.23.0 | トリガー判定 | structured_output_model対応 |
| LLM Provider | Anthropic / Bedrock / OpenAI | 判定モデル | Strands model provider切替 |
| X Posting | tweepy 4.x | X API v2投稿 | OAuth 1.0a |
| UI | Streamlit 1.37+ | 監視・制御 | fragment、session_state |
| Config | PyYAML | YAML設定読み込み | triggers.yaml |
| Env | python-dotenv | 環境変数管理 | .env |

> 詳細な技術選定の根拠と調査結果は`research.md`を参照。

## System Flows

### メインパイプラインフロー

```mermaid
sequenceDiagram
    participant UI as Streamlit UI
    participant AC as AudioCapture
    participant STT as STT Client
    participant TB as TextBuffer
    participant TA as Trigger Agent
    participant XP as X Poster
    participant OAI as OpenAI Transcription API
    participant LLM as LLM Provider
    participant X as X API

    UI->>AC: 開始ボタン押下
    AC->>AC: マイクストリーム開始
    loop STTチャンク処理ループ (設定間隔ごと)
        AC->>STT: 蓄積された音声チャンク
        STT->>STT: WAVフォーマットに変換
        STT->>OAI: POST /v1/audio/transcriptions
        OAI-->>STT: 文字起こしテキスト
        STT->>TB: タイムスタンプ付きテキスト追加
    end

    loop トリガー判定ループ (5秒間隔)
        TB->>TA: 直近N秒分のテキスト + 未発火トリガー
        TA->>LLM: structured_output判定リクエスト
        LLM-->>TA: TriggerResult (matched_ids + reasoning)
        alt トリガー合致あり
            TA->>XP: post_text送信
            alt ドライランモード
                XP->>XP: ログ記録のみ
            else 実投稿モード
                XP->>X: POST /2/tweets
                X-->>XP: 投稿結果
            end
        end
        TA->>UI: 状態更新 (session_state)
    end

    UI->>AC: 停止ボタン押下
    AC->>AC: マイクストリーム停止
```

**Key Decisions**:
- STTはREST API（Transcription API）を使用。音声チャンクを一定間隔で蓄積し、バッチ送信する方式
- トリガー判定はポーリング方式（5秒間隔）。テキスト更新イベント駆動ではなく、レート制限と安定性を優先
- structured_outputで判定結果を取得後、アプリケーション側でX投稿を実行（エージェントにツール呼び出しを委任しない）

## Requirements Traceability

| Requirement | Summary | Components | Interfaces | Flows |
|-------------|---------|------------|------------|-------|
| 1.1 | 16kHz PCM音声取得 | AudioCapture | AudioCaptureService | メインパイプライン |
| 1.2 | 15分間連続入力 | AudioCapture | AudioCaptureService | メインパイプライン |
| 1.3 | マイクデバイス選択 | AudioCapture, Config | AudioCaptureService | — |
| 1.4 | リソース解放 | AudioCapture | AudioCaptureService | — |
| 2.1 | OpenAI Transcription API STT | STTClient | STTClientService | メインパイプライン |
| 2.2 | 日本語指定 | STTClient, Config | STTClientService | — |
| 2.3 | チャンク単位の音声送信 | STTClient | STTClientService | メインパイプライン |
| 2.4 | タイムスタンプ付きバッファ | TextBuffer | TextBufferService | メインパイプライン |
| 2.5 | STTモデル切替 | STTClient, Config | STTClientService | — |
| 2.6 | APIエラー時リトライ | STTClient | STTClientService | — |
| 3.1 | Strands structured_output | TriggerAgent, Models | TriggerAgentService | メインパイプライン |
| 3.2 | バッファテキストで判定 | TriggerAgent, TextBuffer | TriggerAgentService | メインパイプライン |
| 3.3 | 判定間隔5秒 | TriggerAgent | TriggerAgentService | メインパイプライン |
| 3.4 | 意味的合致判定 | TriggerAgent | TriggerAgentService | — |
| 3.5 | 複数トリガー同時合致 | TriggerAgent, Models | TriggerAgentService | — |
| 3.6 | 重複発火防止 | TriggerAgent | TriggerAgentService | — |
| 3.7 | LLMプロバイダー切替 | TriggerAgent, Config | TriggerAgentService | — |
| 3.8 | 判定理由出力 | TriggerAgent, Models | TriggerAgentService | — |
| 4.1 | X API v2 tweepy投稿 | XPoster | XPosterService | メインパイプライン |
| 4.2 | post_text投稿 | XPoster | XPosterService | メインパイプライン |
| 4.3 | アプリ側からの投稿実行 | XPoster | XPosterService | メインパイプライン |
| 4.4 | 投稿ログ記録 | XPoster | XPosterService | — |
| 4.5 | 投稿失敗時非停止 | XPoster | XPosterService | — |
| 4.6 | ドライランモード | XPoster, Config | XPosterService | メインパイプライン |
| 5.1-5.11 | Streamlit UI全般 | StreamlitApp | — | — |
| 6.1-6.5 | 設定管理全般 | Config, Models | ConfigService | — |
| 7.1-7.6 | 非機能要件全般 | 全コンポーネント | — | — |

## Components and Interfaces

| Component | Domain/Layer | Intent | Req Coverage | Key Dependencies | Contracts |
|-----------|--------------|--------|--------------|------------------|-----------|
| AudioCapture | Infrastructure | マイク音声をPCM16チャンクとして取得 | 1.1-1.4 | sounddevice (P0) | Service |
| STTClient | Infrastructure | OpenAI Transcription API（REST）でチャンク単位の文字起こし | 2.1-2.6 | openai (P0) | Service |
| TextBuffer | Domain | タイムスタンプ付き文字起こしテキストの蓄積・取得 | 2.4, 3.2 | なし | Service, State |
| TriggerAgent | Domain | Strands Agentsでトリガー判定 | 3.1-3.8 | strands-agents (P0), LLM Provider (P0) | Service |
| XPoster | Infrastructure | X API v2でツイート投稿 | 4.1-4.6 | tweepy (P0), X API (P0) | Service |
| Config | Infrastructure | YAML/env設定の読み込み・管理 | 6.1-6.5 | PyYAML (P1), python-dotenv (P1) | Service |
| Models | Domain | Pydanticデータモデル定義 | 3.1, 6.2 | pydantic (P0) | — |
| StreamlitApp | Presentation | UI表示・操作・状態管理 | 5.1-5.11 | streamlit (P0) | State |

### Infrastructure Layer

#### AudioCapture

| Field | Detail |
|-------|--------|
| Intent | PCのマイクからリアルタイムに音声データを取得し、キューに出力する |
| Requirements | 1.1, 1.2, 1.3, 1.4 |

**Responsibilities & Constraints**
- sounddevice.InputStreamでコールバックベースの音声取得
- 16kHz、モノラル、int16（PCM16）フォーマット
- 音声チャンクをthread-safeなキューに格納
- マイクデバイスの列挙と選択機能

**Dependencies**
- External: sounddevice — 音声入力 (P0)
- Outbound: STTClient — 音声チャンク提供 (P0)

**Contracts**: Service [x]

##### Service Interface
```python
class AudioCaptureService:
    def list_devices(self) -> list[AudioDevice]: ...
    def start(self, device_id: int | None = None) -> None: ...
    def stop(self) -> None: ...
    def get_audio_queue(self) -> queue.Queue[bytes]: ...
    def is_running(self) -> bool: ...
```
- Preconditions: sounddeviceが利用可能であること
- Postconditions: start後、音声チャンクがキューに蓄積される
- Invariants: 1つのストリームのみ同時に動作

#### STTClient

| Field | Detail |
|-------|--------|
| Intent | OpenAI Transcription API（REST）で蓄積した音声チャンクを文字起こしする |
| Requirements | 2.1, 2.2, 2.3, 2.4, 2.5, 2.6 |

**Responsibilities & Constraints**
- AudioCaptureから音声チャンクを受け取り、設定間隔ごとに蓄積
- 蓄積した音声をWAVフォーマットに変換し、`POST /v1/audio/transcriptions`に送信
- レスポンスから文字起こしテキストを抽出してTextBufferに追加
- APIリクエスト失敗時のリトライ（最大3回、指数バックオフ）

**Dependencies**
- Inbound: AudioCapture — 音声チャンク (P0)
- Outbound: TextBuffer — 文字起こしテキスト (P0)
- External: OpenAI Transcription API — REST (P0)
- External: openai — Python SDKクライアント (P0)

**Contracts**: Service [x]

##### Service Interface
```python
class STTClientService:
    def transcribe(self, audio_data: bytes) -> str: ...
    def set_model(self, model: str) -> None: ...
    def set_language(self, language: str) -> None: ...
```
- Preconditions: OPENAI_API_KEYが設定されていること
- Postconditions: 音声データに対応する文字起こしテキストが返される
- Invariants: 1リクエストの失敗が後続リクエストに影響しない

**Implementation Notes**
- 音声フォーマット: PCM16、16kHz、モノラル（要件通り）
- チャンク間隔: 設定ファイルで指定（デフォルト5秒）。音声を蓄積し一括送信
- WAV変換: `io.BytesIO` + `wave`モジュールでインメモリ変換
- コスト: gpt-4o-mini-transcribe $0.003/分、gpt-4o-transcribe $0.006/分
- リトライ: 最大3回、指数バックオフ（初期1秒、最大10秒）

#### XPoster

| Field | Detail |
|-------|--------|
| Intent | tweepyでX API v2にツイートを投稿する（ドライラン対応） |
| Requirements | 4.1, 4.2, 4.3, 4.4, 4.5, 4.6 |

**Responsibilities & Constraints**
- tweepy.Clientでの認証（OAuth 1.0a）
- ツイート投稿（テキストのみ）
- ドライランモード対応
- 投稿成功/失敗のログ記録
- アプリケーション側から直接呼び出し（エージェントのツールとしては使用しない）

**Dependencies**
- Inbound: TriggerAgent — 投稿指示 (P0)
- External: X API v2 — ツイート投稿 (P0)
- External: tweepy — APIクライアント (P0)

**Contracts**: Service [x]

##### Service Interface
```python
class XPosterService:
    def post_tweet(self, trigger_id: str, text: str) -> PostResult: ...
    def is_dry_run(self) -> bool: ...
    def set_dry_run(self, enabled: bool) -> None: ...
```
- Preconditions: X API認証情報が設定されていること（ドライランモード以外）
- Postconditions: 投稿結果がPostResultとして返される
- Invariants: ドライランモードでは実際の投稿は行われない

**Implementation Notes**
- X API Free Tier制限: 24時間あたり17ツイート（要件定義の「月1,500」は不正確）
- エラーハンドリング: 投稿失敗時はエラーログのみ、アプリは継続

### Domain Layer

#### TextBuffer

| Field | Detail |
|-------|--------|
| Intent | タイムスタンプ付き文字起こしテキストを時系列に蓄積し、指定秒数分を取得する |
| Requirements | 2.4, 3.2 |

**Responsibilities & Constraints**
- スレッドセーフなテキスト蓄積
- タイムスタンプによる時間範囲取得
- 直近N秒分のテキスト結合取得

**Dependencies**
- Inbound: STTClient — テキスト追加 (P0)
- Outbound: TriggerAgent — テキスト提供 (P0)

**Contracts**: Service [x] / State [x]

##### Service Interface
```python
class TextBufferService:
    def add_text(self, text: str, timestamp: float) -> None: ...
    def get_recent_text(self, seconds: float) -> str: ...
    def get_all_entries(self) -> list[TranscriptionEntry]: ...
    def clear(self) -> None: ...
```

##### State Management
- State model: `list[TranscriptionEntry]` — タイムスタンプ付きテキストのリスト
- Persistence: インメモリのみ（セッション中のみ保持）
- Concurrency: `threading.Lock`で排他制御

#### TriggerAgent

| Field | Detail |
|-------|--------|
| Intent | Strands Agentsでトリガー条件と文字起こしテキストの意味的合致を判定する |
| Requirements | 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8 |

**Responsibilities & Constraints**
- Strands Agents SDKでエージェント作成
- `structured_output_model=TriggerResult`で型安全な判定結果取得
- 未発火トリガーのみを判定対象とする
- 判定間隔の最短5秒制御
- LLMプロバイダーの動的切替

**Dependencies**
- Inbound: TextBuffer — 文字起こしテキスト (P0)
- Outbound: XPoster — 投稿指示 (P0)
- External: Strands Agents SDK — エージェントフレームワーク (P0)
- External: LLM Provider (Anthropic/Bedrock/OpenAI) — 判定モデル (P0)

**Contracts**: Service [x]

##### Service Interface
```python
class TriggerAgentService:
    def evaluate(
        self, transcript: str, pending_triggers: list[TriggerConfig]
    ) -> TriggerResult: ...
    def set_provider(self, provider: str, model_id: str) -> None: ...
```
- Preconditions: LLM APIキーが設定されていること、pending_triggersが空でないこと
- Postconditions: TriggerResultにmatched_trigger_idsとreasoningが設定される
- Invariants: 同一トリガーIDは1セッションで1回のみ発火可能

**Implementation Notes**
- `strands-agents>=1.23.0`を使用（`structured_output_model`パラメータ対応）
- システムプロンプトで判定ルールを定義（保守的判定、意味的合致、複数合致対応）
- `ModelRetryStrategy(max_attempts=3)`でスロットリング対策

#### Models（Pydanticデータモデル）

| Field | Detail |
|-------|--------|
| Intent | アプリケーション全体で使用するデータ構造の型安全な定義 |
| Requirements | 3.1, 6.2 |

**Implementation Notes**: コンポーネント間のデータ契約として使用。

### Configuration Layer

#### Config

| Field | Detail |
|-------|--------|
| Intent | triggers.yamlと.envからアプリケーション設定を読み込む |
| Requirements | 6.1, 6.2, 6.3, 6.4, 6.5 |

**Contracts**: Service [x]

##### Service Interface
```python
class ConfigService:
    @classmethod
    def load(cls, trigger_file: str = "triggers.yaml") -> AppConfig: ...
```

### Presentation Layer

#### StreamlitApp

| Field | Detail |
|-------|--------|
| Intent | リアルタイム監視UI、操作ボタン、設定サイドバーを提供する |
| Requirements | 5.1-5.11 |

**Implementation Notes**
- `st.session_state`で全状態を管理
- `@st.fragment(run_every="2s")`でリアルタイム表示を更新
- バックグラウンドスレッド（パイプライン）との通信は`st.session_state`経由
- 操作: 開始/停止ボタン、リセットボタン
- サイドバー: トリガーファイル選択、ドライランスイッチ、モデル選択

## Data Models

### Domain Model

```mermaid
erDiagram
    AppConfig ||--|| Settings : contains
    AppConfig ||--|{ TriggerConfig : contains
    Settings {
        string stt_model
        string llm_provider
        string llm_model
        string language
        int buffer_seconds
        int check_interval_seconds
        bool dry_run
    }
    TriggerConfig {
        string id
        string description
        string post_text
    }
    TriggerState {
        string trigger_id
        bool fired
        float fired_at
    }
    TriggerResult {
        list matched_trigger_ids
        string reasoning
    }
    TranscriptionEntry {
        string text
        float timestamp
    }
    PostResult {
        bool success
        string trigger_id
        string message
        float timestamp
    }
```

### Logical Data Model

**構造定義**:

```python
class Settings(BaseModel):
    stt_model: str = "gpt-4o-mini-transcribe"
    llm_provider: str = "anthropic"
    llm_model: str = "claude-haiku-4-5-20251001"
    language: str = "ja"
    buffer_seconds: int = 45
    check_interval_seconds: int = 5
    dry_run: bool = True

class TriggerConfig(BaseModel):
    id: str
    description: str
    post_text: str

class AppConfig(BaseModel):
    settings: Settings
    triggers: list[TriggerConfig]

class TriggerResult(BaseModel):
    """Strands Agents structured_outputで使用するトリガー判定結果"""
    matched_trigger_ids: list[str] = Field(
        description="合致したトリガーIDのリスト。該当なしの場合は空リスト"
    )
    reasoning: str = Field(
        description="判定理由の説明（デバッグ・ログ用）"
    )

class TriggerState(BaseModel):
    trigger_id: str
    fired: bool = False
    fired_at: float | None = None

class TranscriptionEntry(BaseModel):
    text: str
    timestamp: float

class PostResult(BaseModel):
    success: bool
    trigger_id: str
    message: str
    timestamp: float
```

**Consistency & Integrity**:
- TriggerState: インメモリ管理、セッション中のみ保持
- TranscriptionEntry: TextBufferにリスト形式で蓄積
- TriggerResult: エージェント呼び出しごとに生成（永続化なし）

## Error Handling

### Error Strategy
各コンポーネントでエラーをキャッチし、UIに通知しつつアプリケーション全体は継続する。

### Error Categories and Responses
**External API Errors**:
- OpenAI Transcription APIエラー → リトライ（指数バックオフ、最大3回）、失敗チャンクはスキップして次へ
- LLM APIスロットリング → `ModelRetryStrategy`で自動リトライ
- X API投稿失敗 → エラーログ記録、アプリ継続

**Configuration Errors**:
- triggers.yaml不正 → バリデーションエラー表示、起動中断
- .env未設定 → 該当機能の無効化（ドライランモードへのフォールバック）

### Monitoring
- 全コンポーネントのログ出力（Pythonのloggingモジュール）
- Streamlit UIに接続ステータスと直近エラーを表示

## Testing Strategy

### Unit Tests
- `test_models.py`: Pydanticモデルのバリデーション
- `test_text_buffer.py`: TextBufferの時間範囲取得とスレッドセーフ性
- `test_config.py`: YAML設定の読み込みとデフォルト値
- `test_trigger_agent.py`: TriggerAgentのプロバイダー切替とstructured_output

### Integration Tests
- `test_x_poster.py`: tweepyモックでの投稿ロジック（ドライラン含む）
- `test_stt_client.py`: OpenAI APIモックでのSTTクライアント文字起こし・リトライ
- `test_pipeline.py`: パイプライン全体の統合テスト（モック使用）

### E2E Tests
- マイク→STT→トリガー判定→ドライラン投稿の全フロー（ローカル実行）
- Streamlit UIの開始/停止/リセット操作

## Security Considerations
- APIキー類は`.env`で管理、`.gitignore`に追加
- `.env.example`に必要なキー一覧を記載
- OpenAI APIリクエストにはAPIキーをAuthorizationヘッダーで送信
- ログにAPIキーが出力されないよう注意

## Performance & Scalability
- **レイテンシ目標**: 発話→トリガー発火 15秒以内
  - 音声チャンク蓄積: 5秒（設定間隔）
  - STT API: 1-2秒（REST リクエスト/レスポンス）
  - バッファ蓄積〜判定: 0-5秒（判定間隔による）
  - LLM判定: 2-5秒
  - X投稿: 1-2秒
- **コスト目標**: 15分のLT1回 $0.15以下
  - STT（Transcription API）: ~$0.045（gpt-4o-mini-transcribe $0.003/分 × 15分）〜$0.09（gpt-4o-transcribe $0.006/分 × 15分）
  - LLM判定: ~$0.01-0.05（判定回数による）
  - 合計: ~$0.06-0.14 → **目標達成可能**
- **安定性**: 15分間の連続動作、REST APIのためセッション期限なし
