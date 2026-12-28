# 升級指南

- [從 12.x 升級至 13.0](#upgrade-13.0)
    - [使用 AI 升級](#upgrading-using-ai)

<a name="high-impact-changes"></a>
## 高影響變更

<div class="content-list" markdown="1">

- [更新相依套件](#updating-dependencies)
- [更新 Laravel 安裝程式](#updating-the-laravel-installer)
- [請求偽造防護](#request-forgery-protection)

</div>

<a name="medium-impact-changes"></a>
## 中等影響變更

<div class="content-list" markdown="1">

- [快取 `serializable_classes` 設定](#cache-serializable_classes-configuration)
- [MySQL 或 MariaDB 的資料庫 `upsert`](#database-upsert-mariadb-mysql)

</div>

<a name="low-impact-changes"></a>
## 低影響變更

<div class="content-list" markdown="1">

- [快取前綴與工作階段 Cookie 名稱](#cache-prefixes-and-session-cookie-names)
- [集合模型序列化還原預先載入的關聯](#collection-model-serialization-restores-eager-loaded-relations)
- [`Container::call` 與可為 null 的類別預設值](#containercall-and-nullable-class-defaults)
- [網域路由註冊優先順序](#domain-route-registration-precedence)
- [巢狀 where 條件中的全域範圍移除](#global-scope-removal-in-nested-where-conditions)
- [`JobAttempted` 事件的例外酬載](#jobattempted-event-exception-payload)
- [管理器 `extend` 回呼繫結](#manager-extend-callback-binding)
- [搭配 `JOIN`、`ORDER BY` 與 `LIMIT` 的 MySQL `DELETE` 查詢](#mysql-delete-queries-with-join-order-by-and-limit)
- [分頁 Bootstrap 視圖名稱](#pagination-bootstrap-view-names)
- [多型中介表名稱產生](#polymorphic-pivot-table-name-generation)
- [`QueueBusy` 事件屬性重新命名](#queuebusy-event-property-rename)
- [工作階段 `serialization` 設定](#session-serialization-configuration)
- [在測試之間重設 `Str` 工廠](#str-factories-reset-between-tests)

</div>

<a name="upgrade-13.0"></a>
## 從 12.x 升級至 13.0

#### 預估升級時間：10 分鐘

> [!NOTE]
> 我們會嘗試記錄所有可能的破壞性變更。由於其中一些破壞性變更位於框架較隱晦的部分，這些變更實際上可能只有一部分會影響您的應用程式。為節省時間，您可以使用 [Shift](https://laravelshift.com)。Shift 是由社群維護的服務，可自動化 Laravel 升級。

<a name="upgrading-using-ai"></a>
### 使用 AI 升級

您可以使用 [Laravel Boost](https://github.com/laravel/boost) 自動化升級。Boost 是第一方 MCP 伺服器，可為您的 AI 助理提供引導式升級提示。只要將其安裝在任何 Laravel 12 應用程式中，即可在 Claude Code、Cursor、OpenCode、Gemini 或 VS Code 中使用 `/upgrade-laravel-v13` 斜線指令，開始升級至 Laravel 13。此指令需要 Laravel Boost `^2.0`。

<a name="updating-dependencies"></a>
### 更新相依套件

**影響可能性：高**

您應該更新應用程式 `composer.json` 檔案中的下列相依套件：

<div class="content-list" markdown="1">

- `laravel/framework` 更新至 `^13.0`
- `laravel/boost` 更新至 `^2.0`
- `laravel/tinker` 更新至 `^3.0`
- `phpunit/phpunit` 更新至 `^12.0`
- `pestphp/pest` 更新至 `^4.0`

</div>

<a name="updating-the-laravel-installer"></a>
### 更新 Laravel 安裝程式

如果您使用 Laravel 安裝程式 CLI 工具來建立新的 Laravel 應用程式，您應該更新您的安裝程式，以與 Laravel 13.x 相容。

如果您是透過 `composer global require` 安裝 Laravel 安裝程式，您可以使用 `composer global update` 來更新安裝程式：

```shell
composer global update laravel/installer
```

或者，如果您使用 [Laravel Herd](https://herd.laravel.com) 內附的 Laravel 安裝程式，您應該將 Herd 安裝更新至最新版本。

<a name="cache"></a>
### 快取

<a name="cache-prefixes-and-session-cookie-names"></a>
#### 快取前綴與工作階段 Cookie 名稱

**影響可能性：低**

Laravel 預設的快取與 Redis 索引鍵前綴現在使用以連字號分隔的後綴。

在大多數應用程式中，這項變更不會造成影響，因為應用程式層級的設定檔已經定義了這些值。這主要影響在應用程式設定值不存在時，依賴框架層級備援設定的應用程式。

如果您的應用程式依賴這些產生的預設值，升級後快取索引鍵與工作階段 Cookie 名稱可能會變更：

```php
// Laravel <= 12.x
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_cache_';
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_database_';
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_session';

// Laravel >= 13.x
Str::slug((string) env('APP_NAME', 'laravel')).'-cache-';
Str::slug((string) env('APP_NAME', 'laravel')).'-database-';
Str::slug((string) env('APP_NAME', 'laravel')).'-session';
```

若要保留先前的行為，請在您的環境中明確設定 `CACHE_PREFIX`、`REDIS_PREFIX` 與 `SESSION_COOKIE`。

<a name="store-and-repository-contracts-touch"></a>
#### `Store` 與 `Repository` 契約：`touch`

**影響可能性：極低**

快取契約現在包含 `touch` 方法，用於延長項目的 TTL。如果您維護自訂的快取存放區實作，您應該加入此方法：

```php
// Illuminate\Contracts\Cache\Store
public function touch($key, $seconds);
```

<a name="cache-serializable_classes-configuration"></a>
#### 快取 `serializable_classes` 設定

**影響可能性：中**

應用程式預設的 `cache` 設定現在包含設為 `false` 的 `serializable_classes` 選項。這會強化快取的反序列化行為，以協助防止在您的應用程式的 `APP_KEY` 外洩時發生 PHP 反序列化 gadget 鏈攻擊。如果您的應用程式刻意將 PHP 物件儲存在快取中，您應該明確列出可以反序列化的類別：

```php
'serializable_classes' => [
    App\Data\CachedDashboardStats::class,
    App\Support\CachedPricingSnapshot::class,
],
```

如果您的應用程式先前依賴反序列化任意的快取物件，您必須將該用法遷移為明確的類別允許清單，或改用非物件的快取酬載（例如陣列）。

<a name="container"></a>
### 容器

<a name="containercall-and-nullable-class-defaults"></a>
#### `Container::call` 與可為 null 的類別預設值

**影響可能性：低**

`Container::call` 現在會在沒有繫結存在時，尊重可為 null 的類別參數預設值，與 Laravel 12 導入的建構函式注入行為一致：

```php
$container->call(function (?Carbon $date = null) {
    return $date;
});

// Laravel <= 12.x: Carbon instance
// Laravel >= 13.x: null
```

如果您的方法呼叫注入邏輯依賴先前的行為，您可能需要更新它。

<a name="contracts"></a>
### 契約

<a name="dispatcher-contract-dispatchafterresponse"></a>
#### `Dispatcher` 契約：`dispatchAfterResponse`

**影響可能性：極低**

`Illuminate\Contracts\Bus\Dispatcher` 契約現在包含 `dispatchAfterResponse($command, $handler = null)` 方法。

如果您維護自訂的派送器實作，請將此方法加入您的類別。

<a name="responsefactory-contract-eventstream"></a>
#### `ResponseFactory` 契約：`eventStream`

**影響可能性：極低**

`Illuminate\Contracts\Routing\ResponseFactory` 契約現在包含 `eventStream` 簽章。

如果您維護此契約的自訂實作，您應該加入此方法。

<a name="mustverifyemail-contract-markemailasunverified"></a>
#### `MustVerifyEmail` 契約：`markEmailAsUnverified`

**影響可能性：極低**

`Illuminate\Contracts\Auth\MustVerifyEmail` 契約現在包含 `markEmailAsUnverified()`。

如果您提供此契約的自訂實作，請加入此方法以維持相容。

<a name="database"></a>
### 資料庫

<a name="database-upsert-mariadb-mysql"></a>
#### MySQL 或 MariaDB 的資料庫 `upsert`

**影響可能性：中**

Laravel 現在會驗證呼叫端是否為 `uniqueBy` 提供非空的值，並會擲出 `InvalidArgumentException`，而不是產生無效的 SQL。

儘管 MariaDB 與 MySQL 資料庫驅動程式會忽略 `uniqueBy` 的值，並一律使用資料表的主索引與唯一索引來偵測既有的記錄，此驗證仍然適用。如果 `uniqueBy` 為空，將會擲出 `InvalidArgumentException`。

<a name="mysql-delete-queries-with-join-order-by-and-limit"></a>
#### 搭配 `JOIN`、`ORDER BY` 與 `LIMIT` 的 MySQL `DELETE` 查詢

**影響可能性：低**

Laravel 現在會針對 MySQL 文法編譯完整的 `DELETE ... JOIN` 查詢，包含 `ORDER BY` 與 `LIMIT`。

在先前的版本中，`ORDER BY` / `LIMIT` 子句在聯結的刪除查詢上可能會被默默忽略。在 Laravel 13 中，這些子句會包含在產生的 SQL 中。因此，不支援此語法的資料庫引擎（MySQL，以及 11.8.1 之前的 MariaDB）現在可能會擲出 `QueryException`，而不是執行不受限制的刪除。

<a name="eloquent"></a>
### Eloquent

<a name="model-booting-and-nested-instantiation"></a>
#### 模型啟動與巢狀執行個體化

**影響可能性：極低**

現在不允許在模型仍在啟動時建立新的模型執行個體，且會擲出 `LogicException`。

這會影響在模型的 `boot` 方法或 trait 的 `boot*` 方法內執行個體化模型的程式碼：

```php
protected static function boot()
{
    parent::boot();

    // No longer allowed during booting...
    (new static())->getTable();
}
```

請將此邏輯移到啟動週期之外，以避免巢狀啟動。

<a name="polymorphic-pivot-table-name-generation"></a>
#### 多型中介表名稱產生

**影響可能性：低**

當使用自訂 pivot 模型類別為多型 pivot 模型推斷資料表名稱時，Laravel 現在會產生複數化的名稱。

如果您的應用程式依賴先前為 morph pivot 表推斷的單數名稱，且使用了自訂 pivot 類別，您應該在您的 pivot 模型上明確定義資料表名稱。

<a name="collection-model-serialization-restores-eager-loaded-relations"></a>
#### 集合模型序列化還原預先載入的關聯

**影響可能性：低**

當 Eloquent 模型集合被序列化並還原時（例如在佇列任務中），現在會為集合中的模型還原預先載入的關聯。

如果您的程式碼依賴反序列化後關聯不存在，您可能需要調整該邏輯。

<a name="http-client"></a>
### HTTP 用戶端

<a name="http-client-response-throw-and-throwif-signatures"></a>
#### HTTP 用戶端 `Response::throw` 與 `throwIf` 簽章

**影響可能性：極低**

HTTP 用戶端回應方法現在會在方法簽章中宣告其回呼參數：

```php
public function throw($callback = null);
public function throwIf($condition, $callback = null);
```

如果您在自訂回應類別中覆寫這些方法，請確保您的方法簽章相容。

<a name="notifications"></a>
### 通知

<a name="default-password-reset-subject"></a>
#### 預設密碼重設主旨

**影響可能性：極低**

Laravel 預設的密碼重設郵件主旨已變更：

```text
// Laravel <= 12.x
Reset Password Notification

// Laravel >= 13.x
Reset your password
```

如果您的測試、斷言或翻譯覆寫依賴先前的預設字串，請相應地更新它們。

<a name="queued-notifications-and-missing-models"></a>
#### 佇列通知與遺失的模型

**影響可能性：極低**

佇列通知現在會遵循通知類別上定義的 `#[DeleteWhenMissingModels]` 屬性與 `$deleteWhenMissingModels` 屬性。

在先前的版本中，當您預期任務會被刪除時，遺失的模型仍可能導致佇列通知任務失敗。

<a name="queue"></a>
### 佇列

<a name="jobattempted-event-exception-payload"></a>
#### `JobAttempted` 事件的例外酬載

**影響可能性：低**

`Illuminate\Queue\Events\JobAttempted` 事件現在透過 `$exception` 公開例外物件（或 `null`），取代先前的布林屬性 `$exceptionOccurred`：

```php
// Laravel <= 12.x
$event->exceptionOccurred;

// Laravel >= 13.x
$event->exception;
```

如果您監聽此事件，請相應地更新您的監聽器程式碼。

<a name="queuebusy-event-property-rename"></a>
#### `QueueBusy` 事件屬性重新命名

**影響可能性：低**

`Illuminate\Queue\Events\QueueBusy` 事件的 `$connection` 屬性已重新命名為 `$connectionName`，以與其他佇列事件保持一致。

如果您的監聽器參照 `$connection`，請將其更新為 `$connectionName`。

<a name="queue-contract-method-additions"></a>
#### `Queue` 契約方法新增

**影響可能性：極低**

`Illuminate\Contracts\Queue\Queue` 契約現在包含先前僅在 docblock 中宣告的佇列大小檢查方法。

如果您維護此契約的自訂佇列驅動程式實作，請加入以下項目的實作：

<div class="content-list" markdown="1">

- `pendingSize`
- `delayedSize`
- `reservedSize`
- `creationTimeOfOldestPendingJob`

</div>

<a name="routing"></a>
### 路由

<a name="domain-route-registration-precedence"></a>
#### 網域路由註冊優先順序

**影響可能性：低**

具有明確網域的路由現在在路由比對中會優先於非網域路由。

這可讓萬用子網域路由的行為保持一致，即使非網域路由較早註冊。如果您的應用程式依賴先前網域路由與非網域路由之間的註冊優先順序，請檢閱路由比對行為。

<a name="session"></a>
### 工作階段

<a name="session-serialization-configuration"></a>
#### 工作階段 `serialization` 設定

**影響可能性：低**

為協助防止 PHP 反序列化 gadget 鏈攻擊，應用程式預設骨架現在會將 `config/session.php` 檔案中的工作階段 `serialization` 選項設為 `json`。

如果您正在升級現有的應用程式，並將設定檔與 Laravel 13 骨架同步，將此值從 `php` 更新為 `json` 會使所有作用中的使用者工作階段失效。

如果您希望在升級期間無縫維持作用中的工作階段，您應該確保此值保持設為 `php`。然而，如果您的應用程式不在工作階段中儲存 PHP 物件，且您能接受要求使用者重新驗證，我們建議將此值更新為 `json`，以提升安全性。

<a name="scheduling"></a>
### 排程

<a name="withscheduling-registration-timing"></a>
#### `withScheduling` 註冊時機

**影響可能性：極低**

透過 `ApplicationBuilder::withScheduling()` 註冊的排程現在會延後，直到 `Schedule` 被解析。

如果您的應用程式依賴啟動期間立即註冊排程的時機，您可能需要調整該邏輯。

<a name="security"></a>
### 安全性

<a name="request-forgery-protection"></a>
#### 請求偽造防護

**影響可能性：高**

Laravel 的 CSRF 中介層已從 `VerifyCsrfToken` 重新命名為 `PreventRequestForgery`，且現在包含使用 `Sec-Fetch-Site` 標頭的請求來源驗證。

`VerifyCsrfToken` 與 `ValidateCsrfToken` 仍保留為已棄用的別名，但直接參照應更新為 `PreventRequestForgery`，尤其是在測試或路由定義中排除中介層時：

```php
use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;
use Illuminate\Foundation\Http\Middleware\VerifyCsrfToken;

// Laravel <= 12.x
->withoutMiddleware([VerifyCsrfToken::class]);

// Laravel >= 13.x
->withoutMiddleware([PreventRequestForgery::class]);
```

中介層設定 API 現在也提供 `preventRequestForgery(...)`。

<a name="support"></a>
### 支援

<a name="manager-extend-callback-binding"></a>
#### 管理器 `extend` 回呼繫結

**影響可能性：低**

透過管理器 `extend` 方法註冊的自訂驅動程式閉包，現在會繫結至管理器執行個體。

如果您先前依賴其他已繫結的物件（例如服務提供者執行個體）作為這些回呼內的 `$this`，您應該使用 `use (...)` 將這些值帶入閉包中。

<a name="str-factories-reset-between-tests"></a>
#### 在測試之間重設 `Str` 工廠

**影響可能性：低**

Laravel 現在會在測試收尾期間重設自訂的 `Str` 工廠。

如果您的測試依賴自訂的 UUID / ULID / 隨機字串工廠在測試方法之間持續存在，您應該在每個相關的測試或 setup hook 中設定它們。

<a name="jsfrom-uses-unescaped-unicode-by-default"></a>
#### `Js::from` 預設使用未跳脫的 Unicode

**影響可能性：極低**

`Illuminate\Support\Js::from` 現在預設使用 `JSON_UNESCAPED_UNICODE`。

如果您的測試或前端輸出比較依賴跳脫的 Unicode 序列（例如 `\u00e8`），請更新您的預期。

<a name="utilities"></a>
### 公用程式

<a name="symfony-polyfill"></a>
#### Symfony PHP 8.5 Polyfill 與全域函式衝突

**影響可能性：低**

Laravel 13 導入了對 `symfony/polyfill-php85` 的相依性。在低於 8.5 的 PHP 版本上，此 polyfill 會定義全域函式，例如 `array_first()` 與 `array_last()`，除非它們已在啟動程序的較早階段被定義。

這些函式可能會與舊有的輔助套件（例如 `laravel/helpers`）或使用相同名稱的自訂全域輔助函式衝突。例如，早期的 `array_first()` 輔助函式接受回呼以傳回第一個符合的元素，而 polyfill 版本只會傳回陣列的第一個元素。

為避免衝突並確保在各種 PHP 版本間的行為一致，您應該優先使用 `Illuminate\Support\Arr` 方法：

```php
use Illuminate\Support\Arr;

Arr::first($array, function ($value) {
  return /* condition */;
});
```

<a name="views"></a>
### 視圖

<a name="pagination-bootstrap-view-names"></a>
#### 分頁 Bootstrap 視圖名稱

**影響可能性：低**

Bootstrap 3 預設的內部分頁視圖名稱現在已明確指定：

```text
// Laravel <= 12.x
pagination::default
pagination::simple-default

// Laravel >= 13.x
pagination::bootstrap-3
pagination::simple-bootstrap-3
```

如果您的應用程式直接參照舊的分頁視圖名稱，請更新那些參照。

<a name="eloquent-global-scopes"></a>
### Eloquent 全域範圍

<a name="global-scope-removal-in-nested-where-conditions"></a>
#### 巢狀 where 條件中的全域範圍移除

**影響可能性：低**

在巢狀的 `where` 閉包內移除的全域範圍現在會套用至整個查詢。在先前的版本中，Laravel 會默默忽略它們，並仍將範圍套用至外部查詢。這會影響傳遞至 `where`、`orWhere`、`whereNot` 與 `orWhereNot` 的閉包，而這些閉包會呼叫 `withoutGlobalScope`、`withoutGlobalScopes`，或會移除全域範圍的本地範圍（例如 `onlyTrashed`）：

```php
User::where(function ($query) {
    $query->withoutGlobalScope('active');
})->get();

// Laravel <= 12.x: the "active" scope is still applied
// Laravel >= 13.x: the "active" scope is removed from the entire query
```

由於範圍不再套用至外部查詢，這些查詢現在可能會傳回先前被排除的記錄。如果您的應用程式依賴舊的行為，請改為不要在巢狀閉包中移除範圍。如果您確實打算移除範圍，請改為在外部建構器上呼叫它，例如 `User::withoutGlobalScope('active')->where(...)`。

<a name="miscellaneous"></a>
### 雜項

我們也建議您查看 `laravel/laravel` [GitHub 儲存庫](https://github.com/laravel/laravel)中的變更。雖然這些變更中有許多並非必要，您可能仍希望將這些檔案與您的應用程式保持同步。部分變更會在本升級指南中涵蓋，但其他變更（例如設定檔或註解的變更）則不會。您可以透過 [GitHub 比較工具](https://github.com/laravel/laravel/compare/12.x...13.x)輕鬆檢視這些變更，並選擇對您重要的更新。
