# Laravel MCP

- [簡介](#introduction)
- [安裝](#installation)
    - [發佈路由](#publishing-routes)
- [建立伺服器](#creating-servers)
    - [伺服器註冊](#server-registration)
    - [Web 伺服器](#web-servers)
    - [本機伺服器](#local-servers)
    - [快取提示](#cache-hints)
- [工具](#tools)
    - [建立工具](#creating-tools)
    - [可搜尋的工具目錄](#searchable-tool-catalogs)
    - [工具輸入結構描述](#tool-input-schemas)
    - [工具輸出結構描述](#tool-output-schemas)
    - [驗證工具引數](#validating-tool-arguments)
    - [工具相依性注入](#tool-dependency-injection)
    - [工具註解](#tool-annotations)
    - [條件式工具註冊](#conditional-tool-registration)
    - [工具回應](#tool-responses)
- [提示](#prompts)
    - [建立提示](#creating-prompts)
    - [提示引數](#prompt-arguments)
    - [驗證提示引數](#validating-prompt-arguments)
    - [提示相依性注入](#prompt-dependency-injection)
    - [條件式提示註冊](#conditional-prompt-registration)
    - [提示回應](#prompt-responses)
- [資源](#resources)
    - [建立資源](#creating-resources)
    - [資源範本](#resource-templates)
    - [資源 URI 與 MIME 類型](#resource-uri-and-mime-type)
    - [資源請求](#resource-request)
    - [資源相依性注入](#resource-dependency-injection)
    - [資源註解](#resource-annotations)
    - [條件式資源註冊](#conditional-resource-registration)
    - [資源回應](#resource-responses)
- [應用程式](#apps)
    - [建立應用程式資源](#creating-app-resources)
    - [從工具渲染應用程式](#rendering-apps-from-tools)
    - [應用程式工具可見性](#app-tool-visibility)
    - [應用程式設定](#app-configuration)
    - [使用 Boost 建置應用程式](#building-apps-with-boost)
- [技能](#skills)
- [中繼資料](#metadata)
- [圖示](#icons)
- [用戶端支援功能](#client-capabilities)
- [身分驗證](#authentication)
    - [OAuth 2.1](#oauth)
    - [Sanctum](#sanctum)
- [授權](#authorization)
- [MCP 用戶端](#client)
    - [連線到伺服器](#client-connecting)
    - [具名用戶端](#named-clients)
    - [用戶端身分驗證](#client-authentication)
    - [工具](#client-tools)
    - [提示](#client-prompts)
    - [資源](#client-resources)
- [測試伺服器](#testing-servers)
    - [MCP Inspector](#mcp-inspector)
    - [單元測試](#unit-tests)

<a name="introduction"></a>
## 簡介

[Laravel MCP](https://github.com/laravel/mcp) 提供簡單優雅的方式，讓 AI 用戶端透過 [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro) 與您的 Laravel 應用程式互動。它提供具表現力且流暢的介面，用來定義伺服器、工具、資源與提示，讓 AI 能與您的應用程式互動。

<a name="installation"></a>
## 安裝

開始使用前，請透過 Composer 套件管理員將 Laravel MCP 安裝到您的專案中：

```shell
composer require laravel/mcp
```

<a name="publishing-routes"></a>
### 發佈路由

安裝 Laravel MCP 之後，請執行 `vendor:publish` Artisan 指令，發佈您將在其中定義 MCP 伺服器的 `routes/ai.php` 檔案：

```shell
php artisan vendor:publish --tag=ai-routes
```

此指令會在應用程式的 `routes` 目錄中建立 `routes/ai.php` 檔案，您將用它來註冊您的 MCP 伺服器。

<a name="creating-servers"></a>
## 建立伺服器

您可以使用 `make:mcp-server` Artisan 指令建立 MCP 伺服器。伺服器是中央通訊點，會將工具、資源與提示等 MCP 支援功能提供給 AI 用戶端：

```shell
php artisan make:mcp-server WeatherServer
```

此指令會在 `app/Mcp/Servers` 目錄中建立新的伺服器類別。產生的伺服器類別會繼承 Laravel MCP 的基底 `Laravel\Mcp\Server` 類別，並提供屬性（attribute）與成員屬性，用來設定伺服器以及註冊工具、資源與提示：

```php
<?php

namespace App\Mcp\Servers;

use Laravel\Mcp\Server\Attributes\Instructions;
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Version;
use Laravel\Mcp\Server;

#[Name('Weather Server')]
#[Version('1.0.0')]
#[Instructions('This server provides weather information and forecasts.')]
class WeatherServer extends Server
{
    /**
     * The tools registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Tool>>
     */
    protected array $tools = [
        // GetCurrentWeatherTool::class,
    ];

    /**
     * The resources registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Resource>>
     */
    protected array $resources = [
        // WeatherGuidelinesResource::class,
    ];

    /**
     * The prompts registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Prompt>>
     */
    protected array $prompts = [
        // DescribeWeatherPrompt::class,
    ];
}
```

<a name="server-registration"></a>
### 伺服器註冊

建立伺服器之後，您必須在 `routes/ai.php` 檔案中註冊它，才能讓它可供存取。Laravel MCP 提供兩種註冊伺服器的方法：可用於透過 HTTP 存取之伺服器的 `web`，以及用於命令列伺服器的 `local`。

<a name="web-servers"></a>
### Web 伺服器

Web 伺服器是最常見的伺服器類型，可透過 HTTP POST 請求存取，因此非常適合遠端 AI 用戶端或網頁式整合。請使用 `web` 方法註冊 Web 伺服器：

```php
use App\Mcp\Servers\WeatherServer;
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp/weather', WeatherServer::class);
```

就像一般路由一樣，您可以套用中介層來保護 Web 伺服器：

```php
Mcp::web('/mcp/weather', WeatherServer::class)
    ->middleware(['throttle:mcp']);
```

<a name="local-servers"></a>
### 本機伺服器

本機伺服器以 Artisan 指令的形式執行，非常適合建立本機 AI 助理整合，例如 [Laravel Boost](/docs/{{version}}/installation#installing-laravel-boost)。請使用 `local` 方法註冊本機伺服器：

```php
use App\Mcp\Servers\WeatherServer;
use Laravel\Mcp\Facades\Mcp;

Mcp::local('weather', WeatherServer::class);
```

註冊之後，您通常不需要自己手動執行 `mcp:start` Artisan 指令。而是應設定您的 MCP 用戶端（AI 代理）來啟動伺服器，或使用 [MCP Inspector](#mcp-inspector)。

<a name="cache-hints"></a>
### 快取提示

Laravel MCP 會在可能被快取的回應中加入快取提示，例如伺服器探索、基本項目清單與資源讀取。根據預設，這些回應會標記為 private，且存活時間為零毫秒。

您可以使用 `Cacheable` 屬性來自訂伺服器的預設快取提示：

```php
use Laravel\Mcp\Enums\CacheScope;
use Laravel\Mcp\Server\Attributes\Cacheable;

#[Cacheable(ttlMs: 60_000, scope: CacheScope::Public)]
class WeatherServer extends Server
{
    /**
     * Get the cache hints for individual MCP methods.
     *
     * @return array<string, \Laravel\Mcp\Server\Attributes\Cacheable>
     */
    protected function cacheHints(): array
    {
        return [
            'tools/list' => new Cacheable(ttlMs: 30_000, scope: CacheScope::Public),
        ];
    }
}
```

`CacheScope::Private` 範圍會將快取的回應限制在相同的授權情境內，而 `CacheScope::Public` 則允許在使用者之間共用回應。快取提示僅供參考；是否實際快取回應由 MCP 用戶端或主機決定。`cacheHints` 傳回的方法專屬提示優先於伺服器的 `Cacheable` 屬性。

您可以將 `Cacheable` 屬性套用到資源類別，藉此覆寫伺服器針對個別資源的快取提示：

```php
#[Cacheable(ttlMs: 300_000, scope: CacheScope::Public)]
class WeatherGuidelinesResource extends Resource
{
    // ...
}
```

資源的 `Cacheable` 屬性優先於方法專屬提示與伺服器的預設提示。

<a name="tools"></a>
## 工具

工具讓伺服器可以公開 AI 用戶端能夠呼叫的功能。它們讓語言模型能夠執行動作、執行程式碼，或與外部系統互動：

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Tool;

#[Description('Fetches the current weather forecast for a specified location.')]
class CurrentWeatherTool extends Tool
{
    /**
     * Handle the tool request.
     */
    public function handle(Request $request): Response
    {
        $location = $request->get('location');

        // Get weather...

        return Response::text('The weather is...');
    }

    /**
     * Get the tool's input schema.
     *
     * @return array<string, \Illuminate\JsonSchema\Types\Type>
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'location' => $schema->string()
                ->description('The location to get the weather for.')
                ->required(),
        ];
    }
}
```

<a name="creating-tools"></a>
### 建立工具

若要建立工具，請執行 `make:mcp-tool` Artisan 指令：

```shell
php artisan make:mcp-tool CurrentWeatherTool
```

建立工具之後，請在伺服器的 `$tools` 屬性中註冊它：

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Tools\CurrentWeatherTool;
use Laravel\Mcp\Server;

class WeatherServer extends Server
{
    /**
     * The tools registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Tool>>
     */
    protected array $tools = [
        CurrentWeatherTool::class,
    ];
}
```

<a name="searchable-tool-catalogs"></a>
### 可搜尋的工具目錄

具有大量工具的伺服器，可以將部分工具放入可搜尋的目錄中，而不必向 AI 用戶端公開每一個工具。可搜尋目錄會公開兩個工具：`search_tools`，依工具名稱、描述與輸入結構描述搜尋目錄；以及 `execute_tools`，呼叫搜尋所傳回的一或多個工具。

若要建立可搜尋目錄，請在伺服器的 `$tools` 屬性中將 `ToolSearch` 類別作為陣列鍵使用：

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Tools\CurrentWeatherTool;
use App\Mcp\Tools\HistoricalWeatherTool;
use App\Mcp\Tools\WeatherAlertsTool;
use Laravel\Mcp\Server;
use Laravel\Mcp\Server\Tools\ToolSearch;

class WeatherServer extends Server
{
    /**
     * The tools registered with this MCP server.
     *
     * @var array<int|string, \Laravel\Mcp\Server\Tool|class-string<\Laravel\Mcp\Server\Tool>|array<int, \Laravel\Mcp\Server\Tool|class-string<\Laravel\Mcp\Server\Tool>>>
     */
    protected array $tools = [
        CurrentWeatherTool::class,

        ToolSearch::class => [
            HistoricalWeatherTool::class,
            WeatherAlertsTool::class,
        ],
    ];
}
```

在此範例中，`CurrentWeatherTool` 會直接公開，而歷史天氣與天氣警示工具則可透過可搜尋目錄使用。搜尋或執行目錄中的工具時，仍會遵循條件式工具註冊。

單次 `execute_tools` 呼叫可執行工具的數量上限，以及回應大小上限，分別由 `mcp.tool_search.max_tool_calls` 與 `mcp.tool_search.max_output_bytes` 設定值控制。

<a name="tool-name-title-description"></a>
#### 工具名稱、標題與描述

根據預設，工具的名稱與標題衍生自類別名稱。例如，`CurrentWeatherTool` 的名稱為 `current-weather-tool`，標題為 `Current Weather Tool`。您可以使用 `Name` 與 `Title` 屬性自訂這些值：

```php
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Title;

#[Name('get-optimistic-weather')]
#[Title('Get Optimistic Weather Forecast')]
class CurrentWeatherTool extends Tool
{
    // ...
}
```

工具描述不會自動產生。您應該一律使用 `Description` 屬性提供有意義的描述：

```php
use Laravel\Mcp\Server\Attributes\Description;

#[Description('Fetches the current weather forecast for a specified location.')]
class CurrentWeatherTool extends Tool
{
    //
}
```

> [!NOTE]
> 描述是工具中繼資料的關鍵部分，因為它有助於 AI 模型了解何時以及如何有效使用工具。

<a name="tool-input-schemas"></a>
### 工具輸入結構描述

工具可以定義輸入結構描述，以指定它們接受 AI 用戶端傳入的引數。請使用 Laravel 的 `Illuminate\Contracts\JsonSchema\JsonSchema` 建構器來定義工具的輸入需求：

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Get the tool's input schema.
     *
     * @return array<string, \Illuminate\JsonSchema\Types\Type>
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'location' => $schema->string()
                ->description('The location to get the weather for.')
                ->required(),

            'units' => $schema->string()
                ->enum(['celsius', 'fahrenheit'])
                ->description('The temperature units to use.')
                ->default('celsius'),
        ];
    }
}
```

<a name="tool-output-schemas"></a>
### 工具輸出結構描述

工具可以定義[輸出結構描述](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#output-schema)，以指定其回應的結構。這可讓工具與需要可解析工具結果的 AI 用戶端更妥善地整合。請使用 `outputSchema` 方法定義工具的輸出結構：

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Get the tool's output schema.
     *
     * @return array<string, \Illuminate\JsonSchema\Types\Type>
     */
    public function outputSchema(JsonSchema $schema): array
    {
        return [
            'temperature' => $schema->number()
                ->description('Temperature in Celsius')
                ->required(),

            'conditions' => $schema->string()
                ->description('Weather conditions')
                ->required(),

            'humidity' => $schema->integer()
                ->description('Humidity percentage')
                ->required(),
        ];
    }
}
```

<a name="validating-tool-arguments"></a>
### 驗證工具引數

JSON Schema 定義為工具引數提供了基本結構，但您可能還想強制執行更複雜的驗證規則。

Laravel MCP 與 Laravel 的[驗證功能](/docs/{{version}}/validation)緊密整合。您可以在工具的 `handle` 方法中驗證傳入的工具引數：

```php
<?php

namespace App\Mcp\Tools;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Handle the tool request.
     */
    public function handle(Request $request): Response
    {
        $validated = $request->validate([
            'location' => 'required|string|max:100',
            'units' => 'in:celsius,fahrenheit',
        ]);

        // Fetch weather data using the validated arguments...
    }
}
```

驗證失敗時，AI 用戶端會依據您提供的錯誤訊息採取行動。因此，提供清楚且可據以行動的錯誤訊息至關重要：

```php
$validated = $request->validate([
    'location' => ['required','string','max:100'],
    'units' => 'in:celsius,fahrenheit',
],[
    'location.required' => 'You must specify a location to get the weather for. For example, "New York City" or "Tokyo".',
    'units.in' => 'You must specify either "celsius" or "fahrenheit" for the units.',
]);
```

<a name="tool-dependency-injection"></a>
#### 工具相依性注入

所有工具都會透過 Laravel [服務容器](/docs/{{version}}/container)解析。因此，您可以在工具的建構函式中型別提示它可能需要的任何相依性。宣告的相依性會自動解析並注入工具執行個體：

```php
<?php

namespace App\Mcp\Tools;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Create a new tool instance.
     */
    public function __construct(
        protected WeatherRepository $weather,
    ) {}

    // ...
}
```

除了建構函式注入之外，您也可以在工具的 `handle()` 方法中型別提示相依性。呼叫該方法時，服務容器會自動解析並注入相依性：

```php
<?php

namespace App\Mcp\Tools;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Handle the tool request.
     */
    public function handle(Request $request, WeatherRepository $weather): Response
    {
        $location = $request->get('location');

        $forecast = $weather->getForecastFor($location);

        // ...
    }
}
```

<a name="tool-annotations"></a>
### 工具註解

您可以使用[註解](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations)來強化工具，為 AI 用戶端提供額外的中繼資料。這些註解有助於 AI 模型了解工具的行為與功能。註解會透過屬性加入工具：

```php
<?php

namespace App\Mcp\Tools;

use Laravel\Mcp\Server\Tools\Annotations\IsIdempotent;
use Laravel\Mcp\Server\Tools\Annotations\IsReadOnly;
use Laravel\Mcp\Server\Tool;

#[IsIdempotent]
#[IsReadOnly]
class CurrentWeatherTool extends Tool
{
    //
}
```

可用的註解包括：

<div class="overflow-auto">

| 註解               | 類型    | 描述                                                      |
| ------------------ | ------- | -------------------------------------------------------------------------------------------- |
| `#[IsReadOnly]`    | boolean | 表示工具不會修改其環境。                                  |
| `#[IsDestructive]` | boolean | 表示工具可能會執行破壞性更新（僅在非唯讀時有意義）。      |
| `#[IsIdempotent]`  | boolean | 表示以相同引數重複呼叫不會產生額外影響（在非唯讀時）。      |
| `#[IsOpenWorld]`   | boolean | 表示工具可能會與外部實體互動。                            |

</div>

註解值可以使用布林引數明確設定：

```php
use Laravel\Mcp\Server\Tools\Annotations\IsReadOnly;
use Laravel\Mcp\Server\Tools\Annotations\IsDestructive;
use Laravel\Mcp\Server\Tools\Annotations\IsOpenWorld;
use Laravel\Mcp\Server\Tools\Annotations\IsIdempotent;
use Laravel\Mcp\Server\Tool;

#[IsReadOnly(true)]
#[IsDestructive(false)]
#[IsOpenWorld(false)]
#[IsIdempotent(true)]
class CurrentWeatherTool extends Tool
{
    //
}
```

<a name="conditional-tool-registration"></a>
### 條件式工具註冊

您可以在工具類別中實作 `shouldRegister` 方法，在執行階段有條件地註冊工具。此方法讓您可以根據應用程式狀態、設定或請求參數，判斷工具是否應該可用：

```php
<?php

namespace App\Mcp\Tools;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Determine if the tool should be registered.
     */
    public function shouldRegister(Request $request): bool
    {
        return $request?->user()?->subscribed() ?? false;
    }
}
```

當工具的 `shouldRegister` 方法傳回 `false` 時，它不會出現在可用工具清單中，也無法由 AI 用戶端呼叫。

<a name="tool-responses"></a>
### 工具回應

工具必須傳回 `Laravel\Mcp\Response` 執行個體。Response 類別提供數個便利的方法來建立不同類型的回應：

對於簡單的文字回應，請使用 `text` 方法：

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    // ...

    return Response::text('Weather Summary: Sunny, 72°F');
}
```

若要表示工具執行期間發生錯誤，請使用 `error` 方法：

```php
return Response::error('Unable to fetch weather data. Please try again.');
```

若要傳回圖片或音訊內容，請使用 `image` 與 `audio` 方法：

```php
return Response::image(file_get_contents(storage_path('weather/radar.png')), 'image/png');

return Response::audio(file_get_contents(storage_path('weather/alert.mp3')), 'audio/mp3');
```

您也可以使用 `fromStorage` 方法，直接從 Laravel 檔案系統磁碟載入圖片與音訊內容。MIME 類型會自動從檔案偵測：

```php
return Response::fromStorage('weather/radar.png');
```

如有需要，您可以指定特定的磁碟，或覆寫 MIME 類型：

```php
return Response::fromStorage('weather/radar.png', disk: 's3');

return Response::fromStorage('weather/radar.png', mimeType: 'image/webp');
```

<a name="multiple-content-responses"></a>
#### 多重內容回應

工具可以傳回多個內容片段，方法是傳回 `Response` 執行個體的陣列：

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 *
 * @return array<int, \Laravel\Mcp\Response>
 */
public function handle(Request $request): array
{
    // ...

    return [
        Response::text('Weather Summary: Sunny, 72°F'),
        Response::text("**Detailed Forecast**\n- Morning: 65°F\n- Afternoon: 78°F\n- Evening: 70°F")
    ];
}
```

<a name="embedded-resource-responses"></a>
#### 內嵌資源回應

工具與提示可以使用 `embeddedResource` 方法，將資源的內容直接內嵌在回應中。URI、MIME 類型、註解與內容都取自資源的 `handle` 方法，因此 AI 用戶端會收到與讀取資源時相同的內容，而不需另行發出請求：

```php
return Response::embeddedResource(WeatherGuidelinesResource::class);
```

內嵌[資源範本](#resource-templates)時，請將範本的變數作為第二個引數傳入。您也可以使用 `annotations` 引數覆寫資源的註解：

```php
return Response::embeddedResource(UserFileResource::class, ['userId' => 42, 'fileId' => 'notes.md']);

return Response::embeddedResource(WeatherGuidelinesResource::class, annotations: ['priority' => 0.9]);
```

若要內嵌不屬於資源類別的文字或 blob 內容，請在 `text` 或 `blob` 回應上串接 `asResource` 方法，並提供 URI 與選用的 MIME 類型：

```php
return Response::text($report)->asResource('file:///reports/weather.md', 'text/markdown');

return Response::blob($radar)->asResource('file:///images/radar.png', 'image/png');
```

<a name="structured-responses"></a>
#### 結構化回應

工具可以使用 `structured` 方法傳回[結構化內容](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#structured-content)。這會為 AI 用戶端提供可解析的資料，同時與 JSON 編碼的文字表示法保持向後相容：

```php
return Response::structured([
    'temperature' => 22.5,
    'conditions' => 'Partly cloudy',
    'humidity' => 65,
]);
```

如果您需要在結構化內容之外提供自訂文字，請在回應工廠上使用 `withStructuredContent` 方法：

```php
return Response::make(
    Response::text('Weather is 22.5°C and sunny')
)->withStructuredContent([
    'temperature' => 22.5,
    'conditions' => 'Sunny',
]);
```

<a name="streaming-responses"></a>
#### 串流回應

對於長時間執行的操作或即時資料串流，工具可以從 `handle` 方法傳回[產生器](https://www.php.net/manual/en/language.generators.overview.php)。這樣一來，就能在最終回應之前將中間更新傳送給用戶端：

```php
<?php

namespace App\Mcp\Tools;

use Generator;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Handle the tool request.
     *
     * @return \Generator<int, \Laravel\Mcp\Response>
     */
    public function handle(Request $request): Generator
    {
        $locations = $request->array('locations');

        foreach ($locations as $index => $location) {
            yield Response::notification('processing/progress', [
                'current' => $index + 1,
                'total' => count($locations),
                'location' => $location,
            ]);

            yield Response::text($this->forecastFor($location));
        }
    }
}
```

使用以 Web 為基礎的伺服器時，串流回應會自動開啟 SSE（Server-Sent Events）串流，將每個讓出的訊息作為事件傳送給用戶端。

若要發出標準的 MCP 進度通知（`notifications/progress`），請從產生器中讓出 `Response::progress`。您可以提供目前的進度值，以及選用的 `total` 與 `message` 引數：

```php
<?php

namespace App\Mcp\Tools;

use Generator;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class ImportFilesTool extends Tool
{
    /**
     * Handle the tool request.
     *
     * @return \Generator<int, \Laravel\Mcp\Response>
     */
    public function handle(Request $request): Generator
    {
        $files = $request->array('files');

        foreach ($files as $index => $file) {
            yield Response::progress(
                $index + 1,
                total: count($files),
                message: "Importing {$file}...",
            );

            $this->import($file);
        }

        yield Response::text('All files imported.');
    }
}
```

伺服器會自動將請求的 `_meta.progressToken` 附加到每個進度通知。如果用戶端未在請求中包含 `progressToken`，則會省略進度通知。

<a name="prompts"></a>
## 提示

[提示](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts)讓伺服器可以分享可重複使用的提示範本，供 AI 用戶端與語言模型互動時使用。它們提供標準化的方式來組織常見的查詢與互動。

<a name="creating-prompts"></a>
### 建立提示

若要建立提示，請執行 `make:mcp-prompt` Artisan 指令：

```shell
php artisan make:mcp-prompt DescribeWeatherPrompt
```

建立提示之後，請在伺服器的 `$prompts` 屬性中註冊它：

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Prompts\DescribeWeatherPrompt;
use Laravel\Mcp\Server;

class WeatherServer extends Server
{
    /**
     * The prompts registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Prompt>>
     */
    protected array $prompts = [
        DescribeWeatherPrompt::class,
    ];
}
```

<a name="prompt-name-title-and-description"></a>
#### 提示名稱、標題與描述

根據預設，提示的名稱與標題衍生自類別名稱。例如，`DescribeWeatherPrompt` 的名稱為 `describe-weather-prompt`，標題為 `Describe Weather Prompt`。您可以使用 `Name` 與 `Title` 屬性自訂這些值：

```php
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Title;

#[Name('weather-assistant')]
#[Title('Weather Assistant Prompt')]
class DescribeWeatherPrompt extends Prompt
{
    // ...
}
```

提示描述不會自動產生。您應該一律使用 `Description` 屬性提供有意義的描述：

```php
use Laravel\Mcp\Server\Attributes\Description;

#[Description('Generates a natural-language explanation of the weather for a given location.')]
class DescribeWeatherPrompt extends Prompt
{
    //
}
```

> [!NOTE]
> 描述是提示中繼資料的關鍵部分，因為它有助於 AI 模型了解何時以及如何充分利用提示。

<a name="prompt-arguments"></a>
### 提示引數

提示可以定義引數，讓 AI 用戶端以特定值自訂提示範本。請使用 `arguments` 方法定義您的提示接受哪些引數：

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Server\Prompt;
use Laravel\Mcp\Server\Prompts\Argument;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Get the prompt's arguments.
     *
     * @return array<int, \Laravel\Mcp\Server\Prompts\Argument>
     */
    public function arguments(): array
    {
        return [
            new Argument(
                name: 'tone',
                description: 'The tone to use in the weather description (e.g., formal, casual, humorous).',
                required: true,
            ),
        ];
    }
}
```

<a name="validating-prompt-arguments"></a>
### 驗證提示引數

提示引數會依據其定義自動驗證，但您可能還想強制執行更複雜的驗證規則。

Laravel MCP 與 Laravel 的[驗證功能](/docs/{{version}}/validation)緊密整合。您可以在提示的 `handle` 方法中驗證傳入的提示引數：

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Handle the prompt request.
     */
    public function handle(Request $request): Response
    {
        $validated = $request->validate([
            'tone' => 'required|string|max:50',
        ]);

        $tone = $validated['tone'];

        // Generate the prompt response using the given tone...
    }
}
```

驗證失敗時，AI 用戶端會依據您提供的錯誤訊息採取行動。因此，提供清楚且可據以採取行動的錯誤訊息至關重要：

```php
$validated = $request->validate([
    'tone' => ['required','string','max:50'],
],[
    'tone.*' => 'You must specify a tone for the weather description. Examples include "formal", "casual", or "humorous".',
]);
```

<a name="prompt-dependency-injection"></a>
### 提示相依性注入

所有提示都會透過 Laravel [服務容器](/docs/{{version}}/container)解析。因此，您可以在提示的建構函式中型別提示它可能需要的任何相依性。宣告的相依性會自動解析並注入提示執行個體：

```php
<?php

namespace App\Mcp\Prompts;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Create a new prompt instance.
     */
    public function __construct(
        protected WeatherRepository $weather,
    ) {}

    //
}
```

除了建構函式注入之外，您也可以在提示的 `handle` 方法中型別提示相依性。呼叫該方法時，服務容器會自動解析並注入相依性：

```php
<?php

namespace App\Mcp\Prompts;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Handle the prompt request.
     */
    public function handle(Request $request, WeatherRepository $weather): Response
    {
        $isAvailable = $weather->isServiceAvailable();

        // ...
    }
}
```

<a name="conditional-prompt-registration"></a>
### 條件式提示註冊

您可以在提示類別中實作 `shouldRegister` 方法，在執行階段有條件地註冊提示。此方法讓您可以根據應用程式狀態、設定或請求參數，判斷提示是否應該可用：

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Prompt;

class CurrentWeatherPrompt extends Prompt
{
    /**
     * Determine if the prompt should be registered.
     */
    public function shouldRegister(Request $request): bool
    {
        return $request?->user()?->subscribed() ?? false;
    }
}
```

當提示的 `shouldRegister` 方法傳回 `false` 時，它不會出現在可用提示清單中，也無法由 AI 用戶端呼叫。

<a name="prompt-responses"></a>
### 提示回應

提示可以傳回單一 `Laravel\Mcp\Response`，或 `Laravel\Mcp\Response` 執行個體的可迭代集合。這些回應封裝了將傳送給 AI 用戶端的內容：

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Handle the prompt request.
     *
     * @return array<int, \Laravel\Mcp\Response>
     */
    public function handle(Request $request): array
    {
        $tone = $request->string('tone');

        $systemMessage = "You are a helpful weather assistant. Please provide a weather description in a {$tone} tone.";

        $userMessage = "What is the current weather like in New York City?";

        return [
            Response::text($systemMessage)->asAssistant(),
            Response::text($userMessage),
        ];
    }
}
```

您可以使用 `asAssistant()` 方法，表示某個回應訊息應被視為來自 AI 助理，而一般訊息則被視為使用者輸入。

<a name="resources"></a>
## 資源

[資源](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)讓伺服器可以公開資料與內容，供 AI 用戶端在與語言模型互動時讀取並作為情境使用。它們提供一種方式來分享靜態或動態資訊，例如說明文件、設定，或任何有助於 AI 產生回應的資料。

<a name="creating-resources"></a>
## 建立資源

若要建立資源，請執行 `make:mcp-resource` Artisan 指令：

```shell
php artisan make:mcp-resource WeatherGuidelinesResource
```

建立資源之後，請在伺服器的 `$resources` 屬性中註冊它：

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Resources\WeatherGuidelinesResource;
use Laravel\Mcp\Server;

class WeatherServer extends Server
{
    /**
     * The resources registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Resource>>
     */
    protected array $resources = [
        WeatherGuidelinesResource::class,
    ];
}
```

<a name="resource-name-title-and-description"></a>
#### 資源名稱、標題與描述

根據預設，資源的名稱與標題衍生自類別名稱。例如，`WeatherGuidelinesResource` 的名稱為 `weather-guidelines-resource`，標題為 `Weather Guidelines Resource`。您可以使用 `Name` 與 `Title` 屬性自訂這些值：

```php
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Title;

#[Name('weather-api-docs')]
#[Title('Weather API Documentation')]
class WeatherGuidelinesResource extends Resource
{
    // ...
}
```

資源描述不會自動產生。您應該一律使用 `Description` 屬性提供有意義的描述：

```php
use Laravel\Mcp\Server\Attributes\Description;

#[Description('Comprehensive guidelines for using the Weather API.')]
class WeatherGuidelinesResource extends Resource
{
    //
}
```

> [!NOTE]
> 描述是資源中繼資料的關鍵部分，因為它有助於 AI 模型了解何時以及如何有效使用資源。

<a name="resource-templates"></a>
### 資源範本

[資源範本](https://modelcontextprotocol.io/specification/2026-07-28/server/resources#resource-templates)讓伺服器可以公開符合含變數 URI 模式的動態資源。您不必為每個資源定義靜態 URI，而是可以建立單一資源，依據範本模式處理多個 URI。

<a name="creating-resource-templates"></a>
#### 建立資源範本

若要建立資源範本，請在資源類別上實作 `HasUriTemplate` 介面，並定義傳回 `UriTemplate` 執行個體的 `uriTemplate` 方法：

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Attributes\MimeType;
use Laravel\Mcp\Server\Contracts\HasUriTemplate;
use Laravel\Mcp\Server\Resource;
use Laravel\Mcp\Support\UriTemplate;

#[Description('Access user files by ID')]
#[MimeType('text/plain')]
class UserFileResource extends Resource implements HasUriTemplate
{
    /**
     * Get the URI template for this resource.
     */
    public function uriTemplate(): UriTemplate
    {
        return new UriTemplate('file://users/{userId}/files/{fileId}');
    }

    /**
     * Handle the resource request.
     */
    public function handle(Request $request): Response
    {
        $userId = $request->get('userId');
        $fileId = $request->get('fileId');

        // Fetch and return the file content...

        return Response::text($content);
    }
}
```

當資源實作 `HasUriTemplate` 介面時，它會註冊為資源範本而非靜態資源。AI 用戶端便能使用符合範本模式的 URI 來請求資源，而 URI 中的變數會自動擷取，並可在資源的 `handle` 方法中使用。

<a name="uri-template-syntax"></a>
#### URI 範本語法

URI 範本使用以大括號括住的預留位置，來定義 URI 中的變數區段：

```php
new UriTemplate('file://users/{userId}');
new UriTemplate('file://users/{userId}/files/{fileId}');
new UriTemplate('https://api.example.com/{version}/{resource}/{id}');
```

<a name="accessing-template-variables"></a>
#### 存取範本變數

當 URI 符合您的資源範本時，擷取的變數會自動合併到請求中，並可使用 `get` 方法存取：

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Contracts\HasUriTemplate;
use Laravel\Mcp\Server\Resource;
use Laravel\Mcp\Support\UriTemplate;

class UserProfileResource extends Resource implements HasUriTemplate
{
    public function uriTemplate(): UriTemplate
    {
        return new UriTemplate('file://users/{userId}/profile');
    }

    public function handle(Request $request): Response
    {
        // Access the extracted variable
        $userId = $request->get('userId');

        // Access the full URI if needed
        $uri = $request->uri();

        // Fetch user profile...

        return Response::text("Profile for user {$userId}");
    }
}
```

`Request` 物件同時提供擷取的變數與所請求的原始 URI，讓您在處理資源請求時擁有完整的情境。

<a name="resource-uri-and-mime-type"></a>
### 資源 URI 與 MIME 類型

每個資源都由唯一的 URI 識別，並具有相關聯的 MIME 類型，可協助 AI 用戶端了解資源的格式。

根據預設，資源的 URI 會依據資源名稱產生，因此 `WeatherGuidelinesResource` 的 URI 為 `file://resources/weather-guidelines-resource`。預設 MIME 類型為 `text/plain`。

您可以使用 `Uri` 與 `MimeType` 屬性自訂這些值：

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Server\Attributes\MimeType;
use Laravel\Mcp\Server\Attributes\Uri;
use Laravel\Mcp\Server\Resource;

#[Uri('weather://resources/guidelines')]
#[MimeType('application/pdf')]
class WeatherGuidelinesResource extends Resource
{
}
```

URI 與 MIME 類型有助於 AI 用戶端判斷如何適當地處理與解譯資源內容。

<a name="resource-request"></a>
### 資源請求

有別於工具與提示，資源無法定義輸入結構描述或引數。不過，您仍可在資源的 `handle` 方法中與請求物件互動：

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Handle the resource request.
     */
    public function handle(Request $request): Response
    {
        // ...
    }
}
```

<a name="resource-dependency-injection"></a>
### 資源相依性注入

所有資源都會透過 Laravel [服務容器](/docs/{{version}}/container)解析。因此，您可以在資源的建構函式中型別提示它可能需要的任何相依性。宣告的相依性會自動解析並注入資源執行個體：

```php
<?php

namespace App\Mcp\Resources;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Create a new resource instance.
     */
    public function __construct(
        protected WeatherRepository $weather,
    ) {}

    // ...
}
```

除了建構函式注入之外，您也可以在資源的 `handle` 方法中型別提示相依性。呼叫該方法時，服務容器會自動解析並注入相依性：

```php
<?php

namespace App\Mcp\Resources;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Handle the resource request.
     */
    public function handle(WeatherRepository $weather): Response
    {
        $guidelines = $weather->guidelines();

        return Response::text($guidelines);
    }
}
```

<a name="resource-annotations"></a>
### 資源註解

您可以使用[註解](https://modelcontextprotocol.io/specification/2026-07-28/schema#annotations)來強化資源，為 AI 用戶端提供額外的中繼資料。註解會透過屬性加入資源：

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Enums\Role;
use Laravel\Mcp\Server\Annotations\Audience;
use Laravel\Mcp\Server\Annotations\LastModified;
use Laravel\Mcp\Server\Annotations\Priority;
use Laravel\Mcp\Server\Resource;

#[Audience(Role::User)]
#[LastModified('2025-01-12T15:00:58Z')]
#[Priority(0.9)]
class UserDashboardResource extends Resource
{
    //
}
```

可用的註解包括：

<div class="overflow-auto">

| 註解              | 類型          | 描述                                                          |
| ----------------- | ------------- | --------------------------------------------------------------------------- |
| `#[Audience]`     | Role 或陣列   | 指定預期的受眾（`Role::User`、`Role::Assistant` 或兩者）。      |
| `#[Priority]`     | float         | 介於 0.0 與 1.0 之間的數值分數，表示資源的重要性。              |
| `#[LastModified]` | string        | ISO 8601 時間戳記，顯示資源最後更新的時間。                    |

</div>

<a name="conditional-resource-registration"></a>
### 條件式資源註冊

您可以在資源類別中實作 `shouldRegister` 方法，在執行階段有條件地註冊資源。此方法讓您可以根據應用程式狀態、設定或請求參數，判斷資源是否應該可用：

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Determine if the resource should be registered.
     */
    public function shouldRegister(Request $request): bool
    {
        return $request?->user()?->subscribed() ?? false;
    }
}
```

當資源的 `shouldRegister` 方法傳回 `false` 時，它不會出現在可用資源清單中，也無法由 AI 用戶端存取。

<a name="resource-responses"></a>
### 資源回應

資源必須傳回 `Laravel\Mcp\Response` 執行個體。Response 類別提供數個便利的方法來建立不同類型的回應：

對於簡單的文字內容，請使用 `text` 方法：

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the resource request.
 */
public function handle(Request $request): Response
{
    // ...

    return Response::text($weatherData);
}
```

<a name="resource-link-responses"></a>
#### 資源連結回應

若要傳回資源連結，請使用 `resourceLink` 方法，並提供 URI 與名稱。與內嵌資源不同，資源連結會傳回 URI 指標，由 AI 用戶端自行擷取：

```php
return Response::resourceLink(
    uri: 'file:///data/report.json',
    name: 'monthly-report',
    mimeType: 'application/json',
);
```

您也可以傳入已註冊的資源類別或執行個體，它會自動沿用資源的 URI、名稱、標題、描述與 MIME 類型：

```php
return Response::resourceLink(new WeatherForecastResource);
```

<a name="resource-blob-responses"></a>
#### Blob 回應

若要傳回 blob 內容，請使用 `blob` 方法，並提供 blob 內容：

```php
return Response::blob(file_get_contents(storage_path('weather/radar.png')));
```

傳回 blob 內容時，MIME 類型會由資源所設定的 MIME 類型決定：

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Server\Attributes\MimeType;
use Laravel\Mcp\Server\Resource;

#[MimeType('image/png')]
class WeatherGuidelinesResource extends Resource
{
    //
}
```

<a name="resource-error-responses"></a>
#### 錯誤回應

若要表示資源擷取期間發生錯誤，請使用 `error()` 方法：

```php
return Response::error('Unable to fetch weather data for the specified location.');
```

<a name="apps"></a>
## 應用程式

Laravel MCP 支援 [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview)，這是 Model Context Protocol 的擴充，讓工具在支援的主機中，於沙箱化的 iframe 內渲染互動式 HTML 應用程式。這讓您可以建置儀表板、表單、視覺化以及其他超越純文字回應的豐富體驗。

MCP 應用程式由兩個相互搭配的部分組成：

- 傳回應用程式內含完整內容之 HTML 的 **應用程式資源**。
- 使用 `#[RendersApp]` 屬性連結到應用程式資源的 **工具**。當工具被呼叫時，主機會擷取並渲染所連結的資源。

<a name="creating-app-resources"></a>
### 建立應用程式資源

您可以使用 `make:mcp-app-resource` Artisan 指令建立應用程式資源：

```shell
php artisan make:mcp-app-resource WeatherDashboardApp
```

此指令會建立兩個檔案：`app/Mcp/Resources` 中的 PHP 類別，以及 `resources/views/mcp` 中的 Blade 視圖。視圖名稱會自動從類別名稱推斷。例如，`WeatherDashboardApp` 對應到 `mcp.weather-dashboard-app`：

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\AppMeta;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\AppResource;

#[Description('An interactive weather dashboard.')]
#[AppMeta]
class WeatherDashboardApp extends AppResource
{
    /**
     * Handle the app resource request.
     */
    public function handle(Request $request): Response
    {
        return Response::view('mcp.weather-dashboard-app', [
            'title' => $this->title(),
        ]);
    }
}
```

`AppResource` 繼承基底 `Resource` 類別，並自動設定 MCP Apps 規格所要求的 `ui://` URI 配置與 `text/html;profile=mcp-app` MIME 類型。與任何其他資源一樣，您必須在伺服器的 `$resources` 陣列中註冊它。

產生的 Blade 視圖使用 `<x-mcp::app>` 元件，它會渲染完整的 HTML 文件，其中已隨附用戶端 MCP SDK 並可直接使用：

```blade
<x-mcp::app :title="$title">
    <x-slot:head>
        <script type="module">
        createMcpApp(async (app) => {
            document.getElementById('run-btn').addEventListener('click', async () => {
                const result = await app.callServerTool('get-weather-data', {});
                document.getElementById('output').textContent = result.content[0]?.text ?? '';
            });
        });
        </script>
    </x-slot:head>

    <div id="app">
        <button id="run-btn">Refresh</button>
        <p id="output"></p>
    </div>
</x-mcp::app>
```

`createMcpApp` 全域函式由隨附的 SDK 提供，負責將 iframe 連接到伺服器、套用主機佈景主題，並公開 `callServerTool`、`sendMessage`、`openLink` 等輔助函式以及事件回呼。完整的用戶端 API 請參閱 [MCP Apps 規格](https://modelcontextprotocol.io/extensions/apps/overview)。

<a name="rendering-apps-from-tools"></a>
### 從工具渲染應用程式

若要顯示應用程式資源，請使用 `#[RendersApp]` 屬性將工具連結到它。當工具被呼叫時，Laravel MCP 會將資源的 URI 納入工具中繼資料，讓主機能夠在沙箱化的 iframe 中渲染應用程式：

```php
<?php

namespace App\Mcp\Tools;

use App\Mcp\Resources\WeatherDashboardApp;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\RendersApp;
use Laravel\Mcp\Server\Tool;

#[RendersApp(resource: WeatherDashboardApp::class)]
class ShowWeatherDashboard extends Tool
{
    /**
     * Handle the tool request.
     */
    public function handle(Request $request): Response
    {
        return Response::text('Weather dashboard loaded.');
    }
}
```

只要註冊了任何 `AppResource`，Laravel MCP 就會自動在伺服器的 `extensions` 支援功能中宣告 `io.modelcontextprotocol/ui` 擴充，因此不需要額外的伺服器設定。

<a name="app-tool-visibility"></a>
### 應用程式工具可見性

每個 `#[RendersApp]` 工具都可以透過 `visibility` 引數限制誰能呼叫它。這適用於公開私密、僅限應用程式使用的工具，讓 UI 呼叫這些工具來載入或重新整理資料，而不會讓模型看見這些工具：

```php
use Laravel\Mcp\Server\Attributes\RendersApp;
use Laravel\Mcp\Server\Ui\Enums\Visibility;

#[RendersApp(resource: WeatherDashboardApp::class, visibility: [Visibility::App])]
class GetWeatherData extends Tool
{
    // ...
}
```

`Visibility` 列舉有兩個成員：`Model` 與 `App`，預設為兩者。對於 UI 直接呼叫的後端動作，請使用 `[Visibility::App]`；若想讓工具無法供 UI 使用，則使用 `[Visibility::Model]`。

<a name="app-configuration"></a>
### 應用程式設定

應用程式資源上的 `#[AppMeta]` 屬性會設定 iframe 的內容安全政策（Content Security Policy）、瀏覽器權限，以及應包含在視圖 `<head>` 中的任何程式庫指令碼：

```php
use Laravel\Mcp\Server\Attributes\AppMeta;
use Laravel\Mcp\Server\Ui\Enums\Library;
use Laravel\Mcp\Server\Ui\Enums\Permission;

#[AppMeta(
    connectDomains: ['https://api.weather.com'],
    permissions: [Permission::Geolocation],
    libraries: [Library::Tailwind, Library::Alpine],
)]
class WeatherDashboardApp extends AppResource
{
    // ...
}
```

`Library` 列舉包含常見前端程式庫的預先設定 CDN 指令碼，例如 `Library::Tailwind` 與 `Library::Alpine`，其 CDN 來源會自動合併到 CSP 中。`Permission` 列舉涵蓋瀏覽器權限，例如 `Camera`、`Microphone`、`Geolocation` 與 `ClipboardWrite`。

若需要經過計算或動態的設定，請使用 `Laravel\Mcp\Server\Ui` 命名空間中流暢的 `AppMeta`、`Csp` 與 `Permissions` 建構器，覆寫資源上的 `appMeta` 方法。

<a name="building-apps-with-boost"></a>
### 使用 Boost 建置應用程式

Laravel MCP 包含專屬於建置 MCP Apps 的 [Boost](/docs/{{version}}/boost) 技能參考。如果您已安裝 [Laravel Boost](/docs/{{version}}/boost)，您的 AI 編碼代理可以叫用 `mcp-development` 技能，要求它為您建立應用程式資源、Blade 視圖與連結工具的骨架。

完整的協定參考，包括完整的用戶端 API 與結構描述細節，請參閱官方的 [MCP Apps 說明文件](https://modelcontextprotocol.io/extensions/apps/overview)。

<a name="skills"></a>
## 技能

Laravel MCP 支援透過 [MCP Skills 擴充](https://skills.extensions.modelcontextprotocol.io/specification/beta/skills)（`io.modelcontextprotocol/skills`）提供 [Agent Skills](https://agentskills.io/specification)。用戶端透過 `skills/list` 與 `skills/get` 探索技能，並透過 `resources/read` 讀取其檔案。

每個技能都位於一個目錄中，其中包含具有 YAML frontmatter 的 `SKILL.md` 檔案（`name` 需與目錄名稱相符，並包含 `description`），以及任何支援檔案：

```markdown
---
name: release-checklist
description: Prepare a release using the bundled checklist.
---

# Release Checklist

Read [the checklist](references/checklist.md) before preparing a release.
```

您可以使用 `$skills` 屬性直接在伺服器上註冊技能目錄。相對路徑會從 `resource_path()` 解析，而定義 `$skills` 會自動宣告 skills 擴充與 `resources` 支援功能：

```php
use App\Mcp\Skills\ReleaseChecklist;
use Laravel\Mcp\Server;

class ProjectServer extends Server
{
    protected array $skills = [
        'skills/house-style',
        ReleaseChecklist::class,
    ];
}
```

當技能需要條件式註冊或自訂 URI 時，請使用 `make:mcp-skill` Artisan 指令，搭建 `Skill` 類別與 `SKILL.md` 檔案的骨架：

```shell
php artisan make:mcp-skill ReleaseChecklist
```

您可以定義 `shouldRegister` 方法（透過容器解析），在其傳回 `false` 時對所有技能與資源端點隱藏該技能，並使用 `#[Uri]` 屬性自訂其 URI（預設為 `skill://{name}/SKILL.md`）：

```php
<?php

namespace App\Mcp\Skills;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Attributes\Uri;
use Laravel\Mcp\Server\Skill;

#[Uri('skill://engineering/release-checklist/SKILL.md')]
class ReleaseChecklist extends Skill
{
    public function path(): string
    {
        return 'skills/release-checklist';
    }

    public function shouldRegister(Request $request): bool
    {
        return $request->user()?->can('prepare-releases') ?? false;
    }
}
```

只有 `SKILL.md` 會出現在 `resources/list` 中，而目錄中的所有支援檔案都可透過 `resources/read` 讀取。以點開頭的檔案（dotfiles）與符號連結會被略過，每個技能限制為 512 個檔案與 16 MiB。

如果您的技能並未儲存在磁碟上，例如儲存在資料庫中的技能，您可以使用 `Skill::make` 方法從其內容定義技能。`SKILL.md` 的 frontmatter 會由指定的名稱與描述產生，而 `files` 陣列的鍵則是技能內支援檔案的路徑。由於 `$skills` 屬性會在伺服器的 `boot` 方法執行之後才讀取，您可以為每個請求建置此清單：

```php
use App\Models\SkillRecord;
use Laravel\Mcp\Server;
use Laravel\Mcp\Server\Skill;

class ProjectServer extends Server
{
    /**
     * Bootstrap the server.
     */
    protected function boot(): void
    {
        $this->skills = SkillRecord::all()
            ->map(fn (SkillRecord $record) => Skill::make(
                name: $record->name,
                description: $record->description,
                instructions: $record->instructions,
                files: [
                    'references/checklist.md' => $record->checklist,
                ],
            ))
            ->all();
    }
}
```

使用 `Skill::make` 定義的技能會提供在 `skill://{name}/SKILL.md`，並遵循與技能目錄相同的命名規則與限制。

<a name="metadata"></a>
## 中繼資料

Laravel MCP 也支援 [MCP 規格](https://modelcontextprotocol.io/specification/2026-07-28/basic#_meta)中定義的 `_meta` 欄位，某些 MCP 用戶端或整合會要求此欄位。中繼資料可套用至所有 MCP 基本項目，包括工具、資源與提示，以及它們的回應。

您可以使用 `withMeta` 方法，將中繼資料附加到個別回應內容：

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    return Response::text('The weather is sunny.')
        ->withMeta(['source' => 'weather-api', 'cached' => true]);
}
```

若要在套用至整個回應 Envelope 的結果層級附加中繼資料，請使用 `Response::make` 包裝您的回應，並在傳回的回應工廠執行個體上呼叫 `withMeta`：

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\ResponseFactory;

/**
 * Handle the tool request.
 */
public function handle(Request $request): ResponseFactory
{
    return Response::make(
        Response::text('The weather is sunny.')
    )->withMeta(['request_id' => '12345']);
}
```

若要將中繼資料附加到工具、資源或提示本身，請在類別上定義 `$meta` 屬性：

```php
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Tool;

#[Description('Fetches the current weather forecast.')]
class CurrentWeatherTool extends Tool
{
    protected ?array $meta = [
        'version' => '2.0',
        'author' => 'Weather Team',
    ];

    // ...
}
```

<a name="icons"></a>
## 圖示

MCP 用戶端可以為您的伺服器及其基本項目顯示圖示。您可以使用 `Icon` 屬性，在伺服器、工具、資源或提示上宣告圖示：

```php
use Laravel\Mcp\Enums\IconTheme;
use Laravel\Mcp\Server\Attributes\Icon;

#[Icon('mcp/server.png', mimeType: 'image/png', sizes: ['48x48'])]
#[Icon('mcp/server-dark.svg', theme: IconTheme::Dark)]
class WeatherServer extends Server
{
    // ...
}
```

`Icon` 屬性可重複使用，因此您可以宣告多個圖示，以提供不同大小或淺色、深色主題的變體。

或者，您可以覆寫 `icons` 方法以程式設計方式定義圖示，這在圖示相依於執行階段條件時很有用：

```php
use Laravel\Mcp\Schema\Icon;

class CurrentWeatherTool extends Tool
{
    /**
     * Get the tool's icons.
     *
     * @return array<int, Icon>
     */
    public function icons(): array
    {
        return [
            Icon::from('mcp/tool.png', mimeType: 'image/png'),
        ];
    }
}
```

透過屬性與 `icons` 方法定義的圖示會自動合併。圖示路徑的解析方式如下：

<div class="content-list" markdown="1">

- 具有 URI 配置的路徑（例如 `https:` 或 `data:`）會按原樣使用。
- 相對路徑會使用 Laravel 的 `asset` 輔助函式解析為 URL。

</div>

<a name="client-capabilities"></a>
## 用戶端支援功能

MCP 用戶端會在初始化期間宣告其支援功能，並將其納入請求中。在任何工具、提示或資源處理常式中，您可以使用 `Laravel\Mcp\Request` 執行個體上的 `clientSupports` 方法，檢查已連線的用戶端是否宣告了某項支援功能（對於巢狀支援功能使用「點」記法）：

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    if ($request->clientSupports('sampling.tools')) {
        // ...
    }

    return Response::text('Done.');
}
```

以陣列形式宣告的支援功能物件（包括 `['sampling' => ['tools' => []]]` 之類的空物件）會評估為 `true`。布林支援功能旗標會依宣告傳回，因此 `['roots' => ['listChanged' => true]]` 對 `roots.listChanged` 傳回 `true`，而 `['sampling' => ['enabled' => false]]` 對 `sampling.enabled` 傳回 `false`。

由於 `io.modelcontextprotocol/ui` 等擴充識別碼含有點，您應該使用 `clientSupportsExtension` 方法來判斷用戶端是否宣告了擴充。此方法接受 `Laravel\Mcp\Enums\Extension` 列舉成員或擴充識別碼字串：

```php
use Laravel\Mcp\Enums\Extension;

if ($request->clientSupportsExtension(Extension::Ui)) {
    // ...
}

if ($request->clientSupportsExtension('io.modelcontextprotocol/tasks')) {
    // ...
}
```

<a name="authentication"></a>
## 身分驗證

就像路由一樣，您可以使用中介層來驗證 Web MCP 伺服器。為 MCP 伺服器加入身分驗證後，使用者必須先通過驗證，才能使用伺服器的任何支援功能。

本節說明外部 AI 用戶端存取 **您應用程式的 MCP 伺服器**。若要使用使用者的憑證將您的應用程式連線到其他服務的 MCP 伺服器，請改參閱[用戶端身分驗證](#client-authentication)。

驗證 MCP 伺服器存取權的方式有兩種：透過 [Laravel Sanctum](/docs/{{version}}/sanctum) 的簡單權杖式驗證，或是任何透過 `Authorization` HTTP 標頭傳遞的權杖。或者，您也可以使用 [Laravel Passport](/docs/{{version}}/passport) 透過 OAuth 進行驗證。

<a name="oauth"></a>
### OAuth 2.1

保護以 Web 為基礎的 MCP 伺服器最穩健的方式，是使用 [Laravel Passport](/docs/{{version}}/passport) 實作 OAuth。

透過 OAuth 驗證 MCP 伺服器時，請在 `routes/ai.php` 檔案中叫用 `Mcp::oauthRoutes` 方法，以註冊必要的 OAuth2 探索與用戶端註冊路由。接著，在 `routes/ai.php` 檔案中將 Passport 的 `auth:api` 中介層套用至您的 `Mcp::web` 路由：

```php
use App\Mcp\Servers\WeatherExample;
use Laravel\Mcp\Facades\Mcp;

Mcp::oauthRoutes();

Mcp::web('/mcp/weather', WeatherExample::class)
    ->middleware('auth:api');
```

<a name="new-passport-installation"></a>
#### 新的 Passport 安裝

如果您的應用程式尚未使用 Laravel Passport，請依照 Passport 的[安裝與部署指南](/docs/{{version}}/passport#installation)，將 Passport 加入應用程式。繼續之前，您應該要有 `OAuthenticatable` 模型、新的身分驗證守衛，以及 Passport 金鑰。

接著，您應該發佈 Laravel MCP 提供的 Passport 授權視圖：

```shell
php artisan vendor:publish --tag=mcp-views
```

然後，使用 `Passport::authorizationView` 方法指示 Passport 使用此視圖。通常，此方法應該在應用程式 `AppServiceProvider` 的 `boot` 方法中叫用：

```php
use Laravel\Passport\Passport;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::authorizationView(function ($parameters) {
        return view('mcp.authorize', $parameters);
    });
}
```

此視圖會在驗證期間顯示給終端使用者，以拒絕或核准 AI 代理的驗證嘗試。

![Authorization screen example](data:image/png;base64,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)

> [!NOTE]
> 在此情境中，我們只是將 OAuth 用作底層可驗證模型的轉譯層。我們忽略了 OAuth 的許多層面，例如範圍。

#### 使用現有的 Passport 安裝

如果您的應用程式已經使用 Laravel Passport，Laravel MCP 應該能在您現有的 Passport 安裝中無縫運作，但目前不支援自訂範圍，因為 OAuth 主要被用作底層可驗證模型的轉譯層。

Laravel MCP 透過上述的 `Mcp::oauthRoutes` 方法，加入、宣告並使用單一的 `mcp:use` 範圍。

#### Passport 與 Sanctum 的比較

OAuth2.1 是 Model Context Protocol 規格中記載的驗證機制，也是在 MCP 用戶端中支援最廣泛的機制。因此，我們建議盡可能使用 Passport。

如果您的應用程式已經使用 [Sanctum](/docs/{{version}}/sanctum)，那麼加入 Passport 可能會很麻煩。在這種情況下，我們建議在您有明確且必要的需求要使用僅支援 OAuth 的 MCP 用戶端之前，先使用不含 Passport 的 Sanctum。

<a name="rate-limiting-oauth-routes"></a>
#### OAuth 路由的速率限制

如 MCP 規格與 RFC 7591 所預期，`Mcp::oauthRoutes` 所註冊的動態用戶端註冊路由可公開存取，允許任何 MCP 用戶端在未經驗證的情況下註冊自己。由於每次註冊都會在您的資料庫中建立新的 OAuth 用戶端，您應該使用符合應用程式流量的速率限制來保護這些路由。您可以將路由註冊在套用 Laravel `throttle` 中介層的路由群組中來達成：

```php
use Illuminate\Support\Facades\Route;
use Laravel\Mcp\Facades\Mcp;

Route::middleware('throttle:10,1')->group(function () {
    Mcp::oauthRoutes();
});
```

如果您的 MCP 用戶端不需要動態註冊自己，您可以將 `false` 傳入 `registration` 引數，完全停用用戶端註冊路由：

```php
Mcp::oauthRoutes(registration: false);
```

<a name="sanctum"></a>
### Sanctum

如果您想使用 [Sanctum](/docs/{{version}}/sanctum) 保護 MCP 伺服器，只需在 `routes/ai.php` 檔案中將 Sanctum 的身分驗證中介層加入伺服器。然後，確保您的 MCP 用戶端提供 `Authorization: Bearer <token>` 標頭，以確保驗證成功：

```php
use App\Mcp\Servers\WeatherExample;
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp/demo', WeatherExample::class)
    ->middleware('auth:sanctum');
```

<a name="custom-mcp-authentication"></a>
#### 自訂 MCP 身分驗證

如果您的應用程式會發行自己的自訂 API 權杖，您可以為 `Mcp::web` 路由指派任何您想要的中介層來驗證 MCP 伺服器。您的自訂中介層可以手動檢查 `Authorization` 標頭，以驗證傳入的 MCP 請求。

<a name="authorization"></a>
## 授權

您可以透過 `$request->user()` 方法存取目前經驗證的使用者，讓您在 MCP 工具與資源中執行[授權檢查](/docs/{{version}}/authorization)：

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    if (! $request->user()->can('read-weather')) {
        return Response::error('Permission denied.');
    }

    // ...
}
```

有關保護 MCP 用戶端與伺服器的指引，請參閱 MCP [安全性最佳實務](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices)。

<a name="client"></a>
## MCP 用戶端

除了建置伺服器之外，Laravel MCP 也包含用戶端，可用來連線到其他 MCP 伺服器（無論是第一方或第三方）。用戶端讓您的應用程式探索並呼叫 MCP 伺服器公開的工具，這對於讓您的 [AI 代理](/docs/{{version}}/ai-sdk#mcp-tools)使用外部 MCP 伺服器提供的支援功能特別有用。

例如，聊天應用程式可以使用每位使用者的 GitHub 權杖連線到 GitHub 的 MCP 伺服器，讓其代理能夠回答關於該使用者儲存庫的問題。在此情境中，您的應用程式是 MCP 用戶端；您不需要建立 MCP 伺服器或註冊 `Mcp::web` 路由。

<a name="client-connecting"></a>
### 連線到伺服器

您可以使用 `Client::web` 方法連線到可透過 HTTP 存取的 MCP 伺服器，並傳入伺服器的 URL：

```php
use Laravel\Mcp\Client;

$client = Client::web('https://api.githubcopilot.com/mcp/');
```

若要連線到以命令形式執行的本機 MCP 伺服器，請使用 `Client::local` 方法，並提供啟動伺服器所需的命令與任何引數：

```php
use Laravel\Mcp\Client;

$client = Client::local('php', ['artisan', 'mcp:start']);
```

用戶端採用延遲連線，在您第一次列出或呼叫工具時自動建立連線。如果您需要手動管理連線，可以使用 `connect`、`connected` 與 `disconnect` 方法：

```php
$client->connect();

if ($client->connected()) {
    $capabilities = $client->capabilities();
    $server = $client->serverInfo();
}

$client->disconnect();
```

您可以使用 `withTimeout` 方法自訂請求逾時：

```php
$client = Client::web('https://api.githubcopilot.com/mcp/')->withTimeout(30);
```

<a name="named-clients"></a>
### 具名用戶端

您不必每次需要時都建構用戶端，而是可以選擇註冊可重複使用的具名用戶端。`registerClient` 方法會為對外連線命名；它不會公開 MCP 伺服器，也不會授權使用者。註冊通常在服務提供者的 `boot` 方法中透過 `Mcp` 門面完成：

```php
use Laravel\Mcp\Client;
use Laravel\Mcp\Facades\Mcp;

Mcp::registerClient('github', fn () => Client::web('https://api.githubcopilot.com/mcp/'));
```

註冊之後，您可以在應用程式的任何位置依名稱解析用戶端：

```php
use Laravel\Mcp\Facades\Mcp;

$client = Mcp::client('github');
```

具名用戶端每個請求解析一次，並會在請求生命週期結束時自動中斷連線。

<a name="client-authentication"></a>
### 用戶端身分驗證

<a name="client-bearer-tokens"></a>
#### Bearer 權杖

若要連線到受 bearer 權杖保護的 Web MCP 伺服器，請使用 `withToken` 方法。您可以傳入權杖字串，或延遲解析權杖的閉包：

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Mcp\Client;

$client = Client::web('https://api.githubcopilot.com/mcp/')->withToken(
    config('services.github_mcp.token'),
);

$client = Client::web('https://api.githubcopilot.com/mcp/')->withToken(
    fn () => Auth::user()->github_mcp_token,
);
```

如果您已經透過 [Socialite](/docs/{{version}}/socialite) 或其他帳號連結流程取得合適的權杖，請將該權杖傳給 `withToken`；您不需要註冊 MCP OAuth 路由。

<a name="client-oauth"></a>
#### 使用 OAuth 連結使用者帳號

想像一個聊天應用程式，使用者連結了專案管理服務，然後向代理詢問「我的哪些任務已經逾期？」之類的問題。外部專案管理服務公開了受 OAuth 保護的 MCP 伺服器。您的應用程式必須將每位使用者重新導向到服務的同意畫面，以使用者的核准換取權杖，並儲存該權杖以供日後的工具呼叫使用。

Laravel MCP 使用 `withOAuth` 與 `Mcp::oAuthRoutesFor` 處理此帳號連結流程。首先，在服務提供者中註冊具名用戶端。OAuth 用戶端認證資料會向服務識別您的應用程式，而 `withToken` 會在呼叫工具時提供已連線使用者儲存的存取權杖：

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Mcp\Client;
use Laravel\Mcp\Facades\Mcp;

Mcp::registerClient('projects', fn () => Client::web('https://projects.example.com/mcp')
    ->withOAuth(
        clientId: config('services.projects.client_id'),
        clientSecret: config('services.projects.client_secret'),
    )
    ->withToken(fn () => Auth::user()->projects_token));
```

> [!NOTE]
> `clientId` 與 `clientSecret` 引數可以省略。當授權伺服器支援 [Client ID Metadata Document](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration#client-id-metadata-documents) 時，Laravel 會使用它們，並對舊版伺服器退回使用[動態用戶端註冊](https://datatracker.ietf.org/doc/html/rfc7591)。

授權伺服器必須在其授權伺服器中繼資料中宣告支援 `S256` PKCE 程式碼挑戰方法。如果未宣告支援 PKCE，Laravel 會拒絕驗證嘗試。

接著，在 `routes/ai.php` 檔案中註冊帳號連結路由。回呼會接收用戶端名稱與產生的 `TokenSet`，讓您可以為已登入的使用者儲存權杖：

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Mcp\Client\OAuth\TokenSet;
use Laravel\Mcp\Facades\Mcp;

Mcp::oAuthRoutesFor('projects', function (string $client, TokenSet $token) {
    Auth::user()->update([
        'projects_token' => $token->accessToken,
    ]);

    return redirect('/chat');
}, middleware: ['web', 'auth']);
```

`oAuthRoutesFor` 方法會註冊三個具名路由：將使用者重新導向到授權伺服器的連接路由（`mcp.oauth.{client}.connect`）、交換授權碼並叫用您的處理常式的回呼路由（`mcp.oauth.{client}.callback`），以及公開的 Client ID Metadata Document 路由（`mcp.oauth.{client}.client-metadata`）。

連接與回呼路由根據預設使用 `web` 中介層群組；上方的帳號連結範例加入了 `auth` 以要求已登入的使用者。中繼資料路由不使用此中介層，因為授權伺服器必須能夠擷取它。

您的「連接專案服務」按鈕應將使用者導向連接路由：

```php
return redirect()->route('mcp.oauth.projects.connect');
```

Laravel 會將使用者重新導向到服務以核准存取，在使用者返回時交換授權碼，並叫用您的回呼。在後續的聊天請求中，具名用戶端會使用儲存的權杖。例如，[AI SDK 代理](/docs/{{version}}/ai-sdk#mcp-tools)可以公開該服務的工具：

```php
public function tools(): iterable
{
    return [
        ...Mcp::client('projects')->tools(),
    ];
}
```

請使用[加密轉型](/docs/{{version}}/eloquent-mutators#encrypted-casting)儲存權杖，並將其隱藏於模型序列化之外。如果服務發行的權杖會過期，請同時保存 `TokenSet` 中的更新權杖與到期資訊，並在呼叫工具之前處理更新。對於佇列中的代理，請從明確提供的使用者解析認證資料，而不是使用 `Auth::user()`。

> [!NOTE]
> `Mcp::oAuthRoutesFor` 會將您的使用者連線到外部服務。相對地，`Mcp::oauthRoutes` 允許外部 AI 用戶端使用 Passport 向您自己的 MCP 伺服器進行驗證。上述的帳號連結流程不需要 Passport 或 `Mcp::oauthRoutes`。

<a name="client-metadata"></a>
#### 用戶端中繼資料

中繼資料文件會將您的應用程式描述為公開的 OAuth 用戶端，並使用應用程式的 `APP_URL` 產生用戶端 ID 與回呼 URL。因此，您應該確保在正式環境中正確設定 `APP_URL` 環境變數。您可以使用 `clientMetadataUri` 與 `clientMetadata` 引數自訂中繼資料路由並提供額外的中繼資料：

```php
use Laravel\Mcp\Client\OAuth\TokenSet;
use Laravel\Mcp\Facades\Mcp;

Mcp::oAuthRoutesFor(
    'projects',
    function (string $client, TokenSet $token) {
        // Store the token...

        return redirect('/dashboard');
    },
    clientMetadataUri: 'oauth/projects/client.json',
    clientMetadata: [
        'client_name' => 'Acme Dashboard',
        'logo_uri' => 'https://acme.com/logo.png',
    ],
);
```

<a name="client-tools"></a>
### 工具

您可以使用 `tools` 方法擷取 MCP 伺服器公開的工具，它會傳回以名稱為鍵的工具集合：

```php
use Laravel\Mcp\Facades\Mcp;

$tools = Mcp::client('github')->tools();

foreach ($tools as $tool) {
    $tool->name;
    $tool->title;
    $tool->description;
    $tool->inputSchema;
}
```

用戶端會自動分頁取得所有可用的工具。您可以使用 `limit` 引數限制傳回的工具數量：

```php
$tools = Mcp::client('github')->tools(limit: 10);
```

若要叫用工具，請使用 `callTool` 方法，並傳入工具名稱與引數陣列。傳回的 `ToolResult` 執行個體會公開工具回應：

```php
use Laravel\Mcp\Facades\Mcp;

$result = Mcp::client('github')->callTool('list_issues', [
    'owner' => 'laravel',
    'repo' => 'framework',
]);

$result->text(); // The text content of the response...
(string) $result; // Equivalent to calling text()...
$result->isError; // Whether the tool reported an error...
$result->structuredContent;  // Structured content, if any...
```

或者，您可以直接從列出的工具執行個體叫用工具：

```php
$tools = Mcp::client('github')->tools();

$result = $tools['list_issues']->call([
    'owner' => 'laravel',
    'repo' => 'framework',
]);
```

如果您使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk) 建置代理，您也可以將 MCP 用戶端的工具直接提供給代理，讓模型在回應提示時呼叫它們。如需更多資訊，請參閱 AI SDK 說明文件的 [MCP 工具](/docs/{{version}}/ai-sdk#mcp-tools)一節。

<a name="client-prompts"></a>
### 提示

您可以使用 `prompts` 方法擷取 MCP 伺服器公開的提示，它會傳回以名稱為鍵的提示集合：

```php
use Laravel\Mcp\Facades\Mcp;

$prompts = Mcp::client('github')->prompts();

foreach ($prompts as $prompt) {
    $prompt->name;
    $prompt->title;
    $prompt->description;
    $prompt->arguments;
}
```

用戶端會自動分頁取得所有可用的提示。您可以使用 `limit` 引數限制傳回的提示數量：

```php
$prompts = Mcp::client('github')->prompts(limit: 10);
```

若要擷取提示，請使用 `getPrompt` 方法，並傳入提示名稱與引數陣列。傳回的 `PromptResult` 執行個體會公開產生的訊息：

```php
use Laravel\Mcp\Facades\Mcp;

$result = Mcp::client('github')->getPrompt('issue_to_fix_workflow', [
    'owner' => 'laravel',
    'repo' => 'framework',
    'title' => 'Fix typo in README',
    'description' => 'The installation section has a typo.',
]);

$result->text(); // The text content of the messages...
(string) $result; // Equivalent to calling text()...
$result->messages; // The raw messages returned by the prompt...
$result->description; // The prompt description, if any...
```

<a name="client-resources"></a>
### 資源

您可以使用 `resources` 方法擷取 MCP 伺服器公開的資源，它會傳回以 URI 為鍵的資源集合：

```php
use Laravel\Mcp\Facades\Mcp;

$resources = Mcp::client('github')->resources();

foreach ($resources as $resource) {
    $resource->uri;
    $resource->name;
    $resource->title;
    $resource->description;
    $resource->mimeType;
    $resource->size;
}
```

用戶端會自動分頁取得所有可用的資源。您可以使用 `limit` 引數限制傳回的資源數量：

```php
$resources = Mcp::client('github')->resources(limit: 10);
```

若要讀取資源，請使用 `readResource` 方法，並傳入資源 URI。傳回的 `ResourceReadResult` 執行個體會公開資源內容：

```php
use Laravel\Mcp\Facades\Mcp;

$result = Mcp::client('github')->readResource('repo://laravel/framework/contents/README.md');

$result->content(); // The content of the resource, decoding base64 blobs as needed...
(string) $result; // Equivalent to calling content()...
$result->mimeType(); // The MIME type of the resource, if any...
$result->contents; // The raw contents returned by the resource...
```

<a name="testing-servers"></a>
## 測試伺服器

您可以使用內建的 MCP Inspector 或撰寫單元測試來測試您的 MCP 伺服器。

<a name="mcp-inspector"></a>
### MCP Inspector

[MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) 是一個互動式工具，用於測試與除錯您的 MCP 伺服器。您可以用它連線到伺服器、驗證身分驗證，並嘗試使用工具、資源與提示。

您可以為任何已註冊的伺服器執行 Inspector：

```shell
# Web server...
php artisan mcp:inspector mcp/weather

# Local server named "weather"...
php artisan mcp:inspector weather
```

此指令會啟動 MCP Inspector，並提供用戶端設定供您複製到 MCP 用戶端中，以確保一切設定正確。如果您的 Web 伺服器受身分驗證中介層保護，連線時請務必加入必要的標頭，例如 `Authorization` bearer 權杖。

<a name="unit-tests"></a>
### 單元測試

您可以為您的 MCP 伺服器、工具、資源與提示撰寫單元測試。

開始時，請建立新的測試案例，並在註冊所需基本項目的伺服器上叫用該基本項目。例如，若要測試 `WeatherServer` 上的工具：

```php tab=Pest
test('tool', function () {
    $response = WeatherServer::tool(CurrentWeatherTool::class, [
        'location' => 'New York City',
        'units' => 'fahrenheit',
    ]);

    $response
        ->assertOk()
        ->assertSee('The current weather in New York City is 72°F and sunny.');
});
```

```php tab=PHPUnit
/**
 * Test a tool.
 */
public function test_tool(): void
{
    $response = WeatherServer::tool(CurrentWeatherTool::class, [
        'location' => 'New York City',
        'units' => 'fahrenheit',
    ]);

    $response
        ->assertOk()
        ->assertSee('The current weather in New York City is 72°F and sunny.');
}
```

同樣地，您也可以測試提示與資源：

```php
$response = WeatherServer::prompt(...);
$response = WeatherServer::resource(...);
```

您也可以串接 `actingAs` 方法後再叫用基本項目，以模擬已通過驗證的使用者：

```php
$response = WeatherServer::actingAs($user)->tool(...);
```

若要模擬宣告特定[用戶端支援功能](#client-capabilities)的用戶端，請在叫用工具、提示、資源或補全之前串接 `withClientCapabilities` 方法。根據預設，測試用戶端不會宣告任何支援功能：

```php
$response = WeatherServer::withClientCapabilities([
    'sampling' => ['tools' => []],
])->tool(CurrentWeatherTool::class);
```

收到回應之後，您可以使用各種斷言方法來驗證回應的內容與狀態。

您可以使用 `assertOk` 方法斷言回應成功。這會檢查回應是否沒有任何錯誤：

```php
$response->assertOk();
```

您可以使用 `assertSee` 方法斷言回應包含特定文字：

```php
$response->assertSee('The current weather in New York City is 72°F and sunny.');
```

對於傳回[結構化內容](#structured-responses)的工具，您可以斷言計數、特定路徑的值，以及回應的結構：

```php
$response
    ->assertStructuredContentCount(2, 'data')
    ->assertStructuredContentPath('data.0.location', 'New York City')
    ->assertStructuredContentPaths([
        'data.0.temperature' => 72,
        'data.1.temperature' => 68,
    ])
    ->assertStructuredContentStructure([
        'data' => [
            '*' => ['location', 'temperature'],
        ],
    ]);
```

路徑支援「點」記法。`assertStructuredContentPath` 方法也接受閉包，用來判斷值是否通過指定的真值測試：

```php
$response->assertStructuredContentPath('data.0.temperature', fn (int $temperature): bool => $temperature > 70);
```

下列結構化內容斷言可供使用：

| 方法 | 描述 |
| --- | --- |
| `assertExactStructuredContent($data)` | 斷言結構化內容與給定陣列完全相符。 |
| `assertSimilarStructuredContent($data)` | 斷言結構化內容與給定陣列相符，忽略順序。 |
| `assertStructuredContentCount($count, $key = null)` | 斷言項目數量，可選擇性地指定鍵。 |
| `assertStructuredContentPath($path, $expect)` | 斷言指定路徑的值。 |
| `assertStructuredContentPaths($paths)` | 斷言多組路徑／值配對。 |
| `assertStructuredContentPathCanonicalizing($path, $expect)` | 斷言指定路徑的值，忽略順序。 |
| `assertStructuredContentPathsCanonicalizing($paths)` | 斷言多組路徑／值配對，忽略順序。 |
| `assertStructuredContentFragment($data)` | 斷言片段出現在結構化內容中的任何位置。 |
| `assertStructuredContentFragments($data)` | 斷言每個給定的片段都出現在結構化內容中。 |
| `assertStructuredContentMissing($data)` | 斷言片段未出現在結構化內容中。 |
| `assertStructuredContentMissingExact($data)` | 斷言完全相符的片段未出現在結構化內容中。 |
| `assertStructuredContentMissingPath($path)` | 斷言路徑不存在。 |
| `assertStructuredContentMissingPaths($paths)` | 斷言多個路徑不存在。 |
| `assertStructuredContentStructure($structure)` | 斷言給定的鍵存在，允許其他額外的鍵。 |
| `assertExactStructuredContentStructure($structure)` | 斷言只有給定的鍵存在。 |
| `assertStructuredContentIsArray($key = null)` | 斷言結構化內容（可選擇性地在指定鍵）是 JSON 陣列。 |
| `assertStructuredContentIsObject($key = null)` | 斷言結構化內容（可選擇性地在指定鍵）是 JSON 物件。 |

您可以使用 `assertHasErrors` 方法斷言回應包含錯誤：

```php
$response->assertHasErrors();

$response->assertHasErrors([
    'Something went wrong.',
]);
```

您可以使用 `assertHasNoErrors` 方法斷言回應不包含錯誤：

```php
$response->assertHasNoErrors();
```

若要斷言 JSON-RPC 錯誤回應帶有特定的錯誤碼，以及選用的錯誤 `data`，請使用 `assertErrorCode` 方法：

```php
$response->assertErrorCode(-32602);

$response->assertErrorCode(-32021, [
    'requiredCapabilities' => ['sampling' => []],
]);
```

您可以使用 `assertName()`、`assertTitle()` 與 `assertDescription()` 方法，斷言回應包含特定的中繼資料：

```php
$response->assertName('current-weather-tool');
$response->assertTitle('Current Weather Tool');
$response->assertDescription('Fetches the current weather forecast for a specified location.');
```

您可以使用 `assertSentNotification` 與 `assertNotificationCount` 方法，斷言已傳送通知：

```php
$response->assertSentNotification('processing/progress', [
    'step' => 1,
    'total' => 5,
]);

$response->assertSentNotification('processing/progress', [
    'step' => 2,
    'total' => 5,
]);

$response->assertNotificationCount(5);
```

對於會讓出 `Response::progress` 的串流工具，您可以使用 `assertSentProgress` 方法斷言發出的進度通知：

```php
$response
    ->assertSentProgress(1, total: 2, message: 'Importing report.csv...')
    ->assertSentProgress(2, total: 2);
```

最後，如果您想檢查原始回應內容，可以使用 `dd` 或 `dump` 方法輸出回應以進行除錯：

```php
$response->dd();
$response->dump();
```
