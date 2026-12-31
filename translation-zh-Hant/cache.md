# 快取

- [簡介](#introduction)
- [設定](#configuration)
    - [驅動程式先決條件](#driver-prerequisites)
- [快取用法](#cache-usage)
    - [取得快取執行個體](#obtaining-a-cache-instance)
    - [從快取擷取項目](#retrieving-items-from-the-cache)
    - [將項目儲存至快取](#storing-items-in-the-cache)
    - [延長項目存續時間](#extending-item-lifetime)
    - [從快取移除項目](#removing-items-from-the-cache)
    - [快取記憶化](#cache-memoization)
    - [快取輔助函式](#the-cache-helper)
- [快取標籤](#cache-tags)
    - [儲存已標記的快取項目](#storing-tagged-cache-items)
    - [存取已標記的快取項目](#accessing-tagged-cache-items)
    - [移除已標記的快取項目](#removing-tagged-cache-items)
- [原子鎖定](#atomic-locks)
    - [管理鎖定](#managing-locks)
    - [跨處理程序管理鎖定](#managing-locks-across-processes)
    - [更新鎖定](#refreshing-locks)
    - [並行限制](#concurrency-limiting)
- [快取容錯移轉](#cache-failover)
- [新增自訂快取驅動程式](#adding-custom-cache-drivers)
    - [撰寫驅動程式](#writing-the-driver)
    - [註冊驅動程式](#registering-the-driver)
- [事件](#events)

<a name="introduction"></a>
## 簡介

您的應用程式所執行的一些資料擷取或處理任務，可能會耗用大量 CPU，或需要數秒鐘才能完成。在這種情況下，通常會將擷取到的資料快取一段時間，以便在後續對相同資料的請求中能夠快速擷取。快取的資料通常儲存在速度極快的資料存放區中，例如 [Memcached](https://memcached.org) 或 [Redis](https://redis.io)。

幸運的是，Laravel 為各種快取後端提供了富有表達力且統一的 API，讓您能夠善用其極快的資料擷取能力，並加速您的網頁應用程式。

<a name="configuration"></a>
## 設定

您的應用程式的快取設定檔位於 `config/cache.php`。在此檔案中，您可以指定整個應用程式預設要使用的快取存放區。Laravel 開箱即支援熱門的快取後端，例如 [Memcached](https://memcached.org)、[Redis](https://redis.io)、[DynamoDB](https://aws.amazon.com/dynamodb)、關聯式資料庫與檔案系統磁碟。此外，還提供以檔案為基礎的快取驅動程式，而 `array` 與 `null` 快取驅動程式則為您的自動化測試提供便利的快取後端。

快取設定檔也包含各種其他選項供您檢閱。根據預設，Laravel 設定為使用 `database` 快取驅動程式，它會將序列化的快取物件儲存在應用程式的資料庫中。

<a name="driver-prerequisites"></a>
### 驅動程式先決條件

<a name="prerequisites-database"></a>
#### 資料庫

使用 `database` 快取驅動程式時，您需要一個資料庫資料表來存放快取資料。通常，這會包含在 Laravel 預設的 `0001_01_01_000001_create_cache_table.php` [資料庫遷移](/docs/{{version}}/migrations)中；不過，如果您的應用程式不包含此遷移，您可以使用 `make:cache-table` Artisan 指令來建立它：

```shell
php artisan make:cache-table

php artisan migrate
```

<a name="memcached"></a>
#### Memcached

使用 Memcached 驅動程式需要安裝 [Memcached PECL 套件](https://pecl.php.net/package/memcached)。您可以在 `config/cache.php` 設定檔中列出所有 Memcached 伺服器。此檔案已包含 `memcached.servers` 項目供您開始使用：

```php
'memcached' => [
    // ...

    'servers' => [
        [
            'host' => env('MEMCACHED_HOST', '127.0.0.1'),
            'port' => env('MEMCACHED_PORT', 11211),
            'weight' => 100,
        ],
    ],
],
```

如有需要，您可以將 `host` 選項設為 UNIX 通訊端路徑。若您這麼做，`port` 選項應設為 `0`：

```php
'memcached' => [
    // ...

    'servers' => [
        [
            'host' => '/var/run/memcached/memcached.sock',
            'port' => 0,
            'weight' => 100
        ],
    ],
],
```

<a name="redis"></a>
#### Redis

在 Laravel 中使用 Redis 快取之前，您需要透過 PECL 安裝 PhpRedis PHP 擴充功能，或透過 Composer 安裝 `predis/predis` 套件。[Laravel Sail](/docs/{{version}}/sail) 已包含此擴充功能。此外，官方 Laravel 應用程式平台（例如 [Laravel Cloud](https://cloud.laravel.com) 與 [Laravel Forge](https://forge.laravel.com)）預設已安裝 PhpRedis 擴充功能。

如需有關設定 Redis 的更多資訊，請參閱其 [Laravel 說明文件頁面](/docs/{{version}}/redis#configuration)。

<a name="storage"></a>
#### 儲存

`storage` 快取驅動程式可讓您將快取值儲存在應用程式所設定的任何[檔案系統磁碟](/docs/{{version}}/filesystem)上。當您想使用現有的磁碟（例如 S3 磁碟）作為鍵／值快取存放區時，這會很有用：

```php
'storage' => [
    'driver' => 'storage',
    'disk' => env('CACHE_STORAGE_DISK'),
    'path' => env('CACHE_STORAGE_PATH', 'framework/cache/data'),
],
```

<a name="dynamodb"></a>
#### DynamoDB

在使用 [DynamoDB](https://aws.amazon.com/dynamodb) 快取驅動程式之前，您必須建立一個 DynamoDB 資料表來存放所有快取資料。通常，此資料表應命名為 `cache`。不過，您應根據應用程式 `cache` 設定檔中 `stores.dynamodb.table` 設定值的內容來命名資料表。資料表名稱也可以透過 `DYNAMODB_CACHE_TABLE` 環境變數設定。

此資料表也應有一個字串分割索引鍵，其名稱對應到應用程式 `cache` 設定檔中的 `stores.dynamodb.attributes.key` 設定項目值。根據預設，分割索引鍵應命名為 `key`。

通常，DynamoDB 不會主動從資料表中移除過期的項目。因此，您應在資料表上[啟用存續時間 (TTL)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)。在設定資料表的 TTL 設定時，您應將 TTL 屬性名稱設為 `expires_at`。

接下來，安裝 AWS SDK，讓您的 Laravel 應用程式能夠與 DynamoDB 通訊：

```shell
composer require aws/aws-sdk-php
```

此外，您應確保已為 DynamoDB 快取存放區的設定選項提供值。通常，這些選項（例如 `AWS_ACCESS_KEY_ID` 與 `AWS_SECRET_ACCESS_KEY`）應定義在應用程式的 `.env` 設定檔中：

```php
'dynamodb' => [
    'driver' => 'dynamodb',
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => env('DYNAMODB_CACHE_TABLE', 'cache'),
    'endpoint' => env('DYNAMODB_ENDPOINT'),
],
```

<a name="mongodb"></a>
#### MongoDB

如果您使用 MongoDB，官方的 `mongodb/laravel-mongodb` 套件提供了 `mongodb` 快取驅動程式，並可使用 `mongodb` 資料庫連線進行設定。MongoDB 支援 TTL 索引，可用於自動清除過期的快取項目。

如需有關設定 MongoDB 的更多資訊，請參閱 MongoDB 的[快取與鎖定說明文件](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/cache/)。

<a name="cache-usage"></a>
## 快取用法

<a name="obtaining-a-cache-instance"></a>
### 取得快取執行個體

若要取得快取存放區執行個體，您可以使用 `Cache` 門面，這也是本說明文件通篇將使用的做法。`Cache` 門面為 Laravel 快取契約的基礎實作提供了便利且簡潔的存取方式：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Cache;

class UserController extends Controller
{
    /**
     * Show a list of all users of the application.
     */
    public function index(): array
    {
        $value = Cache::get('key');

        return [
            // ...
        ];
    }
}
```

<a name="accessing-multiple-cache-stores"></a>
#### 存取多個快取存放區

使用 `Cache` 門面，您可以透過 `store` 方法存取各種快取存放區。傳遞給 `store` 方法的名稱應對應到 `cache` 設定檔中 `stores` 設定陣列所列出的其中一個存放區：

```php
$value = Cache::store('file')->get('foo');

Cache::store('redis')->put('bar', 'baz', 600); // 10 Minutes
```

<a name="retrieving-items-from-the-cache"></a>
### 從快取擷取項目

`Cache` 門面的 `get` 方法用於從快取擷取項目。如果項目不存在於快取中，將會傳回 `null`。如有需要，您可以傳遞第二個引數給 `get` 方法，指定當項目不存在時希望傳回的預設值：

```php
$value = Cache::get('key');

$value = Cache::get('key', 'default');
```

您甚至可以傳遞閉包作為預設值。如果指定的項目不存在於快取中，將會傳回閉包的結果。傳遞閉包可讓您延後從資料庫或其他外部服務擷取預設值：

```php
$value = Cache::get('key', function () {
    return DB::table(/* ... */)->get();
});
```

<a name="determining-item-existence"></a>
#### 判斷項目是否存在

`has` 方法可用於判斷項目是否存在於快取中。如果項目存在但其值為 `null`，此方法也會傳回 `false`：

```php
if (Cache::has('key')) {
    // ...
}
```

<a name="incrementing-decrementing-values"></a>
#### 遞增／遞減值

`increment` 與 `decrement` 方法可用於調整快取中整數項目的值。這兩個方法都接受一個選擇性的第二引數，表示要將項目的值遞增或遞減多少：

```php
// Initialize the value if it does not exist...
Cache::add('key', 0, now()->plus(hours: 4));

// Increment or decrement the value...
Cache::increment('key');
Cache::increment('key', $amount);
Cache::decrement('key');
Cache::decrement('key', $amount);
```

<a name="retrieve-store"></a>
#### 擷取並儲存

有時您可能希望從快取擷取項目，但同時在請求的項目不存在時儲存預設值。例如，您可能希望從快取擷取所有使用者，若快取中沒有這些使用者，則改從資料庫擷取並將其加入快取。您可以使用 `Cache::remember` 方法來做到這一點：

```php
$value = Cache::remember('users', $seconds, function () {
    return DB::table('users')->get();
});
```

如果項目不存在於快取中，Laravel 會執行傳遞給 `remember` 方法的閉包，並將結果放入快取中。

如果您需要知道項目是從快取擷取而來，還是透過執行指定的閉包取得，您可以使用 `rememberWithWarmth` 方法。此方法會傳回一個包含快取值與布林值的陣列，該布林值表示項目是否為「warm」，亦即它是從快取擷取而來，而非由閉包解析：

```php
[$value, $warm] = Cache::rememberWithWarmth('users', $seconds, function () {
    return DB::table('users')->get();
});
```

您可以使用 `rememberForever` 方法從快取擷取項目；若項目不存在，則將其永久儲存：

```php
$value = Cache::rememberForever('users', function () {
    return DB::table('users')->get();
});
```

<a name="swr"></a>
#### 先提供過期資料再重新驗證

使用 `Cache::remember` 方法時，如果快取值已過期，部分使用者可能會遇到回應時間緩慢的情況。對於某些類型的資料，可以允許先提供部分過期的資料，同時在背景重新計算快取值，避免部分使用者在計算快取值時遇到回應時間緩慢的情況。這通常稱為「先提供過期資料再重新驗證」（stale-while-revalidate）模式，而 `Cache::flexible` 方法提供了此模式的實作。

flexible 方法接受一個陣列，用來指定快取值被視為「新鮮」的時間長度，以及何時變為「過期」。陣列中的第一個值代表快取被視為新鮮的秒數，而第二個值則定義在必須重新計算之前，可以將它作為過期資料提供的時間長度。

如果請求是在新鮮期間內（第一個值之前）做出，快取會立即傳回而無需重新計算。如果請求是在過期期間內（兩個值之間）做出，則會將過期值提供給使用者，並註冊一個[延後函式](/docs/{{version}}/helpers#deferred-functions)，在回應傳送給使用者之後重新整理快取值。如果請求是在第二個值之後做出，快取會被視為已過期，並立即重新計算該值，這可能會導致使用者的回應較慢：

```php
$value = Cache::flexible('users', [5, 10], function () {
    return DB::table('users')->get();
});
```

<a name="retrieve-delete"></a>
#### 擷取並刪除

如果您需要從快取擷取項目然後刪除該項目，可以使用 `pull` 方法。與 `get` 方法類似，如果項目不存在於快取中，將會傳回 `null`：

```php
$value = Cache::pull('key');

$value = Cache::pull('key', 'default');
```

<a name="storing-items-in-the-cache"></a>
### 將項目儲存至快取

您可以使用 `Cache` 門面上的 `put` 方法將項目儲存至快取：

```php
Cache::put('key', 'value', $seconds = 10);
```

如果未傳遞儲存時間給 `put` 方法，項目將會無限期地儲存：

```php
Cache::put('key', 'value');
```

除了以整數傳遞秒數之外，您也可以傳遞一個代表快取項目所需到期時間的 `DateTime` 執行個體：

```php
Cache::put('key', 'value', now()->plus(minutes: 10));
```

<a name="store-if-not-present"></a>
#### 若不存在則儲存

`add` 方法只有在項目尚未存在於快取存放區時，才會將項目加入快取。如果項目確實加入快取，方法會傳回 `true`。否則，方法會傳回 `false`。`add` 方法是一項原子操作：

```php
Cache::add('key', 'value', $seconds);
```

<a name="extending-item-lifetime"></a>
### 延長項目存續時間

`touch` 方法可讓您延長現有快取項目的存續時間 (TTL)。如果快取項目存在且其到期時間已成功延長，`touch` 方法會傳回 `true`。如果項目不存在於快取中，方法會傳回 `false`：

```php
Cache::touch('key', 3600);
```

您可以提供 `DateTimeInterface`、`DateInterval` 或 `Carbon` 執行個體來指定確切的到期時間：

```php
Cache::touch('key', now()->addHours(2));
```

<a name="storing-items-forever"></a>
#### 永久儲存項目

`forever` 方法可用於將項目永久儲存在快取中。由於這些項目不會到期，必須使用 `forget` 方法將它們從快取中手動移除：

```php
Cache::forever('key', 'value');
```

> [!NOTE]
> 如果您使用 Memcached 驅動程式，當快取達到其大小限制時，可能會移除以「永久」方式儲存的項目。

<a name="removing-items-from-the-cache"></a>
### 從快取移除項目

您可以使用 `forget` 方法從快取移除項目：

```php
Cache::forget('key');
```

您也可以提供零或負數的到期秒數來移除項目：

```php
Cache::put('key', 'value', 0);

Cache::put('key', 'value', -5);
```

您可以使用 `flush` 方法清除整個快取：

```php
Cache::flush();
```

您可以使用 `flushLocks` 方法清除快取中所有的原子鎖定：

```php
Cache::flushLocks();
```

> [!WARNING]
> 清除快取不會遵循您設定的快取「前綴」，且會從快取中移除所有項目。當您清除與其他應用程式共用的快取時，請仔細考慮這一點。

<a name="cache-memoization"></a>
### 快取記憶化

Laravel 的 `memo` 快取驅動程式可讓您在單一請求或任務執行期間，暫時將已解析的快取值儲存在記憶體中。這可避免在同一次執行中重複命中快取，大幅提升效能。

若要使用記憶化快取，請叫用 `memo` 方法：

```php
use Illuminate\Support\Facades\Cache;

$value = Cache::memo()->get('key');
```

`memo` 方法可選擇性地接受快取存放區的名稱，用來指定記憶化驅動程式所裝飾的基礎快取存放區：

```php
// Using the default cache store...
$value = Cache::memo()->get('key');

// Using the Redis cache store...
$value = Cache::memo('redis')->get('key');
```

針對指定金鑰的第一次 `get` 呼叫會從快取存放區擷取值，但在同一請求或任務中的後續呼叫將會從記憶體擷取值：

```php
// Hits the cache...
$value = Cache::memo()->get('key');

// Does not hit the cache, returns memoized value...
$value = Cache::memo()->get('key');
```

當呼叫會修改快取值的方法（例如 `put`、`increment`、`remember` 等）時，記憶化快取會自動忘記記憶化的值，並將該變更方法呼叫委派給基礎快取存放區：

```php
Cache::memo()->put('name', 'Taylor'); // Writes to underlying cache...
Cache::memo()->get('name');           // Hits underlying cache...
Cache::memo()->get('name');           // Memoized, does not hit cache...

Cache::memo()->put('name', 'Tim');    // Forgets memoized value, writes new value...
Cache::memo()->get('name');           // Hits underlying cache again...
```

<a name="the-cache-helper"></a>
### 快取輔助函式

除了使用 `Cache` 門面之外，您也可以使用全域 `cache` 函式透過快取擷取和儲存資料。當 `cache` 函式以單一字串引數呼叫時，它會傳回指定金鑰的值：

```php
$value = cache('key');
```

如果您提供一組鍵／值對的陣列與到期時間給該函式，它會在指定的期間內將值儲存在快取中：

```php
cache(['key' => 'value'], $seconds);

cache(['key' => 'value'], now()->plus(minutes: 10));
```

當 `cache` 函式在沒有任何引數的情況下呼叫時，它會傳回 `Illuminate\Contracts\Cache\Factory` 實作的執行個體，讓您能夠呼叫其他快取方法：

```php
cache()->remember('users', $seconds, function () {
    return DB::table('users')->get();
});
```

> [!NOTE]
> 在測試全域 `cache` 函式的呼叫時，您可以使用 `Cache::shouldReceive` 方法，就像您[測試門面](/docs/{{version}}/mocking#mocking-facades)時一樣。

<a name="cache-tags"></a>
## 快取標籤

> [!WARNING]
> 使用 `file`、`dynamodb`、`database` 或 `storage` 快取驅動程式時，不支援快取標籤。

<a name="storing-tagged-cache-items"></a>
### 儲存已標記的快取項目

快取標籤讓您可以為快取中的相關項目加上標籤，然後清除所有被指派指定標籤的快取值。您可以透過傳入依序排列的標籤名稱陣列來存取已標記的快取。例如，讓我們存取一個已標記的快取並 `put` 一個值到快取中：

```php
use Illuminate\Support\Facades\Cache;

Cache::tags(['people', 'artists'])->put('John', $john, $seconds);
Cache::tags(['people', 'authors'])->put('Anne', $anne, $seconds);
```

<a name="accessing-tagged-cache-items"></a>
### 存取已標記的快取項目

透過標籤儲存的項目，若未同時提供當初用於儲存該值的標籤，可能無法存取。若要擷取已標記的快取項目，請將相同順序的標籤清單傳遞給 `tags` 方法，然後以您想擷取的金鑰呼叫 `get` 方法：

```php
$john = Cache::tags(['people', 'artists'])->get('John');

$anne = Cache::tags(['people', 'authors'])->get('Anne');
```

<a name="removing-tagged-cache-items"></a>
### 移除已標記的快取項目

您可以清除所有被指派某個標籤或一組標籤的項目。例如，下列程式碼會移除所有標記為 `people`、`authors` 或同時標記兩者的快取。因此，`Anne` 與 `John` 都會從快取中移除：

```php
Cache::tags(['people', 'authors'])->flush();
```

相對地，下列程式碼只會移除標記為 `authors` 的快取值，因此 `Anne` 會被移除，但 `John` 不會：

```php
Cache::tags('authors')->flush();
```

<a name="atomic-locks"></a>
## 原子鎖定

> [!WARNING]
> 若要使用此功能，您的應用程式必須使用 `memcached`、`redis`、`dynamodb`、`database`、`file` 或 `array` 快取驅動程式作為應用程式的預設快取驅動程式。此外，所有伺服器都必須與同一個中央快取伺服器通訊。

<a name="managing-locks"></a>
### 管理鎖定

原子鎖定可讓您操作分散式鎖定，而無需擔心競爭條件。例如，[Laravel Cloud](https://cloud.laravel.com) 使用原子鎖定來確保同一時間伺服器上只會執行一個遠端任務。您可以使用 `Cache::lock` 方法建立與管理鎖定：

```php
use Illuminate\Support\Facades\Cache;

$lock = Cache::lock('foo', 10);

if ($lock->get()) {
    // Lock acquired for 10 seconds...

    $lock->release();
}
```

`get` 方法也接受閉包。閉包執行完畢後，Laravel 會自動釋放鎖定：

```php
Cache::lock('foo', 10)->get(function () {
    // Lock acquired for 10 seconds and automatically released...
});
```

如果鎖定在您請求時無法取得，您可以指示 Laravel 等候指定的秒數。如果無法在指定的時間限制內取得鎖定，將會擲出 `Illuminate\Contracts\Cache\LockTimeoutException`：

```php
use Illuminate\Contracts\Cache\LockTimeoutException;

$lock = Cache::lock('foo', 10);

try {
    $lock->block(5);

    // Lock acquired after waiting a maximum of 5 seconds...
} catch (LockTimeoutException $e) {
    // Unable to acquire lock...
} finally {
    $lock->release();
}
```

上述範例可以透過傳遞閉包給 `block` 方法來簡化。當閉包傳遞給此方法時，Laravel 會嘗試在指定的秒數內取得鎖定，並在閉包執行完畢後自動釋放鎖定：

```php
Cache::lock('foo', 10)->block(5, function () {
    // Lock acquired for 10 seconds after waiting a maximum of 5 seconds...
});
```

<a name="managing-locks-across-processes"></a>
### 跨處理程序管理鎖定

有時，您可能希望在一個處理程序中取得鎖定，並在另一個處理程序中釋放它。例如，您可能在網頁請求期間取得鎖定，並希望在該請求所觸發的佇列任務結束時釋放鎖定。在這種情況下，您應將此鎖定範圍限定的「擁有者權杖」傳遞給佇列任務，以便該任務能使用指定的權杖重新建立鎖定。

在下列範例中，如果成功取得鎖定，我們將會派送一個佇列任務。此外，我們將透過鎖定的 `owner` 方法，將鎖定的擁有者權杖傳遞給佇列任務：

```php
$podcast = Podcast::find($id);

$lock = Cache::lock('processing', 120);

if ($lock->get()) {
    ProcessPodcast::dispatch($podcast, $lock->owner());
}
```

在應用程式的 `ProcessPodcast` 任務中，我們可以使用擁有者權杖還原並釋放鎖定：

```php
Cache::restoreLock('processing', $this->owner)->release();
```

如果您想忽略目前的擁有者來釋放鎖定，可以使用 `forceRelease` 方法：

```php
Cache::lock('processing')->forceRelease();
```

<a name="refreshing-locks"></a>
### 更新鎖定

如果您需要延長您目前擁有的鎖定的到期時間，可以使用 `refresh` 方法。如果未提供秒數，將會使用鎖定原始的持續時間。這對於長時間執行的作業很有用，您可以在其中選擇取得短時間的鎖定並定期延長它，而不是取得一個到期時間很長的鎖定：

```php
$lock = Cache::lock('generate-reports', 60);

if ($lock->get()) {
    foreach ($reports as $report) {
        $report->generate();

        // Extend the lock for another 60 seconds...
        $lock->refresh();
    }

    $lock->release();
}
```

<a name="concurrency-limiting"></a>
### 並行限制

Laravel 的原子鎖定功能也提供了幾種限制閉包並行執行的方法。當您想讓基礎架構中僅有一個執行個體在執行時，請使用 `withoutOverlapping`：

```php
Cache::withoutOverlapping('foo', function () {
    // Lock acquired after waiting a maximum of 10 seconds...
});
```

根據預設，鎖定會一直持有直到閉包執行完畢，且該方法最多等候 10 秒來取得鎖定。您可以使用額外的引數來自訂這些值：

```php
Cache::withoutOverlapping('foo', function () {
    // Lock acquired for 120 seconds after waiting a maximum of 5 seconds...
}, lockFor: 120, waitFor: 5);
```

如果無法在指定的等候時間內取得鎖定，將會擲出 `Illuminate\Contracts\Cache\LockTimeoutException`。

如果您想要受控制的平行處理，請使用 `funnel` 方法來設定並行執行的最大數量。`funnel` 方法適用於任何支援鎖定的快取驅動程式：

```php
Cache::funnel('foo')
    ->limit(3)
    ->releaseAfter(60)
    ->block(10)
    ->then(function () {
        // Concurrency lock acquired...
    }, function () {
        // Could not acquire concurrency lock...
    });
```

`funnel` 金鑰可識別被限制的資源。`limit` 方法定義並行執行的最大數量。`releaseAfter` 方法設定安全性逾時秒數，超過後已取得的槽位會自動釋放。`block` 方法設定要等候多少秒以取得可用的槽位。

如果您偏好透過例外處理逾時，而不是提供失敗閉包，則可以省略第二個閉包。如果無法在指定的等候時間內取得鎖定，將會擲出 `Illuminate\Cache\Limiters\LimiterTimeoutException`：

```php
use Illuminate\Cache\Limiters\LimiterTimeoutException;

try {
    Cache::funnel('foo')
        ->limit(3)
        ->releaseAfter(60)
        ->block(10)
        ->then(function () {
            // Concurrency lock acquired...
        });
} catch (LimiterTimeoutException $e) {
    // Unable to acquire concurrency lock...
}
```

如果您想為並行限制器使用特定的快取存放區，可以在所需的存放區上叫用 `funnel` 方法：

```php
Cache::store('redis')->funnel('foo')
    ->limit(3)
    ->block(10)
    ->then(function () {
        // Concurrency lock acquired using the "redis" store...
    });
```

> [!NOTE]
> `funnel` 方法要求快取存放區實作 `Illuminate\Contracts\Cache\LockProvider` 介面。如果您嘗試對不支援鎖定的快取存放區使用 `funnel`，將會擲出 `BadMethodCallException`。

<a name="cache-failover"></a>
## 快取容錯移轉

`failover` 快取驅動程式在與快取互動時提供自動容錯移轉功能。如果 `failover` 存放區的主要快取存放區因任何原因失敗，Laravel 會自動嘗試使用清單中下一個已設定的存放區。這對於確保正式環境中的高可用性特別有用，因為在這些環境中快取的可靠性至關重要。

若要設定容錯移轉快取存放區，請指定 `failover` 驅動程式，並提供一個依序嘗試的存放區名稱陣列。根據預設，Laravel 在應用程式的 `config/cache.php` 設定檔中包含了一個容錯移轉設定範例：

```php
'failover' => [
    'driver' => 'failover',
    'stores' => [
        'database',
        'array',
    ],
],
```

設定好使用 `failover` 驅動程式的存放區之後，您需要在應用程式的 `.env` 檔案中將容錯移轉存放區設為預設快取存放區，才能使用容錯移轉功能：

```ini
CACHE_STORE=failover
```

當快取存放區作業失敗且容錯移轉啟動時，Laravel 會派送 `Illuminate\Cache\Events\CacheFailedOver` 事件，讓您能夠回報或記錄某個快取存放區已失敗。

<a name="adding-custom-cache-drivers"></a>
## 新增自訂快取驅動程式

<a name="writing-the-driver"></a>
### 撰寫驅動程式

若要建立我們的自訂快取驅動程式，我們首先需要實作 `Illuminate\Contracts\Cache\Store` [契約](/docs/{{version}}/contracts)。因此，一個 MongoDB 快取實作可能看起來像這樣：

```php
<?php

namespace App\Extensions;

use Illuminate\Contracts\Cache\Store;

class MongoStore implements Store
{
    public function get($key) {}
    public function many(array $keys) {}
    public function put($key, $value, $seconds) {}
    public function putMany(array $values, $seconds) {}
    public function increment($key, $value = 1) {}
    public function decrement($key, $value = 1) {}
    public function forever($key, $value) {}
    public function touch($key, $seconds) {}
    public function forget($key) {}
    public function flush() {}
    public function getPrefix() {}
}
```

我們只需要使用 MongoDB 連線來實作這些方法中的每一個。如需如何實作每個方法的範例，請查看 [Laravel 框架原始碼](https://github.com/laravel/framework)中的 `Illuminate\Cache\MemcachedStore`。一旦我們的實作完成，我們可以透過呼叫 `Cache` 門面的 `extend` 方法來完成自訂驅動程式的註冊：

```php
Cache::extend('mongo', function (Application $app) {
    return Cache::repository(new MongoStore);
});
```

> [!NOTE]
> 如果您想知道自訂快取驅動程式程式碼該放在哪裡，您可以在 `app` 目錄中建立一個 `Extensions` 命名空間。不過，請記住 Laravel 並沒有僵化的應用程式結構，您可以依照自己的偏好自由組織應用程式。

<a name="registering-the-driver"></a>
### 註冊驅動程式

若要向 Laravel 註冊自訂快取驅動程式，我們將使用 `Cache` 門面上的 `extend` 方法。由於其他服務提供者可能會在其 `boot` 方法中嘗試讀取快取值，因此我們會在 `booting` 回呼中註冊自訂驅動程式。透過使用 `booting` 回呼，我們可以確保自訂驅動程式會在呼叫應用程式服務提供者的 `boot` 方法之前、且在呼叫所有服務提供者的 `register` 方法之後完成註冊。我們會在應用程式的 `App\Providers\AppServiceProvider` 類別的 `register` 方法中註冊我們的 `booting` 回呼：

```php
<?php

namespace App\Providers;

use App\Extensions\MongoStore;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        $this->app->booting(function () {
             Cache::extend('mongo', function (Application $app) {
                 return Cache::repository(new MongoStore);
             });
         });
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        // ...
    }
}
```

傳遞給 `extend` 方法的第一個引數是驅動程式的名稱。這會對應到您 `config/cache.php` 設定檔中的 `driver` 選項。第二個引數是一個應傳回 `Illuminate\Cache\Repository` 執行個體的閉包。該閉包會收到一個 `$app` 執行個體，它是[服務容器](/docs/{{version}}/container)的執行個體。

一旦您的擴充功能註冊完成，請將 `CACHE_STORE` 環境變數或應用程式 `config/cache.php` 設定檔中的 `default` 選項更新為您的擴充功能名稱。

<a name="events"></a>
## 事件

若要在每次快取作業時執行程式碼，您可以監聽快取所派送的各種[事件](/docs/{{version}}/events)：

<div class="overflow-auto">

| Event Name                                      |
|-------------------------------------------------|
| `Illuminate\Cache\Events\CacheFlushed`          |
| `Illuminate\Cache\Events\CacheFlushing`         |
| `Illuminate\Cache\Events\CacheFlushFailed`      |
| `Illuminate\Cache\Events\CacheLocksFlushed`     |
| `Illuminate\Cache\Events\CacheLocksFlushing`    |
| `Illuminate\Cache\Events\CacheLocksFlushFailed` |
| `Illuminate\Cache\Events\CacheHit`              |
| `Illuminate\Cache\Events\CacheMissed`           |
| `Illuminate\Cache\Events\ForgettingKey`         |
| `Illuminate\Cache\Events\KeyForgetFailed`       |
| `Illuminate\Cache\Events\KeyForgotten`          |
| `Illuminate\Cache\Events\KeyWriteFailed`        |
| `Illuminate\Cache\Events\KeyWritten`            |
| `Illuminate\Cache\Events\RetrievingKey`         |
| `Illuminate\Cache\Events\RetrievingManyKeys`    |
| `Illuminate\Cache\Events\WritingKey`            |
| `Illuminate\Cache\Events\WritingManyKeys`       |

</div>

為了提升效能，您可以在應用程式的 `config/cache.php` 設定檔中，將指定快取存放區的 `events` 設定選項設為 `false` 來停用快取事件：

```php
'database' => [
    'driver' => 'database',
    // ...
    'events' => false,
],
```
