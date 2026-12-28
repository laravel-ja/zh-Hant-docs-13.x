# Laravel AI SDK

- [簡介](#introduction)
- [安裝](#installation)
    - [設定](#configuration)
    - [自訂基礎 URL](#custom-base-urls)
    - [與 OpenAI 相容的服務提供者](#openai-compatible-providers)
    - [隨選服務提供者](#on-demand-providers)
    - [服務提供者支援](#provider-support)
- [代理](#agents)
    - [提示](#prompting)
    - [對話情境](#conversation-context)
    - [結構化輸出](#structured-output)
    - [附件](#attachments)
    - [串流](#streaming)
    - [廣播](#broadcasting)
    - [佇列處理](#queueing)
    - [工具](#tools)
    - [延遲載入工具](#deferred-tool-loading)
    - [檔案儲存工具](#file-storage-tools)
    - [MCP 工具](#mcp-tools)
    - [技能](#skills)
    - [服務提供者工具](#provider-tools)
    - [子代理](#sub-agents)
    - [中介層](#middleware)
    - [匿名代理](#anonymous-agents)
    - [代理設定](#agent-configuration)
    - [服務提供者選項](#provider-options)
    - [提示快取](#prompt-caching)
- [人工工具核准](#human-tool-approval)
    - [完整核准流程](#complete-approval-flow)
- [圖片](#images)
- [音訊 (TTS)](#audio)
- [轉錄 (STT)](#transcription)
- [文字摘要](#text-summarization)
- [嵌入](#embeddings)
    - [多模態嵌入](#multimodal-embeddings)
    - [查詢嵌入](#querying-embeddings)
    - [快取嵌入](#caching-embeddings)
- [重新排序](#reranking)
    - [重新排序集合](#reranking-collections)
- [分類](#classification)
    - [分類圖片](#classifying-images)
    - [是或否決策](#yes-or-no-decisions)
    - [從集合中選擇](#choosing-from-collections)
- [檔案](#files)
    - [在對話中使用已儲存的檔案](#using-stored-files-in-conversations)
- [向量存放區](#vector-stores)
    - [將檔案加入存放區](#adding-files-to-stores)
    - [列出存放區中的文件](#listing-store-documents)
- [使用量](#usage)
- [容錯移轉](#failover)
- [測試](#testing)
    - [代理](#testing-agents)
    - [圖片](#testing-images)
    - [音訊](#testing-audio)
    - [轉錄](#testing-transcriptions)
    - [嵌入](#testing-embeddings)
    - [重新排序](#testing-reranking)
    - [分類](#testing-classification)
    - [檔案](#testing-files)
    - [向量存放區](#testing-vector-stores)
- [事件](#events)

<a name="introduction"></a>
## 簡介

[Laravel AI SDK](https://github.com/laravel/ai) 提供統一且富表達力的 API，用來與 OpenAI、Anthropic、Gemini 等 AI 服務提供者互動。透過 AI SDK，您可以建構具備工具與結構化輸出的智慧代理、產生圖片、合成與轉錄音訊、建立向量嵌入，以及更多功能 —— 全都使用一致且符合 Laravel 習慣的介面。

若要將您的代理連接到 Slack、Telegram、GitHub 或網頁聊天，請使用 [Laravel Converse](/docs/{{version}}/converse)。若想從已經完整串接好的設定開始建立新代理，請使用 [Agent Kit](/docs/{{version}}/agent-kit)。

<a name="installation"></a>
## 安裝

您可以透過 Composer 安裝 Laravel AI SDK：

```shell
composer require laravel/ai
```

接著，您應該使用 `vendor:publish` Artisan 指令發佈 AI SDK 的設定與遷移檔案：

```shell
php artisan vendor:publish --provider="Laravel\Ai\AiServiceProvider"
```

最後，您應該執行應用程式的資料庫遷移。這會建立 `agent_conversations` 與 `agent_conversation_messages` 資料表，AI SDK 用它來儲存對話內容：

```shell
php artisan migrate
```

<a name="configuration"></a>
### 設定

您可以在應用程式的 `config/ai.php` 設定檔中定義 AI 服務提供者的認證資料，或是在應用程式的 `.env` 檔案中定義為環境變數：

```ini
ANTHROPIC_API_KEY=
AZURE_OPENAI_API_KEY=
COHERE_API_KEY=
DEEPSEEK_API_KEY=
ELEVENLABS_API_KEY=
GEMINI_API_KEY=
GROQ_API_KEY=
LARAVEL_CLOUD_MODEL_GATEWAY_API_KEY=
MISTRAL_API_KEY=
OLLAMA_API_KEY=
OPENAI_API_KEY=
OPENAI_COMPATIBLE_API_KEY=
OPENAI_COMPATIBLE_URL=
OPENROUTER_API_KEY=
JINA_API_KEY=
TYPESAFE_API_KEY=
VOYAGEAI_API_KEY=
XAI_API_KEY=
```

用於文字、圖片、音訊、轉錄與嵌入的預設模型，也可以在應用程式的 `config/ai.php` 設定檔中設定。

<a name="custom-base-urls"></a>
### 自訂基礎 URL

預設情況下，Laravel AI SDK 會直接連線到各服務提供者的公開 API 端點。不過，您可能需要將請求路由到不同的端點 —— 例如使用代理服務集中管理 API 金鑰、實作速率限制，或將流量路由通過企業閘道。

您可以透過在服務提供者設定中加入 `url` 參數來設定自訂基礎 URL：

```php
'providers' => [
    'openai' => [
        'driver' => 'openai',
        'key' => env('OPENAI_API_KEY'),
        'url' => env('OPENAI_URL'),
    ],

    'anthropic' => [
        'driver' => 'anthropic',
        'key' => env('ANTHROPIC_API_KEY'),
        'url' => env('ANTHROPIC_URL'),
    ],
],
```

當您透過代理服務（例如 LiteLLM 或 Azure OpenAI Gateway）路由請求，或使用替代端點時，這會很有用。

以下服務提供者支援自訂基礎 URL：OpenAI、Anthropic、Gemini、Groq、Cohere、DeepSeek、xAI、OpenRouter 與 TypeSafe。

<a name="openai-compatible-providers"></a>
### 與 OpenAI 相容的服務提供者

如果您使用的是與 OpenAI 相容的 API，例如 LM Studio、vLLM、Together、Fireworks 或本機閘道，您可以設定 `openai-compatible` 服務提供者。`url` 選項為必填，而 `key` 選項為選填，提供時會以 Bearer 權杖傳送：

```php
'providers' => [
    'local' => [
        'driver' => 'openai-compatible',
        'url' => env('LOCAL_AI_URL'),
        'key' => env('LOCAL_AI_API_KEY'),
    ],
],
```

設定完成後，您可以像使用其他服務提供者一樣使用這個具名服務提供者：

```php
agent()->prompt('What is Laravel?', provider: 'local', model: 'local-model');
```

您也可以為服務提供者設定預設文字模型，這樣就不需要明確傳入模型：

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'text' => [
            'default' => env('LOCAL_AI_MODEL'),
        ],
    ],
],
```

您可以在設定中定義 `headers` 陣列，為該服務提供者送出的每個請求加入自訂 HTTP 標頭。當端點除了 Bearer 權杖之外還需要額外的識別或身分驗證標頭時，這會很有用：

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'headers' => [
        'X-Tenant-Id' => env('LOCAL_AI_TENANT_ID'),
    ],
],
```

與 OpenAI 相容的服務提供者支援文字產生、串流、工具、結構化輸出、圖片附件、嵌入、轉錄與分類。如果您的端點需要額外的請求主體欄位，請使用[服務提供者選項](#provider-options)提供。

<a name="openai-compatible-embeddings"></a>
#### 與 OpenAI 相容的嵌入

由於任意端點沒有已知的模型，若要在與 OpenAI 相容的服務提供者上使用 `embeddings()`，您必須設定預設的嵌入模型。您也可以設定固定的維度值；若省略，請求會在不帶 `dimensions` 參數的情況下傳送，並使用模型原生的維度。

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'embeddings' => [
            'default' => 'text-embedding-qwen3-embedding-0.6b',
            'dimensions' => 1024, // optional
        ],
    ],
],
```

<a name="openai-compatible-transcriptions"></a>
#### 與 OpenAI 相容的轉錄

同樣地，若要在與 OpenAI 相容的服務提供者上使用 `Transcription`，您必須設定預設的轉錄模型。音訊會以標準的 multipart 請求上傳到端點的 `/audio/transcriptions` 路由：

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'transcription' => [
            'default' => 'whisper-1',
        ],
    ],
],
```

> [!NOTE]
> 與 OpenAI 相容的服務提供者以及 Groq 服務提供者不支援說話者分離（diarization）。在這些服務提供者上呼叫 `diarize` 方法會擲出例外。

<a name="openai-compatible-classification"></a>
#### 與 OpenAI 相容的分類

如果您的端點實作了 OpenAI 的 decisions 端點，您可以在與 OpenAI 相容的服務提供者上使用[分類](#classification)。SDK 會將問題傳送到端點的 `/decisions` 路由，並支援[圖片附件](#classifying-images)。由於 SDK 不知道您的端點支援哪些模型，請設定預設的分類模型，或將模型傳入 `classify` 方法：

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'classification' => [
            'default' => env('LOCAL_AI_MODEL'),
        ],
    ],
],
```

<a name="on-demand-providers"></a>
### 隨選服務提供者

有時您可能需要使用未定義在應用程式設定檔中的服務提供者認證資料，例如在多租用戶應用程式中為每個租用戶儲存在資料庫裡的 API 金鑰。您可以使用 `Ai::build` 方法從設定陣列建立服務提供者。該陣列的結構應該與應用程式 `config/ai.php` 設定檔中的服務提供者項目相同：

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Ai;

$response = (new SalesCoach)->prompt('Analyze this sales transcript...', provider: [
    Ai::build([
        'driver' => 'anthropic',
        'key' => $user->anthropic_key,
    ]),
]);
```

隨選服務提供者可用在任何接受服務提供者的地方，包括[容錯移轉](#failover)清單，以及產生圖片、音訊、轉錄與嵌入時。若要為隨選服務提供者指定模型，請在其設定中包含 `models` 陣列：

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...', provider: [
    Ai::build(['driver' => 'anthropic', 'key' => $user->anthropic_key]),
    Ai::build([
        'driver' => 'openai',
        'key' => $user->openai_key,
        'models' => ['text' => ['default' => 'gpt-6']],
    ]),
]);
```

當代理應該一律使用隨選服務提供者時，您可以從代理的 `provider` 方法回傳該服務提供者。由於服務提供者會在代理被使用時重新建構，這種做法也很適合[佇列處理](#queueing)的代理：

```php
use Laravel\Ai\Ai;
use Laravel\Ai\Providers\Provider;

public function provider(): Provider
{
    return Ai::build($this->user->aiConfiguration());
}
```

> [!NOTE]
> 您應該如上方範例所示，以陣列的形式傳入隨選服務提供者。如果您在隨選服務提供者的設定陣列中指定 `name`，該名稱可能不會對應到內建服務提供者，或您 `config/ai.php` 設定檔中定義的服務提供者。

<a name="provider-support"></a>
### 服務提供者支援

AI SDK 在各項功能中支援多種服務提供者。下表摘要說明每項功能可使用的服務提供者：

<div class="overflow-auto">

| 功能 | 服務提供者 |
|---|---|
| 文字 | OpenAI, OpenAI Compatible, Anthropic, Gemini, Azure, Bedrock, Groq, xAI, DeepSeek, Mistral, Ollama, OpenRouter, Cohere, Laravel Cloud |
| 圖片 | OpenAI, Gemini, xAI, Azure, Bedrock, OpenRouter |
| TTS | OpenAI, ElevenLabs, Gemini, Mistral, OpenRouter |
| STT | OpenAI, OpenAI Compatible, ElevenLabs, Groq, Mistral, Gemini, OpenRouter |
| 嵌入 | OpenAI, OpenAI Compatible, Gemini, Azure, Bedrock, Cohere, Mistral, Jina, VoyageAI, Ollama, OpenRouter, Laravel Cloud |
| 重新排序 | Cohere, Jina, VoyageAI, Bedrock, OpenRouter |
| 分類 | OpenAI, OpenAI Compatible, Gemini, TypeSafe, OpenRouter, Laravel Cloud |
| 檔案 | OpenAI, Anthropic, Gemini, Azure, OpenRouter |

</div>

您可以在程式碼中使用 `Laravel\Ai\Enums\Lab` 列舉來參照服務提供者，而不必使用純字串：

```php
use Laravel\Ai\Enums\Lab;

Lab::Anthropic;
Lab::OpenAI;
Lab::OpenAICompatible;
Lab::Gemini;
// ...
```

<a name="agents"></a>
## 代理

代理是在 Laravel AI SDK 中與 AI 服務提供者互動的基本建構區塊。每個代理都是一個專用的 PHP 類別，封裝了與大型語言模型互動所需的指示、對話情境、工具與輸出結構描述。您可以將代理視為專精的助理 —— 銷售教練、文件分析器、支援機器人 —— 您只需設定一次，就能在整個應用程式中依需要向它下提示。

您可以透過 `make:agent` Artisan 指令建立代理：

```shell
php artisan make:agent SalesCoach

php artisan make:agent SalesCoach --structured
```

在產生的代理類別中，您可以定義系統提示／指示、訊息內容、可用工具與輸出結構描述（若適用）：

```php
<?php

namespace App\Ai\Agents;

use App\Ai\Tools\RetrievePreviousTranscripts;
use App\Models\History;
use App\Models\User;
use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Messages\Message;
use Laravel\Ai\Promptable;
use Stringable;

class SalesCoach implements Agent, Conversational, HasTools, HasStructuredOutput
{
    use Promptable;

    public function __construct(public User $user) {}

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return 'You are a sales coach, analyzing transcripts and providing feedback and an overall sales strength score.';
    }

    /**
     * Get the list of messages comprising the conversation so far.
     */
    public function messages(): iterable
    {
        return History::where('user_id', $this->user->id)
            ->latest()
            ->limit(50)
            ->get()
            ->reverse()
            ->map(function ($message) {
                return new Message($message->role, $message->content);
            })->all();
    }

    /**
     * Get the tools available to the agent.
     *
     * @return Tool[]
     */
    public function tools(): iterable
    {
        return [
            new RetrievePreviousTranscripts,
        ];
    }

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'feedback' => $schema->string()->required(),
            'score' => $schema->integer()->min(1)->max(10)->required(),
        ];
    }
}
```

<a name="prompting"></a>
### 提示

若要向代理下提示，請先使用 `make` 方法或一般的建構方式建立執行個體，然後呼叫 `prompt`：

```php
$response = (new SalesCoach)
    ->prompt('Analyze this sales transcript...');

return (string) $response;
```

`make` 方法會從容器解析您的代理，使依賴注入能自動進行。您也可以將引數傳入代理的建構子：

```php
$agent = SalesCoach::make(user: $user);
```

藉由將額外引數傳入 `prompt` 方法，您可以在下提示時覆寫預設的服務提供者、模型或 HTTP 逾時：

```php
$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: Lab::Anthropic,
    model: 'claude-sonnet-5',
    timeout: 120,
);
```

<a name="raw-http-responses"></a>
#### 原始 HTTP 回應

從文字產生代理傳回的每個回應，都會透過 `raw` 屬性公開底層服務提供者 API 呼叫的原始 HTTP 回應。這讓您能存取不屬於 AI SDK 泛用回應的服務提供者特定資訊 —— 速率限制標頭、請求 ID 或其他實際的酬載欄位：

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

$response->raw; // Illuminate\Http\Client\Response|null

$response->raw->header('X-RateLimit-Remaining-Requests');
$response->raw->json('id');
```

在工具呼叫迴圈中，每個步驟都會保留其自身請求的原始回應：

```php
foreach ($response->steps as $step) {
    $step->raw?->header('X-RateLimit-Remaining-Requests');
}
```

圖片、轉錄、嵌入、重新排序、分類與檔案回應也都會公開相同的 `raw` 屬性。例如，您可以讀取 OpenRouter 為某個請求回報的成本：

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for(['Hello world'])->generate(provider: 'openrouter');

$response->raw?->json('usage.cost');
```

> **注意：** 在串流回應時、使用 Bedrock 服務提供者時（它透過 AWS SDK 而非 HTTP 用戶端執行 API 呼叫）、完全由[快取](#caching-embeddings)提供的嵌入、序列化後的回應，以及模擬回應（除非透過 `withRawResponse` 明確提供），`raw` 屬性會是 `null`。

<a name="conversation-context"></a>
### 對話情境

如果您的代理實作了 `Conversational` 介面，您可以使用 `messages` 方法回傳先前的對話情境（若適用）：

```php
/**
 * Get the list of messages comprising the conversation so far.
 */
public function messages(): iterable
{
    return $this->user->history()
        ->latest()
        ->limit(50)
        ->get()
        ->reverse()
        ->map(fn ($message) => new Message(
            $message->role, $message->content,
        ))->all();
}
```

如果您的代理未實作 `Conversational` 介面，您可以使用 `withMessages` 方法為單次執行提供對話歷史記錄，例如由應用程式前端傳送的歷史記錄：

```php
use Laravel\Ai\Messages\Message;

$response = (new SalesCoach)
    ->withMessages([
        new Message('user', 'Analyze this sales transcript...'),
        new Message('assistant', 'The rep never asked for the close.'),
    ])
    ->prompt('What should they say next time?');
```

實作 `Conversational` 介面的代理會自行載入歷史記錄，因此同時結合兩種做法會擲出 `LogicException`。

<a name="remembering-conversations"></a>
#### 記住對話

> **警告：** 在使用 `RemembersConversations` trait 之前，您應該使用 `vendor:publish` Artisan 指令發佈並執行 AI SDK 的遷移。這些遷移會建立儲存對話所需的資料表。

如果您希望 Laravel 自動為代理儲存與取出對話歷史記錄，您可以使用 `RemembersConversations` trait。這個 trait 提供簡單的方式將對話訊息保存到資料庫，而不需要手動實作 `Conversational` 介面：

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, Conversational
{
    use Promptable, RemembersConversations;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): string
    {
        return 'You are a sales coach...';
    }
}
```

使用 `RemembersConversations` trait 時，請不要在代理類別中手動定義 `messages` 方法。如果存在 `messages` 方法，它會優先於 trait 的實作，對話歷史記錄就不會從資料庫載入。

若要為使用者開始新的對話，請在下提示之前呼叫 `forUser` 方法：

```php
$response = (new SalesCoach)->forUser($user)->prompt('Hello!');

$conversationId = $response->conversationId;
```

對話 ID 會隨回應一併傳回，您可以將其儲存以供日後參照。如果您想使用 Eloquent 擷取使用者的所有對話，可以將 `HasConversations` trait 加入您的使用者模型：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Laravel\Ai\Concerns\HasConversations;

class User extends Authenticatable
{
    use HasConversations;
}
```

將 trait 加入模型後，您就可以透過 `conversations` 關聯取出並查詢該使用者的對話：

```php
$conversations = $user->conversations()
    ->latest('updated_at')
    ->paginate(20);
```

若要繼續既有的對話，請使用 `continue` 方法：

```php
$response = (new SalesCoach)
    ->continue($conversationId, as: $user)
    ->prompt('Tell me more about that.');
```

`continueOrStart` 方法可用來繼續指定的對話，或在指定的 ID 為 `null` 時開始新的對話：

```php
$response = (new SalesCoach)
    ->continueOrStart($conversationId, as: $user)
    ->prompt('Hello!');
```

使用 `RemembersConversations` trait 時，先前的訊息會自動載入，並在下提示時包含在對話情境中。每次互動後，新訊息（使用者與助理雙方）會自動儲存。每個回應也會包含所儲存之對話與訊息的 ID：

```php
$response->conversationId;
$response->userMessageId;
$response->assistantMessageId;
```

預設情況下，AI SDK 會額外發出一次 AI 請求，為每個新對話產生標題。如果您想停用 AI 產生的對話標題，可以在應用程式的 `config/ai.php` 設定檔中將 `ai.conversations.generate_title` 設定選項設為 `false`：

```php
'conversations' => [
    'generate_title' => false,
],
```

當停用 AI 產生的對話標題時，會改用初始提示的截斷版本作為對話的標題。

<a name="conversation-participants"></a>
#### 對話參與者

雖然使用者是最常見的對話參與者，對話也可以屬於任何 Eloquent 模型。請使用 `forParticipant` 方法為其他類型的模型開始對話：

```php
$response = (new SalesCoach)
    ->forParticipant($team)
    ->prompt('Review our latest sales results.');
```

參與者的 morph class 與主鍵會與對話一起儲存。因此，不同類型但主鍵相同的模型（例如 `User` ID `1` 與 `Team` ID `1`）會有各自獨立的對話歷史記錄。`forUser` 方法是 `forParticipant` 的別名。

您可以使用 `continueLastConversation` 方法，繼續該參與者與此代理最近的一次對話。對話的範圍限定在代理，因此只會繼續該代理曾參與的對話：

```php
$response = (new SalesCoach)
    ->continueLastConversation($team)
    ->prompt('Tell me more about that.');
```

繼續特定對話時，請將參與者傳入 `continue` 方法：

```php
$response = (new SalesCoach)
    ->continue($conversationId, as: $team)
    ->prompt('Tell me more about that.');
```

`HasConversations` trait 可以加入任何參與對話的 Eloquent 模型。產生的 `conversations` 關聯是限定在該模型類型與主鍵範圍內的多型關聯。您也可以透過反向關聯存取擁有該對話的參與者：

```php
$conversations = $team->conversations;

$participant = $conversation->participant;
```

如果您的應用程式使用多種參與者模型類型，您應該考慮定義 [Eloquent morph map](/docs/{{version}}/eloquent-relationships#custom-polymorphic-types)，讓儲存的參與者類型不與您的模型類別名稱耦合。

> [!WARNING]
> `continue` 與 `continueOrStart` 方法不會驗證指定的參與者是否擁有該對話。您的應用程式應該在繼續對話之前授權存取該對話。

<a name="inspecting-stored-conversations"></a>
#### 檢視已儲存的對話

向使用者顯示對話時，您通常需要訊息 ID、時間戳記與工具呼叫等詳細資訊。您可以從服務容器解析對話存放區，以讀取已儲存的訊息，而不必直接查詢 AI SDK 的資料表：

```php
use Laravel\Ai\Contracts\ConversationStore;

$store = app(ConversationStore::class);
```

訊息會使用游標分頁，依最新優先的順序傳回，並以 `StoredMessage` 執行個體呈現，其中包含每則訊息的 ID、時間戳記、使用量、中繼資料與附件：

```php
$messages = $store->paginateConversationMessages($conversationId, perPage: 25);

foreach ($messages as $message) {
    $message->id;
    $message->role;
    $message->content;
    $message->createdAt;
    $message->usage;
    $message->status;
}
```

每一輪（turn）由使用者的提示與助理的回覆組成，會儲存為一連串的步驟。一個步驟是對服務提供者的一次請求，因此模型呼叫工具的某一輪會包含多個步驟。每個工具結果會記錄在產生它的工具呼叫上。`toolCalls`、`providerToolCalls` 與 `toolResults` 方法會依序攤平這些步驟，因此您不必自行走訪它們：

```php
$message->steps;

$message->toolCalls();
$message->providerToolCalls();
$message->toolResults();
```

工具呼叫在執行後會包含 `result`。包含 `approval_reason` 但沒有 `result` 的工具呼叫，仍在等待[工具核准](#human-tool-approval)。

`status` 屬性包含一個 `Laravel\Ai\Enums\MessageStatus` 執行個體。中途失敗的輪次會以 `Failed` 儲存，並保留它已經完成的步驟，因此在失敗之前執行過的工具呼叫仍會留在歷史記錄中。當對話繼續時，任何沒有記錄結果的工具呼叫都會以「已中斷」標記傳送給模型，因為 Laravel 無法判斷它是否執行過。

在透過應用程式前端提供的 ID 繼續對話之前，您應該驗證該對話是否屬於指定的參與者：

```php
abort_unless($store->conversationBelongsTo(
    $conversationId, $user->getMorphClass(), $user->getKey()
), 403);
```

如果最近一輪暫停並等待[工具核准](#human-tool-approval)，您可以在重新載入頁面後渲染其待定的工具呼叫，而不必恢復執行：

```php
foreach ($store->pendingApprovalsFor($conversationId) as $approval) {
    // $approval->id, $approval->tool, $approval->arguments, $approval->reason...
}
```

這些方法由 `PaginatesConversations`、`VerifiesConversationOwnership` 與 `ResolvesPendingApprovals` 契約定義。內建的資料庫存放區實作了這三者，而自訂存放區可以只實作它需要的契約。

<a name="structured-output"></a>
### 結構化輸出

如果您希望代理傳回結構化輸出，請實作 `HasStructuredOutput` 介面，這要求您的代理定義 `schema` 方法：

```php
<?php

namespace App\Ai\Agents;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasStructuredOutput
{
    use Promptable;

    // ...

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'score' => $schema->integer()->required(),
        ];
    }
}
```

向傳回結構化輸出的代理下提示時，您可以像存取陣列一樣存取傳回的 `StructuredAgentResponse`：

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

return $response['score'];
```

<a name="structured-output-nested-objects"></a>
#### 巢狀物件

若要定義巢狀的結構化輸出，請使用 `object` 方法並傳入閉包：

```php
<?php

namespace App\Ai\Agents;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasStructuredOutput
{
    use Promptable;

    // ...

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'score' => $schema->integer()->required(),
            'metadata' => $schema->object(fn ($schema) => [
                'confidence' => $schema->string()->enum(['low', 'medium', 'high'])->required(),
                'language' => $schema->string()->required(),
            ])->required(),
        ];
    }
}
```

<a name="structured-output-arrays-of-objects"></a>
#### 物件陣列

如果您的代理應該傳回一組結構化項目，請結合 `array` 與 `object` 方法：

```php
public function schema(JsonSchema $schema): array
{
    return [
        'feedback' => $schema->array()
            ->items(
                $schema->object(fn ($schema) => [
                    'comment' => $schema->string()->required(),
                    'score' => $schema->integer()->required(),
                ])
            )
            ->required(),
    ];
}
```

如果某個值可能符合數種結構描述中的其中一種，請使用 `anyOf` 方法：

```php
public function schema(JsonSchema $schema): array
{
    return [
        'content' => $schema->anyOf([
            $schema->object(fn ($schema) => [
                'type' => $schema->string()->enum(['article'])->required(),
                'title' => $schema->string()->required(),
            ]),
            $schema->object(fn ($schema) => [
                'type' => $schema->string()->enum(['image'])->required(),
                'url' => $schema->string()->required(),
            ]),
        ])->required(),
    ];
}
```

<a name="attachments"></a>
### 附件

下提示時，您也可以在提示中傳入附件，讓模型檢視圖片與文件：

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Files;

$response = (new SalesCoach)->prompt(
    'Analyze the attached sales transcript...',
    attachments: [
        Files\Document::fromStorage('transcript.pdf'), // Attach a document from a filesystem disk...
        Files\Document::fromPath('/home/laravel/transcript.md'), // Attach a document from a local path...
        $request->file('transcript'), // Attach an uploaded file...
    ]
);
```

同樣地，`Laravel\Ai\Files\Image` 類別可用來將圖片附加到提示中：

```php
use App\Ai\Agents\ImageAnalyzer;
use Laravel\Ai\Files;

$response = (new ImageAnalyzer)->prompt(
    'What is in this image?',
    attachments: [
        Files\Image::fromStorage('photo.jpg'), // Attach an image from a filesystem disk...
        Files\Image::fromPath('/home/laravel/photo.jpg'), // Attach an image from a local path...
        $request->file('photo'), // Attach an uploaded file...
    ]
);
```

<a name="streaming"></a>
### 串流

您可以呼叫 `stream` 方法來串流代理的回應。傳回的 `StreamableAgentResponse` 可以直接從路由傳回，自動將串流回應（SSE）傳送給用戶端：

```php
use App\Ai\Agents\SalesCoach;

Route::get('/coach', function () {
    return (new SalesCoach)->stream('Analyze this sales transcript...');
});
```

`then` 方法可用來提供一個閉包，在整個回應串流給用戶端之後被叫用：

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Responses\StreamedAgentResponse;

Route::get('/coach', function () {
    return (new SalesCoach)
        ->stream('Analyze this sales transcript...')
        ->then(function (StreamedAgentResponse $response) {
            // $response->text, $response->events, $response->usage...
        });
});
```

或者，您也可以手動逐一走訪串流事件：

```php
$stream = (new SalesCoach)->stream('Analyze this sales transcript...');

foreach ($stream as $event) {
    // ...
}
```

回應也包含模型的推理過程與它所引用的任何來源。使用 `RemembersConversations` trait 時，兩者都會與助理訊息一起儲存：

```php
use Laravel\Ai\Responses\StreamedAgentResponse;

(new SalesCoach)
    ->stream('Analyze this sales transcript...')
    ->then(function (StreamedAgentResponse $response) {
        $response->reasoning; // '' unless the model returned reasoning text...
        $response->meta->citations;
    });
```

`prompt` 方法傳回的回應也提供推理內容。

<a name="streaming-using-the-vercel-ai-sdk-protocol"></a>
<a name="stream-protocols"></a>
#### 串流協定

預設情況下，串流回應使用 AI SDK 自身的事件格式。不過，您也可以改用前端的串流協定，讓您的代理搭配現有的聊天介面，而不必自行建置介面。

您可以在可串流的回應上呼叫 `usingVercelDataProtocol` 方法，使用 [Vercel AI SDK 串流協定](https://ai-sdk.dev/docs/ai-sdk-ui/stream-protocol)來串流事件：

```php
use App\Ai\Agents\SalesCoach;

Route::get('/coach', function () {
    return (new SalesCoach)
        ->stream('Analyze this sales transcript...')
        ->usingVercelDataProtocol();
});
```

如果您的應用程式前端自行指派訊息 ID，您可以傳入該 ID：

```php
->usingVercelDataProtocol($request->string('messageId'));
```

或者，可以使用 `usingAgentUserInteractionProtocol` 方法，透過 [Agent User Interaction（AG-UI）協定](https://docs.ag-ui.com)來串流：

```php
Route::post('/coach', function (Request $request) {
    return (new SalesCoach)
        ->forUser($request->user())
        ->stream($request->string('prompt'))
        ->usingAgentUserInteractionProtocol();
});
```

`threadId` 與 `runId` 引數為選填，預設值分別是對話 ID 與呼叫 ID：

```php
->usingAgentUserInteractionProtocol(
    threadId: $request->input('threadId'),
    runId: $request->input('runId'),
);
```

若要使用 AI SDK 未實作的協定，您可以將自己的 `Laravel\Ai\Streaming\Protocols\StreamProtocol` 實作傳入 `usingProtocol` 方法：

```php
use App\Ai\Protocols\CustomProtocol;

return (new SalesCoach)
    ->stream('Analyze this sales transcript...')
    ->usingProtocol(new CustomProtocol);
```

<a name="chat-requests"></a>
<a name="frontend-integration"></a>
#### 前端整合

若要為應用程式的頁面加入聊天介面，請使用 [Laravel Converse 網頁聊天](/docs/{{version}}/converse#web-chat)。

如果您要使用 Vercel 的 `useChat` 或 CopilotKit 等程式庫自行建置介面，您的應用程式只需要處理它送出的請求。每個請求都包含對話歷史記錄、最新的使用者訊息，以及任何工具核准回應。

`Vercel::chat` 與 `AgentUserInteraction::chat` 方法會將這樣的請求轉換成物件，可直接傳入代理的 `stream` 方法：

```php
use Laravel\Ai\Vercel\Vercel;

Route::post('/chat', function (Request $request) {
    $chat = Vercel::chat($request);

    return (new SupportAgent)
        ->withMessages($chat->history())
        ->stream($chat)
        ->usingProtocol($chat->protocol());
});
```

如果請求包含[核准決定](#human-tool-approval)，代理會使用這些決定來恢復執行。否則，代理會以該請求最新的使用者訊息與附件作為提示。`protocol` 方法會傳回用戶端所使用的協定。

> [!NOTE]
> 實作 `Conversational` 介面的代理會自行載入歷史記錄，因此可以省略 `withMessages` 方法。

`AgentUserInteraction::chat` 方法為 AG-UI 用戶端提供相同的 API，另外還提供請求的討論串與 run ID：

```php
use Laravel\Ai\AgentUserInteraction\AgentUserInteraction;

$chat = AgentUserInteraction::chat($request);

$chat->threadId();
$chat->runId();
```

您也可以將已儲存的訊息轉換回用戶端預期的格式，讓用戶端顯示先前的對話，例如在重新載入頁面之後：

```php
$messages = $conversation->messages()->oldest()->get();

return ['messages' => Vercel::toUiMessages($messages)];
```

`AgentUserInteraction::toClientState` 方法為 AG-UI 用戶端執行相同的轉換，另外還會傳回任何待處理的核准中斷：

```php
return AgentUserInteraction::toClientState($messages);
```

<a name="broadcasting"></a>
### 廣播

您可以用幾種不同方式廣播串流事件。首先，您可以直接在串流事件上呼叫 `broadcast` 或 `broadcastNow` 方法：

```php
use App\Ai\Agents\SalesCoach;
use Illuminate\Broadcasting\Channel;

$stream = (new SalesCoach)->stream('Analyze this sales transcript...');

foreach ($stream as $event) {
    $event->broadcast(new Channel('channel-name'));
}
```

或者，您可以呼叫代理的 `broadcastOnQueue` 方法，將代理作業排入佇列，並在串流事件可用時進行廣播：

```php
(new SalesCoach)->broadcastOnQueue(
    'Analyze this sales transcript...',
    new Channel('channel-name'),
);
```

每個事件會以其類型進行廣播，例如 `stream_start`、`text_delta`、`tool_call`、`tool_result` 與 `stream_end`。服務提供者傳回的錯誤一律以 `error` 廣播，而服務提供者自身的錯誤碼可在酬載的 `type` 鍵中取得。當佇列廣播失敗時，會廣播 `stream_failed` 事件，讓您的前端可以停止等待回應。由於這些是[自訂廣播名稱](/docs/{{version}}/broadcasting#broadcast-name)，在[使用 Laravel Echo 監聽](/docs/{{version}}/broadcasting#listening-for-events)時，您應該在名稱前加上 `.`：

```js
Echo.channel('channel-name')
    .listen('.text_delta', (event) => {
        // event.delta...
    })
    .listen('.error', (event) => {
        // event.type, event.message...
    })
    .listen('.stream_failed', (event) => {
        // ...
    });
```

<a name="skipping-oversized-events"></a>
#### 略過過大的事件

有些廣播平台會將 WebSocket 訊息限制在約 10KB。資料量大的串流事件（例如大型工具結果）可能超過這個限制，導致廣播失敗。您可以使用 `WithoutBroadcasting` 屬性將特定事件類型排除在廣播之外：

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Attributes\WithoutBroadcasting;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;
use Laravel\Ai\Streaming\Events\ToolCall;
use Laravel\Ai\Streaming\Events\ToolResult;

#[WithoutBroadcasting(ToolCall::class, ToolResult::class)]
class SearchAgent implements Agent, HasTools
{
    use Promptable;

    // ...
}
```

被排除的事件永遠不會被廣播，但仍會保存到 `agent_conversation_messages` 資料表，因此您的前端可以在串流完成後載入完整的工具資料。這對佇列式（`broadcastOnQueue`）與同步式（`broadcast` / `broadcastNow`）廣播都有效。

<a name="queueing"></a>
### 佇列處理

使用代理的 `queue` 方法，您可以向代理下提示，但讓它在背景處理回應，讓您的應用程式保持快速與靈敏。`then` 與 `catch` 方法可用來註冊閉包，在回應可用時或發生例外時被叫用：

```php
use Illuminate\Http\Request;
use Laravel\Ai\Responses\AgentResponse;
use Throwable;

Route::post('/coach', function (Request $request) {
    (new SalesCoach)
        ->queue($request->input('transcript'))
        ->then(function (AgentResponse $response) {
            // ...
        })
        ->catch(function (Throwable $e) {
            // ...
        });

    return back();
});
```

<a name="tools"></a>
### 工具

工具可用來為代理提供額外功能，讓它們在回應提示時加以運用。工具可以使用 `make:tool` Artisan 指令建立：

```shell
php artisan make:tool RandomNumberGenerator
```

產生的工具會放在應用程式的 `app/Ai/Tools` 目錄中。每個工具都包含一個 `handle` 方法，當代理需要使用該工具時會被叫用：

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class RandomNumberGenerator implements Tool
{
    /**
     * Get the description of the tool's purpose.
     */
    public function description(): Stringable|string
    {
        return 'This tool may be used to generate cryptographically secure random numbers.';
    }

    /**
     * Execute the tool.
     */
    public function handle(Request $request): Stringable|string
    {
        return (string) random_int($request['min'], $request['max']);
    }

    /**
     * Get the tool's schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'min' => $schema->integer()->min(0)->required(),
            'max' => $schema->integer()->required(),
        ];
    }
}
```

定義工具之後，您可以在任何代理的 `tools` 方法中傳回它：

```php
use App\Ai\Tools\RandomNumberGenerator;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        new RandomNumberGenerator,
    ];
}
```

<a name="runtime-tool-overrides"></a>
#### 執行階段工具覆寫

`withTools` 方法可用來取代代理執行個體所宣告的工具。這對於依租戶區分或由功能旗標控制的工具集很有用：

```php
$response = (new SupportAgent)
    ->withTools([new LookupOrder])
    ->prompt('Where is order 12345?');
```

您也可以傳入閉包，它會接收代理所宣告的工具，讓您附加或篩選這些工具：

```php
$response = (new SupportAgent)
    ->withTools(fn (array $tools) => [...$tools, new LookupOrder])
    ->prompt('Where is order 12345?');
```

<a name="validating-tool-arguments"></a>
#### 驗證工具引數

雖然工具的結構描述會限制模型可以提供的引數，您仍可以使用請求的 `validate` 方法來驗證傳入的引數：

```php
public function handle(Request $request): Stringable|string
{
    $validated = $request->validate([
        'city' => 'required|string',
        'days' => 'required|integer|max:7',
    ]);

    return $this->forecast($validated['city'], $validated['days']);
}
```

當驗證失敗時，驗證訊息會作為工具的結果傳回給模型，讓它能修正引數並再次呼叫工具。

<a name="repairing-tool-calls"></a>
#### 修復工具呼叫

使用 `RepairToolCalls` 屬性，讓代理在模型呼叫未知的本機工具時能夠恢復。Laravel 會將失敗的呼叫連同可用本機工具的名稱傳回給模型，讓它能修正該呼叫：

```php
use Laravel\Ai\Attributes\RepairToolCalls;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;

#[RepairToolCalls]
class SupportAgent implements Agent, HasTools
{
    use Promptable;

    // ...
}
```

當 Laravel 自動推導最大步驟數時，此屬性會為修復後的呼叫增加一個步驟。明確設定的 `MaxSteps` 上限則維持不變。

<a name="handling-tool-failures"></a>
#### 處理工具失敗

當工具擲出例外時，代理的執行會繼續進行。該例外會回報給應用程式的例外處理常式，會派送一個 `ToolFailed` [事件](#events)，而模型會收到失敗結果作為工具的結果，讓它能說明出了什麼問題或嘗試其他做法。例如，如果工具擲出訊息為「Order 1234 can no longer be refunded.」的例外，模型會收到：

```text
The tool call failed: Order 1234 can no longer be refunded.
```

失敗的結果可透過回應的 `toolResults` 取得，串流回應則會將其作為失敗的 `tool_result` 事件發出。作為工具使用的[子代理](#sub-agents)在擲出例外時也以相同方式處理。

<a name="similarity-search"></a>
#### 相似度搜尋

`SimilaritySearch` 工具讓代理使用儲存在您資料庫中的向量嵌入，搜尋與指定查詢相似的文件。當您想讓代理存取並搜尋應用程式的資料時，這對檢索增強生成（RAG）很有用。

建立相似度搜尋工具最簡單的方式，是搭配具有向量嵌入的 Eloquent 模型使用 `usingModel` 方法：

```php
use App\Models\Document;
use Laravel\Ai\Tools\SimilaritySearch;

public function tools(): iterable
{
    return [
        SimilaritySearch::usingModel(Document::class, 'embedding'),
    ];
}
```

第一個引數是 Eloquent 模型類別，第二個引數是包含向量嵌入的欄位。

您也可以提供介於 `0.0` 與 `1.0` 之間的最低相似度臨界值，以及用來自訂查詢的閉包：

```php
SimilaritySearch::usingModel(
    model: Document::class,
    column: 'embedding',
    minSimilarity: 0.7,
    limit: 10,
    query: fn ($query) => $query->where('published', true),
),
```

為了更進一步控制，您可以建立相似度搜尋工具，並提供傳回搜尋結果的自訂閉包：

```php
use App\Models\Document;
use Laravel\Ai\Tools\SimilaritySearch;

public function tools(): iterable
{
    return [
        new SimilaritySearch(using: function (string $query) {
            return Document::query()
                ->where('user_id', $this->user->id)
                ->whereVectorSimilarTo('embedding', $query)
                ->limit(10)
                ->get();
        }),
    ];
}
```

您可以使用 `withDescription` 方法來自訂工具的描述：

```php
SimilaritySearch::usingModel(Document::class, 'embedding')
    ->withDescription('Search the knowledge base for relevant articles.'),
```

<a name="deferred-tool-loading"></a>
### 延遲載入工具

預設情況下，代理公開的每個工具都會隨每次請求傳送給服務提供者。當代理提供大量工具時，這會消耗詞元，並可能降低模型選擇工具的準確度。在 OpenAI、Azure 或 Anthropic 上使用 `ToolSearch` 服務提供者工具，您可以延遲工具定義，讓服務提供者只在需要時才載入它們：

```php
use App\Ai\Tools\RefundOrder;
use App\Ai\Tools\SearchInvoices;
use App\Ai\Tools\Weather;
use Laravel\Ai\Providers\Tools\ToolSearch;

public function tools(): iterable
{
    return [
        new Weather,
        new ToolSearch(tools: [
            new SearchInvoices,
            new RefundOrder,
        ]),
    ];
}
```

被包裝的工具不需要任何修改。服務提供者會在這些工具與提示相關時搜尋並載入它們，之後代理就能像其他工具一樣呼叫它們。

使用 Anthropic 時，可以使用 `strategy` 引數來決定服務提供者應如何搜尋延遲載入的工具。支援的策略為 `regex`（預設）與 `bm25`：

```php
new ToolSearch(tools: [new SearchInvoices], strategy: 'bm25'),
```

使用 Anthropic 時，可以使用 `withProviderOptions` 方法將額外的服務提供者特定選項傳入搜尋工具：

```php
(new ToolSearch(tools: [new SearchInvoices]))
    ->withProviderOptions(['cache_control' => ['type' => 'ephemeral']]),
```

> [!WARNING]
> 不支援工具搜尋的服務提供者會擲出例外，而不是默默丟棄延遲載入的工具。此外，Anthropic 要求至少有一個工具需在 `ToolSearch` 包裝之外提供。

<a name="file-storage-tools"></a>
### 檔案儲存工具

`FileStorage` 工具工廠讓您能為代理提供 Laravel [檔案系統磁碟](/docs/{{version}}/filesystem)的存取權。`all` 方法會傳回工具，讓代理可以列出、讀取、檢視、產生 URL、寫入、刪除、複製與移動指定磁碟上的檔案：

```php
use Laravel\Ai\Tools\FileStorage;

public function tools(): iterable
{
    return FileStorage::all('local');
}
```

如果您的代理只能檢視檔案，請使用 `readOnly` 方法：

```php
return FileStorage::readOnly('local');
```

這些方法會傳回 `Illuminate\Support\Collection`，讓您可以進一步篩選提供給代理的工具：

```php
use Laravel\Ai\Tools\Filesystem\DeleteFile;

return FileStorage::all('s3')
    ->reject(fn ($tool) => $tool instanceof DeleteFile);
```

<a name="mcp-tools"></a>
### MCP 工具

如果您的應用程式使用 [Laravel MCP](/docs/{{version}}/mcp)，您可以為代理提供由 [Model Context Protocol](https://modelcontextprotocol.io) 伺服器公開的工具。使用 [Laravel MCP 用戶端](/docs/{{version}}/mcp#client)，您可以連線到遠端或本機的 MCP 伺服器，並將其工具直接傳給您的代理。

> [!NOTE]
> MCP 工具需要您的應用程式安裝 [Laravel MCP](/docs/{{version}}/mcp) 套件。

由於 MCP 用戶端的 `tools` 方法會傳回集合，請使用 `...` 運算子將其展開到代理的 `tools` 陣列中：

```php
use App\Ai\Tools\RandomNumberGenerator;
use Laravel\Mcp\Client;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Client::web('https://mcp.example.com')
            ->withToken($token)
            ->tools(),

        new RandomNumberGenerator,
    ];
}
```

AI SDK 會自動包裝每個 MCP 工具，讓代理可以像其他工具一樣呼叫它。您也可以使用[具名 MCP 用戶端](/docs/{{version}}/mcp#named-clients)：

```php
use Laravel\Mcp\Facades\Mcp;

public function tools(): iterable
{
    return [
        ...Mcp::client('github')->tools(),
    ];
}
```

或者連線到[本機 MCP 伺服器](/docs/{{version}}/mcp#client-connecting)：

```php
use Laravel\Mcp\Client;

public function tools(): iterable
{
    return [
        ...Client::local('php', ['artisan', 'mcp:start'])->tools(),
    ];
}
```

關於建立 MCP 用戶端與進行身分驗證的更多資訊（包括 Bearer 權杖與 OAuth），請參閱 [MCP 用戶端文件](/docs/{{version}}/mcp#client)。

<a name="skills"></a>
### 技能

[Agent Skills](https://agentskills.io) 是包含指示與支援檔案的資料夾，用來教導代理如何執行特定任務。由於技能遵循開放標準，同一個技能可以在您應用程式的代理與您用來建置應用程式的編碼代理之間共用。

每個技能都是應用程式 `resources/skills` 目錄中的一個子目錄，其中包含 `SKILL.md` 檔案。該目錄中的其他檔案（例如參考文件）會與技能一起打包：

```text
resources/skills/
└── refund-policy/
    ├── SKILL.md
    └── references/EDGE-CASES.md
```

`SKILL.md` 檔案開頭是 YAML frontmatter，包含技能的 `name` 與說明何時應使用該技能的 `description`，其後則是技能的指示：

```markdown
---
name: refund-policy
description: Use when a customer asks for a refund or disputes a charge.
---

# Refund Policy

Customers may request a full refund within 30 days of purchase...
```

如果省略 `name`，會使用技能所在目錄的名稱。沒有 `description` 的技能會被忽略。

若要讓代理存取您的技能，請實作 `HasSkills` 介面，並從 `skills` 方法傳回您的技能來源：

```php
use Laravel\Ai\Contracts\HasSkills;
use Laravel\Ai\Skills\Skill;

class SupportAgent implements Agent, HasSkills
{
    use Promptable;

    public function skills(): iterable
    {
        return [
            resource_path('skills'),
            base_path('.agents/skills'),
            new Skill('house-style', 'Use when you write copy for a customer.', view('skills.house-style')),
            fn () => $this->user->team->skills->map(
                fn ($skill) => new Skill($skill->name, $skill->description, $skill->instructions)
            ),
        ];
    }
}
```

來源可以是目錄、`Skill` 執行個體，或傳回技能的閉包，後者只有在代理需要時才會被叫用。當兩個技能同名時，先列出的來源優先。

代理會收到一個 `LoadSkill` 工具，其中列出每個技能的名稱與描述，並且只在提示需要時才載入技能的完整指示與隨附的文字檔案。二進位檔案與大於 256 KB 的檔案不會被傳回。

<a name="provider-tools"></a>
### 服務提供者工具

服務提供者工具是由 AI 服務提供者原生實作的特殊工具，提供網頁搜尋、URL 擷取與檔案搜尋等功能。與一般工具不同，服務提供者工具是由服務提供者本身執行，而不是由您的應用程式執行。

服務提供者工具可以由代理的 `tools` 方法傳回。

<a name="web-search"></a>
#### 網頁搜尋

`WebSearch` 服務提供者工具讓代理搜尋網路以取得即時資訊。這對於回答關於時事、近期資料，或自模型訓練截止之後可能已有變化的主題很有用。

**支援的服務提供者：** Anthropic、OpenAI、Azure、Gemini、xAI、Groq、OpenRouter

```php
use Laravel\Ai\Providers\Tools\WebSearch;

public function tools(): iterable
{
    return [
        new WebSearch,
    ];
}
```

您可以設定網頁搜尋工具，限制搜尋次數或將結果限制在特定網域：

```php
(new WebSearch)->max(5)->allow(['laravel.com', 'php.net']),
```

若要依使用者位置精確調整搜尋結果，請使用 `location` 方法：

```php
(new WebSearch)->location(
    city: 'New York',
    region: 'NY',
    country: 'US'
);
```

> [!NOTE]
> Groq 只在 GPT-OSS 模型上支援網頁搜尋，並會忽略 `max`、`allow` 與 `location` 方法。

<a name="web-fetch"></a>
#### 網頁擷取

`WebFetch` 服務提供者工具讓代理擷取並閱讀網頁內容。當您需要代理分析特定 URL 或從已知網頁取得詳細資訊時，這會很有用。

**支援的服務提供者：** Anthropic、Gemini、OpenRouter

```php
use Laravel\Ai\Providers\Tools\WebFetch;

public function tools(): iterable
{
    return [
        new WebFetch,
    ];
}
```

您可以設定網頁擷取工具，限制擷取次數或限制在特定網域：

```php
(new WebFetch)->max(3)->allow(['docs.laravel.com']),
```

<a name="file-search"></a>
#### 檔案搜尋

`FileSearch` 服務提供者工具讓代理搜尋[檔案](#files)，這些檔案儲存在[向量存放區](#vector-stores)中。這透過讓代理在您上傳的文件中搜尋相關資訊，實現了檢索增強生成（RAG）。

**支援的服務提供者：** OpenAI、Azure、Gemini、xAI

```php
use Laravel\Ai\Providers\Tools\FileSearch;

public function tools(): iterable
{
    return [
        new FileSearch(stores: ['store_id']),
    ];
}
```

您可以提供多個向量存放區 ID，以跨多個存放區搜尋：

```php
new FileSearch(stores: ['store_1', 'store_2']);
```

如果您的檔案具有[中繼資料](#adding-files-to-stores)，您可以提供 `where` 引數來篩選搜尋結果。對於簡單的相等篩選，請傳入陣列：

```php
new FileSearch(stores: ['store_id'], where: [
    'author' => 'Taylor Otwell',
    'year' => 2026,
]);
```

對於更複雜的篩選，您可以傳入閉包，它會接收一個 `FileSearchQuery` 執行個體：

```php
use Laravel\Ai\Providers\Tools\FileSearchQuery;

new FileSearch(stores: ['store_id'], where: fn (FileSearchQuery $query) =>
    $query->where('author', 'Taylor Otwell')
        ->whereNot('status', 'draft')
        ->whereIn('category', ['news', 'updates'])
);
```

<a name="code-execution"></a>
#### 程式碼執行

`CodeExecution` 服務提供者工具讓代理在 AI 服務提供者託管的沙箱環境中執行程式碼。這對於執行計算與分析資料很有用。

**支援的服務提供者：** Anthropic、OpenAI、Azure、Gemini、xAI、Groq

```php
use Laravel\Ai\Providers\Tools\CodeExecution;

public function tools(): iterable
{
    return [new CodeExecution];
}
```

使用 OpenAI 或 Azure 時，您可以透過服務提供者選項讓[已儲存的檔案](#files)可供沙箱環境使用：

```php
(new CodeExecution)->withProviderOptions([
    'container' => ['type' => 'auto', 'file_ids' => ['file_123']],
]);
```

> [!NOTE]
> Groq 只在 GPT-OSS 模型上支援程式碼執行。

<a name="sub-agents"></a>
### 子代理

代理也可以從另一個代理的 `tools` 方法傳回。當代理作為工具傳回時，父代理可以將特定任務委派給子代理，並在回答原始提示時使用子代理的回應。當通用代理需要存取具有自身指示、工具、模型設定或服務提供者偏好的專精代理時，這會很有用。

例如，客服代理可以將退款資格問題委派給專責的退款代理：

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;

class CustomerSupportAgent implements Agent, HasTools
{
    use Promptable;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): string
    {
        return 'You help customers with account, order, and billing questions. Delegate refund policy questions to the refunds specialist.';
    }

    /**
     * Get the tools available to the agent.
     *
     * @return Tool[]
     */
    public function tools(): iterable
    {
        return [
            new RefundsAgent,
        ];
    }
}
```

若要自訂子代理向父代理公開的方式，請在子代理上實作 `CanActAsTool` 介面，並定義工具的名稱與描述：

```php
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Contracts\CanActAsTool;
use Laravel\Ai\Enums\Lab;

#[Provider(Lab::Anthropic)]
class RefundsAgent implements Agent, CanActAsTool, HasTools
{
    /**
     * Get the agent's tool name.
     */
    public function name(): string
    {
        return 'refunds_specialist';
    }

    /**
     * Get the agent's tool description.
     */
    public function description(): string
    {
        return 'Determine whether an order is eligible for a refund and explain the next step.';
    }

    // ...
}
```

如果子代理未實作 `CanActAsTool`，Laravel 會使用該代理類別的 basename 作為工具名稱，並使用一般性的描述，要求父代理傳入清楚且獨立完整的任務描述。每次子代理的呼叫都在隔離的環境中執行，不會收到父代理的對話歷史記錄。

> [!WARNING]
> 子代理目前不支援需要[人工核准](#human-tool-approval)的工具。如果子代理的工具需要核准，子代理會暫停。然而父代理會收到一般的工具結果並繼續執行，而不會通知您的應用程式有待核准的項目。請在頂層代理上註冊需要核准的工具。

當父代理正在[串流](#streaming)時，其子代理也會串流，除非它們產生[結構化輸出](#structured-output)。對於串流的子代理，父代理會發出預備的 `ToolResult` 事件，其中包含子代理迄今產生的文字。工具呼叫的最終結果會接在這些事件之後，因此您在手動逐一走訪事件時可以略過預備事件：

```php
use Laravel\Ai\Streaming\Events\ToolResult;

foreach ($stream as $event) {
    if ($event instanceof ToolResult && $event->preliminary) {
        continue;
    }

    // ...
}
```

回應值（例如 `text`、`usage` 與 `toolResults`）會忽略預備事件。[Vercel 協定](#stream-protocols)會將它們呈現為原生串流工具輸出，因此 `useChat` 不需任何自訂程式碼就能顯示進度，而 AG-UI 協定則將它們回報為活動快照。子代理的最終文字會成為工具呼叫的結果，可透過完成後回應的 `toolResults` 取得。完成後回應的 `text`、`reasoning`、`citations` 與 `usage` 只包含父代理自身的輸出。若要追蹤子代理的使用量，您可以監聽 `AgentStreamed` [事件](#events)，並將事件的 `prompt->parentInvocationId` 與父回應的 `invocationId` 進行比對。

<a name="middleware"></a>
### 中介層

代理支援中介層，讓您能在每個產生步驟傳送給服務提供者之前攔截並修改它。中介層每個步驟會被叫用一次，因此需要三個步驟的執行會叫用它三次。中介層可以使用 `make:agent-middleware` Artisan 指令建立：

```shell
php artisan make:agent-middleware LogPrompts
```

產生的中介層會放在應用程式的 `app/Ai/Middleware` 目錄中。若要為代理加入中介層，請實作 `HasMiddleware` 介面，並定義 `middleware` 方法傳回中介層類別的陣列：

```php
<?php

namespace App\Ai\Agents;

use App\Ai\Middleware\LogPrompts;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasMiddleware;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasMiddleware
{
    use Promptable;

    // ...

    /**
     * Get the agent's middleware.
     */
    public function middleware(): array
    {
        return [
            new LogPrompts,
        ];
    }
}
```

每個中介層類別都應定義 `handle` 方法，它會接收一個 `PendingStep` 與一個 `Closure`，後者負責將步驟傳給下一個中介層：

```php
<?php

namespace App\Ai\Middleware;

use Closure;
use Illuminate\Support\Facades\Log;
use Laravel\Ai\PendingStep;

class LogPrompts
{
    /**
     * Handle the pending generation step.
     */
    public function handle(PendingStep $step, Closure $next)
    {
        Log::info('Prompting agent', ['model' => $step->model]);

        return $next($step);
    }
}
```

除了即將傳送的 `provider`、`model`、`instructions`、`messages` 與 `tools` 之外，該步驟也會公開已經完成的步驟、它們合併的使用量，以及執行的進度：

```php
$step->steps;
$step->usage;

$step->number;
$step->isFirstStep();
$step->isFinalStep;
```

`withModel`、`withInstructions`、`withMessages`、`withTools`、`onlyTools`、`withoutTools`、`withToolChoice`、`withMaxTokens` 與 `withProviderOptions` 方法各自會傳回步驟的副本。例如，您可以在代理使用過某個高成本工具後將其移除：

```php
public function handle(PendingStep $step, Closure $next)
{
    if (! $step->isFirstStep()) {
        $step = $step->withoutTools('SearchDocumentation');
    }

    return $next($step);
}
```

或者，您可以透過摘要對話的中間部分，讓長時間的工具呼叫迴圈維持在內容視窗之內：

```php
use App\Ai\Agents\Summarizer;
use Laravel\Ai\Messages\UserMessage;

public function handle(PendingStep $step, Closure $next)
{
    if (count($step->messages) > 40) {
        $summary = (new Summarizer)->prompt(
            collect(array_slice($step->messages, 1, -10))->map->content->implode("\n"),
        )->text;

        $step = $step->withMessages([
            $step->messages[0],
            new UserMessage("Summary of the conversation so far: {$summary}"),
            ...array_slice($step->messages, -10),
        ]);
    }

    return $next($step);
}
```

傳入 `withMessages` 方法的訊息只會變更目前步驟所傳送的內容。之後的步驟與已儲存的對話仍會使用完整、未摘要的歷史記錄。

您可以使用 `then` 方法，在模型回應該步驟之後、其工具呼叫被執行之前執行程式碼。這對同步與串流回應都有效：

```php
use Laravel\Ai\Gateway\StepResponse;

public function handle(PendingStep $step, Closure $next)
{
    return $next($step)->then(function (StepResponse $response) {
        Log::info('Agent responded', ['text' => $response->text]);
    });
}
```

中介層必須傳回 `$next` 的結果、一個 `StepResponse`，或 `StepResult::stop()`。傳回 `StepResponse` 可以在不叫用模型的情況下回應步驟，例如提供快取的回應。傳回 `StepResult::stop()` 則結束執行。任何其他傳回值都會造成 `LogicException`。

<a name="stopping-runs"></a>
#### 停止執行

若要在下一次模型呼叫之前結束代理的執行，請使用 `Stop` 中介層。例如，您可以在使用者按下「停止」按鈕時，或執行達到輸入詞元預算時停止執行。回應會保留已完成的步驟與它們合併的使用量：

```php
use Illuminate\Support\Facades\Cache;
use Laravel\Ai\Contracts\HasMiddleware;
use Laravel\Ai\Middleware\Stop;
use Laravel\Ai\PendingStep;

public function middleware(): array
{
    return [
        // Stop when the user has pressed the "stop" button...
        Stop::when(fn (PendingStep $step) => Cache::has("chat:{$this->user->id}:stopped")),

        // Stop when the run has used at least 50,000 input tokens...
        Stop::unless(fn (PendingStep $step) => $step->usage->inputTokens < 50_000),
    ];
}
```

在每個步驟之前，`when` 會在條件為真時停止執行，而 `unless` 會在條件為偽時停止執行。被停止的串流執行會具有 `cancelled` 的結束原因。

自訂中介層也可以傳回 `StepResult::stop()` 而非 `$next` 的結果來結束執行：

```php
use Laravel\Ai\Gateway\StepResult;

public function handle(PendingStep $step, Closure $next)
{
    return $this->cancelled($step) ? StepResult::stop() : $next($step);
}
```

<a name="anonymous-agents"></a>
### 匿名代理

有時您可能想快速與模型互動，而不建立專用的代理類別。您可以使用 `agent` 函式建立臨時的匿名代理：

```php
use function Laravel\Ai\{agent};

$response = agent(
    instructions: 'You are an expert at software development.',
    messages: [],
    tools: [],
)->prompt('Tell me about Laravel');
```

匿名代理也可以產生結構化輸出：

```php
use Illuminate\Contracts\JsonSchema\JsonSchema;

use function Laravel\Ai\{agent};

$response = agent(
    schema: fn (JsonSchema $schema) => [
        'number' => $schema->integer()->required(),
    ],
)->prompt('Generate a random number less than 100');
```

<a name="agent-configuration"></a>
### 代理設定

您可以使用 PHP 屬性來設定代理的文字產生選項。可用的屬性如下：

- `MaxSteps`：代理在使用工具時可採用的最大步驟數。
- `MaxTokens`：模型可產生的最大詞元數。
- `Model`：代理應使用的模型。
- `Provider`：代理要使用的 AI 服務提供者（或用於容錯移轉的多個服務提供者）。
- `Temperature`：產生時使用的取樣溫度（0.0 至 1.0）。
- `Timeout`：代理請求的 HTTP 逾時秒數（預設：60）。
- `TopP`：產生時使用的核取樣機率（0.0 至 1.0）。
- `UseCheapestModel`：使用服務提供者最便宜的文字模型以最佳化成本。
- `UseSmartestModel`：針對複雜任務使用服務提供者能力最強的文字模型。

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Attributes\MaxSteps;
use Laravel\Ai\Attributes\MaxTokens;
use Laravel\Ai\Attributes\Model;
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Attributes\Temperature;
use Laravel\Ai\Attributes\Timeout;
use Laravel\Ai\Attributes\TopP;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;

#[Provider(Lab::Anthropic)]
#[Model('claude-sonnet-5')]
#[MaxSteps(10)]
#[MaxTokens(4096)]
#[Temperature(0.7)]
#[Timeout(120)]
#[TopP(0.9)]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

`UseCheapestModel` 與 `UseSmartestModel` 屬性讓您不必指定模型名稱，就能自動為指定的服務提供者選擇最具成本效益或能力最強的模型。當您想在不同服務提供者之間最佳化成本或能力時，這會很有用：

```php
use Laravel\Ai\Attributes\UseCheapestModel;
use Laravel\Ai\Attributes\UseSmartestModel;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Promptable;

#[UseCheapestModel]
class SimpleSummarizer implements Agent
{
    use Promptable;

    // Will use the cheapest model (e.g., Haiku)...
}

#[UseSmartestModel]
class ComplexReasoner implements Agent
{
    use Promptable;

    // Will use the most capable model (e.g., Opus)...
}
```

> [!NOTE]
> `UseCheapestModel` 與 `UseSmartestModel` 所選用的底層模型，可能隨著服務提供者推出新模型而在 Laravel AI SDK 的不同版本之間變更。切換模型可能帶來行為變更、已棄用的參數，以及顯著的成本差異。如果您需要穩定且可預期的模型與價格，請使用 `Model` 屬性明確指定模型。

<a name="provider-options"></a>
### 服務提供者選項

如果您的代理需要傳遞服務提供者特定的選項（例如 OpenAI 的推理強度或懲罰設定），請實作 `HasProviderOptions` 契約並定義 `providerOptions` 方法：

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasProviderOptions;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasProviderOptions
{
    use Promptable;

    // ...

    /**
     * Get provider-specific generation options.
     */
    public function providerOptions(Lab|string $provider): array
    {
        return match ($provider) {
            Lab::OpenAI => [
                'reasoning' => ['effort' => 'low'],
                'frequency_penalty' => 0.5,
                'presence_penalty' => 0.3,
            ],
            Lab::Anthropic => [
                'thinking' => ['budget_tokens' => 1024],
                'cache_control' => ['type' => 'ephemeral'],
            ],
            default => [],
        };
    }
}
```

`providerOptions` 方法會接收目前使用的服務提供者（`Lab` 列舉或字串），讓您可以為每個服務提供者傳回不同的選項。這在使用[容錯移轉](#failover)時特別有用，因為每個備援服務提供者都可以收到自己的設定。

上方 Anthropic 的範例也會透過 `cache_control` 啟用[提示快取](#prompt-caching)。

[圖片](#images)、[音訊](#audio)、[轉錄](#transcription)、[嵌入](#embeddings)與[重新排序](#reranking)建構器也接受服務提供者選項：

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')
    ->withProviderOptions(['speed' => 1.25])
    ->generate();
```

您也可以傳入閉包來取代陣列，它會接收目前使用的服務提供者。

<a name="custom-http-headers"></a>
#### 自訂 HTTP 標頭

在應用程式 `config/ai.php` 設定檔中為服務提供者設定的標頭，會在該服務提供者發出的每個請求中傳送。若要以個別請求為基礎傳送標頭（例如 AI 閘道使用的中繼資料），您可以使用 `withHeaders` 方法；該方法可用於圖片、音訊、轉錄、嵌入與重新排序建構器，以及[檔案上傳](#files)：

```php
use Laravel\Ai\Embeddings;

$embeddings = Embeddings::for($chunks)
    ->withHeaders(['cf-aig-metadata' => json_encode(['team' => $team->id])])
    ->withProviderOptions(['dimensions' => 1024])
    ->generate();
```

標頭也可以提供為閉包，它會接收目前使用的服務提供者。標頭不會包含在請求主體中，也不會影響[嵌入快取鍵](#caching-embeddings)。

<a name="prompt-caching"></a>
### 提示快取

大多數服務提供者會自動快取重複的提示前綴，並對快取的部分提供折扣計費。OpenAI、Gemini、Groq、DeepSeek 與 xAI 不需要任何設定，您可以透過回應的使用量檢視節省的金額：

```php
$response->usage->cacheReadInputTokens;
$response->usage->cacheWriteInputTokens;
```

這兩個計數都是輸入詞元總數的子集，[使用量說明文件](#usage)中有進一步說明。

`anthropic` 與 `bedrock` 服務提供者只在有要求時才快取。`CacheInstructions` 與 `CacheToolDefinitions` 屬性會在代理的指示與工具定義結尾放置快取中斷點，讓每次對話都從快取讀取該前綴，而不再重新寫入：

```php
use Laravel\Ai\Attributes\CacheInstructions;
use Laravel\Ai\Attributes\CacheToolDefinitions;

#[CacheInstructions]
#[CacheToolDefinitions]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

如果您的指示在每次請求時都會變更（例如指示中內嵌了目前日期），請只使用 `CacheToolDefinitions`。快取每次請求都會變更的前綴，每次都會建立新的快取項目，因此您付費寫入快取卻永遠不會重複使用它。

不支援這些屬性的服務提供者會忽略它們，因此代理在使用[容錯移轉](#failover)時可以安全地宣告它們。

快取的前綴預設會保留五分鐘。如果您將 TTL 傳入屬性，Anthropic 可以將其保留一小時：

```php
#[CacheInstructions('1h')]
#[CacheToolDefinitions('1h')]
```

或者，可以透過最上層的 `cache_control` [服務提供者選項](#provider-options)啟用 Anthropic 的自動快取。這會在請求的最後一個區塊之後放置單一中斷點，因此中斷點會隨著對話成長而前進，且每一輪都會從快取讀取先前的輪次。兩種機制可以併用。

`CacheMessages` 屬性是自動快取的屬性版做法。它會在最後一則訊息之後放置中斷點，讓中斷點隨著對話成長而前進，並接受選填的 `'1h'` TTL。`anthropic`、`bedrock` 與 `openrouter` 服務提供者支援它：

```php
use Laravel\Ai\Attributes\CacheMessages;
use Laravel\Ai\Attributes\CacheToolDefinitions;

#[CacheToolDefinitions]
#[CacheMessages]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

如果您同時傳入最上層的 `cache_control` 服務提供者選項，它的優先順序會高於 `CacheMessages` 屬性。

> [!WARNING]
> 服務提供者建構提示的順序是工具、指示、訊息，因此一小時的中斷點不能接在效期較短的中斷點之後。例如，`#[CacheToolDefinitions('1h')]` 搭配 `#[CacheInstructions('5m')]` 是允許的，但 `#[CacheInstructions('1h')]` 搭配 `#[CacheToolDefinitions('5m')]` 會擲出 `InvalidArgumentException`。同樣地，如果您的指示或工具定義的快取時間不足一小時，一小時的 `CacheMessages` 屬性或以最上層的 `cache_control` 選項也會擲出例外。

<a name="human-tool-approval"></a>
## 人工工具核准

> [!WARNING]
> 工具核准需要在恢復執行時能夠取得暫停輪次的歷史記錄。您應該使用 `Conversational` 代理（例如使用 `RemembersConversations` trait 的代理），或使用 [`withMessages` 方法](#conversation-context)從應用程式前端提供歷史記錄。兩者都不做的代理會在工具暫停時擲出 `ApprovalNotResumableException`。

執行敏感或不可逆動作的工具，可能需要在執行前取得人工核准。若要讓工具可要求核准，請實作 `Approvable` 契約並使用 `InteractsWithApprovals` trait。可核准的工具預設需要核准：

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\Storage;
use Laravel\Ai\Concerns\InteractsWithApprovals;
use Laravel\Ai\Contracts\Approvable;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class DeleteFile implements Approvable, Tool
{
    use InteractsWithApprovals;

    /**
     * Get the description of the tool's purpose.
     */
    public function description(): Stringable|string
    {
        return 'Delete a file from storage.';
    }

    /**
     * Execute the tool.
     */
    public function handle(Request $request): Stringable|string
    {
        Storage::delete($request['path']);

        return "Deleted [{$request['path']}].";
    }

    /**
     * Get the tool's schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'path' => $schema->string()->required(),
        ];
    }
}
```

若要依工具呼叫的引數判斷是否需要核准，請在工具上定義 `needsApproval` 方法。此方法可以傳回布林值，或傳回包含核准要求原因的 `Approval` 執行個體：

```php
use Laravel\Ai\Approvals\Approval;

/**
 * Determine whether the tool needs approval for the given request.
 */
protected function needsApproval(Request $request): Approval|bool
{
    return str_starts_with($request['path'], 'temporary/')
        ? false
        : Approval::required('This will permanently delete a file.');
}
```

當從代理的 `tools` 方法傳回工具時，您可以覆寫該工具的核准要求：

```php
public function tools(): iterable
{
    return [
        (new SendNotification)->withoutApproval(),
        (new DeleteFile)->requireApproval('Deletion review required.'),
    ];
}
```

當可核准的工具被呼叫時，代理會在執行前暫停。您可以檢視回應的待處理核准，其中包含每個工具呼叫的 ID、工具名稱、引數與核准原因：

```php
$response = (new FileAssistant)
    ->forUser($user)
    ->prompt('Delete the old invoice.');

if ($response->hasPendingApprovals()) {
    foreach ($response->pendingApprovals as $approval) {
        // $approval->id
        // $approval->tool
        // $approval->arguments
        // $approval->reason
    }
}
```

若要恢復代理，請繼續該對話，並提供包含每個待處理工具呼叫之決定的 `Decisions` 執行個體。決定可以核准該呼叫、拒絕它，或在執行前編輯其引數：

```php
use Laravel\Ai\Approvals\Decision;
use Laravel\Ai\Approvals\Decisions;

$response = (new FileAssistant)
    ->continue($conversationId, as: $user)
    ->prompt(Decisions::from([
        'call_abc' => Decision::approve(),
        'call_ghi' => Decision::reject('The invoice must be retained.'),
    ]));
```

> [!WARNING]
> 暫停的輪次是以其對話與待處理的工具呼叫來比對，而不是以暫停它們的參與者來比對。因此，您的應用程式應該在恢復對話之前授權存取該對話（如[完整核准流程](#complete-approval-flow)所示），或使用對話存放區的 `conversationBelongsTo` 方法驗證存取權。

布林值 `true` 與 `false` 可以作為核准與拒絕的簡寫。每個待處理的工具呼叫都必須收到一個決定。未知、缺少或先前已解決的工具呼叫 ID 都會導致擲出 `ApprovalMismatchException`。您可以使用 `approveRemaining` 或 `rejectRemaining` 方法，為沒有明確決定的呼叫提供預設值：

```php
$decisions = Decisions::from([
    'call_abc' => true,
])->rejectRemaining('Not approved.');

$response = (new FileAssistant)
    ->continue($conversationId, as: $user)
    ->prompt($decisions);
```

附有結果的拒絕（例如 `Decision::reject('Not approved.')`）會傳回給模型，讓它可以繼續回應。沒有結果的拒絕會在記錄該拒絕之後停止生成迴圈。

`prompt`、`stream`、`queue`、`broadcast`、`broadcastNow` 與 `broadcastOnQueue` 方法皆支援工具核准。

在串流與廣播期間，暫停會以 `tool_approval_request` 事件表示。使用 [Vercel AI SDK 串流協定](#stream-protocols)時，核准要求與結果會以該協定原生的工具核准部分發出，而 Agent User Interaction 協定則將它們回報為中斷。

使用任一種協定的用戶端會將其決定與對話的其他部分一起傳送，因此[聊天請求](#frontend-integration)可以直接傳給代理：

```php
$chat = Vercel::chat($request);

return (new FileAssistant)
    ->continue($conversationId, as: $request->user())
    ->stream($chat)
    ->usingProtocol($chat->protocol());
```

當暫停的輪次恢復時，恢復的步驟會合併到該輪次中，因此每一輪都會儲存為單一的助理訊息。回應的 `assistantMessageId` 包含暫停訊息的 ID，而該訊息的使用量同時包含暫停與恢復兩部分。

對於佇列處理的代理，產生的回應會傳給 `then` 回呼，而 Laravel 也會派送 `ToolApprovalRequested` 事件。

Laravel 會在要求模型繼續之前，先儲存已核准工具的結果。如果之後生成失敗，該核准已經被解決。請以一般的文字提示繼續對話，而不要再次提交相同的核准決定。

<a name="complete-approval-flow"></a>
### 完整核准流程

以下路由示範完整的核准流程，可接受新的文字提示或來自聊天畫面的核准決定。此範例假設應用程式的 `User` 模型使用 `HasConversations` trait：

```php
use App\Ai\Agents\FileAssistant;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Route;
use Illuminate\Validation\Rule;
use Laravel\Ai\Approvals\Decision;
use Laravel\Ai\Approvals\Decisions;
use Laravel\Ai\Models\Conversation;

Route::post('/chat/{conversation}', function (Request $request, Conversation $conversation) {
    Gate::authorize('view', $conversation);

    $validated = $request->validate([
        'message' => ['nullable', 'string', 'required_without:decisions', 'prohibits:decisions'],
        'decisions' => ['nullable', 'array', 'required_without:message', 'prohibits:message'],
        'decisions.*.action' => ['required_with:decisions', Rule::in(['approve', 'reject'])],
        'decisions.*.result' => ['nullable', 'string'],
    ]);

    $prompt = isset($validated['decisions'])
        ? Decisions::from(collect($validated['decisions'])->map(
            fn (array $decision) => match ($decision['action']) {
                'approve' => Decision::approve(),
                'reject' => Decision::reject($decision['result'] ?? null),
            }
        )->all())
        : $validated['message'];

    $response = (new FileAssistant)
        ->continue($conversation->id, as: $request->user())
        ->prompt($prompt);

    return [
        'conversation_id' => $response->conversationId,
        'status' => $response->hasPendingApprovals() ? 'awaiting_approval' : 'complete',
        'message' => $response->text,
        'approvals' => $response->pendingApprovals,
    ];
})->middleware('auth');
```

當回應狀態為 `awaiting_approval` 時，聊天畫面應該呈現待處理的核准，並以工具呼叫 ID 作為每個決定的鍵，將使用者的選擇提交到相同的端點。否則，畫面可以提交單純的 `message` 值：

```json
{
    "decisions": {
        "call_abc": {
            "action": "approve"
        },
        "call_def": {
            "action": "reject",
            "result": "The invoice must be retained."
        }
    }
}
```

<a name="images"></a>
## 圖片

`Laravel\Ai\Image` 類別可用來使用 `openai`、`gemini` 或 `xai` 服務提供者產生圖片：

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')->generate();

$rawContent = (string) $image;
```

`square`、`portrait` 與 `landscape` 方法可用來控制圖片的長寬比，而 `quality` 方法可用來引導模型決定最終圖片品質（`high`、`medium`、`low`）。`timeout` 方法可用來指定 HTTP 逾時秒數：

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')
    ->quality('high')
    ->landscape()
    ->timeout(120)
    ->generate();
```

您可以使用 `attachments` 方法附加參考圖片：

```php
use Laravel\Ai\Files;
use Laravel\Ai\Image;

$image = Image::of('Update this photo of me to be in the style of an impressionist painting.')
    ->attachments([
        Files\Image::fromStorage('photo.jpg'),
        // Files\Image::fromPath('/home/laravel/photo.jpg'),
        // Files\Image::fromUrl('https://example.com/photo.jpg'),
        // $request->file('photo'),
    ])
    ->landscape()
    ->generate();
```

有些服務提供者可以在單一請求中產生多張圖片。OpenAI、Azure 與 xAI 接受 `n` [服務提供者選項](#provider-options)，而回應會包含所有傳回的圖片：

```php
$response = Image::of('A donut sitting on the kitchen counter')
    ->withProviderOptions(['n' => 4])
    ->generate();

count($response);           // 4
$response->images;          // A collection of generated images...
$response->firstImage();    // The first generated image...
```

產生的圖片可以輕鬆儲存到應用程式 `config/filesystems.php` 設定檔中設定的預設磁碟：

```php
$image = Image::of('A donut sitting on the kitchen counter')->generate();

$path = $image->store();
$path = $image->storeAs('image.jpg');
$path = $image->storePublicly();
$path = $image->storePubliclyAs('image.jpg');
```

圖片產生也可以排入佇列：

```php
use Laravel\Ai\Image;
use Laravel\Ai\Responses\ImageResponse;

Image::of('A donut sitting on the kitchen counter')
    ->portrait()
    ->queue()
    ->then(function (ImageResponse $image) {
        $path = $image->store();

        // ...
    });
```

<a name="audio"></a>
## 音訊

`Laravel\Ai\Audio` 類別可用來從指定的文字產生音訊：

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')->generate();

$rawContent = (string) $audio;
```

您也可以使用 Laravel `Stringable` 類別提供的 `toAudio` 方法，從字串產生音訊：

```php
use Illuminate\Support\Str;

$audio = Str::of('I love coding with Laravel.')->toAudio();
```

`male`、`female` 與 `voice` 方法可用來決定產生音訊的聲音：

```php
$audio = Audio::of('I love coding with Laravel.')
    ->female()
    ->generate();

$audio = Audio::of('I love coding with Laravel.')
    ->voice('voice-id-or-name')
    ->generate();
```

同樣地，`instructions` 方法可用來動態引導模型，決定產生音訊聽起來應該如何：

```php
$audio = Audio::of('I love coding with Laravel.')
    ->female()
    ->instructions('Said like a pirate')
    ->generate();
```

產生的音訊可以輕鬆儲存到應用程式 `config/filesystems.php` 設定檔中設定的預設磁碟：

```php
$audio = Audio::of('I love coding with Laravel.')->generate();

$path = $audio->store();
$path = $audio->storeAs('audio.mp3');
$path = $audio->storePublicly();
$path = $audio->storePubliclyAs('audio.mp3');
```

音訊產生也可以排入佇列：

```php
use Laravel\Ai\Audio;
use Laravel\Ai\Responses\AudioResponse;

Audio::of('I love coding with Laravel.')
    ->queue()
    ->then(function (AudioResponse $audio) {
        $path = $audio->store();

        // ...
    });
```

<a name="transcription"></a>
## 轉錄

`Laravel\Ai\Transcription` 類別可用來產生指定音訊的轉錄文字：

```php
use Laravel\Ai\Transcription;

$transcript = Transcription::fromPath('/home/laravel/audio.mp3')->generate();
$transcript = Transcription::fromStorage('audio.mp3')->generate();
$transcript = Transcription::fromUpload($request->file('audio'))->generate();

return (string) $transcript;
```

`diarize` 方法可用來表示您希望回應除了原始文字轉錄之外，還包含說話者分離的轉錄，讓您可以取得依說話者分段的轉錄內容：

```php
$transcript = Transcription::fromStorage('audio.mp3')
    ->diarize()
    ->generate();
```

轉錄產生也可以排入佇列：

```php
use Laravel\Ai\Transcription;
use Laravel\Ai\Responses\TranscriptionResponse;

Transcription::fromStorage('audio.mp3')
    ->queue()
    ->then(function (TranscriptionResponse $transcript) {
        // ...
    });
```

<a name="text-summarization"></a>
## 文字摘要

您可以使用 Laravel `Stringable` 類別提供的 `summarize` 方法來摘要文字。預設情況下，摘要不會超過三句，並會使用所設定服務提供者最便宜的文字模型產生：

```php
use Illuminate\Support\Str;

$summary = Str::of($article)->summarize();
```

您可以指定摘要使用的最大句數、服務提供者、模型與逾時。`Str` 類別也提供該方法的靜態版本：

```php
use Laravel\Ai\Enums\Lab;

$summary = Str::of($article)->summarize(
    sentences: 4,
    provider: Lab::Anthropic,
    model: 'claude-sonnet-5',
    timeout: 30,
);

$summary = Str::summarize($article, sentences: 4);
```

<a name="embeddings"></a>
## 嵌入

您可以使用 Laravel `Stringable` 類別提供的全新 `toEmbeddings` 方法，輕鬆為任何指定的字串產生向量嵌入：

```php
use Illuminate\Support\Str;

$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

或者，您可以使用 `Embeddings` 類別一次為多個輸入產生嵌入：

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for([
    'Napa Valley has great wine.',
    'Laravel is a PHP framework.',
])->generate();

$response->embeddings; // [[0.123, 0.456, ...], [0.789, 0.012, ...]]
```

您可以指定嵌入的維度與服務提供者：

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->dimensions(1536)
    ->generate(Lab::OpenAI, 'text-embedding-3-small');
```

<a name="multimodal-embeddings"></a>
### 多模態嵌入

除了字串之外，`Embeddings::for` 方法也接受圖片、音訊、文件與影片輸入，讓您可以為非文字內容產生嵌入。Gemini 支援圖片、音訊、文件與影片嵌入，而 VoyageAI 支援圖片與影片嵌入：

```php
use Laravel\Ai\Embeddings;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Files\Image;
use Laravel\Ai\Files\Video;

$response = Embeddings::for([
    'A vineyard at sunset.',
    Image::fromStorage('vineyard.jpg'),
    Video::fromPath('/home/laravel/tour.mp4'),
])->generate(Lab::Gemini);
```

多模態輸入使用與[附件相同的檔案類別](#attachments)。這些檔案可以從本機路徑、檔案系統磁碟、遠端 URL 或 Base64 編碼的內容建立。圖片、文件與影片也可以從上傳的檔案建立，而文件則可以從原始字串內容建立：

```php
use Laravel\Ai\Files\Audio;
use Laravel\Ai\Files\Document;
use Laravel\Ai\Files\Image;
use Laravel\Ai\Files\Video;

Image::fromPath('/home/laravel/photo.jpg');
Image::fromStorage('photo.jpg');
Image::fromUpload($request->file('photo'));

Audio::fromPath('/home/laravel/clip.mp3');
Audio::fromStorage('clip.mp3');

Video::fromPath('/home/laravel/video.mp4');
Video::fromStorage('video.mp4');
Video::fromUpload($request->file('video'));

Document::fromUrl('https://example.com/report.pdf');
Document::fromString('Laravel is a PHP framework.', 'text/plain');
Document::fromUpload($request->file('report'));
```

> [!NOTE]
> VoyageAI 不允許在單一請求中混用遠端 URL 媒體與 Base64 編碼媒體。本機、已儲存與上傳的檔案會以 Base64 編碼的內容傳送，而文字輸入可以與任一種媒體來源合併使用。請參閱服務提供者的說明文件，以確認可用的多模態模型與輸入。

<a name="querying-embeddings"></a>
### 查詢嵌入

產生嵌入之後，您通常會將它們儲存在資料庫的 `vector` 欄位中，以便日後查詢。Laravel 透過 `pgvector` 擴充功能在 PostgreSQL 上，以及在 MariaDB 上，原生支援向量欄位。開始時，請在遷移中定義 `vector` 欄位並指定維度數量：

```php
Schema::ensureVectorExtensionExists();

Schema::create('documents', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('content');
    $table->vector('embedding', dimensions: 1536);
    $table->timestamps();
});
```

您也可以加入向量索引來加速相似度搜尋。在向量欄位上呼叫 `index` 時，Laravel 會自動建立使用餘弦距離的 HNSW 索引：

```php
$table->vector('embedding', dimensions: 1536)->index();
```

在 Eloquent 模型上，您應該使用 `AsVector` 轉型來轉換向量欄位：

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

若要查詢相似的記錄，請使用 `whereVectorSimilarTo` 方法。此方法會依最低餘弦相似度（介於 `0.0` 與 `1.0` 之間，其中 `1.0` 代表完全相同）篩選結果，並依相似度排序結果：

```php
use App\Models\Document;

$documents = Document::query()
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

`$queryEmbedding` 可以是浮點數陣列或純字串。當傳入字串時，Laravel 會自動為它產生嵌入：

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', 'best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

如果您需要更進一步的控制，可以個別使用較低階的 `whereVectorDistanceLessThan`、`selectVectorDistance` 與 `orderByVectorDistance` 方法：

```php
$documents = Document::query()
    ->select('*')
    ->selectVectorDistance('embedding', $queryEmbedding, as: 'distance')
    ->whereVectorDistanceLessThan('embedding', $queryEmbedding, maxDistance: 0.3)
    ->orderByVectorDistance('embedding', $queryEmbedding)
    ->limit(10)
    ->get();
```

如果您想讓代理能將相似度搜尋作為工具執行，請查看[相似度搜尋](#similarity-search)工具的說明文件。

> [!NOTE]
> 向量查詢目前支援使用 `pgvector` 擴充功能的 PostgreSQL 連線，或 MariaDB 11.7 以上版本使用其原生向量支援。

<a name="caching-embeddings"></a>
### 快取嵌入

快取嵌入的產生可以避免對相同輸入重複進行 API 呼叫。若要啟用快取，請將 `ai.caching.embeddings.cache` 設定選項設為 `true`：

```php
'caching' => [
    'embeddings' => [
        'cache' => true,
        'store' => env('CACHE_STORE', 'database'),
        'individually' => true,
        // ...
    ],
],
```

啟用快取後，嵌入會快取 30 天。快取鍵取決於服務提供者、模型、維度與輸入內容，確保相同的請求傳回快取的結果，而不同的設定則會產生新的嵌入。

預設情況下，每個輸入的嵌入會以其自身的鍵快取，因此之後的請求即使輸入集合或其順序已改變，仍可能對先前見過的輸入命中快取。若改為將整組輸入快取在單一鍵之下，請將 `ai.caching.embeddings.individually` 設定選項設為 `false`。

即使全域快取已停用，您也可以使用 `cache` 方法為特定請求啟用快取：

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->cache()
    ->generate();
```

您可以指定自訂的快取時間（秒）：

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->cache(seconds: 3600) // Cache for 1 hour
    ->generate();
```

`toEmbeddings` Stringable 方法也接受 `cache` 引數：

```php
// Cache with default duration...
$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings(cache: true);

// Cache for a specific duration...
$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings(cache: 3600);
```

<a name="reranking"></a>
## 重新排序

重新排序讓您可以依文件與指定查詢的相關性，重新排列文件清單。這可用於透過語意理解來改善搜尋結果：

`Laravel\Ai\Reranking` 類別可用來重新排序文件：

```php
use Laravel\Ai\Reranking;

$response = Reranking::of([
    'Django is a Python web framework.',
    'Laravel is a PHP web application framework.',
    'React is a JavaScript library for building user interfaces.',
])->rerank('PHP frameworks');

// Access the top result...
$response->first()->document; // "Laravel is a PHP web application framework."
$response->first()->score;    // 0.95
$response->first()->index;    // 1 (original position)
```

`limit` 方法可用來限制傳回的結果數量，而 `timeout` 方法可用來指定 HTTP 逾時秒數，預設為 30：

```php
$response = Reranking::of($documents)
    ->limit(5)
    ->timeout(60)
    ->rerank('search query');
```

<a name="reranking-collections"></a>
### 重新排序集合

為了方便起見，Laravel 集合可以使用 `rerank` 巨集來重新排序。第一個引數指定要用於重新排序的欄位，第二個引數則是查詢：

```php
// Rerank by a single field...
$posts = Post::all()
    ->rerank('body', 'Laravel tutorials');

// Rerank by multiple fields (sent as JSON)...
$reranked = $posts->rerank(['title', 'body'], 'Laravel tutorials');

// Rerank using a closure to build the document...
$reranked = $posts->rerank(
    fn ($post) => $post->title.': '.$post->body,
    'Laravel tutorials'
);
```

您也可以限制結果數量並指定服務提供者：

```php
$reranked = $posts->rerank(
    by: 'content',
    query: 'Laravel tutorials',
    limit: 10,
    provider: Lab::Cohere,
    timeout: 60,
);
```

<a name="classification"></a>
## 分類

> [!WARNING]
> 分類功能目前為實驗性，其 API 可能在 AI SDK 未來的次要版本中變更。

分類讓您可以針對指定的字串或資料陣列提出一組固定的問題，並為每個問題收到帶有機率佐證的具型別答案，而不是自由形式的文字。這對於路由、內容審核與評分很有用，因為您需要將答案與臨界值比較，或在測試中對它做出斷言。

`Laravel\Ai\Classification` 類別可用來分類內容。每個問題都會被指定一個鍵，而對應的答案可以使用該鍵從回應中取得：

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Classification\Boolean;
use Laravel\Ai\Classification\Choice;
use Laravel\Ai\Classification\Score;

$result = Classification::of($supportRequest)
    ->questions([
        'urgent' => new Boolean('Does this request need an immediate response?', [
            'true' => 'Explicitly time-sensitive',
            'false' => 'No urgency expressed',
        ]),
        'department' => new Choice('Which team should handle this request?', [
            'billing' => 'Payments, invoices, and refunds',
            'technical' => 'Bugs, outages, and integrations',
            'sales' => 'Pricing, plans, and upgrades',
        ]),
        'frustration' => new Score('How frustrated is the customer?', [
            'Calm',
            'Frustrated',
            'Very angry',
        ]),
    ])
    ->classify();
```

`Boolean` 問題會傳回答案為「真」的機率。`isTrue` 方法可用來判斷該機率是否達到指定的臨界值，臨界值預設為 `0.5`：

```php
$result['urgent']->probability;             // 0.94
$result['urgent']->isTrue(threshold: 0.8);  // true
```

`Choice` 問題會傳回指定選項中的其中一個，以及每個選項的機率。`confidence` 屬性表示服務提供者對於整組機率的確定程度，當服務提供者無法測量時會是 `null`：

```php
$result['department']->choice;                      // 'technical'
$result['department']->probabilityOf('technical');  // 0.87
$result['department']->probabilities;               // ['billing' => 0.08, 'technical' => 0.87, 'sales' => 0.05]
$result['department']->confidence;                  // 0.82
```

`Score` 問題會傳回在所提供之有序等級中的位置。`score` 屬性為機率加權值，可能落在兩個等級之間，而 `level` 與 `label` 方法則描述最可能的等級：

```php
$result['frustration']->score;          // 1.24, the probability-weighted level
$result['frustration']->level();        // 1, the most probable level
$result['frustration']->label();        // 'Frustrated'
$result['frustration']->normalized();   // 0.62, the score as a fraction of the highest level
$result['frustration']->probabilities;  // [0.12, 0.52, 0.36]
```

提供給 `Boolean` 問題的判斷準則、提供給 `Choice` 問題的選項描述，以及提供給 `Score` 問題的等級，在單一句子不足以說明時都可以是陣列。`Choice` 問題至少需要兩個選項，而 `Score` 問題至少需要兩個等級。

回應可以迭代、計數，並以陣列方式存取。此外，`answer` 方法可用來取得單一答案，而 `collect` 方法會將所有答案以[集合](/docs/{{version}}/collections)形式傳回：

```php
$result->answer('urgent');
$result->collect();

$result->usage;
$result->meta->provider;
```

<a name="classifying-images"></a>
### 分類圖片

使用 OpenAI、OpenAI 相容、Gemini、TypeSafe、OpenRouter 或 Laravel Cloud 服務提供者時，可以將圖片作為 `of` 方法的第二個引數傳入，與指定的內容一起分類。圖片可以使用與[附件相同的檔案類別](#attachments)建立：

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Classification\Boolean;
use Laravel\Ai\Files\Image;

$result = Classification::of('Inspect the product in this photo.', [
    Image::fromPath($photo),
])
    ->question('damaged', new Boolean('Does the product have visible damage?'))
    ->classify(provider: 'openai');
```

若要在問題中參照特定圖片，請以字串鍵附加圖片。SDK 會將每張圖片的鍵作為其名稱傳送給服務提供者：

```php
$result = Classification::of('Inspect the products in these photos.', [
    'front' => Image::fromPath($front),
    'back' => Image::fromPath($back),
])
    ->question('damaged', new Boolean('Is the product in `front` or `back` damaged?'))
    ->classify();
```

<a name="yes-or-no-decisions"></a>
### 是或否決策

對於單一的「是或否」決策，您可以使用 Laravel `Stringable` 類別提供的 `decide` 方法，它會傳回布林值而非完整回應。您可以描述「是」與「否」分別代表什麼，並指定答案必須達到的機率，預設為 `0.5`：

```php
use Illuminate\Support\Str;

if (Str::of($message)->decide('Is this spam?')) {
    // ...
}

$spam = Str::of($message)->decide('Is this spam?', criteria: [
    'true' => 'Unsolicited bulk mail.',
    'false' => 'A genuine message from a customer.',
], threshold: 0.9);
```

<a name="choosing-from-collections"></a>
### 從集合中選擇

若要從選項清單中快速選擇單一項目，您可以使用 Laravel `Collection` 類別提供的 `decide` 方法。此方法接受一個問題與要分類的文字，並傳回集合中所選的項目。

字串與列舉的集合可以直接使用，而其他項目則應使用 `by` 引數來命名。您也可以透過 `describe` 引數提供欄位、欄位陣列或閉包，讓模型取得每個選項的更多細節：

```php
$department = collect(['billing', 'technical', 'sales'])
    ->decide('Which team should handle this request?', $ticket->body);

$priority = collect(Priority::cases())
    ->decide('How urgent is this request?', $ticket->body);

$department = Department::all()->decide(
    'Which department should handle this request?',
    $ticket->body,
    by: 'name',
    describe: 'description',
);
```

透過 `describe` 引數定義的描述，會作為模型判斷文字是否符合該選項的準則，這在選項名稱本身有歧義時很有幫助。當 `describe` 引數傳入閉包時，它會接收每個項目，並應傳回描述該項目的字串或陣列：

```php
$priority = collect(Priority::cases())->decide(
    'How urgent is this request?',
    $ticket->body,
    describe: fn (Priority $priority) => $priority->description(),
);
```

當字串集合以字串作為鍵時，其鍵會作為選項，其值會作為描述，並傳回所選的鍵。如果有提供 `threshold` 且所選選項的機率低於該臨界值，則傳回 `null`：

```php
$department = collect([
    'billing' => 'Payments, invoices, and refunds',
    'technical' => 'Bugs, outages, and integrations',
])->decide('Which team should handle this request?', $ticket->body, threshold: 0.6) ?? 'triage';
```

<a name="files"></a>
## 檔案

`Laravel\Ai\Files` 類別或個別的檔案類別可用來將檔案儲存在 AI 服務提供者上，以便日後在對話中使用。這對於大型文件或您想多次參照而不必重新上傳的檔案很有用：

```php
use Laravel\Ai\Files\Document;
use Laravel\Ai\Files\Image;

// Store a file from a local path...
$response = Document::fromPath('/home/laravel/document.pdf')->put();
$response = Image::fromPath('/home/laravel/photo.jpg')->put();

// Store a file that is stored on a filesystem disk...
$response = Document::fromStorage('document.pdf', disk: 'local')->put();
$response = Image::fromStorage('photo.jpg', disk: 'local')->put();

// Store a file that is stored on a remote URL...
$response = Document::fromUrl('https://example.com/document.pdf')->put();
$response = Image::fromUrl('https://example.com/photo.jpg')->put();

return $response->id;
```

您也可以儲存原始內容或上傳的檔案：

```php
use Laravel\Ai\Files;
use Laravel\Ai\Files\Document;

// Store raw content...
$stored = Document::fromString('Hello, World!', 'text/plain')->put();

// Store an uploaded file...
$stored = Document::fromUpload($request->file('document'))->put();
```

檔案儲存之後，您在透過代理產生文字時可以參照該檔案，而不必重新上傳：

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Files;

$response = (new SalesCoach)->prompt(
    'Analyze the attached sales transcript...',
    attachments: [
        Files\Document::fromId('file-id') // Attach a stored document...
    ]
);
```

若要取出先前儲存的檔案，請在檔案執行個體上使用 `get` 方法：

```php
use Laravel\Ai\Files\Document;

$file = Document::fromId('file-id')->get();

$file->id;
$file->mimeType();
```

若要從服務提供者刪除檔案，請使用 `delete` 方法：

```php
Document::fromId('file-id')->delete();
```

預設情況下，`Files` 類別會使用應用程式 `config/ai.php` 設定檔中設定的預設 AI 服務提供者。對於大多數操作，您可以使用 `provider` 引數指定不同的服務提供者：

```php
$response = Document::fromPath(
    '/home/laravel/document.pdf'
)->put(provider: Lab::Anthropic);
```

您可以使用 `withProviderOptions` 方法傳入服務提供者特定的上傳選項。例如，您可以設定 OpenAI 檔案的 `purpose`：

```php
use Laravel\Ai\Files\Document;

$response = Document::fromPath('/home/laravel/knowledge.txt')
    ->withProviderOptions(['purpose' => 'assistants'])
    ->put();
```

若要依服務提供者限定選項，請傳入會接收目前服務提供者的閉包：

```php
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Files\Document;

$response = Document::fromPath('/home/laravel/training.jsonl')
    ->withProviderOptions(fn (Lab|string $provider) => match ($provider) {
        Lab::OpenAI => ['purpose' => 'fine-tune'],
        default => [],
    })
    ->put();
```

<a name="using-stored-files-in-conversations"></a>
### 在對話中使用已儲存的檔案

檔案儲存在服務提供者之後，您可以在代理對話中使用 `Document` 或 `Image` 類別的 `fromId` 方法來參照它：

```php
use App\Ai\Agents\DocumentAnalyzer;
use Laravel\Ai\Files;
use Laravel\Ai\Files\Document;

$stored = Document::fromPath('/path/to/report.pdf')->put();

$response = (new DocumentAnalyzer)->prompt(
    'Summarize this document.',
    attachments: [
        Document::fromId($stored->id),
    ],
);
```

同樣地，已儲存的圖片可以使用 `Image` 類別來參照：

```php
use Laravel\Ai\Files;
use Laravel\Ai\Files\Image;

$stored = Image::fromPath('/path/to/photo.jpg')->put();

$response = (new ImageAnalyzer)->prompt(
    'What is in this image?',
    attachments: [
        Image::fromId($stored->id),
    ],
);
```

<a name="vector-stores"></a>
## 向量存放區

向量存放區讓您可以建立可搜尋的檔案集合，用於檢索增強生成（RAG）。`Laravel\Ai\Stores` 類別提供建立、取得與刪除向量存放區的方法：

```php
use Laravel\Ai\Stores;

// Create a new vector store...
$store = Stores::create('Knowledge Base');

// Create a store with additional options...
$store = Stores::create(
    name: 'Knowledge Base',
    description: 'Documentation and reference materials.',
    expiresWhenIdleFor: days(30),
);

return $store->id;
```

若要依 ID 取得既有的向量存放區，請使用 `get` 方法：

```php
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

$store->id;
$store->name;
$store->fileCounts;
$store->ready;
```

若要刪除向量存放區，請在 `Stores` 類別或存放區執行個體上使用 `delete` 方法：

```php
use Laravel\Ai\Stores;

// Delete by ID...
Stores::delete('store_id');

// Or delete via a store instance...
$store = Stores::get('store_id');

$store->delete();
```

<a name="adding-files-to-stores"></a>
### 將檔案加入存放區

取得向量存放區之後，您可以使用 `add` 方法將[檔案](#files)加入其中。加入存放區的檔案會自動被索引，以供[檔案搜尋服務提供者工具](#file-search)進行語意搜尋：

```php
use Laravel\Ai\Files\Document;
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

// Add a file that has already been stored with the provider...
$document = $store->add('file_id');
$document = $store->add(Document::fromId('file_id'));

// Or, store and add a file in one step...
$document = $store->add(Document::fromPath('/path/to/document.pdf'));
$document = $store->add(Document::fromStorage('manual.pdf'));
$document = $store->add($request->file('document'));

$document->id;
$document->fileId;
```

> **注意：** 通常將先前已儲存的檔案加入向量存放區時，傳回的文件 ID 會與檔案先前指派的 ID 相同；不過，有些向量儲存服務提供者可能會傳回新的、不同的「文件 ID」。因此，建議您一律將兩個 ID 都儲存在資料庫中，以便日後參照。

將檔案加入 Gemini 存放區時，Laravel 會等待匯入完成，以便在呼叫傳回時文件即可搜尋。如果匯入失敗或超過五分鐘，會擲出 `Laravel\Ai\Exceptions\AiException`，因此您可能希望從[佇列任務](/docs/{{version}}/queues)加入 Gemini 檔案。

將檔案加入存放區時，您可以附加中繼資料到檔案上。這些中繼資料之後可在使用[檔案搜尋服務提供者工具](#file-search)時用來篩選搜尋結果：

```php
$store->add(Document::fromPath('/path/to/document.pdf'), metadata: [
    'author' => 'Taylor Otwell',
    'department' => 'Engineering',
    'year' => 2026,
]);
```

若要從存放區中移除檔案，請使用 `remove` 方法：

```php
$store->remove('file_id');
```

從向量存放區移除檔案並不會將其從服務提供者的[檔案儲存](#files)中移除。若要同時從向量存放區移除檔案並從檔案儲存永久刪除，請使用 `deleteFile` 引數：

```php
$store->remove('file_abc123', deleteFile: true);
```

<a name="listing-store-documents"></a>
### 列出存放區中的文件

**支援的服務提供者：** OpenAI、Azure、Gemini

若要列出存放區中的文件，請使用 `documents` 方法。此方法會傳回[延遲集合](/docs/{{version}}/collections#lazy-collections)，因此只有在您走訪集合時才會向服務提供者請求每一頁文件：

```php
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

foreach ($store->documents() as $document) {
    $document->id;
    $document->fileId;
    $document->status;
    $document->metadata;
}
```

`status` 屬性是 `Laravel\Ai\Enums\StoreDocumentStatus` 列舉值，可能為 `Completed`、`Pending` 或 `Failed`，或在服務提供者未回報狀態時為 `null`。您可以使用 `completed` 方法判斷服務提供者是否已完成文件的處理。加入檔案時附加的任何中繼資料會以陣列形式傳回。

文件的 ID 不一定與建立它的檔案 ID 相同，因此您應該將文件本身或其 `id` 傳入 `remove` 方法。Gemini 不會傳回原始檔案的 ID，因此 Gemini 存放區的 `fileId` 屬性會是 `null`。

由於移除文件會改變服務提供者傳回的頁面，您應該在移除之前使用 `collect` 方法收集想要移除的文件：

```php
use Laravel\Ai\Enums\StoreDocumentStatus;
use Laravel\Ai\Responses\Data\StoreDocument;

$store->documents()
    ->filter(fn (StoreDocument $document) => $document->status === StoreDocumentStatus::Failed)
    ->collect()
    ->each(fn (StoreDocument $document) => $store->remove($document));
```

<a name="usage"></a>
## 使用量

每個回應都包含一個 `usage` 屬性，內含服務提供者回報的詞元計數。輸入與輸出計數都是總計，因此被計為快取或推理詞元的詞元也會包含在它們所屬的總計中：

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

$response->usage->inputTokens;
$response->usage->outputTokens;
$response->usage->totalTokens();
```

文字產生會傳回 `Laravel\Ai\Responses\Data\TextUsage` 執行個體，它會將這些總計進一步細分。當服務提供者未回報時，這些值都會是 `null` 而非 `0`：

```php
$response->usage->cacheReadInputTokens; // Subset of the input tokens read from a prompt cache...
$response->usage->cacheWriteInputTokens; // Subset of the input tokens written to a prompt cache...
$response->usage->reasoningTokens; // Subset of the output tokens spent on reasoning...

$response->usage->uncachedInputTokens(); // Input tokens that were neither read from nor written to the cache...
```

快取讀取、快取寫入與未快取的輸入會以不同費率計費，因此您應該分別為這三個計數計價，而不是只使用輸入總計。

其餘能力會傳回包含其專屬計數的使用量物件：

<div class="overflow-auto">

| 能力 | 使用量物件 | 增加 |
|---|---|---|
| 文字、分類 | `TextUsage` | 快取讀取、快取寫入與推理詞元 |
| 圖片 | `ImageUsage` | `imageInputTokens` 與 `imageOutputTokens` |
| 轉錄 | `TranscriptionUsage` | `audioSeconds`，轉錄音訊的長度 |
| 重新排序 | `RerankingUsage` | `searchUnits`，有些服務提供者以此而非詞元計費 |
| 音訊、嵌入 | `Usage` | |

</div>

並非每個服務提供者都會回報每個計數，服務提供者未回報的計數會是 `null`：

```php
use Laravel\Ai\Image;
use Laravel\Ai\Transcription;

Image::of('A donut sitting on the kitchen counter')->generate()->usage->imageOutputTokens;

Transcription::fromPath('/home/laravel/meeting.mp3')->generate()->usage->audioSeconds;
```

<a name="failover"></a>
## 容錯移轉

進行提示或產生其他媒體時，您可以提供服務提供者／模型陣列，以便在主要服務提供者發生服務中斷或速率限制時，自動容錯移轉到備援服務提供者／模型：

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Image;

$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: [Lab::OpenAI, Lab::Anthropic],
);

$image = Image::of('A donut sitting on the kitchen counter')
    ->generate(provider: [Lab::Gemini, Lab::xAI]);
```

只有擲出 `FailoverableException` 時才會發生容錯移轉 —— 例如速率限制（`RateLimitedException`）、服務提供者超載或無法使用（`ProviderOverloadedException`），或額度不足（`InsufficientCreditsException`）。一般錯誤（例如驗證錯誤或錯誤的請求）不會觸發容錯移轉。

當您傳入單純的服務提供者清單（例如 `[Lab::OpenAI, Lab::Anthropic]`）時，每個服務提供者都會使用其預設模型。若要為容錯移轉鏈中的每個服務提供者指定特定模型，請傳入以服務提供者為鍵的關聯陣列，並使用 `Lab` 列舉的 `value` 作為鍵（列舉成員無法直接作為 PHP 陣列鍵）：

```php
use Laravel\Ai\Enums\Lab;

$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: [
        Lab::Gemini->value => 'gemini-3-flash-preview',
        Lab::DeepSeek->value => 'deepseek-v4-pro',
    ],
);
```

<a name="testing"></a>
## 測試

當模擬佇列處理的圖片、音訊、轉錄或嵌入產生時，任何註冊在佇列產生上的 `then` 回呼都會以模擬回應被叫用，讓您可以測試回呼中包含的邏輯。如果您希望這些回呼不被叫用，也可以使用 `Queue::fake()` 模擬佇列。

<a name="testing-agents"></a>
### 代理

若要在測試期間模擬代理的回應，請在代理類別上呼叫 `fake` 方法。您可以選擇性提供回應陣列或閉包：

```php
use App\Ai\Agents\SalesCoach;

// Automatically generate a fixed response for every prompt...
SalesCoach::fake();

// Provide a list of prompt responses...
SalesCoach::fake([
    'First response',
    'Second response',
]);

// Dynamically handle prompt responses based on the incoming prompt...
SalesCoach::fake(function (string $prompt) {
    return 'Response for: '.$prompt;
});
```

模擬會傳回結構化輸出的代理時，您可以提供陣列作為回應。代理會傳回包含所給資料的結構化回應：

```php
SalesCoach::fake([
    ['score' => 87],
]);
```

您也可以模擬正在等待工具核准的回應：

```php
use Laravel\Ai\Approvals\PendingApproval;
use Laravel\Ai\Responses\AgentResponse;

FileAssistant::fake([
    AgentResponse::fakeWithPendingApprovals([
        new PendingApproval(
            id: 'call_abc',
            tool: 'DeleteFile',
            arguments: ['path' => 'invoice.pdf'],
            reason: 'This will permanently delete a file.',
        ),
    ]),
]);

$response = (new FileAssistant)->prompt('Delete the invoice.');

$response->hasPendingApprovals(); // true
```

此外，您也可以模擬包含推理內容的回應。模擬會發出推理事件，因此串流執行也會回報推理內容：

```php
use Laravel\Ai\Responses\AgentResponse;

SalesCoach::fake([
    AgentResponse::fakeWithReasoning('They asked about pricing.', 'Plans start at $10.'),
]);

$response = (new SalesCoach)->stream('What does it cost?');

foreach ($response as $event) {
    // ...
}

$response->reasoning; // 'They asked about pricing.'
```

> **注意：** 當對傳回結構化輸出的代理叫用 `Agent::fake()` 且未明確提供模擬輸出時，Laravel 會自動產生符合代理所定義輸出結構描述的模擬資料。

向代理下提示之後，您可以對收到的提示做出斷言：

```php
use Laravel\Ai\Prompts\AgentPrompt;

SalesCoach::assertPrompted('Analyze this...');

SalesCoach::assertPrompted(function (AgentPrompt $prompt) {
    return $prompt->contains('Analyze');
});

SalesCoach::assertPromptedTimes(3);

SalesCoach::assertNotPrompted('Missing prompt');

SalesCoach::assertNeverPrompted();
```

斷言核准後的延續時，您可以檢查提示的核准決定：

```php
use Laravel\Ai\Approvals\Decisions;
use Laravel\Ai\Prompts\AgentPrompt;

FileAssistant::fake();

(new FileAssistant)->prompt(Decisions::from([
    'call_abc' => true,
]));

FileAssistant::assertPrompted(function (AgentPrompt $prompt) {
    return $prompt->hasApprovalDecisions()
        && $prompt->approvalDecisions->get('call_abc')->isApproved();
});
```

對於佇列處理的代理呼叫，請使用佇列斷言方法：

```php
use Laravel\Ai\QueuedAgentPrompt;

SalesCoach::assertQueued('Analyze this...');

SalesCoach::assertQueued(function (QueuedAgentPrompt $prompt) {
    return $prompt->contains('Analyze');
});

SalesCoach::assertNotQueued('Missing prompt');

SalesCoach::assertNeverQueued();
```

若要確保所有的代理呼叫都有對應的模擬回應，您可以使用 `preventStrayPrompts`。如果代理在沒有定義模擬回應的情況下被呼叫，會擲出例外：

```php
SalesCoach::fake()->preventStrayPrompts();
```

<a name="testing-images"></a>
### 圖片

圖片產生可以透過在 `Image` 類別上叫用 `fake` 方法來模擬。圖片被模擬之後，就可以對記錄下來的圖片產生提示執行各種斷言：

```php
use Laravel\Ai\Image;
use Laravel\Ai\Prompts\ImagePrompt;
use Laravel\Ai\Prompts\QueuedImagePrompt;

// Automatically generate a fixed response for every prompt...
Image::fake();

// Provide a list of prompt responses...
Image::fake([
    base64_encode($firstImage),
    base64_encode($secondImage),
]);

// Dynamically handle prompt responses based on the incoming prompt...
Image::fake(function (ImagePrompt $prompt) {
    return base64_encode('...');
});
```

產生圖片之後，您可以對收到的提示做出斷言：

```php
Image::assertGenerated(function (ImagePrompt $prompt) {
    return $prompt->contains('sunset') && $prompt->isLandscape();
});

Image::assertNotGenerated(
    fn (ImagePrompt $prompt) => $prompt->contains('Missing prompt')
);

Image::assertNothingGenerated();
```

對於佇列處理的圖片產生，請使用佇列斷言方法：

```php
Image::assertQueued(
    fn (QueuedImagePrompt $prompt) => $prompt->contains('sunset')
);

Image::assertNotQueued(
    fn (QueuedImagePrompt $prompt) => $prompt->contains('Missing prompt')
);

Image::assertNothingQueued();
```

若要確保所有的圖片產生都有對應的模擬回應，您可以使用 `preventStrayImages`。如果圖片在沒有定義模擬回應的情況下產生，會擲出例外：

```php
Image::fake()->preventStrayImages();
```

<a name="testing-audio"></a>
### 音訊

音訊產生可以透過在 `Audio` 類別上叫用 `fake` 方法來模擬。音訊被模擬之後，就可以對記錄下來的音訊產生提示執行各種斷言：

```php
use Laravel\Ai\Audio;
use Laravel\Ai\Prompts\AudioPrompt;
use Laravel\Ai\Prompts\QueuedAudioPrompt;

// Automatically generate a fixed response for every prompt...
Audio::fake();

// Provide a list of prompt responses...
Audio::fake([
    base64_encode($firstAudio),
    base64_encode($secondAudio),
]);

// Dynamically handle prompt responses based on the incoming prompt...
Audio::fake(function (AudioPrompt $prompt) {
    return base64_encode('...');
});
```

產生音訊之後，您可以對收到的提示做出斷言：

```php
Audio::assertGenerated(function (AudioPrompt $prompt) {
    return $prompt->contains('Hello') && $prompt->isFemale();
});

Audio::assertNotGenerated(
    fn (AudioPrompt $prompt) => $prompt->contains('Missing prompt')
);

Audio::assertNothingGenerated();
```

對於佇列處理的音訊產生，請使用佇列斷言方法：

```php
Audio::assertQueued(
    fn (QueuedAudioPrompt $prompt) => $prompt->contains('Hello')
);

Audio::assertNotQueued(
    fn (QueuedAudioPrompt $prompt) => $prompt->contains('Missing prompt')
);

Audio::assertNothingQueued();
```

若要確保所有的音訊產生都有對應的模擬回應，您可以使用 `preventStrayAudio`。如果音訊在沒有定義模擬回應的情況下產生，會擲出例外：

```php
Audio::fake()->preventStrayAudio();
```

<a name="testing-transcriptions"></a>
### 轉錄

轉錄產生可以透過在 `Transcription` 類別上叫用 `fake` 方法來模擬。轉錄被模擬之後，就可以對記錄下來的轉錄產生提示執行各種斷言：

```php
use Laravel\Ai\Transcription;
use Laravel\Ai\Prompts\TranscriptionPrompt;
use Laravel\Ai\Prompts\QueuedTranscriptionPrompt;

// Automatically generate a fixed response for every prompt...
Transcription::fake();

// Provide a list of prompt responses...
Transcription::fake([
    'First transcription text.',
    'Second transcription text.',
]);

// Dynamically handle prompt responses based on the incoming prompt...
Transcription::fake(function (TranscriptionPrompt $prompt) {
    return 'Transcribed text...';
});
```

產生轉錄之後，您可以對收到的提示做出斷言：

```php
Transcription::assertGenerated(function (TranscriptionPrompt $prompt) {
    return $prompt->language === 'en' && $prompt->isDiarized();
});

Transcription::assertNotGenerated(
    fn (TranscriptionPrompt $prompt) => $prompt->language === 'fr'
);

Transcription::assertNothingGenerated();
```

對於佇列處理的轉錄產生，請使用佇列斷言方法：

```php
Transcription::assertQueued(
    fn (QueuedTranscriptionPrompt $prompt) => $prompt->isDiarized()
);

Transcription::assertNotQueued(
    fn (QueuedTranscriptionPrompt $prompt) => $prompt->language === 'fr'
);

Transcription::assertNothingQueued();
```

若要確保所有的轉錄產生都有對應的模擬回應，您可以使用 `preventStrayTranscriptions`。如果轉錄在沒有定義模擬回應的情況下產生，會擲出例外：

```php
Transcription::fake()->preventStrayTranscriptions();
```

<a name="testing-embeddings"></a>
### 嵌入

嵌入產生可以透過在 `Embeddings` 類別上叫用 `fake` 方法來模擬。嵌入被模擬之後，就可以對記錄下來的嵌入產生提示執行各種斷言：

```php
use Laravel\Ai\Embeddings;
use Laravel\Ai\Prompts\EmbeddingsPrompt;
use Laravel\Ai\Prompts\QueuedEmbeddingsPrompt;

// Automatically generate fake embeddings of the proper dimensions for every prompt...
Embeddings::fake();

// Provide a list of prompt responses...
Embeddings::fake([
    [$firstEmbeddingVector],
    [$secondEmbeddingVector],
]);

// Dynamically handle prompt responses based on the incoming prompt...
Embeddings::fake(function (EmbeddingsPrompt $prompt) {
    return array_map(
        fn () => Embeddings::fakeEmbedding($prompt->dimensions),
        $prompt->inputs
    );
});
```

產生嵌入之後，您可以對收到的提示做出斷言：

```php
Embeddings::assertGenerated(function (EmbeddingsPrompt $prompt) {
    return $prompt->contains('Laravel') && $prompt->dimensions === 1536;
});

Embeddings::assertNotGenerated(
    fn (EmbeddingsPrompt $prompt) => $prompt->contains('Other')
);

Embeddings::assertNothingGenerated();
```

對於佇列處理的嵌入產生，請使用佇列斷言方法：

```php
Embeddings::assertQueued(
    fn (QueuedEmbeddingsPrompt $prompt) => $prompt->contains('Laravel')
);

Embeddings::assertNotQueued(
    fn (QueuedEmbeddingsPrompt $prompt) => $prompt->contains('Other')
);

Embeddings::assertNothingQueued();
```

若要確保所有的嵌入產生都有對應的模擬回應，您可以使用 `preventStrayEmbeddings`。如果嵌入在沒有定義模擬回應的情況下產生，會擲出例外：

```php
Embeddings::fake()->preventStrayEmbeddings();
```

<a name="testing-reranking"></a>
### 重新排序

重新排序操作可以透過在 `Reranking` 類別上叫用 `fake` 方法來模擬：

```php
use Laravel\Ai\Reranking;
use Laravel\Ai\Prompts\RerankingPrompt;
use Laravel\Ai\Responses\Data\RankedDocument;

// Automatically generate a fake reranked responses...
Reranking::fake();

// Provide custom responses...
Reranking::fake([
    [
        new RankedDocument(index: 0, document: 'First', score: 0.95),
        new RankedDocument(index: 1, document: 'Second', score: 0.80),
    ],
]);
```

重新排序之後，您可以對執行過的操作做出斷言：

```php
Reranking::assertReranked(function (RerankingPrompt $prompt) {
    return $prompt->contains('Laravel') && $prompt->limit === 5;
});

Reranking::assertNotReranked(
    fn (RerankingPrompt $prompt) => $prompt->contains('Django')
);

Reranking::assertNothingReranked();
```

<a name="testing-classification"></a>
### 分類

分類可以透過在 `Classification` 類別上叫用 `fake` 方法來模擬。如果未提供自訂回應，Laravel 會自動產生符合每個問題形式的答案：

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Prompts\ClassificationPrompt;
use Laravel\Ai\Responses\Data\BooleanAnswer;
use Laravel\Ai\Responses\Data\ChoiceAnswer;

// Automatically generate fake answers...
Classification::fake();

// Provide answers for specific questions...
Classification::fake([
    [
        'urgent' => new BooleanAnswer(0.94),
        'department' => new ChoiceAnswer('technical', [
            'billing' => 0.08,
            'technical' => 0.87,
            'sales' => 0.05,
        ], confidence: 0.82),
    ],
]);

// Build answers from the prompt...
Classification::fake(fn (ClassificationPrompt $prompt) => [
    'urgent' => new BooleanAnswer($prompt->contains('ASAP') ? 1.0 : 0.0),
]);
```

從模擬回應中省略的問題仍會收到產生的答案，因此您的測試只需要提供它們要做出斷言的答案。

分類之後，您可以對執行過的操作做出斷言：

```php
Classification::assertClassified(function (ClassificationPrompt $prompt) {
    return $prompt->contains('refund') && $prompt->asks('department');
});

Classification::assertNotClassified(
    fn (ClassificationPrompt $prompt) => $prompt->asks('sentiment')
);

Classification::assertNothingClassified();
```

<a name="testing-files"></a>
### 檔案

檔案操作可以透過在 `Files` 類別上叫用 `fake` 方法來模擬：

```php
use Laravel\Ai\Files;

Files::fake();
```

檔案操作被模擬之後，您可以對發生的上傳與刪除做出斷言：

```php
use Laravel\Ai\Contracts\Files\StorableFile;
use Laravel\Ai\Files\Document;

// Store files...
Document::fromString('Hello, Laravel!', mimeType: 'text/plain')
    ->as('hello.txt')
    ->put();

// Make assertions...
Files::assertStored(fn (StorableFile $file) =>
    (string) $file === 'Hello, Laravel!' &&
        $file->mimeType() === 'text/plain'
);

Files::assertNotStored(fn (StorableFile $file) =>
    (string) $file === 'Hello, World!'
);

Files::assertNothingStored();
```

若要對檔案刪除做出斷言，您可以傳入檔案 ID：

```php
Files::assertDeleted('file-id');
Files::assertNotDeleted('file-id');
Files::assertNothingDeleted();
```

<a name="testing-vector-stores"></a>
### 向量存放區

向量存放區操作可以透過在 `Stores` 類別上叫用 `fake` 方法來模擬。模擬存放區也會自動模擬[檔案操作](#files)：

```php
use Laravel\Ai\Stores;

Stores::fake();
```

存放區操作被模擬之後，您可以對建立或刪除的存放區做出斷言：

```php
use Laravel\Ai\Stores;

// Create store...
$store = Stores::create('Knowledge Base');

// Make assertions...
Stores::assertCreated('Knowledge Base');

Stores::assertCreated(fn (string $name, ?string $description) =>
    $name === 'Knowledge Base'
);

Stores::assertNotCreated('Other Store');

Stores::assertNothingCreated();
```

若要對存放區刪除做出斷言，您可以提供存放區 ID：

```php
Stores::assertDeleted('store_id');
Stores::assertNotDeleted('other_store_id');
Stores::assertNothingDeleted();
```

若要斷言檔案已加入或從存放區中移除，請在指定的 `Store` 執行個體上使用斷言方法：

```php
Stores::fake();

$store = Stores::get('store_id');

// Add / remove files...
$store->add('added_id');
$store->remove('removed_id');

// Make assertions...
$store->assertAdded('added_id');
$store->assertRemoved('removed_id');

$store->assertNotAdded('other_file_id');
$store->assertNotRemoved('other_file_id');
```

如果檔案在單一請求中同時儲存到服務提供者的[檔案儲存](#files)並加入向量存放區，您可能不知道該檔案在服務提供者上的 ID。在這種情況下，您可以將閉包傳入 `assertAdded` 方法，以對加入檔案的內容做出斷言：

```php
use Laravel\Ai\Contracts\Files\StorableFile;
use Laravel\Ai\Files\Document;

$store->add(Document::fromString('Hello, World!', 'text/plain')->as('hello.txt'));

$store->assertAdded(fn (StorableFile $file) => $file->name() === 'hello.txt');
$store->assertAdded(fn (StorableFile $file) => $file->content() === 'Hello, World!');
```

當存放區操作被模擬時，加入存放區的檔案會由存放區的 `documents` 方法傳回，而移除的檔案則不會。您也可以使用 `withDocuments` 方法以文件預先填入模擬的存放區，該方法接受檔案 ID 或 `StoreDocument` 執行個體：

```php
use Laravel\Ai\Enums\StoreDocumentStatus;
use Laravel\Ai\Responses\Data\StoreDocument;
use Laravel\Ai\Stores;

Stores::fake()->withDocuments('store_id', [
    'file_id',
    new StoreDocument('document_id', status: StoreDocumentStatus::Pending),
]);

$documents = Stores::get('store_id')->documents();
```

<a name="events"></a>
## 事件

Laravel AI SDK 會派送各種[事件](/docs/{{version}}/events)，包括：

- `AddingFileToStore`
- `AddingFileToStoreFailed`
- `AgentFailed`
- `AgentFailedOver`
- `AgentPrompted`
- `AgentStreamed`
- `AudioFailed`
- `AudioGenerated`
- `ClassificationFailed`
- `Classified`
- `Classifying`
- `CreatingStore`
- `CreatingStoreFailed`
- `EmbeddingsFailed`
- `EmbeddingsGenerated`
- `FileAddedToStore`
- `FileDeleted`
- `FileRemovedFromStore`
- `FileStored`
- `GeneratingAudio`
- `GeneratingEmbeddings`
- `GeneratingImage`
- `GeneratingTranscription`
- `ImageFailed`
- `ImageGenerated`
- `InvokingTool`
- `PromptingAgent`
- `ProviderFailedOver`
- `RemovingFileFromStore`
- `RemovingFileFromStoreFailed`
- `Reranked`
- `Reranking`
- `RerankingFailed`
- `StartingStep`
- `StepCompleted`
- `StepFailed`
- `StoreCreated`
- `StoreDeleted`
- `StoringFile`
- `StoringFileFailed`
- `StreamingAgent`
- `ToolApprovalRequested`
- `ToolApprovalResolved`
- `ToolFailed`
- `ToolInvoked`
- `TranscriptionFailed`
- `TranscriptionGenerated`

您可以監聽這些事件中的任何一個，以記錄或儲存 AI SDK 的使用資訊。
