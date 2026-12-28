# Laravel Pulse

- [簡介](#introduction)
- [安裝](#installation)
    - [設定](#configuration)
- [儀表板](#dashboard)
    - [授權](#dashboard-authorization)
    - [自訂](#dashboard-customization)
    - [解析使用者](#dashboard-resolving-users)
    - [卡片](#dashboard-cards)
- [擷取項目](#capturing-entries)
    - [記錄器](#recorders)
    - [篩選](#filtering)
- [效能](#performance)
    - [使用不同的資料庫](#using-a-different-database)
    - [Redis 匯入](#ingest)
    - [取樣](#sampling)
    - [修剪](#trimming)
    - [處理 Pulse 例外](#pulse-exceptions)
- [自訂卡片](#custom-cards)
    - [卡片元件](#custom-card-components)
    - [樣式](#custom-card-styling)
    - [資料擷取與彙總](#custom-card-data)

<a name="introduction"></a>
## 簡介

[Laravel Pulse](https://github.com/laravel/pulse) 讓您一眼看清應用程式的效能與使用情況。透過 Pulse，您可以追查緩慢的任務與端點等瓶頸、找出最活躍的使用者，以及更多功能。

如需深入除錯個別事件，請參閱 [Laravel Telescope](/docs/{{version}}/telescope)。

<a name="installation"></a>
## 安裝

> [!WARNING]
> Pulse 的第一方儲存實作目前需要 MySQL、MariaDB 或 PostgreSQL 資料庫。如果您使用不同的資料庫引擎，您將需要一個獨立的 MySQL、MariaDB 或 PostgreSQL 資料庫來存放 Pulse 資料。

您可以使用 Composer 套件管理員安裝 Pulse：

```shell
composer require laravel/pulse
```

接著，您應該使用 `vendor:publish` Artisan 指令發佈 Pulse 的設定檔與遷移檔案：

```shell
php artisan vendor:publish --provider="Laravel\Pulse\PulseServiceProvider"
```

最後，您應該執行 `migrate` 指令，以建立儲存 Pulse 資料所需的資料表：

```shell
php artisan migrate
```

Pulse 的資料庫遷移執行完畢後，您便可以透過 `/pulse` 路由存取 Pulse 儀表板。

> [!NOTE]
> 如果您不想將 Pulse 資料儲存在應用程式的主要資料庫中，您可以[指定專用的資料庫連線](#using-a-different-database)。

<a name="configuration"></a>
### 設定

Pulse 的許多設定選項都可以透過環境變數控制。若要查看可用選項、註冊新的記錄器或設定進階選項，您可以發佈 `config/pulse.php` 設定檔：

```shell
php artisan vendor:publish --tag=pulse-config
```

如果您的快取設定定義了 `serializable_classes` 陣列，您將需要將這些類別加入該陣列，以支援預設的 Pulse 卡片：

```php
'serializable_classes' => [
    // ...
    Carbon\CarbonImmutable::class,
    Illuminate\Support\Collection::class,
    stdClass::class,
],
```

<a name="dashboard"></a>
## 儀表板

<a name="dashboard-authorization"></a>
### 授權

Pulse 儀表板可以透過 `/pulse` 路由存取。預設情況下，您只能在 `local` 環境中存取此儀表板，因此您需要透過自訂 `'viewPulse'` 授權閘道來為您的正式環境設定授權。您可以在應用程式的 `app/Providers/AppServiceProvider.php` 檔案中完成這件事：

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Gate::define('viewPulse', function (User $user) {
        return $user->isAdmin();
    });

    // ...
}
```

<a name="dashboard-customization"></a>
### 自訂

Pulse 儀表板的卡片與版面配置可以透過發佈儀表板視圖來設定。儀表板視圖將會發佈到 `resources/views/vendor/pulse/dashboard.blade.php`：

```shell
php artisan vendor:publish --tag=pulse-dashboard
```

儀表板由 [Livewire](https://livewire.laravel.com/) 驅動，可讓您自訂卡片與版面配置，而不需要重新建置任何 JavaScript 資源。

在此檔案中，`<x-pulse>` 元件負責渲染儀表板，並為卡片提供格線版面配置。如果您希望儀表板橫跨整個畫面寬度，您可以為該元件提供 `full-width` prop：

```blade
<x-pulse full-width>
    ...
</x-pulse>
```

預設情況下，`<x-pulse>` 元件會建立 12 欄的格線，但您可以使用 `cols` prop 來自訂：

```blade
<x-pulse cols="16">
    ...
</x-pulse>
```

每張卡片接受 `cols` 與 `rows` prop 來控制空間與位置：

```blade
<livewire:pulse.usage cols="4" rows="2" />
```

大多數卡片也接受 `expand` prop，以顯示完整卡片而不需捲動：

```blade
<livewire:pulse.slow-queries expand />
```

<a name="dashboard-resolving-users"></a>
### 解析使用者

對於顯示使用者資訊的卡片（例如「應用程式使用情況」卡片），Pulse 只會記錄使用者的 ID。在渲染儀表板時，Pulse 會從您預設的 `Authenticatable` 模型解析 `name` 與 `email` 欄位，並使用 Gravatar 網路服務顯示頭像。

您可以在應用程式的 `App\Providers\AppServiceProvider` 類別中呼叫 `Pulse::user` 方法來自訂欄位與頭像。

`user` 方法接受一個閉包，該閉包會收到要顯示的 `Authenticatable` 模型，並應傳回一個陣列，其中包含使用者的 `name`、`extra` 與 `avatar` 資訊：

```php
use Laravel\Pulse\Facades\Pulse;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Pulse::user(fn ($user) => [
        'name' => $user->name,
        'extra' => $user->email,
        'avatar' => $user->avatar_url,
    ]);

    // ...
}
```

> [!NOTE]
> 您可以完全自訂已驗證使用者的擷取與取得方式，方法是實作 `Laravel\Pulse\Contracts\ResolvesUsers` 契約，並將其繫結於 Laravel 的[服務容器](/docs/{{version}}/container#binding-a-singleton)中。

<a name="dashboard-cards"></a>
### 卡片

<a name="servers-card"></a>
#### 伺服器

`<livewire:pulse.servers />` 卡片會顯示所有執行 `pulse:check` 指令的伺服器的系統資源使用量。如需系統資源回報的詳細資訊，請參閱[伺服器記錄器](#servers-recorder)的說明文件。

如果您在基礎架構中替換了伺服器，您可能希望在經過一段時間後，停止在 Pulse 儀表板中顯示已停用的伺服器。您可以使用 `ignore-after` prop 達成這個目的，它接受一個秒數，表示多少秒後應將停用的伺服器從 Pulse 儀表板中移除。或者，您也可以提供相對時間格式的字串，例如 `1 hour` 或 `3 days and 1 hour`：

```blade
<livewire:pulse.servers ignore-after="3 hours" />
```

<a name="application-usage-card"></a>
#### 應用程式使用情況

`<livewire:pulse.usage />` 卡片會顯示向您的應用程式發出請求、派送任務以及遇到緩慢請求的前 10 名使用者。

如果您希望同時在畫面上檢視所有使用量指標，您可以多次加入此卡片並指定 `type` 屬性：

```blade
<livewire:pulse.usage type="requests" />
<livewire:pulse.usage type="slow_requests" />
<livewire:pulse.usage type="jobs" />
```

若要了解如何自訂 Pulse 擷取與顯示使用者資訊的方式，請參閱我們關於[解析使用者](#dashboard-resolving-users)的說明文件。

> [!NOTE]
> 如果您的應用程式收到大量請求或派送大量任務，您可能希望啟用[取樣](#sampling)。如需詳細資訊，請參閱[使用者請求記錄器](#user-requests-recorder)、[使用者任務記錄器](#user-jobs-recorder)與[緩慢任務記錄器](#slow-jobs-recorder)的說明文件。

<a name="exceptions-card"></a>
#### 例外

`<livewire:pulse.exceptions />` 卡片會顯示應用程式中發生例外的頻率與最近發生時間。預設情況下，例外會依例外類別與發生位置分組。如需詳細資訊，請參閱[例外記錄器](#exceptions-recorder)的說明文件。

<a name="queues-card"></a>
#### 佇列

`<livewire:pulse.queues />` 卡片會顯示應用程式中佇列的輸送量，包括已排入佇列、處理中、已處理、已釋出與失敗的任務數量。如需詳細資訊，請參閱[佇列記錄器](#queues-recorder)的說明文件。

<a name="slow-requests-card"></a>
#### 緩慢請求

`<livewire:pulse.slow-requests />` 卡片會顯示傳入應用程式且超過設定臨界值的請求，預設臨界值為 1,000ms。如需詳細資訊，請參閱[緩慢請求記錄器](#slow-requests-recorder)的說明文件。

<a name="slow-jobs-card"></a>
#### 緩慢任務

`<livewire:pulse.slow-jobs />` 卡片會顯示應用程式中已排入佇列且超過設定臨界值的任務，預設臨界值為 1,000ms。如需詳細資訊，請參閱[緩慢任務記錄器](#slow-jobs-recorder)的說明文件。

<a name="slow-queries-card"></a>
#### 緩慢查詢

`<livewire:pulse.slow-queries />` 卡片會顯示應用程式中超過設定臨界值的資料庫查詢，預設臨界值為 1,000ms。

預設情況下，緩慢查詢會依 SQL 查詢（不含繫結參數）與發生位置分組，但如果您希望僅依 SQL 查詢分組，您可以選擇不擷取位置。

如果您因為極大型的 SQL 查詢進行語法醒目提示而遇到渲染效能問題，您可以加入 `without-highlighting` prop 來停用醒目提示：

```blade
<livewire:pulse.slow-queries without-highlighting />
```

如需詳細資訊，請參閱[緩慢查詢記錄器](#slow-queries-recorder)的說明文件。

<a name="slow-outgoing-requests-card"></a>
#### 緩慢傳出請求

`<livewire:pulse.slow-outgoing-requests />` 卡片會顯示使用 Laravel [HTTP 用戶端](/docs/{{version}}/http-client)發出且超過設定臨界值的傳出請求，預設臨界值為 1,000ms。

預設情況下，項目會依完整 URL 分組。不過，您可能希望使用正規表示式來正規化或分組類似的傳出請求。如需詳細資訊，請參閱[緩慢傳出請求記錄器](#slow-outgoing-requests-recorder)的說明文件。

<a name="cache-card"></a>
#### 快取

`<livewire:pulse.cache />` 卡片會顯示應用程式的快取命中與未命中統計資料，包含全域與個別鍵。

預設情況下，項目會依鍵分組。不過，您可能希望使用正規表示式來正規化或分組類似的鍵。如需詳細資訊，請參閱[快取互動記錄器](#cache-interactions-recorder)的說明文件。

<a name="capturing-entries"></a>
## 擷取項目

大多數 Pulse 記錄器會根據 Laravel 派送的框架事件自動擷取項目。然而，[伺服器記錄器](#servers-recorder)與部分第三方卡片必須定期輪詢資訊。若要使用這些卡片，您必須在每一個應用程式伺服器上執行 `pulse:check` 常駐程式：

```shell
php artisan pulse:check
```

> [!NOTE]
> 若要讓 `pulse:check` 處理程序永久在背景中執行，您應該使用像是 Supervisor 的處理程序監視器，以確保該指令不會停止執行。

由於 `pulse:check` 指令是長時間執行的處理程序，若未重新啟動，它將不會看到您程式碼庫的變更。您應該在應用程式的部署過程中呼叫 `pulse:restart` 指令來優雅地重新啟動它：

```shell
php artisan pulse:restart
```

> [!NOTE]
> Pulse 使用[快取](/docs/{{version}}/cache)來儲存重新啟動訊號，因此在使用此功能之前，您應該確認應用程式已正確設定快取驅動程式。

<a name="recorders"></a>
### 記錄器

記錄器負責從您的應用程式擷取項目，以便記錄到 Pulse 資料庫中。記錄器會在 [Pulse 設定檔](#configuration)的 `recorders` 區段中註冊與設定。

<a name="cache-interactions-recorder"></a>
#### 快取互動

`CacheInteractions` 記錄器會擷取應用程式中發生的[快取](/docs/{{version}}/cache)命中與未命中資訊，以便顯示在[快取](#cache-card)卡片上。

您可以選擇性地調整[取樣率](#sampling)與忽略的鍵模式。

您也可以設定鍵分組，讓類似的鍵分組為單一項目。例如，您可能希望從快取相同類型資訊的鍵中移除唯一 ID。分組是使用正規表示式來「尋找並取代」鍵的部分內容。設定檔中包含了一個範例：

```php
Recorders\CacheInteractions::class => [
    // ...
    'groups' => [
        // '/:\d+/' => ':*',
    ],
],
```

將會使用第一個符合的模式。如果沒有模式符合，則鍵會依原樣擷取。

<a name="exceptions-recorder"></a>
#### 例外

`Exceptions` 記錄器會擷取應用程式中可回報例外的資訊，以便顯示在[例外](#exceptions-card)卡片上。

您可以選擇性地調整[取樣率](#sampling)與忽略的例外模式。您也可以設定是否擷取例外發生的位置。擷取的位置會顯示在 Pulse 儀表板上，有助於追查例外的來源；然而，如果相同的例外在多個位置發生，它將會依每個唯一位置出現多次。

<a name="queues-recorder"></a>
#### 佇列

`Queues` 記錄器會擷取應用程式佇列的資訊，以便顯示在[佇列](#queues-card)卡片上。

您可以選擇性地調整[取樣率](#sampling)與忽略的任務模式。

<a name="slow-jobs-recorder"></a>
#### 緩慢任務

`SlowJobs` 記錄器會擷取應用程式中緩慢任務的資訊，以便顯示在[緩慢任務](#slow-jobs-recorder)卡片上。

您可以選擇性地調整緩慢任務臨界值、[取樣率](#sampling)與忽略的任務模式。

您可能有某些任務預期會比其他任務花費更久。在這些情況下，您可以設定每個任務的臨界值：

```php
Recorders\SlowJobs::class => [
    // ...
    'threshold' => [
        '#^App\\Jobs\\GenerateYearlyReports$#' => 5000,
        'default' => env('PULSE_SLOW_JOBS_THRESHOLD', 1000),
    ],
],
```

如果沒有正規表示式模式符合任務的類別名稱，則會使用 `'default'` 值。

<a name="slow-outgoing-requests-recorder"></a>
#### 緩慢傳出請求

`SlowOutgoingRequests` 記錄器會擷取使用 Laravel [HTTP 用戶端](/docs/{{version}}/http-client)發出且超過設定臨界值的傳出 HTTP 請求資訊，以便顯示在[緩慢傳出請求](#slow-outgoing-requests-card)卡片上。

您可以選擇性地調整緩慢傳出請求臨界值、[取樣率](#sampling)與忽略的 URL 模式。

您可能有某些傳出請求預期會比其他請求花費更久。在這些情況下，您可以設定每個請求的臨界值：

```php
Recorders\SlowOutgoingRequests::class => [
    // ...
    'threshold' => [
        '#backup.zip$#' => 5000,
        'default' => env('PULSE_SLOW_OUTGOING_REQUESTS_THRESHOLD', 1000),
    ],
],
```

如果沒有正規表示式模式符合請求的 URL，則會使用 `'default'` 值。

您也可以設定 URL 分組，讓類似的 URL 分組為單一項目。例如，您可能希望從 URL 路徑中移除唯一 ID，或僅依網域分組。分組是使用正規表示式來「尋找並取代」URL 的部分內容。設定檔中包含了一些範例：

```php
Recorders\SlowOutgoingRequests::class => [
    // ...
    'groups' => [
        // '#^https://api\.github\.com/repos/.*$#' => 'api.github.com/repos/*',
        // '#^https?://([^/]*).*$#' => '\1',
        // '#/\d+#' => '/*',
    ],
],
```

將會使用第一個符合的模式。如果沒有模式符合，則 URL 會依原樣擷取。

<a name="slow-queries-recorder"></a>
#### 緩慢查詢

`SlowQueries` 記錄器會擷取應用程式中超過設定臨界值的任何資料庫查詢，以便顯示在[緩慢查詢](#slow-queries-card)卡片上。

您可以選擇性地調整緩慢查詢臨界值、[取樣率](#sampling)與忽略的查詢模式。您也可以設定是否擷取查詢的位置。擷取的位置會顯示在 Pulse 儀表板上，有助於追查查詢的來源；然而，如果相同的查詢在多個位置執行，它將會依每個唯一位置出現多次。

您可能有某些查詢預期會比其他查詢花費更久。在這些情況下，您可以設定每個查詢的臨界值：

```php
Recorders\SlowQueries::class => [
    // ...
    'threshold' => [
        '#^insert into `yearly_reports`#' => 5000,
        'default' => env('PULSE_SLOW_QUERIES_THRESHOLD', 1000),
    ],
],
```

如果沒有正規表示式模式符合查詢的 SQL，則會使用 `'default'` 值。

<a name="slow-requests-recorder"></a>
#### 緩慢請求

`Requests` 記錄器會擷取對您的應用程式發出請求的資訊，以便顯示在[緩慢請求](#slow-requests-card)與[應用程式使用情況](#application-usage-card)卡片上。

您可以選擇性地調整緩慢路由臨界值、[取樣率](#sampling)與忽略的路徑。

您可能有某些請求預期會比其他請求花費更久。在這些情況下，您可以設定每個請求的臨界值：

```php
Recorders\SlowRequests::class => [
    // ...
    'threshold' => [
        '#^/admin/#' => 5000,
        'default' => env('PULSE_SLOW_REQUESTS_THRESHOLD', 1000),
    ],
],
```

如果沒有正規表示式模式符合請求的 URL，則會使用 `'default'` 值。

<a name="servers-recorder"></a>
#### 伺服器

`Servers` 記錄器會擷取支撐您應用程式的伺服器的 CPU、記憶體與儲存空間使用量，以便顯示在[伺服器](#servers-card)卡片上。此記錄器需要在您希望監控的每一部伺服器上執行 [pulse:check 指令](#capturing-entries)。

每部回報的伺服器都必須有唯一的名稱。預設情況下，Pulse 會使用 PHP 的 `gethostname` 函式所傳回的值。如果您希望自訂此名稱，您可以設定 `PULSE_SERVER_NAME` 環境變數：

```env
PULSE_SERVER_NAME=load-balancer
```

Pulse 設定檔也允許您自訂所監控的目錄。

<a name="user-jobs-recorder"></a>
#### 使用者任務

`UserJobs` 記錄器會擷取應用程式中派送任務的使用者資訊，以便顯示在[應用程式使用情況](#application-usage-card)卡片上。

您可以選擇性地調整[取樣率](#sampling)與忽略的任務模式。

<a name="user-requests-recorder"></a>
#### 使用者請求

`UserRequests` 記錄器會擷取向您的應用程式發出請求的使用者資訊，以便顯示在[應用程式使用情況](#application-usage-card)卡片上。

您可以選擇性地調整[取樣率](#sampling)與忽略的 URL 模式。

<a name="filtering"></a>
### 篩選

如我們所見，許多[記錄器](#recorders)提供透過設定，依傳入項目的值（例如請求的 URL）來「忽略」項目的能力。但有時候，依其他因素（例如目前通過身分驗證的使用者）來篩選記錄可能會很有用。若要篩選掉這些記錄，您可以傳遞一個閉包給 Pulse 的 `filter` 方法。通常，`filter` 方法應該在應用程式 `AppServiceProvider` 的 `boot` 方法中呼叫：

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Pulse\Entry;
use Laravel\Pulse\Facades\Pulse;
use Laravel\Pulse\Value;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Pulse::filter(function (Entry|Value $entry) {
        return Auth::user()->isNotAdmin();
    });

    // ...
}
```

<a name="performance"></a>
## 效能

Pulse 的設計目標是能直接放入現有的應用程式，而不需要任何額外的基礎架構。然而，對於高流量的應用程式，有幾種方法可以消除 Pulse 可能對應用程式效能造成的任何影響。

<a name="using-a-different-database"></a>
### 使用不同的資料庫

對於高流量的應用程式，您可能偏好為 Pulse 使用專用的資料庫連線，以避免影響您的應用程式資料庫。

您可以透過設定 `PULSE_DB_CONNECTION` 環境變數，來自訂 Pulse 所使用的[資料庫連線](/docs/{{version}}/database#configuration)。

```env
PULSE_DB_CONNECTION=pulse
```

<a name="ingest"></a>
### Redis 匯入

> [!WARNING]
> Redis 匯入需要 Redis 6.2 或更新版本，以及 `phpredis` 或 `predis` 作為應用程式設定的 Redis 用戶端驅動程式。

預設情況下，Pulse 會在 HTTP 回應已傳送給用戶端或任務已處理完畢後，將項目直接儲存到[設定的資料庫連線](#using-a-different-database)；然而，您可以使用 Pulse 的 Redis 匯入驅動程式，改為將項目傳送到 Redis 串流。這可以透過設定 `PULSE_INGEST_DRIVER` 環境變數來啟用：

```ini
PULSE_INGEST_DRIVER=redis
```

Pulse 預設會使用您的預設 [Redis 連線](/docs/{{version}}/redis#configuration)，但您可以透過 `PULSE_REDIS_CONNECTION` 環境變數加以自訂：

```ini
PULSE_REDIS_CONNECTION=pulse
```

> [!WARNING]
> 使用 Redis 匯入驅動程式時，如果您的應用程式有使用 Redis 佇列，您的 Pulse 安裝應該一律使用與該佇列不同的 Redis 連線。

使用 Redis 匯入時，您將需要執行 `pulse:work` 指令來監控串流，並將項目從 Redis 搬移到 Pulse 的資料庫資料表中。

```shell
php artisan pulse:work
```

> [!NOTE]
> 若要讓 `pulse:work` 處理程序永久在背景中執行，您應該使用像是 Supervisor 的處理程序監視器，以確保 Pulse 工作者不會停止執行。

由於 `pulse:work` 指令是長時間執行的處理程序，若未重新啟動，它將不會看到您程式碼庫的變更。您應該在應用程式的部署過程中呼叫 `pulse:restart` 指令來優雅地重新啟動它：

```shell
php artisan pulse:restart
```

> [!NOTE]
> Pulse 使用[快取](/docs/{{version}}/cache)來儲存重新啟動訊號，因此在使用此功能之前，您應該確認應用程式已正確設定快取驅動程式。

<a name="sampling"></a>
### 取樣

預設情況下，Pulse 會擷取應用程式中發生的每一個相關事件。對於高流量的應用程式，這可能會導致需要在儀表板中彙總數百萬筆資料庫資料列，尤其是較長的時間範圍。

您可以改為選擇在特定的 Pulse 資料記錄器上啟用「取樣」。例如，將[使用者請求](#user-requests-recorder)記錄器的取樣率設為 `0.1`，表示您只會記錄應用程式約 10% 的請求。在儀表板中，數值將會按比例放大並加上 `~` 前綴，以表示它們是近似值。

一般而言，特定指標的項目越多，您就可以在不犧牲太多準確性的情況下，將取樣率設得越低。

<a name="trimming"></a>
### 修剪

Pulse 會在儲存的項目超出儀表板範圍後自動修剪它們。修剪是在匯入資料時使用樂透系統進行，該系統可以在 Pulse [設定檔](#configuration)中自訂。

<a name="pulse-exceptions"></a>
### 處理 Pulse 例外

如果在擷取 Pulse 資料時發生例外，例如無法連線到儲存資料庫，Pulse 會默默地失敗，以避免影響您的應用程式。

如果您希望自訂這些例外的處理方式，您可以傳遞一個閉包給 `handleExceptionsUsing` 方法：

```php
use Laravel\Pulse\Facades\Pulse;
use Illuminate\Support\Facades\Log;

Pulse::handleExceptionsUsing(function ($e) {
    Log::debug('An exception happened in Pulse', [
        'message' => $e->getMessage(),
        'stack' => $e->getTraceAsString(),
    ]);
});
```

<a name="custom-cards"></a>
## 自訂卡片

Pulse 可讓您建立自訂卡片，以顯示與您應用程式特定需求相關的資料。Pulse 使用 [Livewire](https://livewire.laravel.com)，因此您可能想在建立第一張自訂卡片之前[先閱讀其說明文件](https://livewire.laravel.com/docs)。

<a name="custom-card-components"></a>
### 卡片元件

在 Laravel Pulse 中建立自訂卡片，首先是延伸基礎的 `Card` Livewire 元件並定義對應的視圖：

```php
namespace App\Livewire\Pulse;

use Laravel\Pulse\Livewire\Card;
use Livewire\Attributes\Lazy;

#[Lazy]
class TopSellers extends Card
{
    public function render()
    {
        return view('livewire.pulse.top-sellers');
    }
}
```

使用 Livewire 的[延遲載入](https://livewire.laravel.com/docs/lazy)功能時，`Card` 元件會自動提供一個預留位置，並遵循傳遞給您元件的 `cols` 與 `rows` 屬性。

在撰寫 Pulse 卡片對應的視圖時，您可以運用 Pulse 的 Blade 元件來獲得一致的外觀與感受：

```blade
<x-pulse::card :cols="$cols" :rows="$rows" :class="$class" wire:poll.5s="">
    <x-pulse::card-header name="Top Sellers">
        <x-slot:icon>
            ...
        </x-slot:icon>
    </x-pulse::card-header>

    <x-pulse::scroll :expand="$expand">
        ...
    </x-pulse::scroll>
</x-pulse::card>
```

應該將 `$cols`、`$rows`、`$class` 與 `$expand` 變數傳遞給各自對應的 Blade 元件，以便從儀表板視圖自訂卡片版面配置。您也可能希望在視圖中加入 `wire:poll.5s=""` 屬性，讓卡片自動更新。

一旦您定義好 Livewire 元件與範本，該卡片就可以被加入您的[儀表板視圖](#dashboard-customization)：

```blade
<x-pulse>
    ...

    <livewire:pulse.top-sellers cols="4" />
</x-pulse>
```

> [!NOTE]
> 如果您的卡片包含在套件中，您將需要使用 `Livewire::component` 方法向 Livewire 註冊該元件。

<a name="custom-card-styling"></a>
### 樣式

如果您的卡片需要 Pulse 內含的類別與元件之外的額外樣式，有幾種選項可以為您的卡片加入自訂 CSS。

<a name="custom-card-styling-vite"></a>
#### Laravel Vite 整合

如果您的自訂卡片位於應用程式的程式碼庫中，且您使用 Laravel 的 [Vite 整合](/docs/{{version}}/vite)，您可以更新 `vite.config.js` 檔案，為您的卡片加入專用的 CSS 進入點：

```js
laravel({
    input: [
        'resources/css/pulse/top-sellers.css',
        // ...
    ],
}),
```

接著，您可以在[儀表板視圖](#dashboard-customization)中使用 `@vite` Blade 指令，指定您卡片的 CSS 進入點：

```blade
<x-pulse>
    @vite('resources/css/pulse/top-sellers.css')

    ...
</x-pulse>
```

<a name="custom-card-styling-css"></a>
#### CSS 檔案

對於其他使用情況，包括位於套件中的 Pulse 卡片，您可以指示 Pulse 載入額外的樣式表，方法是在您的 Livewire 元件上定義 `css` 方法，傳回您的 CSS 檔案路徑：

```php
class TopSellers extends Card
{
    // ...

    protected function css()
    {
        return __DIR__.'/../../dist/top-sellers.css';
    }
}
```

當此卡片被加入儀表板時，Pulse 會自動將此檔案的內容包含在 `<style>` 標籤中，因此不需要發佈到 `public` 目錄。

<a name="custom-card-styling-tailwind"></a>
#### Tailwind CSS

使用 Tailwind CSS 時，您應該建立專用的 CSS 進入點。下列範例排除了 Pulse 已包含的 Tailwind [Preflight](https://tailwindcss.com/docs/preflight) 基礎樣式，並使用 CSS 選擇器來限定 Tailwind 的範圍，以避免與 Pulse 的 Tailwind 類別衝突：

```css
@import "tailwindcss/theme.css";

@custom-variant dark (&:where(.dark, .dark *));
@source "./../../views/livewire/pulse/top-sellers.blade.php";

@theme {
  /* ... */
}

#top-sellers {
  @import "tailwindcss/utilities.css" source(none);
}
```

您還需要在卡片的視圖中加入 `id` 或 `class` 屬性，使其符合您在進入點中的 CSS 選擇器：

```blade
<x-pulse::card id="top-sellers" :cols="$cols" :rows="$rows" class="$class">
    ...
</x-pulse::card>
```

<a name="custom-card-data"></a>
### 資料擷取與彙總

自訂卡片可以從任何地方擷取與顯示資料；不過，您可能希望運用 Pulse 強大且高效率的資料記錄與彙總系統。

<a name="custom-card-data-capture"></a>
#### 擷取項目

Pulse 可讓您使用 `Pulse::record` 方法記錄「項目」：

```php
use Laravel\Pulse\Facades\Pulse;

Pulse::record('user_sale', $user->id, $sale->amount)
    ->sum()
    ->count();
```

提供給 `record` 方法的第一個引數是您所記錄項目的 `type`，而第二個引數是 `key`，用來決定彙總資料應該如何分組。對於大多數彙總方法，您還需要指定要彙總的 `value`。在上面的範例中，被彙總的值是 `$sale->amount`。接著您可以呼叫一個或多個彙總方法（例如 `sum`），讓 Pulse 將預先彙總的值擷取到「儲存桶」中，以便日後有效率地擷取。

可用的彙總方法有：

* `avg`
* `count`
* `max`
* `min`
* `sum`

> [!NOTE]
> 在建立會擷取目前已驗證使用者 ID 的卡片套件時，您應該使用 `Pulse::resolveAuthenticatedUserId()` 方法，它會尊重對應用程式所做的任何[使用者解析器自訂](#dashboard-resolving-users)。

<a name="custom-card-data-retrieval"></a>
#### 擷取彙總資料

當您延伸 Pulse 的 `Card` Livewire 元件時，您可以使用 `aggregate` 方法來擷取儀表板目前檢視期間的彙總資料：

```php
class TopSellers extends Card
{
    public function render()
    {
        return view('livewire.pulse.top-sellers', [
            'topSellers' => $this->aggregate('user_sale', ['sum', 'count'])
        ]);
    }
}
```

`aggregate` 方法會傳回一個 PHP `stdClass` 物件的集合。每個物件會包含先前擷取的 `key` 屬性，以及每個所請求彙總的鍵：

```blade
@foreach ($topSellers as $seller)
    {{ $seller->key }}
    {{ $seller->sum }}
    {{ $seller->count }}
@endforeach
```

Pulse 主要會從預先彙總的儲存桶擷取資料；因此，指定的彙總必須事先使用 `Pulse::record` 方法擷取過。最舊的儲存桶通常會有一部分落在期間之外，因此 Pulse 會彙總最舊的項目來填補缺口，為整個期間提供準確的值，而不需要在每次輪詢請求時彙總整個期間。

您也可以使用 `aggregateTotal` 方法擷取特定類型的總計值。例如，下列方法會擷取所有使用者銷售額的總計，而不是依使用者分組。

```php
$total = $this->aggregateTotal('user_sale', 'sum');
```

<a name="custom-card-displaying-users"></a>
#### 顯示使用者

當處理以使用者 ID 作為鍵記錄的彙總時，您可以使用 `Pulse::resolveUsers` 方法將鍵解析為使用者記錄：

```php
$aggregates = $this->aggregate('user_sale', ['sum', 'count']);

$users = Pulse::resolveUsers($aggregates->pluck('key'));

return view('livewire.pulse.top-sellers', [
    'sellers' => $aggregates->map(fn ($aggregate) => (object) [
        'user' => $users->find($aggregate->key),
        'sum' => $aggregate->sum,
        'count' => $aggregate->count,
    ])
]);
```

`find` 方法會傳回一個包含 `name`、`extra` 與 `avatar` 鍵的物件，您可以選擇性地將其直接傳遞給 `<x-pulse::user-card>` Blade 元件：

```blade
<x-pulse::user-card :user="{{ $seller->user }}" :stats="{{ $seller->sum }}" />
```

<a name="custom-recorders"></a>
#### 自訂記錄器

套件作者可能會希望提供記錄器類別，讓使用者可以設定資料的擷取。

記錄器會註冊在應用程式 `config/pulse.php` 設定檔的 `recorders` 區段中：

```php
[
    // ...
    'recorders' => [
        Acme\Recorders\Deployments::class => [
            // ...
        ],

        // ...
    ],
]
```

記錄器可以藉由指定 `$listen` 屬性來監聽事件。Pulse 會自動註冊監聽器，並呼叫記錄器的 `record` 方法：

```php
<?php

namespace Acme\Recorders;

use Acme\Events\Deployment;
use Illuminate\Support\Facades\Config;
use Laravel\Pulse\Facades\Pulse;

class Deployments
{
    /**
     * The events to listen for.
     *
     * @var array<int, class-string>
     */
    public array $listen = [
        Deployment::class,
    ];

    /**
     * Record the deployment.
     */
    public function record(Deployment $event): void
    {
        $config = Config::get('pulse.recorders.'.static::class);

        Pulse::record(
            // ...
        );
    }
}
```
