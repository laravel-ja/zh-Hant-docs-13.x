# Agent Kit

- [簡介](#introduction)
- [建立應用程式](#creating-an-application)
    - [設定您的 AI 服務提供者](#configuring-your-ai-provider)
    - [應用程式結構](#application-structure)
- [建立您的第一個代理](#building-your-first-agent)
    - [撰寫指示](#writing-the-instructions)
    - [為代理提供工具](#giving-the-agent-a-tool)
    - [註冊機器人](#registering-the-bot)
    - [與代理聊天](#chatting-with-the-agent)
    - [評估代理](#evaluating-the-agent)
    - [部署代理](#deploying-the-agent)
    - [將代理連線到 Slack](#connecting-the-agent-to-slack)
- [後續步驟](#next-steps)

<a name="introduction"></a>
## 簡介

[Agent Kit](https://github.com/laravel/agent-kit) 是一個 Laravel 入門套件，用於建立能在 Slack、Telegram、GitHub 與 Microsoft Teams 中與您的團隊並肩工作的 AI 代理。它整合了用於撰寫代理與工具的 [Laravel AI SDK](/docs/{{version}}/ai-sdk)、用於將它們連線到聊天平台的 [Laravel Converse](/docs/{{version}}/converse)，以及用於呼叫外部 MCP 伺服器上工具的 [Laravel MCP](/docs/{{version}}/mcp)。對話記憶、Webhook 路由與佇列處理皆已設定完成，因此您可以專注於代理要完成的工作。

Agent Kit 不包含網頁前端或使用者身分驗證。如果您想要使用者在您應用程式自己的頁面上與代理聊天，請改為從 Laravel 的全端[入門套件](/docs/{{version}}/starter-kits)之一開始，並依照 Converse 的[網頁聊天指南](/docs/{{version}}/converse#web-chat)操作。

<a name="creating-an-application"></a>
## 建立應用程式

Agent Kit 需要 PHP 8.4 或更新版本。請使用 Composer 的 `create-project` 指令建立新的應用程式：

```shell
composer create-project laravel/agent-kit my-agent
```

此指令會安裝您應用程式的相依套件、建立其 `.env` 檔案與 SQLite 資料庫、產生應用程式金鑰，並執行您的資料庫遷移。接著它會執行 [Laravel Boost](/docs/{{version}}/boost) 安裝程式，詢問您使用哪些編碼代理（例如 Claude Code 或 Cursor），並為 AI SDK、Converse 與 Agent Kit 設定指南。

<a name="configuring-your-ai-provider"></a>
### 設定您的 AI 服務提供者

新的應用程式預設使用 OpenAI。請將您的 OpenAI API 金鑰加入 `.env`：

```ini
OPENAI_API_KEY=sk-your-key
```

您可以使用 [AI SDK 支援](/docs/{{version}}/ai-sdk#provider-support)的任何服務提供者。例如，如果您想改用 Anthropic，請在 `.env` 中設定 `ANTHROPIC_API_KEY`，並將 `config/ai.php` 中的 `default` 選項變更為 `anthropic`。

<a name="application-structure"></a>
### 應用程式結構

Agent Kit 沿用 Laravel 的[目錄結構](/docs/{{version}}/structure)，並針對代理進行精簡，另新增少數項目：

<div class="content-list" markdown="1">

- `app/Ai/Agents` 存放您的代理。新的應用程式會從一個 `Assistant` 代理開始。
- `app/Ai/Tools` 存放代理可以呼叫的工具。第一次執行 `make:tool` 時，Artisan 會建立此目錄。
- `routes/bot.php` 註冊將您的代理連線到聊天平台的機器人。
- `tests/Evals` 存放您的評估，這些評估會將真實的提示傳送給您的代理，並為其回答評分。

</div>

<a name="building-your-first-agent"></a>
## 建立您的第一個代理

為了瞭解這些元件如何搭配運作，我們將建立一個會在 Slack 中回答問題的天氣代理。您會撰寫代理的指示、提供一個查詢即時天氣資料的工具、在終端機中與代理聊天、以評估驗證代理的回答，然後將代理連線到 Slack。

<a name="writing-the-instructions"></a>
### 撰寫指示

新的應用程式會從 `app/Ai/Agents/Assistant.php` 中的 `Assistant` 代理開始。該類別定義代理遵循的指示以及它可以呼叫的工具：

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Promptable;
use Laravel\Ai\Providers\Tools\ProviderTool;
use Stringable;

class Assistant implements Agent, Conversational, HasTools
{
    use Promptable, RemembersConversations;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return <<<'MD'
        You are a helpful assistant.
        MD;
    }

    /**
     * Get the tools available to the agent.
     *
     * @return list<Agent|Tool|ProviderTool>
     */
    public function tools(): iterable
    {
        return [
            // ...Mcp::client('github')->tools(),
        ];
    }
}
```

[`RemembersConversations`](/docs/{{version}}/ai-sdk#remembering-conversations) trait 會將每段對話儲存在您的資料庫中，因此代理會在對話歷史記錄中保留 Slack 討論串中較早的訊息。

代理的 `instructions` 方法可以傳回純字串或 [Blade 視圖](/docs/{{version}}/blade)。傳回視圖可讓您直接將即時的應用程式資料（例如今天的日期）包含在提示中。由於新的應用程式不包含 `resources` 目錄，請建立 `resources/views/instructions/assistant.blade.php`：

```blade
You are a weather assistant for a team spread across many cities.

Answer questions about the weather and nothing else. Keep replies to a
sentence or two. You are talking in a chat window, not writing a report.
Always name the city a reading is for.

Today is {{ now()->toFormattedDateString() }}.
```

接著，更新 `app/Ai/Agents/Assistant.php`，讓其 `instructions` 方法傳回該視圖：

```php
/**
 * Get the instructions that the agent should follow.
 */
public function instructions(): Stringable|string
{
    return view('instructions.assistant');
}
```

<a name="giving-the-agent-a-tool"></a>
### 為代理提供工具

工具讓代理可以查詢即時資料並執行動作。沒有工具時，模型只能依據訓練時學到的內容，因此無法查詢今天的天氣。請使用 `make:tool` Artisan 指令產生天氣工具：

```shell
php artisan make:tool CurrentWeatherTool
```

每個工具都定義三個方法：`description` 說明工具的功能、`schema` 宣告工具接受的引數，而 `handle` 會在模型呼叫工具時執行。此工具會從 [Open-Meteo](https://open-meteo.com) 擷取即時天氣資料，該服務免費且不需要 API 金鑰。請將 `app/Ai/Tools/CurrentWeatherTool.php` 的內容取代為下列程式碼：

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\Http;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class CurrentWeatherTool implements Tool
{
    /**
     * Get the description of the tool's purpose.
     */
    public function description(): Stringable|string
    {
        return 'Get the current weather in a city.';
    }

    /**
     * Execute the tool.
     */
    public function handle(Request $request): Stringable|string
    {
        $city = $request->string('city')->trim()->toString();

        $place = Http::get('https://geocoding-api.open-meteo.com/v1/search', [
            'name' => $city,
            'count' => 1,
        ])->json('results.0');

        if ($place === null) {
            return "No city named [{$city}] could be found. Ask the user to confirm the spelling.";
        }

        $current = Http::get('https://api.open-meteo.com/v1/forecast', [
            'latitude' => $place['latitude'],
            'longitude' => $place['longitude'],
            'current' => 'temperature_2m,wind_speed_10m',
        ])->json('current');

        return "{$place['name']}, {$place['country']}: {$current['temperature_2m']}°C, wind {$current['wind_speed_10m']} km/h.";
    }

    /**
     * Get the tool's schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'city' => $schema->string()
                ->description('The city to look up, such as "Lisbon" or "Austin, Texas".')
                ->required(),
        ];
    }
}
```

第一個請求會解析城市的座標，第二個請求則擷取該座標目前的溫度與風速。如果 Open-Meteo 找不到該城市，工具會傳回一則純文字訊息，讓模型可以要求使用者確認拼字。模型會讀取 `description` 與 `schema` 中的引數描述，以決定何時呼叫工具以及要傳入哪些引數。

接著，在 `app/Ai/Agents/Assistant.php` 中，從 `tools` 方法傳回該工具，將其註冊：

```php
use App\Ai\Tools\CurrentWeatherTool;

/**
 * Get the tools available to the agent.
 *
 * @return list<Agent|Tool|ProviderTool>
 */
public function tools(): iterable
{
    return [
        new CurrentWeatherTool,
    ];
}
```

AI SDK 會以類別名稱將每個工具傳遞給模型，因此您可以在提示中依名稱參照 `CurrentWeatherTool`。請更新 `resources/views/instructions/assistant.blade.php`，要求每個天氣問題都使用該工具：

```blade
You are a weather assistant for a team spread across many cities.

Use the `CurrentWeatherTool` tool before answering any question about the weather.
It is your only source, so never answer from memory.

Answer questions about the weather and nothing else. Keep replies to a
sentence or two. You are talking in a chat window, not writing a report.
Always name the city a reading is for.

Today is {{ now()->toFormattedDateString() }}.
```

<a name="registering-the-bot"></a>
### 註冊機器人

[機器人](/docs/{{version}}/converse#defining-bots)會將代理連線到一個或多個聊天平台。您會在 `routes/bot.php` 中註冊機器人，為每個機器人提供名稱、代理類別，以及它監聽的連線。新的應用程式會將 `Assistant` 註冊為 `assistant`，且不含任何平台連線。請取代 `routes/bot.php` 的內容，將機器人命名為 `weather` 並啟用 `slack` 連線：

```php
<?php

use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('weather', Assistant::class)
    ->connection('slack');
```

機器人的名稱會成為其 Webhook 路徑的一部分，因此此機器人會在 `/converse/weather/slack` 接收 Slack 事件。連線後，機器人會回覆直接訊息與頻道提及。當有人在頻道討論串中提及機器人後，Converse 會將該機器人訂閱到該討論串，因此後續的回覆不需要再次提及。

若要驗證您的機器人註冊，請執行 `converse:list` Artisan 指令：

```shell
php artisan converse:list
```

輸出會將 `weather` 列為監聽 `slack` 與 `terminal` 的 `agent` 類型機器人。Converse 會自動為每個機器人附加 `terminal` 連線，讓您可以從命令列與它聊天：

```text
+---------+-------+-------------------------+-----------------+----------+-----------+
| Bot     | Kind  | Handlers                | Connections     | Debounce | Schedules |
+---------+-------+-------------------------+-----------------+----------+-----------+
| weather | agent | App\Ai\Agents\Assistant | slack, terminal | 0s       | -         |
+---------+-------+-------------------------+-----------------+----------+-----------+
```

<a name="chatting-with-the-agent"></a>
### 與代理聊天

在將代理連線到 Slack 之前，請先在您的終端機中使用 `converse:chat` 在本機試用。終端機聊天會在您的 shell 中同步執行，因此不需要佇列工作者、部署或 Slack App：

```shell
php artisan converse:chat weather
```

提出一個與天氣有關的問題。代理回應時，終端機會印出每個工具呼叫及其輸出，然後是代理的回覆、詞元數量與經過時間：

```text
 ┌ You ─────────────────────────────────────────────────────────┐
 │ Do I need a jacket in Lisbon?                                │
 └──────────────────────────────────────────────────────────────┘

  ⋮ is thinking...
  ⋮ Running CurrentWeatherTool...
  ⏺ CurrentWeatherTool(city: "Lisbon") 812ms
    ⎿ Lisbon, Portugal: 18.4°C, wind 12.6 km/h.

  weather ───────────────────────────────────────────────────────
  It is 18°C and breezy in Lisbon, so a light jacket is enough.

  498 tokens · 2.4s
```

輸入 `exit` 或按 Escape 即可離開聊天。

<a name="evaluating-the-agent"></a>
### 評估代理

由於代理的措辭每次執行都不同，精確字串斷言很脆弱。評估會將真實的提示傳送給您的代理，並要求模型針對每個回答是否符合您描述的條件進行評分。Agent Kit 包含 [Pest 的](https://pestphp.com)評估外掛，它提供 `toSatisfy` 預期。請將 `tests/Evals/AssistantTest.php` 中的範例評估取代為您天氣代理的測試：

```php
<?php

use App\Ai\Agents\Assistant;

it('reports the weather for a city', function () {
    expect(Assistant::class)
        ->prompt('Do I need a jacket in Lisbon?')
        ->toSatisfy('Gives the current temperature in Lisbon');
});
```

由於此評估會直接對 `Assistant` 送出提示，而不是透過 Converse 討論串，因此在聊天期間，代理不會收到 [Converse 新增的內建工具](/docs/{{version}}/converse#agent-tools)，例如 `ListMessages`。

Pest 在一般測試執行期間會略過評估，讓您的單元測試保持快速且免費。將 `--evals` 傳遞給 `test` Composer 指令碼來執行您的評估：

```shell
composer test -- --evals
```

> [!WARNING]
> 評估會將實際請求傳送給您的 AI 服務提供者，並預設使用 OpenAI 為每個回答評分，因此每次執行都會產生 API 費用。若要使用不同的服務提供者為回答評分，請在 `.env` 中設定 `PEST_EVALS_LARAVEL_SCORING_PROVIDER` 與 `PEST_EVALS_LARAVEL_SCORING_MODEL`。

<a name="deploying-the-agent"></a>
### 部署代理

在將機器人連線到 Slack 之前，您的應用程式必須能透過公開的 HTTPS URL 存取，讓 Slack 可以驗證您的 Webhook 端點並傳遞事件。讓代理上線最快的方式是將它部署到 [Laravel Cloud](https://cloud.laravel.com)，它會為每個環境提供一個免費的 `laravel.cloud` 網域（含 HTTPS），並讓您之後附加自訂網域。

請將您的應用程式推送到 GitHub、GitLab 或 Bitbucket 上的 Git 儲存庫，然後從該儲存庫建立 Laravel Cloud 應用程式。在您環境的設定中，附加資料庫、啟用佇列工作者，並在部署前加入 `OPENAI_API_KEY` 環境變數。Converse 會在您的佇列上處理每個傳入的 Slack 事件，因此必須有佇列工作者正在執行，機器人才能回覆。

部署後，您的機器人 Slack Webhook URL 是您環境的網域加上機器人的 Webhook 路徑：

```text
https://weather-agent.laravel.cloud/converse/weather/slack
```

> [!NOTE]
> 如果您希望在部署前先在 Slack 中試用代理，請執行 `composer run dev` 同時啟動本機開發伺服器與佇列工作者。使用 [Expose](https://expose.dev)、[ngrok](https://ngrok.com) 或 [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) 等通道公開該伺服器，並在 `converse:setup` 詢問您應用程式的 URL 時輸入該通道的 HTTPS URL。

<a name="connecting-the-agent-to-slack"></a>
### 將代理連線到 Slack

Converse 會透過 `converse:setup` Artisan 指令將您的機器人連線到聊天平台。請確認您的機器人已在 `routes/bot.php` 的 `slack` 連線上註冊，因為只要機器人未註冊某個連線，Converse 就會對該連線的 Webhook 回應 `404` 狀態碼。請執行 Slack 的設定指令：

```shell
php artisan converse:setup slack
```

此指令會逐步引導您建立 Slack App、將其憑證寫入您本機的 `.env` 檔案，並將 Slack App 指向您機器人的 Webhook URL。請將 `converse:setup` 寫入的變數複製到您的 Laravel Cloud 環境變數中並重新部署。然後再次執行 `php artisan converse:setup slack`，並輸入您已部署的 URL。每當應用程式的 URL 變更時，請重新執行此指令。

接著，在機器人應讀取的每個頻道中傳送 `/invite @weather`，將機器人邀請到該頻道。機器人不需要邀請即可接收直接訊息。

現在，在您已邀請機器人的頻道中提及 `@weather`。當 `CurrentWeatherTool` 執行時，Slack 會顯示狀態「Running CurrentWeatherTool...」，然後機器人會在討論串中回覆。

如果您的機器人使用斜線指令，請在 Slack App 的 **Slash Commands** 頁面新增它們，因為 `converse:setup` 不會為您建立。再次執行 `converse:setup slack` 也會更新您既有的斜線指令，使其指向新 URL。

> [!NOTE]
> 如果機器人未回覆提及，請檢查您的環境是否有正在執行的佇列工作者，以及是否已設定 `OPENAI_API_KEY`。

<a name="next-steps"></a>
## 後續步驟

現在您的天氣代理已在 Slack 中回答問題，您已準備好擴充它的功能。若要傳回結構化輸出、要求[人工工具核准](/docs/{{version}}/ai-sdk#human-tool-approval)、設定服務提供者容錯移轉，或在測試中模擬代理，請查看 [AI SDK 說明文件](/docs/{{version}}/ai-sdk)。

若要傳送互動式卡片、處理斜線指令，或對聊天中的訊息做出回應，請查看 [Converse 說明文件](/docs/{{version}}/converse)。其 [AI 代理](/docs/{{version}}/converse#ai-agents)章節說明了[內建的代理工具](/docs/{{version}}/converse#agent-tools)、[工具核准](/docs/{{version}}/converse#tool-approvals)與[排程輪次](/docs/{{version}}/converse#scheduled-turns)。

您也可以將機器人連線到 [Telegram](/docs/{{version}}/converse#telegram)、[GitHub](/docs/{{version}}/converse#github) 或 [Microsoft Teams](/docs/{{version}}/converse#microsoft-teams)。在 `routes/bot.php` 中加入這些連線：

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('weather', Assistant::class)
    ->connection('slack', 'telegram', 'github', 'teams');
```

接著為每個新連線執行 `converse:setup`，例如 `php artisan converse:setup telegram`。

Agent Kit 也隨附 [Laravel MCP](/docs/{{version}}/mcp)，且 `config/mcp.php` 已為 GitHub、Linear 與 Playwright 定義用戶端。若要讓代理取得 [MCP 伺服器的工具](/docs/{{version}}/ai-sdk#mcp-tools)，請在 `app/Ai/Agents/Assistant.php` 的 `tools` 方法中傳回它們：

```php
use App\Ai\Tools\CurrentWeatherTool;
use Laravel\Mcp\Facades\Mcp;

/**
 * Get the tools available to the agent.
 *
 * @return list<Agent|Tool|ProviderTool>
 */
public function tools(): iterable
{
    return [
        new CurrentWeatherTool,
        ...Mcp::client('github')->tools(),
    ];
}
```

`github` 用戶端會使用 GitHub 個人存取權杖進行驗證，因此請在傳回其工具之前，於 `.env` 中設定 `MCP_GITHUB_TOKEN`。
