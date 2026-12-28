# 日誌

- [簡介](#introduction)
- [設定](#configuration)
    - [可用的通道驅動程式](#available-channel-drivers)
    - [通道先決條件](#channel-prerequisites)
    - [記錄棄用警告](#logging-deprecation-warnings)
- [建構日誌堆疊](#building-log-stacks)
- [寫入日誌訊息](#writing-log-messages)
    - [情境資訊](#contextual-information)
    - [寫入特定通道](#writing-to-specific-channels)
- [Monolog 通道自訂](#monolog-channel-customization)
    - [為通道自訂 Monolog](#customizing-monolog-for-channels)
    - [建立 Monolog 處理常式通道](#creating-monolog-handler-channels)
    - [透過工廠建立自訂通道](#creating-custom-channels-via-factories)
- [使用 Pail 追蹤日誌訊息](#tailing-log-messages-using-pail)
    - [安裝](#pail-installation)
    - [用法](#pail-usage)
    - [篩選日誌](#pail-filtering-logs)

<a name="introduction"></a>
## 簡介

為了協助您進一步了解應用程式內部的運作情況，Laravel 提供了強大的日誌服務，讓您可以將訊息記錄到檔案、系統錯誤日誌，甚至記錄到 Slack 來通知您的整個團隊。

Laravel 的日誌功能以「通道」為基礎。每個通道代表一種寫入日誌資訊的特定方式。例如，`single` 通道會將日誌寫入單一日誌檔案，而 `slack` 通道則會將日誌訊息傳送到 Slack。日誌訊息可以依照其嚴重程度寫入多個通道。

在底層，Laravel 使用了 [Monolog](https://github.com/Seldaek/monolog) 程式庫，它提供各種強大日誌處理常式的支援。Laravel 讓設定這些處理常式變得輕而易舉，您可以混合搭配它們，自訂應用程式的日誌處理方式。

<a name="configuration"></a>
## 設定

所有控制應用程式日誌行為的設定選項都位於 `config/logging.php` 設定檔中。此檔案可讓您設定應用程式的日誌通道，因此請務必檢閱每個可用的通道及其選項。我們將在下方檢閱幾個常見選項。

根據預設，Laravel 在記錄訊息時會使用 `stack` 通道。`stack` 通道用於將多個日誌通道彙總為單一通道。如需建構堆疊的詳細資訊，請參閱[下方的說明文件](#building-log-stacks)。

<a name="available-channel-drivers"></a>
### 可用的通道驅動程式

每個日誌通道的運作都仰賴一個「驅動程式」。驅動程式決定日誌訊息實際記錄的方式與位置。每個 Laravel 應用程式都提供下列日誌通道驅動程式。這些驅動程式大多已在您應用程式的 `config/logging.php` 設定檔中備有項目，因此請務必檢閱此檔案以熟悉其內容：

<div class="overflow-auto">

| 名稱         | 說明                                                                 |
| ------------ | -------------------------------------------------------------------- |
| `custom`     | 呼叫指定工廠以建立通道的驅動程式。                                   |
| `daily`      | 以 `RotatingFileHandler` 為基礎、每日輪替的 Monolog 驅動程式。       |
| `monthly`    | 以 `RotatingFileHandler` 為基礎、每月輪替的 Monolog 驅動程式。       |
| `errorlog`   | 以 `ErrorLogHandler` 為基礎的 Monolog 驅動程式。                     |
| `monolog`    | 可使用任何支援的 Monolog 處理常式的 Monolog 工廠驅動程式。           |
| `single`     | 以單一檔案或路徑為基礎的日誌通道（`StreamHandler`）。                |
| `slack`      | 以 `SlackWebhookHandler` 為基礎的 Monolog 驅動程式。                 |
| `stack`      | 用來協助建立「多通道」通道的包裝程式。                               |
| `syslog`     | 以 `SyslogHandler` 為基礎的 Monolog 驅動程式。                       |

</div>

> [!NOTE]
> 請參閱[進階通道自訂](#monolog-channel-customization)的說明文件，進一步了解 `monolog` 與 `custom` 驅動程式。

<a name="configuring-the-channel-name"></a>
#### 設定通道名稱

根據預設，Monolog 具現化時會使用符合目前環境的「通道名稱」，例如 `production` 或 `local`。若要變更此值，您可以在通道設定中新增 `name` 選項：

```php
'stack' => [
    'driver' => 'stack',
    'name' => 'channel-name',
    'channels' => ['single', 'slack'],
],
```

<a name="channel-prerequisites"></a>
### 通道先決條件

<a name="configuring-the-single-daily-and-monthly-channels"></a>
#### 設定 Single、Daily 與 Monthly 通道

`single`、`daily` 與 `monthly` 通道有三個選用的設定選項：`bubble`、`permission` 與 `locking`。

<div class="overflow-auto">

| 名稱         | 說明                                                                          | 預設值  |
| ------------ | ----------------------------------------------------------------------------- | ------- |
| `bubble`     | 指出訊息在處理後是否應向上冒泡至其他通道。                                    | `true`  |
| `locking`    | 在寫入日誌檔案之前嘗試鎖定該檔案。                                            | `false` |
| `permission` | 日誌檔案的權限。                                                              | `0644`  |

</div>

此外，`daily` 與 `monthly` 通道的保留原則可以透過 `max_files` 設定選項來設定。您也可以使用 `LOG_DAILY_DAYS` 環境變數來設定 `daily` 通道的保留期間。

<a name="configuring-the-papertrail-channel"></a>
#### 設定 Papertrail 通道

`papertrail` 通道需要 `host` 與 `port` 設定選項。這些選項可以透過 `PAPERTRAIL_URL` 與 `PAPERTRAIL_PORT` 環境變數來定義。您可以在 [Papertrail](https://help.papertrailapp.com/kb/configuration/configuring-centralized-logging-from-php-apps/#send-events-from-php-app) 取得這些值。

<a name="configuring-the-slack-channel"></a>
#### 設定 Slack 通道

`slack` 通道需要 `url` 設定選項。此值可以透過 `LOG_SLACK_WEBHOOK_URL` 環境變數來定義。此 URL 應與您為 Slack 團隊設定的[傳入 Webhook](https://slack.com/apps/A0F7XDUAZ-incoming-webhooks) URL 相符。

根據預設，Slack 只會接收 `critical` 層級及以上的日誌；不過，您可以使用 `LOG_LEVEL` 環境變數來調整，或修改 Slack 日誌通道設定陣列中的 `level` 設定選項。

<a name="logging-deprecation-warnings"></a>
### 記錄棄用警告

PHP、Laravel 與其他程式庫經常通知使用者其部分功能已棄用，並將在未來的版本中移除。如果您想要記錄這些棄用警告，您可以使用 `LOG_DEPRECATIONS_CHANNEL` 環境變數，或在應用程式的 `config/logging.php` 設定檔中指定您偏好的 `deprecations` 日誌通道：

```php
'deprecations' => [
    'channel' => env('LOG_DEPRECATIONS_CHANNEL', 'null'),
    'trace' => env('LOG_DEPRECATIONS_TRACE', false),
],

'channels' => [
    // ...
]
```

或者，您可以定義名為 `deprecations` 的日誌通道。如果存在此名稱的日誌通道，它將一律用於記錄棄用警告：

```php
'channels' => [
    'deprecations' => [
        'driver' => 'single',
        'path' => storage_path('logs/php-deprecation-warnings.log'),
    ],
],
```

<a name="building-log-stacks"></a>
## 建構日誌堆疊

如前所述，`stack` 驅動程式可讓您為了方便而將多個通道合併成單一日誌通道。為了說明如何使用日誌堆疊，讓我們看看您可能在正式環境應用程式中看到的設定範例：

```php
'channels' => [
    'stack' => [
        'driver' => 'stack',
        'channels' => ['syslog', 'slack'], // [tl! add]
        'ignore_exceptions' => false,
    ],

    'syslog' => [
        'driver' => 'syslog',
        'level' => env('LOG_LEVEL', 'debug'),
        'facility' => env('LOG_SYSLOG_FACILITY', LOG_USER),
        'replace_placeholders' => true,
    ],

    'slack' => [
        'driver' => 'slack',
        'url' => env('LOG_SLACK_WEBHOOK_URL'),
        'username' => env('LOG_SLACK_USERNAME', 'Laravel Log'),
        'emoji' => env('LOG_SLACK_EMOJI', ':boom:'),
        'level' => env('LOG_LEVEL', 'critical'),
        'replace_placeholders' => true,
    ],
],
```

讓我們剖析此設定。首先，請注意我們的 `stack` 通道透過其 `channels` 選項彙總了另外兩個通道：`syslog` 與 `slack`。因此，記錄訊息時，這兩個通道都有機會記錄該訊息。不過，如下方所示，這些通道是否實際記錄訊息，可能取決於訊息的嚴重程度／「層級」。

<a name="log-levels"></a>
#### 日誌層級

請注意上方範例中 `syslog` 與 `slack` 通道設定裡的 `level` 設定選項。此選項決定訊息必須達到的最低「層級」，才能由該通道記錄。為 Laravel 日誌服務提供支援的 Monolog，提供了 [RFC 5424 規格](https://tools.ietf.org/html/rfc5424)中定義的所有日誌層級。依嚴重程度遞減排列，這些日誌層級為：**emergency**、**alert**、**critical**、**error**、**warning**、**notice**、**info** 與 **debug**。

因此，假設我們使用 `debug` 方法記錄一則訊息：

```php
Log::debug('An informational message.');
```

根據我們的設定，`syslog` 通道會將該訊息寫入系統日誌；不過，由於該訊息不是 `critical` 或以上層級，因此不會傳送到 Slack。然而，如果我們記錄一則 `emergency` 訊息，它將同時傳送到系統日誌與 Slack，因為 `emergency` 層級高於這兩個通道的最低層級臨界值：

```php
Log::emergency('The system is down!');
```

<a name="writing-log-messages"></a>
## 寫入日誌訊息

您可以使用 `Log` [門面](/docs/{{version}}/facades)將資訊寫入日誌。如前所述，記錄器提供 [RFC 5424 規格](https://tools.ietf.org/html/rfc5424)中定義的八個日誌層級：**emergency**、**alert**、**critical**、**error**、**warning**、**notice**、**info** 與 **debug**：

```php
use Illuminate\Support\Facades\Log;

Log::emergency($message);
Log::alert($message);
Log::critical($message);
Log::error($message);
Log::warning($message);
Log::notice($message);
Log::info($message);
Log::debug($message);
```

您可以呼叫上述任何方法，為對應的層級記錄訊息。根據預設，訊息會寫入由您的 `logging` 設定檔所設定的預設日誌通道：

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Support\Facades\Log;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     */
    public function show(string $id): View
    {
        Log::info('Showing the user profile for user: {id}', ['id' => $id]);

        return view('user.profile', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

<a name="contextual-information"></a>
### 情境資訊

您可以將情境資料陣列傳遞給日誌方法。此情境資料會與日誌訊息一起格式化並顯示：

```php
use Illuminate\Support\Facades\Log;

Log::info('User {id} failed to login.', ['id' => $user->id]);
```

有時您可能希望指定一些情境資訊，讓它們包含在特定通道中所有後續的日誌項目裡。例如，您可能希望記錄與應用程式每個傳入請求相關聯的請求 ID。為此，您可以呼叫 `Log` 門面的 `withContext` 方法：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AssignRequestId
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = (string) Str::uuid();

        Log::withContext([
            'request-id' => $requestId
        ]);

        $response = $next($request);

        $response->headers->set('Request-Id', $requestId);

        return $response;
    }
}
```

如果您想要在*所有*日誌通道之間共用情境資訊，您可以叫用 `Log::shareContext()` 方法。此方法會將情境資訊提供給所有已建立的通道以及之後建立的任何通道：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AssignRequestId
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = (string) Str::uuid();

        Log::shareContext([
            'request-id' => $requestId
        ]);

        // ...
    }
}
```

> [!NOTE]
> 如果您需要在處理佇列任務時共用日誌情境，您可以使用[任務中介層](/docs/{{version}}/queues#job-middleware)。

<a name="writing-to-specific-channels"></a>
### 寫入特定通道

有時您可能希望將訊息記錄到應用程式預設通道以外的通道。您可以使用 `Log` 門面上的 `channel` 方法，取得並記錄到設定檔中定義的任何通道：

```php
use Illuminate\Support\Facades\Log;

Log::channel('slack')->info('Something happened!');
```

如果您想要建立由多個通道組成的隨選日誌堆疊，您可以使用 `stack` 方法：

```php
Log::stack(['single', 'slack'])->info('Something happened!');
```

<a name="on-demand-channels"></a>
#### 隨選通道

您也可以在執行階段提供設定來建立隨選通道，而不需要該設定存在於應用程式的 `logging` 設定檔中。為此，您可以將設定陣列傳遞給 `Log` 門面的 `build` 方法：

```php
use Illuminate\Support\Facades\Log;

Log::build([
  'driver' => 'single',
  'path' => storage_path('logs/custom.log'),
])->info('Something happened!');
```

您可能也想將隨選通道納入隨選日誌堆疊中。這可以透過將您的隨選通道執行個體包含在傳遞給 `stack` 方法的陣列中來實現：

```php
use Illuminate\Support\Facades\Log;

$channel = Log::build([
  'driver' => 'single',
  'path' => storage_path('logs/custom.log'),
]);

Log::stack(['slack', $channel])->info('Something happened!');
```

<a name="monolog-channel-customization"></a>
## Monolog 通道自訂

<a name="customizing-monolog-for-channels"></a>
### 為通道自訂 Monolog

有時您可能需要完全掌控現有通道中 Monolog 的設定方式。例如，您可能想為 Laravel 內建的 `single` 通道設定自訂的 Monolog `FormatterInterface` 實作。

首先，在通道設定中定義 `tap` 陣列。`tap` 陣列應包含一組類別，這些類別應有機會在 Monolog 執行個體建立後自訂（或「tap」）該執行個體。這些類別並沒有約定俗成的放置位置，因此您可以自由地在應用程式內建立目錄來存放這些類別：

```php
'single' => [
    'driver' => 'single',
    'tap' => [App\Logging\CustomizeFormatter::class],
    'path' => storage_path('logs/laravel.log'),
    'level' => env('LOG_LEVEL', 'debug'),
    'replace_placeholders' => true,
],
```

在通道上設定好 `tap` 選項後，您就可以定義將自訂 Monolog 執行個體的類別。此類別只需要一個方法：`__invoke`，它會接收 `Illuminate\Log\Logger` 執行個體。`Illuminate\Log\Logger` 執行個體會將所有方法呼叫代理到基礎的 Monolog 執行個體：

```php
<?php

namespace App\Logging;

use Illuminate\Log\Logger;
use Monolog\Formatter\LineFormatter;

class CustomizeFormatter
{
    /**
     * Customize the given logger instance.
     */
    public function __invoke(Logger $logger): void
    {
        foreach ($logger->getHandlers() as $handler) {
            $handler->setFormatter(new LineFormatter(
                '[%datetime%] %channel%.%level_name%: %message% %context% %extra%'
            ));
        }
    }
}
```

> [!NOTE]
> 您所有的「tap」類別都會由[服務容器](/docs/{{version}}/container)解析，因此它們所需的任何建構函式相依性都會自動被注入。

<a name="creating-monolog-handler-channels"></a>
### 建立 Monolog 處理常式通道

Monolog 有各種[可用的處理常式](https://github.com/Seldaek/monolog/tree/main/src/Monolog/Handler)，而 Laravel 並未為每種處理常式內建通道。在某些情況下，您可能希望建立自訂通道，它只是某個沒有對應 Laravel 日誌驅動程式的特定 Monolog 處理常式執行個體。使用 `monolog` 驅動程式即可輕鬆建立這些通道。

使用 `monolog` 驅動程式時，`handler` 設定選項用於指定要具現化哪個處理常式。您也可以使用 `handler_with` 設定選項，指定處理常式所需的任何建構函式參數：

```php
'logentries' => [
    'driver'  => 'monolog',
    'handler' => Monolog\Handler\SyslogUdpHandler::class,
    'handler_with' => [
        'host' => 'my.logentries.internal.datahubhost.company.com',
        'port' => '10000',
    ],
],
```

<a name="monolog-formatters"></a>
#### Monolog 格式化器

使用 `monolog` 驅動程式時，Monolog 的 `LineFormatter` 會作為預設格式化器。不過，您可以使用 `formatter` 與 `formatter_with` 設定選項，自訂傳遞給處理常式的格式化器類型：

```php
'browser' => [
    'driver' => 'monolog',
    'handler' => Monolog\Handler\BrowserConsoleHandler::class,
    'formatter' => Monolog\Formatter\HtmlFormatter::class,
    'formatter_with' => [
        'dateFormat' => 'Y-m-d',
    ],
],
```

如果您使用的 Monolog 處理常式能夠提供自己的格式化器，您可以將 `formatter` 設定選項的值設為 `default`：

```php
'newrelic' => [
    'driver' => 'monolog',
    'handler' => Monolog\Handler\NewRelicHandler::class,
    'formatter' => 'default',
],
```

<a name="monolog-processors"></a>
#### Monolog 處理器

Monolog 也可以在記錄訊息之前處理這些訊息。您可以建立自己的處理器，或使用 [Monolog 提供的現有處理器](https://github.com/Seldaek/monolog/tree/main/src/Monolog/Processor)。

如果您想要為 `monolog` 驅動程式自訂處理器，請在通道設定中新增 `processors` 設定值：

```php
'memory' => [
    'driver' => 'monolog',
    'handler' => Monolog\Handler\StreamHandler::class,
    'handler_with' => [
        'stream' => 'php://stderr',
    ],
    'processors' => [
        // Simple syntax...
        Monolog\Processor\MemoryUsageProcessor::class,

        // With options...
        [
            'processor' => Monolog\Processor\PsrLogMessageProcessor::class,
            'with' => ['removeUsedContextFields' => true],
        ],
    ],
],
```

<a name="creating-custom-channels-via-factories"></a>
### 透過工廠建立自訂通道

如果您想要定義完全自訂的通道，並完全掌控 Monolog 的具現化與設定，您可以在 `config/logging.php` 設定檔中指定 `custom` 驅動程式類型。您的設定應包含 `via` 選項，其中包含將被叫用以建立 Monolog 執行個體的工廠類別名稱：

```php
'channels' => [
    'example-custom-channel' => [
        'driver' => 'custom',
        'via' => App\Logging\CreateCustomLogger::class,
    ],
],
```

設定好 `custom` 驅動程式通道後，您就可以定義將建立 Monolog 執行個體的類別。此類別只需要一個 `__invoke` 方法，該方法應傳回 Monolog 記錄器執行個體。此方法會接收通道設定陣列作為其唯一引數：

```php
<?php

namespace App\Logging;

use Monolog\Logger;

class CreateCustomLogger
{
    /**
     * Create a custom Monolog instance.
     */
    public function __invoke(array $config): Logger
    {
        return new Logger(/* ... */);
    }
}
```

<a name="tailing-log-messages-using-pail"></a>
## 使用 Pail 追蹤日誌訊息

您可能經常需要即時追蹤應用程式的日誌。例如，在除錯問題時，或在監控應用程式日誌以找出特定類型錯誤時。

Laravel Pail 是一個套件，可讓您直接從命令列輕鬆深入檢視 Laravel 應用程式的日誌檔案。與標準的 `tail` 指令不同，Pail 的設計可搭配任何日誌驅動程式使用，包括 [Laravel Nightwatch](https://nightwatch.laravel.com)、Sentry 或 Flare。此外，Pail 提供一組實用的篩選器，協助您快速找到所要尋找的內容。

<img src="https://laravel.com/img/docs/pail-example.png">

<a name="pail-installation"></a>
### 安裝

> [!WARNING]
> Laravel Pail 需要 [PCNTL](https://www.php.net/manual/en/book.pcntl.php) PHP 擴充功能。

首先，請使用 Composer 套件管理員將 Pail 安裝到您的專案中：

```shell
composer require --dev laravel/pail
```

<a name="pail-usage"></a>
### 用法

若要開始追蹤日誌，請執行 `pail` 指令：

```shell
php artisan pail
```

若要提高輸出的詳細程度並避免內容被截斷（…），請使用 `-v` 選項：

```shell
php artisan pail -v
```

若要取得最詳細的輸出並顯示例外堆疊追蹤，請使用 `-vv` 選項：

```shell
php artisan pail -vv
```

若要停止追蹤日誌，請隨時按下 `Ctrl+C`。

<a name="pail-filtering-logs"></a>
### 篩選日誌

<a name="pail-filtering-logs-filter-option"></a>
#### `--filter`

您可以使用 `--filter` 選項，依日誌的類型、檔案、訊息與堆疊追蹤內容來篩選日誌：

```shell
php artisan pail --filter="QueryException"
```

<a name="pail-filtering-logs-message-option"></a>
#### `--message`

若只依日誌訊息來篩選，您可以使用 `--message` 選項：

```shell
php artisan pail --message="User created"
```

<a name="pail-filtering-logs-level-option"></a>
#### `--level`

`--level` 選項可用於依[日誌層級](#log-levels)來篩選日誌：

```shell
php artisan pail --level=error
```

<a name="pail-filtering-logs-user-option"></a>
#### `--user`

若只顯示在特定使用者通過身分驗證時所寫入的日誌，您可以將該使用者的 ID 提供給 `--user` 選項：

```shell
php artisan pail --user=1
```
