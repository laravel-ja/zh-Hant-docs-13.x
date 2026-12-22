# Laravel Telescope

- [簡介](#introduction)
- [安裝](#installation)
    - [僅限本地安裝](#local-only-installation)
    - [設定](#configuration)
    - [資料修剪](#data-pruning)
    - [儀表板授權](#dashboard-authorization)
- [升級 Telescope](#upgrading-telescope)
- [篩選](#filtering)
    - [項目](#filtering-entries)
    - [批次](#filtering-batches)
- [標籤](#tagging)
- [可用的監視器](#available-watchers)
    - [批次監視器](#batch-watcher)
    - [快取監視器](#cache-watcher)
    - [指令監視器](#command-watcher)
    - [傾印監視器](#dump-watcher)
    - [事件監視器](#event-watcher)
    - [例外監視器](#exception-watcher)
    - [閘道監視器](#gate-watcher)
    - [HTTP 用戶端監視器](#http-client-watcher)
    - [任務監視器](#job-watcher)
    - [日誌監視器](#log-watcher)
    - [郵件監視器](#mail-watcher)
    - [模型監視器](#model-watcher)
    - [通知監視器](#notification-watcher)
    - [查詢監視器](#query-watcher)
    - [Redis 監視器](#redis-watcher)
    - [請求監視器](#request-watcher)
    - [排程監視器](#schedule-watcher)
    - [視圖監視器](#view-watcher)
- [顯示使用者頭像](#displaying-user-avatars)

<a name="introduction"></a>
## 簡介

[Laravel Telescope](https://github.com/laravel/telescope) 是您本地 Laravel 開發環境的絕佳良伴。Telescope 可深入洞察進入您應用程式的請求、例外、日誌項目、資料庫查詢、佇列中的任務、郵件、通知、快取操作、排程任務、變數傾印，以及更多內容。

<img src="https://laravel.com/img/docs/telescope-example.png">

<a name="installation"></a>
## 安裝

您可以使用 Composer 套件管理員將 Telescope 安裝到您的 Laravel 專案中：

```shell
composer require laravel/telescope
```

安裝 Telescope 後，請使用 `telescope:install` Artisan 指令發佈其資源與遷移。安裝 Telescope 後，您還應執行 `migrate` 指令，以建立儲存 Telescope 資料所需的資料表：

```shell
php artisan telescope:install

php artisan migrate
```

最後，您可以透過 `/telescope` 路由存取 Telescope 儀表板。

<a name="local-only-installation"></a>
### 僅限本地安裝

如果您打算僅使用 Telescope 來協助本地開發，可以使用 `--dev` 旗標安裝 Telescope：

```shell
composer require laravel/telescope --dev

php artisan telescope:install

php artisan migrate
```

執行 `telescope:install` 後，您應從應用程式的 `bootstrap/providers.php` 設定檔中移除 `TelescopeServiceProvider` 服務提供者的註冊。取而代之的是，在 `App\Providers\AppServiceProvider` 類別的 `register` 方法中手動註冊 Telescope 的服務提供者。我們會在註冊這些服務提供者之前，確保目前的環境為 `local`：

```php
/**
 * Register any application services.
 */
public function register(): void
{
    if ($this->app->environment('local') && class_exists(\Laravel\Telescope\TelescopeServiceProvider::class)) {
        $this->app->register(\Laravel\Telescope\TelescopeServiceProvider::class);
        $this->app->register(TelescopeServiceProvider::class);
    }
}
```

最後，您還應透過在 `composer.json` 檔案中加入以下內容，防止 Telescope 套件被[自動探索](/docs/{{version}}/packages#package-discovery)：

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "laravel/telescope"
        ]
    }
},
```

<a name="configuration"></a>
### 設定

發佈 Telescope 的資源後，其主要設定檔將位於 `config/telescope.php`。此設定檔可讓您設定[監視器選項](#available-watchers)。每個設定選項都包含其用途的說明，因此請務必詳細瀏覽此檔案。

如有需要，您可以使用 `enabled` 設定選項完全停用 Telescope 的資料收集：

```php
'enabled' => env('TELESCOPE_ENABLED', true),
```

<a name="content-security-policy-csp-nonce"></a>
#### 內容安全政策 (CSP) Nonce

如果您想在 Telescope 視圖所使用的 script 與 style 標籤上，使用 [nonce 屬性](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/nonce) 作為[內容安全政策](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)的一部分，您可以使用 `Telescope::cspNonce` 方法來指定要使用的 nonce。此方法通常應在中介層中叫用，以便為每個請求指派新的 nonce：

```php
use Closure;
use Illuminate\Http\Request;
use Laravel\Telescope\Telescope;
use Symfony\Component\HttpFoundation\Response;

public function handle(Request $request, Closure $next): Response
{
    Telescope::cspNonce('csp-nonce');

    return $next($request);
}
```

您可以將此中介層加入應用程式 `config/telescope.php` 設定檔的 `middleware` 選項中：

```php
'middleware' => [
    'web',
    App\Http\Middleware\AddTelescopeCspNonce::class,
    Authorize::class,
],
```

<a name="data-pruning"></a>
### 資料修剪

若未進行修剪，`telescope_entries` 資料表可能會非常快速地累積記錄。為緩解此問題，您應[排程](/docs/{{version}}/scheduling) `telescope:prune` Artisan 指令每天執行：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('telescope:prune')->daily();
```

根據預設，所有超過 24 小時的項目都會被修剪。您可以在呼叫指令時使用 `hours` 選項，以決定要保留 Telescope 資料多久。例如，以下指令會刪除所有在 48 小時前建立的記錄：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('telescope:prune --hours=48')->daily();
```

<a name="dashboard-authorization"></a>
### 儀表板授權

Telescope 儀表板可透過 `/telescope` 路由存取。根據預設，您只能在 `local` 環境中存取此儀表板。在您的 `app/Providers/TelescopeServiceProvider.php` 檔案中，有一個[授權閘道](/docs/{{version}}/authorization#gates)的定義。此授權閘道控制**非本地**環境中對 Telescope 的存取。您可以自由修改此閘道以限制對您 Telescope 安裝的存取：

```php
use App\Models\User;

/**
 * Register the Telescope gate.
 *
 * This gate determines who can access Telescope in non-local environments.
 */
protected function gate(): void
{
    Gate::define('viewTelescope', function (User $user) {
        return in_array($user->email, [
            'taylor@laravel.com',
        ]);
    });
}
```

> [!WARNING]
> 您應確保在正式環境中將 `APP_ENV` 環境變數變更為 `production`。否則，您的 Telescope 安裝將會公開可用。

<a name="upgrading-telescope"></a>
## 升級 Telescope

升級到新的 Telescope 大版本時，請務必仔細檢閱[升級指南](https://github.com/laravel/telescope/blob/master/UPGRADE.md)。

此外，升級到任何新的 Telescope 版本時，您應重新發佈 Telescope 的資源：

```shell
php artisan telescope:publish
```

為了讓資源保持最新狀態並避免未來更新時發生問題，您可以將 `vendor:publish --tag=laravel-assets` 指令加入應用程式 `composer.json` 檔案中的 `post-update-cmd` 指令碼：

```json
{
    "scripts": {
        "post-update-cmd": [
            "@php artisan vendor:publish --tag=laravel-assets --ansi --force"
        ]
    }
}
```

<a name="filtering"></a>
## 篩選

<a name="filtering-entries"></a>
### 項目

您可以透過 `App\Providers\TelescopeServiceProvider` 類別中定義的 `filter` 閉包，篩選 Telescope 所記錄的資料。此閉包預設會記錄 `local` 環境中的所有資料，以及所有其他環境中的例外、失敗的任務、排程任務與具有受監控標籤的資料：

```php
use Laravel\Telescope\IncomingEntry;
use Laravel\Telescope\Telescope;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->hideSensitiveRequestDetails();

    Telescope::filter(function (IncomingEntry $entry) {
        if ($this->app->environment('local')) {
            return true;
        }

        return $entry->isReportableException() ||
            $entry->isFailedJob() ||
            $entry->isScheduledTask() ||
            $entry->isSlowQuery() ||
            $entry->hasMonitoredTag();
    });
}
```

<a name="filtering-batches"></a>
### 批次

`filter` 閉包會針對個別項目篩選資料，而您可以使用 `filterBatch` 方法註冊一個閉包，以篩選指定請求或主控台指令的所有資料。如果該閉包傳回 `true`，則所有項目都會被 Telescope 記錄：

```php
use Illuminate\Support\Collection;
use Laravel\Telescope\IncomingEntry;
use Laravel\Telescope\Telescope;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->hideSensitiveRequestDetails();

    Telescope::filterBatch(function (Collection $entries) {
        if ($this->app->environment('local')) {
            return true;
        }

        return $entries->contains(function (IncomingEntry $entry) {
            return $entry->isReportableException() ||
                $entry->isFailedJob() ||
                $entry->isScheduledTask() ||
                $entry->isSlowQuery() ||
                $entry->hasMonitoredTag();
            });
    });
}
```

<a name="tagging"></a>
## 標籤

Telescope 可讓您依「標籤」搜尋項目。通常，標籤是 Eloquent 模型類別名稱或已驗證的使用者 ID，Telescope 會自動將它們加入項目中。有時，您可能想要將自訂標籤附加到項目上。若要達成此目的，您可以使用 `Telescope::tag` 方法。`tag` 方法接受一個閉包，該閉包應傳回標籤的陣列。閉包傳回的標籤會與 Telescope 自動附加到項目的任何標籤合併。通常，您應在 `App\Providers\TelescopeServiceProvider` 類別的 `register` 方法中呼叫 `tag` 方法：

```php
use Laravel\Telescope\EntryType;
use Laravel\Telescope\IncomingEntry;
use Laravel\Telescope\Telescope;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->hideSensitiveRequestDetails();

    Telescope::tag(function (IncomingEntry $entry) {
        return $entry->type === EntryType::REQUEST
            ? ['status:'.$entry->content['response_status']]
            : [];
    });
}
```

<a name="available-watchers"></a>
## 可用的監視器

Telescope「監視器」會在執行請求或主控台指令時收集應用程式資料。您可以在 `config/telescope.php` 設定檔中自訂您想要啟用的監視器清單：

```php
'watchers' => [
    Watchers\CacheWatcher::class => true,
    Watchers\CommandWatcher::class => true,
    // ...
],
```

某些監視器還允許您提供其他自訂選項：

```php
'watchers' => [
    Watchers\QueryWatcher::class => [
        'enabled' => env('TELESCOPE_QUERY_WATCHER', true),
        'slow' => 100,
    ],
    // ...
],
```

<a name="batch-watcher"></a>
### 批次監視器

批次監視器會記錄佇列[批次](/docs/{{version}}/queues#job-batching)的相關資訊，包括任務與連線資訊。

<a name="cache-watcher"></a>
### 快取監視器

快取監視器會在快取鍵被命中、未命中、更新與遺忘時記錄資料。

<a name="command-watcher"></a>
### 指令監視器

指令監視器會在每次執行 Artisan 指令時記錄其引數、選項、結束代碼與輸出。如果您想讓該監視器排除某些指令不被記錄，可以在 `config/telescope.php` 檔案的 `ignore` 選項中指定該指令：

```php
'watchers' => [
    Watchers\CommandWatcher::class => [
        'enabled' => env('TELESCOPE_COMMAND_WATCHER', true),
        'ignore' => ['key:generate'],
    ],
    // ...
],
```

<a name="dump-watcher"></a>
### 傾印監視器

傾印監視器會記錄並在 Telescope 中顯示您的變數傾印。使用 Laravel 時，可以使用全域 `dump` 函式傾印變數。傾印監視器分頁必須在瀏覽器中保持開啟，否則傾印會被此監視器忽略。

<a name="event-watcher"></a>
### 事件監視器

事件監視器會記錄應用程式派送的[事件](/docs/{{version}}/events)的酬載、監聽器與廣播資料。Laravel 框架的內部事件會被事件監視器忽略。

<a name="exception-watcher"></a>
### 例外監視器

例外監視器會記錄應用程式擲出的任何可報告例外的資料與堆疊追蹤。

<a name="gate-watcher"></a>
### 閘道監視器

閘道監視器會記錄應用程式[閘道與原則](/docs/{{version}}/authorization)檢查的資料與結果。如果您想讓該監視器排除某些能力不被記錄，可以在 `config/telescope.php` 檔案的 `ignore_abilities` 選項中指定它們：

```php
'watchers' => [
    Watchers\GateWatcher::class => [
        'enabled' => env('TELESCOPE_GATE_WATCHER', true),
        'ignore_abilities' => ['viewNova'],
    ],
    // ...
],
```

<a name="http-client-watcher"></a>
### HTTP 用戶端監視器

HTTP 用戶端監視器會記錄應用程式發出的[HTTP 用戶端請求](/docs/{{version}}/http-client)。

<a name="job-watcher"></a>
### 任務監視器

任務監視器會記錄應用程式派送的任何[任務](/docs/{{version}}/queues)的資料與狀態。

<a name="log-watcher"></a>
### 日誌監視器

日誌監視器會記錄應用程式寫入的任何日誌的[日誌資料](/docs/{{version}}/logging)。

根據預設，Telescope 只會記錄 `error` 等級及以上的日誌。不過，您可以修改應用程式 `config/telescope.php` 設定檔中的 `level` 選項來變更此行為：

```php
'watchers' => [
    Watchers\LogWatcher::class => [
        'enabled' => env('TELESCOPE_LOG_WATCHER', true),
        'level' => 'debug',
    ],

    // ...
],
```

<a name="mail-watcher"></a>
### 郵件監視器

郵件監視器可讓您在瀏覽器中預覽應用程式寄出的[電子郵件](/docs/{{version}}/mail)及其相關資料。您也可以將該電子郵件下載為 `.eml` 檔案。

<a name="model-watcher"></a>
### 模型監視器

模型監視器會在 Eloquent [模型事件](/docs/{{version}}/eloquent#events)派送時記錄模型變更。您可以透過該監視器的 `events` 選項指定應記錄哪些模型事件：

```php
'watchers' => [
    Watchers\ModelWatcher::class => [
        'enabled' => env('TELESCOPE_MODEL_WATCHER', true),
        'events' => ['eloquent.created*', 'eloquent.updated*'],
    ],
    // ...
],
```

如果您想記錄指定請求期間填入的模型數量，請啟用 `hydrations` 選項：

```php
'watchers' => [
    Watchers\ModelWatcher::class => [
        'enabled' => env('TELESCOPE_MODEL_WATCHER', true),
        'events' => ['eloquent.created*', 'eloquent.updated*'],
        'hydrations' => true,
    ],
    // ...
],
```

<a name="notification-watcher"></a>
### 通知監視器

通知監視器會記錄應用程式傳送的所有[通知](/docs/{{version}}/notifications)。如果通知觸發了電子郵件，且您已啟用郵件監視器，該電子郵件也會可在郵件監視器畫面上預覽。

<a name="query-watcher"></a>
### 查詢監視器

查詢監視器會記錄應用程式執行的所有查詢的原始 SQL、繫結與執行時間。該監視器也會將執行時間超過 100 毫秒的查詢標記為 `slow`。您可以使用該監視器的 `slow` 選項自訂慢速查詢的臨界值：

```php
'watchers' => [
    Watchers\QueryWatcher::class => [
        'enabled' => env('TELESCOPE_QUERY_WATCHER', true),
        'slow' => 50,
    ],
    // ...
],
```

<a name="redis-watcher"></a>
### Redis 監視器

Redis 監視器會記錄應用程式執行的所有 [Redis](/docs/{{version}}/redis) 指令。如果您使用 Redis 進行快取，快取指令也會被 Redis 監視器記錄。

<a name="request-watcher"></a>
### 請求監視器

請求監視器會記錄與應用程式處理的任何請求相關聯的請求、標頭、工作階段及回應資料。您可以透過 `size_limit` 選項（以千位元組為單位）限制記錄的回應資料：

```php
'watchers' => [
    Watchers\RequestWatcher::class => [
        'enabled' => env('TELESCOPE_REQUEST_WATCHER', true),
        'size_limit' => env('TELESCOPE_RESPONSE_SIZE_LIMIT', 64),
    ],
    // ...
],
```

<a name="schedule-watcher"></a>
### 排程監視器

排程監視器會記錄應用程式執行之任何[排程任務](/docs/{{version}}/scheduling)的指令與輸出。

<a name="view-watcher"></a>
### 視圖監視器

視圖監視器會記錄渲染視圖時使用的[視圖](/docs/{{version}}/views)名稱、路徑、資料與「composers」。

<a name="displaying-user-avatars"></a>
## 顯示使用者頭像

Telescope 儀表板會顯示在儲存給定項目時已驗證之使用者的頭像。根據預設，Telescope 會使用 Gravatar 網路服務擷取頭像。不過，您可以透過在 `App\Providers\TelescopeServiceProvider` 類別中註冊回呼來自訂頭像 URL。該回呼會接收使用者的 ID 與電子郵件地址，並應傳回使用者的頭像圖片 URL：

```php
use App\Models\User;
use Laravel\Telescope\Telescope;

/**
 * Register any application services.
 */
public function register(): void
{
    // ...

    Telescope::avatar(function (?string $id, ?string $email) {
        return ! is_null($id)
            ? '/avatars/'.User::find($id)->avatar_path
            : '/generic-avatar.jpg';
    });
}
```
