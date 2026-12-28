# 佇列

- [簡介](#introduction)
    - [連線與佇列](#connections-vs-queues)
    - [驅動程式注意事項與先決條件](#driver-prerequisites)
- [建立任務](#creating-jobs)
    - [產生任務類別](#generating-job-classes)
    - [類別結構](#class-structure)
    - [唯一任務](#unique-jobs)
    - [去抖任務](#debounced-jobs)
    - [加密任務](#encrypted-jobs)
- [任務中介層](#job-middleware)
    - [速率限制](#rate-limiting)
    - [避免任務重疊](#preventing-job-overlaps)
    - [節流例外](#throttling-exceptions)
    - [釋放任務](#releasing-jobs)
    - [略過任務](#skipping-jobs)
- [派送任務](#dispatching-jobs)
    - [延遲派送](#delayed-dispatching)
    - [同步派送](#synchronous-dispatching)
    - [大量派送](#bulk-dispatching)
    - [派送前準備任務](#preparing-jobs-before-dispatch)
    - [任務與資料庫交易](#jobs-and-database-transactions)
    - [任務串接](#job-chaining)
    - [自訂佇列與連線](#customizing-the-queue-and-connection)
    - [指定任務嘗試次數上限／逾時值](#max-job-attempts-and-timeout)
    - [SQS FIFO 與公平佇列](#sqs-fifo-and-fair-queues)
    - [佇列容錯移轉](#queue-failover)
    - [錯誤處理](#error-handling)
- [任務批次](#job-batching)
    - [定義可批次任務](#defining-batchable-jobs)
    - [派送批次](#dispatching-batches)
    - [串接與批次](#chains-and-batches)
    - [將任務加入批次](#adding-jobs-to-batches)
    - [檢視批次](#inspecting-batches)
    - [取消批次](#cancelling-batches)
    - [批次失敗](#batch-failures)
    - [修剪批次](#pruning-batches)
    - [將批次儲存在 DynamoDB](#storing-batches-in-dynamodb)
- [將閉包排入佇列](#queueing-closures)
- [執行佇列工作者](#running-the-queue-worker)
    - [`queue:work` 指令](#the-queue-work-command)
    - [佇列優先順序](#queue-priorities)
    - [佇列工作者與部署](#queue-workers-and-deployment)
    - [回應工作者訊號](#reacting-to-worker-signals)
    - [任務到期與逾時](#job-expirations-and-timeouts)
    - [暫停與恢復佇列工作者](#pausing-and-resuming-queue-workers)
- [Supervisor 設定](#supervisor-configuration)
- [處理失敗的任務](#dealing-with-failed-jobs)
    - [任務失敗後的清理](#cleaning-up-after-failed-jobs)
    - [重試失敗的任務](#retrying-failed-jobs)
    - [忽略遺失的模型](#ignoring-missing-models)
    - [修剪失敗的任務](#pruning-failed-jobs)
    - [將失敗的任務儲存在 DynamoDB](#storing-failed-jobs-in-dynamodb)
    - [停用失敗任務儲存](#disabling-failed-job-storage)
    - [失敗任務事件](#failed-job-events)
- [從佇列清除任務](#clearing-jobs-from-queues)
- [監控您的佇列](#monitoring-your-queues)
- [測試](#testing)
    - [模擬部分任務](#faking-a-subset-of-jobs)
    - [測試任務鏈](#testing-job-chains)
    - [測試任務批次](#testing-job-batches)
    - [測試任務／佇列互動](#testing-job-queue-interactions)
- [任務事件](#job-events)

<a name="introduction"></a>
## 簡介

在建置 Web 應用程式時，您可能會有一些任務（例如解析並儲存上傳的 CSV 檔案）在一般 Web 請求期間執行會耗費太多時間。幸運的是，Laravel 讓您可以輕鬆建立可於背景處理的佇列任務。透過將耗時的任務移至佇列，您的應用程式便能以極快的速度回應 Web 請求，並為您的客戶提供更好的使用者體驗。

Laravel 佇列在多種不同的佇列後端之間提供統一的佇列 API，例如 [Amazon SQS](https://aws.amazon.com/sqs/)、[Redis](https://redis.io)，甚至是關聯式資料庫。

Laravel 的佇列設定選項儲存在您應用程式的 `config/queue.php` 設定檔中。在這個檔案中，您會找到框架內附各佇列驅動程式的連線設定，包括 database、[Amazon SQS](https://aws.amazon.com/sqs/)、[Redis](https://redis.io) 與 [Beanstalkd](https://beanstalkd.github.io/) 驅動程式，以及會立即執行任務的同步驅動程式（供開發或測試期間使用）。此外也內附一個 `null` 佇列驅動程式，會捨棄排入佇列的任務。

> [!NOTE]
> Laravel Horizon 是為您的 Redis 佇列打造的優美儀表板與設定系統。請查看完整的 [Horizon 說明文件](/docs/{{version}}/horizon) 以取得更多資訊。

<a name="connections-vs-queues"></a>
### 連線與佇列

在開始使用 Laravel 佇列之前，重要的是先理解「連線」與「佇列」之間的區別。在您的 `config/queue.php` 設定檔中，有一個 `connections` 設定陣列。這個選項定義了與後端佇列服務（例如 Amazon SQS、Beanstalk 或 Redis）的連線。然而，任何一個佇列連線都可能有多個「佇列」，您可以將它們想成不同的堆疊或成堆的佇列任務。

請注意，`queue` 設定檔中的每個連線設定範例都包含一個 `queue` 屬性。這是任務被送往指定連線時會派送到的預設佇列。換句話說，如果您派送任務時沒有明確指定要派送到哪個佇列，該任務就會被放到連線設定的 `queue` 屬性所定義的佇列上：

```php
use App\Jobs\ProcessPodcast;

// This job is sent to the default connection's default queue...
ProcessPodcast::dispatch();

// This job is sent to the default connection's "emails" queue...
ProcessPodcast::dispatch()->onQueue('emails');
```

有些應用程式可能根本不需要將任務推送到多個佇列，而偏好只有一個簡單的佇列。然而，對於希望區分任務處理優先順序或劃分任務處理方式的應用程式來說，將任務推送到多個佇列可能特別有用，因為 Laravel 佇列工作者可讓您依優先順序指定它應該處理哪些佇列。例如，如果您將任務推送到 `high` 佇列，您可以執行一個給予它們較高處理優先順序的工作者：

```shell
php artisan queue:work --queue=high,default
```

<a name="driver-prerequisites"></a>
### 驅動程式注意事項與先決條件

<a name="database"></a>
#### 資料庫

若要使用 `database` 佇列驅動程式，您需要一個資料表來存放任務。通常，這已包含在 Laravel 預設的 `0001_01_01_000002_create_jobs_table.php` [資料庫遷移](/docs/{{version}}/migrations) 中；不過，如果您的應用程式不包含這個遷移，您可以使用 `make:queue-table` Artisan 指令來建立它：

```shell
php artisan make:queue-table

php artisan migrate
```

<a name="redis"></a>
#### Redis

若要使用 `redis` 佇列驅動程式，您應該在 `config/database.php` 設定檔中設定 Redis 資料庫連線。

如果您的應用程式有多個執行個體共用同一部 Redis 伺服器，每個執行個體應該使用自己的[鍵前置詞](/docs/{{version}}/redis#key-prefixes)或 Redis 資料庫。否則，某個執行個體的佇列工作者可能會處理另一個執行個體所派送的任務。

> [!WARNING]
> `redis` 佇列驅動程式不支援 `serializer` 與 `compression` 這兩個 Redis 選項。

<a name="redis-cluster"></a>
##### Redis 叢集

如果您的 Redis 佇列連線使用 [Redis 叢集](https://redis.io/docs/latest/operate/rs/databases/durability-ha/clustering)，您的佇列名稱必須包含[鍵雜湊標籤](https://redis.io/docs/latest/develop/using-commands/keyspace/#hashtags)。這是必要條件，以確保某個佇列的所有 Redis 鍵都會被放到同一個雜湊槽中：

```php
'redis' => [
    'driver' => 'redis',
    'connection' => env('REDIS_QUEUE_CONNECTION', 'default'),
    'queue' => env('REDIS_QUEUE', '{default}'),
    'retry_after' => env('REDIS_QUEUE_RETRY_AFTER', 90),
    'block_for' => null,
    'after_commit' => false,
],
```

<a name="blocking"></a>
##### 阻塞

使用 Redis 佇列時，您可以使用 `block_for` 設定選項來指定驅動程式在逐一走訪工作者迴圈並重新輪詢 Redis 資料庫之前，應該等待任務變為可用的時間長度。

根據您的佇列負載調整這個值，會比持續輪詢 Redis 資料庫以取得新任務更有效率。例如，您可以將值設為 `5`，表示驅動程式在等待任務變為可用時應該阻塞五秒：

```php
'redis' => [
    'driver' => 'redis',
    'connection' => env('REDIS_QUEUE_CONNECTION', 'default'),
    'queue' => env('REDIS_QUEUE', 'default'),
    'retry_after' => env('REDIS_QUEUE_RETRY_AFTER', 90),
    'block_for' => 5,
    'after_commit' => false,
],
```

> [!WARNING]
> 將 `block_for` 設為 `0` 會讓佇列工作者無限期阻塞，直到有任務可用為止。這也會阻止 `SIGTERM` 之類的訊號被處理，直到下一個任務處理完成為止。

<a name="sqs-overflow-storage"></a>
#### SQS 溢位儲存

Amazon SQS 會限制佇列訊息酬載的最大大小。如果您需要派送的任務酬載可能超過這個限制，您可以設定 Laravel 將過大的 SQS 酬載儲存在快取存放區中，改由 SQS 傳送指標。若要啟用此功能，請在您的 SQS 佇列連線設定中新增一個 `overflow` 陣列：

```php
'sqs' => [
    'driver' => 'sqs',
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'prefix' => env('SQS_PREFIX', 'https://sqs.us-east-1.amazonaws.com/your-account-id'),
    'queue' => env('SQS_QUEUE', 'default'),
    'suffix' => env('SQS_SUFFIX'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'after_commit' => false,
    'overflow' => [
        'enabled' => env('SQS_OVERFLOW_ENABLED', false),
        'store' => env('SQS_OVERFLOW_STORE'),
        'always' => false,
        'delete_after_processing' => true,
        'flush_on_clear' => env('SQS_OVERFLOW_FLUSH_ON_CLEAR', false),
    ],
],
```

啟用溢位儲存後，Laravel 會將至少 1 MB 的酬載儲存在所設定的快取存放區中。如果 `always` 選項為 `true`，每個 SQS 酬載都會被儲存在快取存放區中，不論其大小為何。由於佇列任務在處理時需要從快取存放區取回自己的酬載，您應該選擇一個能將酬載保留到工作者處理完畢的存放區。依預設，儲存的酬載會在對應任務成功處理並從 SQS 刪除之後一併刪除。

如果 `flush_on_clear` 選項為 `true`，當 `queue:clear` 指令清除 SQS 佇列時，所設定的溢位快取存放區會被清空。由於清空快取存放區可能會移除該存放區中的所有項目，因此啟用此選項時，您應該將 SQS 溢位儲存設定為使用專用的快取存放區。

<a name="other-driver-prerequisites"></a>
#### 其他驅動程式先決條件

下列佇列驅動程式需要以下相依套件。這些相依套件可以透過 Composer 套件管理員安裝：

<div class="content-list" markdown="1">

- Amazon SQS：`aws/aws-sdk-php ~3.0`
- Beanstalkd：`pda/pheanstalk ^7.0|^8.0`
- Redis：`predis/predis ~3.0` 或 phpredis PHP 擴充功能
- [MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/queues/)：`mongodb/laravel-mongodb`

</div>

<a name="creating-jobs"></a>
## 建立任務

<a name="generating-job-classes"></a>
### 產生任務類別

依預設，您應用程式中所有可排入佇列的任務都儲存在 `app/Jobs` 目錄中。如果 `app/Jobs` 目錄不存在，當您執行 `make:job` Artisan 指令時就會自動建立它：

```shell
php artisan make:job ProcessPodcast
```

產生的類別會實作 `Illuminate\Contracts\Queue\ShouldQueue` 介面，向 Laravel 指出該任務應該被推入佇列以非同步執行。

> [!NOTE]
> 任務的存根可以透過[存根發佈](/docs/{{version}}/artisan#stub-customization)來自訂。

<a name="class-structure"></a>
### 類別結構

任務類別非常簡單，通常只包含一個 `handle` 方法，會在佇列處理該任務時被叫用。讓我們從一個範例任務類別開始看起。在這個範例中，我們假設自己經營一個 podcast 發佈服務，需要在已上傳的 podcast 檔案發佈前先進行處理：

```php
<?php

namespace App\Jobs;

use App\Models\Podcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public Podcast $podcast,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(AudioProcessor $processor): void
    {
        // Process uploaded podcast...
    }
}
```

在這個範例中，請注意我們能夠將 [Eloquent 模型](/docs/{{version}}/eloquent) 直接傳入佇列任務的建構函式。由於任務使用了 `Queueable` trait，Eloquent 模型及其已載入的關聯會在任務處理時被妥善地序列化與反序列化。

如果您的佇列任務在其建構函式中接受 Eloquent 模型，只有該模型的識別碼會被序列化到佇列上。當任務實際處理時，佇列系統會自動從資料庫重新取回完整的模型執行個體及其已載入的關聯。這種模型序列化方式可讓傳送給佇列驅動程式的任務酬載小得多。

<a name="handle-method-dependency-injection"></a>
#### `handle` 方法相依性注入

`handle` 方法會在佇列處理該任務時被叫用。請注意，我們可以在任務的 `handle` 方法上以型別提示宣告相依性。Laravel [服務容器](/docs/{{version}}/container) 會自動注入這些相依性。

如果您想完全控制容器如何將相依性注入 `handle` 方法，您可以使用容器的 `bindMethod` 方法。`bindMethod` 方法接受一個回呼，該回呼會收到任務與容器。在回呼中，您可以自由地以任何方式叫用 `handle` 方法。通常，您應該在 `App\Providers\AppServiceProvider` [服務提供者](/docs/{{version}}/providers) 的 `boot` 方法中呼叫此方法：

```php
use App\Jobs\ProcessPodcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Foundation\Application;

$this->app->bindMethod([ProcessPodcast::class, 'handle'], function (ProcessPodcast $job, Application $app) {
    return $job->handle($app->make(AudioProcessor::class));
});
```

> [!WARNING]
> 二進位資料（例如原始圖片內容）在傳給佇列任務之前，應先透過 `base64_encode` 函式處理。否則，任務在放入佇列時可能無法正確序列化為 JSON。

<a name="handling-relationships"></a>
#### 佇列任務的關聯

由於所有已載入的 Eloquent 模型關聯在任務排入佇列時也會被序列化，因此序列化後的任務字串有時可能會相當大。此外，當任務被反序列化並從資料庫重新取回模型關聯時，這些關聯會被完整取回。任務排入佇列過程中、模型被序列化之前所套用的任何關聯限制，在任務反序列化時都不會套用。因此，如果您想只處理某個關聯的子集，您應該在佇列任務內重新限制該關聯。

或者，為了防止關聯被序列化，您可以在設定屬性值時於模型上呼叫 `withoutRelations` 方法。這個方法會回傳一個不含已載入關聯的模型執行個體：

```php
/**
 * Create a new job instance.
 */
public function __construct(
    Podcast $podcast,
) {
    $this->podcast = $podcast->withoutRelations();
}
```

如果您只需要移除特定關聯而保留其餘關聯，您可以使用 `withoutRelation` 方法：

```php
$this->podcast = $podcast->withoutRelation('comments');
```

如果您使用 [PHP 建構函式屬性提升](https://www.php.net/manual/en/language.oop5.decon.php#language.oop5.decon.constructor.promotion)，並想指出某個 Eloquent 模型不應將其關聯序列化，您可以使用 `WithoutRelations` 屬性：

```php
use Illuminate\Queue\Attributes\WithoutRelations;

/**
 * Create a new job instance.
 */
public function __construct(
    #[WithoutRelations]
    public Podcast $podcast,
) {}
```

為了方便，如果您希望所有模型在序列化時都不含關聯，您可以將 `WithoutRelations` 屬性套用到整個類別，而不必逐一套用到每個模型：

```php
<?php

namespace App\Jobs;

use App\Models\DistributionPlatform;
use App\Models\Podcast;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\WithoutRelations;

#[WithoutRelations]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public Podcast $podcast,
        public DistributionPlatform $platform,
    ) {}
}
```

如果任務收到的是 Eloquent 模型的集合或陣列，而不是單一模型，則該集合內的模型在任務被反序列化並執行時，其關聯不會被還原。這是為了避免處理大量模型的任務耗用過多資源。

<a name="unique-jobs"></a>
### 唯一任務

> [!WARNING]
> 唯一任務需要支援[鎖定](/docs/{{version}}/cache#atomic-locks)的快取驅動程式。目前，`memcached`、`redis`、`dynamodb`、`database`、`file` 與 `array` 快取驅動程式支援原子鎖定。

> [!WARNING]
> 唯一任務的限制不適用於批次內的任務。

有時，您可能想確保在任一時刻佇列上只有特定任務的一個執行個體。您可以透過在任務類別上實作 `ShouldBeUnique` 介面來達成。這個介面不需要您在類別上定義任何額外的方法：

```php
<?php

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUnique;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    // ...
}
```

在上述範例中，`UpdateSearchIndex` 任務是唯一的。因此，如果該任務的另一個執行個體已在佇列上且尚未處理完成，這個任務就不會被派送。

在某些情況下，您可能想定義一個特定的「鍵」來讓任務保持唯一，或者您可能想指定一個逾時時間，超過之後該任務就不再保持唯一。若要達成這點，您可以使用 `UniqueFor` 屬性，並在任務類別上定義 `uniqueId` 方法：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Queue\Attributes\UniqueFor;

#[UniqueFor(3600)]
class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    /**
     * The product instance.
     *
     * @var \App\Models\Product
     */
    public $product;

    /**
     * Get the unique ID for the job.
     */
    public function uniqueId(): string
    {
        return $this->product->id;
    }
}
```
在上述範例中，`UpdateSearchIndex` 任務會依產品 ID 保持唯一。因此，任何具有相同產品 ID 的新派送都會被忽略，直到既有的任務處理完成為止。此外，如果既有的任務未在一小時內處理，唯一鎖定就會被釋放，屆時便能將另一個具有相同唯一鍵的任務派送到佇列。

> [!WARNING]
> 如果您的應用程式從多部 Web 伺服器或多個容器派送任務，您應該確保所有伺服器都與同一個中央快取伺服器通訊，讓 Laravel 能準確判斷任務是否唯一。

<a name="keeping-jobs-unique-until-processing-begins"></a>
#### 讓任務保持唯一直到開始處理

依預設，唯一任務會在任務處理完成或所有重試嘗試都失敗之後才「解除鎖定」。然而，有時您會希望任務在開始處理之前就立即解除鎖定。若要達成這點，您的任務應該實作 `ShouldBeUniqueUntilProcessing` 契約，而不是 `ShouldBeUnique` 契約：

```php
<?php

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUniqueUntilProcessing;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUniqueUntilProcessing
{
    // ...
}
```

<a name="unique-job-locks"></a>
#### 唯一任務鎖定

在幕後，當 `ShouldBeUnique` 任務被派送時，Laravel 會嘗試以 `uniqueId` 鍵取得一個[鎖定](/docs/{{version}}/cache#atomic-locks)。如果該鎖定已被持有，任務就不會被派送。這個鎖定會在任務處理完成或所有重試嘗試都失敗時被釋放。依預設，Laravel 會使用預設的快取驅動程式來取得此鎖定。不過，如果您想使用其他驅動程式來取得鎖定，您可以定義一個 `uniqueVia` 方法，回傳應該使用的快取驅動程式：

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    // ...

    /**
     * Get the cache driver for the unique job lock.
     */
    public function uniqueVia(): Repository
    {
        return Cache::driver('redis');
    }
}
```

> [!NOTE]
> 如果您只是想限制任務的並行處理，請改用 [WithoutOverlapping](/docs/{{version}}/queues#preventing-job-overlaps) 任務中介層。

<a name="debounced-jobs"></a>
### 去抖任務

有時，您可能想確保當同一個任務在短時間視窗內被派送多次時，只有最新一次派送會實際執行。您可以透過在任務上加入 `DebounceFor` 屬性來達成：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\DebounceFor;

#[DebounceFor(30)]
class UpdateSearchIndex implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(public int $productId)
    {
    }

    /**
     * Get the debounce ID for the job.
     */
    public function debounceId(): string
    {
        return (string) $this->productId;
    }
}
```

在上述範例中，在 `30` 秒內為同一個產品重複派送 `UpdateSearchIndex` 會對任務進行去抖，讓只有最新一次派送會執行。

如果您想限制經常重新派送的任務最多可以被延後多久，您可以將 `maxWait` 引數提供給 `DebounceFor` 屬性：

```php
#[DebounceFor(30, maxWait: 120)]
class UpdateSearchIndex implements ShouldQueue
{
    use Queueable;

    // ...
}
```

您可以透過在任務上定義 `debounceVia` 方法來自訂用於去抖追蹤的快取存放區：

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

public function debounceVia(): Repository
{
    return Cache::driver('redis');
}
```

如果去抖任務被較新的派送取代，Laravel 會派送 `Illuminate\Queue\Events\JobDebounced` 事件，並將被取代的任務從佇列中移除。

> [!WARNING]
> 去抖任務與唯一任務互斥。使用 `DebounceFor` 屬性的任務不應實作 `ShouldBeUnique`。

> [!WARNING]
> 如果您的應用程式從多部 Web 伺服器或多個容器派送去抖任務，您應該確保所有伺服器都與同一個中央快取伺服器通訊。

<a name="encrypted-jobs"></a>
### 加密任務

Laravel 讓您可以透過[加密](/docs/{{version}}/encryption)確保任務資料的隱私與完整性。若要開始使用，只需將 `ShouldBeEncrypted` 介面加入任務類別。一旦這個介面被加入類別，Laravel 就會在將任務推入佇列之前自動加密它：

```php
<?php

use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;

class UpdateSearchIndex implements ShouldQueue, ShouldBeEncrypted
{
    // ...
}
```

<a name="job-middleware"></a>
## 任務中介層

任務中介層讓您能夠在佇列任務的執行外圍包覆自訂邏輯，減少任務本身的樣板程式碼。例如，請看以下 `handle` 方法，它利用 Laravel 的 Redis 速率限制功能，讓每五秒只允許一個任務進行處理：

```php
use Illuminate\Support\Facades\Redis;

/**
 * Execute the job.
 */
public function handle(): void
{
    Redis::throttle('key')->block(0)->allow(1)->every(5)->then(function () {
        info('Lock obtained...');

        // Handle job...
    }, function () {
        // Could not obtain lock...

        return $this->release(5);
    });
}
```

雖然這段程式碼是有效的，但 `handle` 方法的實作會變得雜亂，因為其中摻雜了 Redis 速率限制邏輯。此外，對於任何其他我們想限制速率的任務，都必須重複這段速率限制邏輯。與其在 handle 方法中直接進行速率限制，我們可以改為定義一個負責速率限制的任務中介層：

```php
<?php

namespace App\Jobs\Middleware;

use Closure;
use Illuminate\Support\Facades\Redis;

class RateLimited
{
    /**
     * Process the queued job.
     *
     * @param  \Closure(object): void  $next
     */
    public function handle(object $job, Closure $next): void
    {
        Redis::throttle('key')
            ->block(0)->allow(1)->every(5)
            ->then(function () use ($job, $next) {
                // Lock obtained...

                $next($job);
            }, function () use ($job) {
                // Could not obtain lock...

                $job->release(5);
            });
    }
}
```

如您所見，就像[路由中介層](/docs/{{version}}/middleware)一樣，任務中介層會收到正在處理的任務，以及一個應該被叫用以繼續處理該任務的回呼。

您可以使用 `make:job-middleware` Artisan 指令產生新的任務中介層類別。建立任務中介層之後，可以透過從任務的 `middleware` 方法回傳它們，將其附加到任務上。由 `make:job` Artisan 指令產生的任務並不包含這個方法，因此您需要手動將它加入您的任務類別：

```php
use App\Jobs\Middleware\RateLimited;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new RateLimited];
}
```

> [!NOTE]
> 任務中介層也可以指派給[可排入佇列的事件監聽器](/docs/{{version}}/events#queued-event-listeners)、[郵件](/docs/{{version}}/mail#queueing-mail)與[通知](/docs/{{version}}/notifications#queueing-notifications)。

<a name="rate-limiting"></a>
### 速率限制

雖然我們剛才示範了如何撰寫自己的速率限制任務中介層，但 Laravel 其實內附了一個速率限制中介層，您可以用它來限制任務的速率。就像[路由速率限制器](/docs/{{version}}/routing#defining-rate-limiters)一樣，任務速率限制器是使用 `RateLimiter` 門面的 `for` 方法來定義的。

例如，您可能希望允許使用者每小時備份一次資料，同時對付費客戶不設這種限制。若要達成這點，您可以在 `AppServiceProvider` 的 `boot` 方法中定義一個 `RateLimiter`：

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    RateLimiter::for('backups', function (object $job) {
        return $job->user->vipCustomer()
            ? Limit::none()
            : Limit::perHour(1)->by($job->user->id);
    });
}
```

在上述範例中，我們定義了每小時的速率限制；不過，您可以使用 `perMinute` 方法輕鬆定義以分鐘為單位的速率限制。此外，您可以將任何想要的值傳給速率限制的 `by` 方法；不過，這個值最常用來依客戶區分速率限制：

```php
return Limit::perMinute(50)->by($job->user->id);
```

定義好速率限制之後，您可以使用 `Illuminate\Queue\Middleware\RateLimited` 中介層將速率限制器附加到任務上。每次任務超過速率限制時，這個中介層就會依速率限制的持續時間，以適當的延遲將任務釋放回佇列：

```php
use Illuminate\Queue\Middleware\RateLimited;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new RateLimited('backups')];
}
```

將受速率限制的任務釋放回佇列，仍然會累加該任務的 `attempts` 總次數。您可能希望相應地調整任務類別上的 `Tries` 與 `MaxExceptions` 屬性。或者，您可能希望使用 [retryUntil 方法](#time-based-attempts) 來定義任務不再被嘗試為止的時間長度。

您也可以使用 `releaseAfter` 方法，指定在被釋放的任務再次被嘗試之前必須經過的秒數：

```php
/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new RateLimited('backups'))->releaseAfter(60)];
}
```

如果您不希望任務在受到速率限制時被重試，您可以使用 `dontRelease` 方法：

```php
/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new RateLimited('backups'))->dontRelease()];
}
```

<a name="rate-limiting-with-redis"></a>
#### 使用 Redis 進行速率限制

如果您使用 Redis，您可以使用 `Illuminate\Queue\Middleware\RateLimitedWithRedis` 中介層，它針對 Redis 進行了調校，比基本的速率限制中介層更有效率：

```php
use Illuminate\Queue\Middleware\RateLimitedWithRedis;

public function middleware(): array
{
    return [new RateLimitedWithRedis('backups')];
}
```

`connection` 方法可以用來指定中介層應該使用哪個 Redis 連線：

```php
return [(new RateLimitedWithRedis('backups'))->connection('limiter')];
```

<a name="preventing-job-overlaps"></a>
### 避免任務重疊

Laravel 內附一個 `Illuminate\Queue\Middleware\WithoutOverlapping` 中介層，讓您可以根據任意鍵避免任務重疊。當佇列任務正在修改一個同一時間只應由一個任務修改的資源時，這會很有幫助。

例如，讓我們假設您有一個會更新使用者信用分數的佇列任務，而您想避免同一個使用者 ID 的信用分數更新任務重疊。若要達成這點，您可以從任務的 `middleware` 方法回傳 `WithoutOverlapping` 中介層：

```php
use Illuminate\Queue\Middleware\WithoutOverlapping;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new WithoutOverlapping($this->user->id)];
}
```

將重疊的任務釋放回佇列，仍然會累加該任務的嘗試總次數。您可能希望相應地調整任務類別上的 `Tries` 與 `MaxExceptions` 屬性。例如，將 `Tries` 維持在預設的 1，就能避免任何重疊的任務稍後被重試。

任何同類型的重疊任務都會被釋放回佇列。您也可以指定在被釋放的任務再次被嘗試之前必須經過的秒數：

```php
/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->releaseAfter(60)];
}
```

如果您希望立即刪除任何重疊的任務，讓它們不會被重試，您可以使用 `dontRelease` 方法：

```php
/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->dontRelease()];
}
```

`WithoutOverlapping` 中介層是由 Laravel 的原子鎖定功能提供支援。有時，您的任務可能會意外失敗或逾時，導致鎖定未被釋放。因此，您可以使用 `expireAfter` 方法明確地定義鎖定的到期時間。例如，下列範例會指示 Laravel 在任務開始處理三分鐘後釋放 `WithoutOverlapping` 鎖定：

```php
/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->expireAfter(180)];
}
```

> [!WARNING]
> `WithoutOverlapping` 中介層需要支援[鎖定](/docs/{{version}}/cache#atomic-locks)的快取驅動程式。目前，`memcached`、`redis`、`dynamodb`、`database`、`file` 與 `array` 快取驅動程式支援原子鎖定。

<a name="sharing-lock-keys"></a>
#### 在任務類別之間共用鎖定鍵

依預設，`WithoutOverlapping` 中介層只會避免相同類別的重疊任務。因此，即使兩個不同的任務類別使用相同的鎖定鍵，它們仍可能會發生重疊。不過，您可以使用 `shared` 方法指示 Laravel 將該鍵套用到所有任務類別：

```php
use Illuminate\Queue\Middleware\WithoutOverlapping;

class ProviderIsDown
{
    // ...

    public function middleware(): array
    {
        return [
            (new WithoutOverlapping("status:{$this->provider}"))->shared(),
        ];
    }
}

class ProviderIsUp
{
    // ...

    public function middleware(): array
    {
        return [
            (new WithoutOverlapping("status:{$this->provider}"))->shared(),
        ];
    }
}
```

<a name="throttling-exceptions"></a>
### 節流例外

Laravel 內附一個 `Illuminate\Queue\Middleware\ThrottlesExceptions` 中介層，讓您可以對例外進行節流。一旦任務擲出指定數量的例外，所有後續執行該任務的嘗試都會被延後，直到指定的時間區間過去為止。這個中介層對於與不穩定第三方服務互動的任務特別有用。

例如，讓我們假設有一個與第三方 API 互動的佇列任務，而該 API 開始擲出例外。若要節流例外，您可以從任務的 `middleware` 方法回傳 `ThrottlesExceptions` 中介層。通常，這個中介層應該搭配實作[以時間為基礎的嘗試](#time-based-attempts)的任務使用：

```php
use DateTime;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new ThrottlesExceptions(10, 5 * 60)];
}

/**
 * Determine the time at which the job should timeout.
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 30);
}
```

中介層接受的第一個建構函式引數是任務在被節流之前可以擲出的例外數量，而第二個建構函式引數是在任務被節流之後、再次被嘗試之前應該經過的秒數。在上述程式碼範例中，如果任務連續擲出 10 個例外，我們會等待 5 分鐘才再次嘗試該任務，並受 30 分鐘的時間上限約束。

當任務擲出例外但尚未達到例外臨界值時，該任務通常會立即被重試。不過，您可以在將中介層附加到任務時呼叫 `backoff` 方法，指定這類任務應該延遲的分鐘數：

```php
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 5 * 60))->backoff(5)];
}
```

`backoff` 方法也接受一個會收到所擲出例外的閉包，讓延遲時間可以動態決定：

```php
use App\Exceptions\RateLimitedException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;
use Throwable;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 5 * 60))->backoff(
        fn (Throwable $throwable) => $throwable instanceof RateLimitedException
            ? $throwable->retryAfterMinutes()
            : 5
    )];
}
```

在內部，這個中介層使用 Laravel 的快取系統來實作速率限制，並以任務的類別名稱作為快取的「鍵」。您可以在將中介層附加到任務時呼叫 `by` 方法來覆寫這個鍵。如果您有多個任務與同一個第三方服務互動，並希望它們共用一個共同的節流「儲存桶」以確保遵守單一共用限制，這可能會很有用：

```php
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->by('key')];
}
```

依預設，這個中介層會節流每一個例外。您可以在將中介層附加到任務時叫用 `when` 方法來修改這個行為。這樣一來，只有提供給 `when` 方法的閉包回傳 `true` 時，該例外才會被節流：

```php
use Illuminate\Http\Client\HttpClientException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->when(
        fn (Throwable $throwable) => $throwable instanceof HttpClientException
    )];
}
```

`when` 方法會將任務釋放回佇列或擲出例外，而不同於此，`deleteWhen` 方法讓您可以在特定例外發生時將任務完全刪除：

```php
use App\Exceptions\CustomerDeletedException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(2, 10 * 60))->deleteWhen(CustomerDeletedException::class)];
}
```

如果您希望將被節流的例外回報給應用程式的例外處理常式，您可以在將中介層附加到任務時叫用 `report` 方法。您也可以選擇性地提供一個閉包給 `report` 方法，如此一來只有當該閉包回傳 `true` 時，例外才會被回報：

```php
use Illuminate\Http\Client\HttpClientException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Get the middleware the job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->report(
        fn (Throwable $throwable) => $throwable instanceof HttpClientException
    )];
}
```

<a name="throttling-exceptions-with-redis"></a>
#### 使用 Redis 節流例外

如果您使用 Redis，您可以使用 `Illuminate\Queue\Middleware\ThrottlesExceptionsWithRedis` 中介層，它針對 Redis 進行了調校，比基本的例外節流中介層更有效率：

```php
use Illuminate\Queue\Middleware\ThrottlesExceptionsWithRedis;

public function middleware(): array
{
    return [new ThrottlesExceptionsWithRedis(10, 10 * 60)];
}
```

`connection` 方法可以用來指定中介層應該使用哪個 Redis 連線：

```php
return [(new ThrottlesExceptionsWithRedis(10, 10 * 60))->connection('limiter')];
```

<a name="releasing-jobs"></a>
### 釋放任務

`Release` 中介層讓您可以在不執行任務的情況下，將任務釋放回佇列。如果給定條件評估為 `true`，`Release::when` 方法會釋放該任務；而如果條件評估為 `false`，`Release::unless` 方法則會釋放該任務：

```php
use Illuminate\Queue\Middleware\Release;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [
        Release::when($condition, releaseAfter: 60),
    ];
}
```

將任務釋放回佇列，仍然會累加該任務的嘗試總次數。您可能希望相應地調整任務類別上的 `Tries` 與 `MaxExceptions` 屬性。

您也可以將 `Closure` 傳給 `when` 與 `unless` 方法，以進行更複雜的條件評估：

```php
use Illuminate\Queue\Middleware\Release;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [
        Release::when(function (): bool {
            return ! $this->order->isPaid();
        }, releaseAfter: 60),
    ];
}
```

<a name="skipping-jobs"></a>
### 略過任務

`Skip` 中介層讓您可以指定某個任務應該被略過／刪除，而不需要修改任務的邏輯。如果給定條件評估為 `true`，`Skip::when` 方法會刪除該任務；而如果條件評估為 `false`，`Skip::unless` 方法則會刪除該任務：

```php
use Illuminate\Queue\Middleware\Skip;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [
        Skip::when($condition),
    ];
}
```

您也可以將 `Closure` 傳給 `when` 與 `unless` 方法，以進行更複雜的條件評估：

```php
use Illuminate\Queue\Middleware\Skip;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [
        Skip::when(function (): bool {
            return $this->shouldSkip();
        }),
    ];
}
```

<a name="dispatching-jobs"></a>
## 派送任務

寫好任務類別之後，您可以使用任務本身的 `dispatch` 方法來派送它。傳給 `dispatch` 方法的引數會提供給任務的建構函式：

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Store a new podcast.
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // ...

        ProcessPodcast::dispatch($podcast);

        return redirect('/podcasts');
    }
}
```

如果您想有條件地派送任務，您可以使用 `dispatchIf` 與 `dispatchUnless` 方法：

```php
ProcessPodcast::dispatchIf($accountActive, $podcast);

ProcessPodcast::dispatchUnless($accountSuspended, $podcast);
```

在新的 Laravel 應用程式中，`database` 連線被定義為預設佇列。您可以透過變更應用程式 `.env` 檔案中的 `QUEUE_CONNECTION` 環境變數，指定不同的預設佇列連線。

<a name="delayed-dispatching"></a>
### 延遲派送

如果您想指定某個任務不應立即被佇列工作者處理，您可以在派送任務時使用 `delay` 方法。例如，讓我們指定某個任務在派送後 10 分鐘才可供處理：

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Store a new podcast.
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // ...

        ProcessPodcast::dispatch($podcast)
            ->delay(now()->plus(minutes: 10));

        return redirect('/podcasts');
    }
}
```

在某些情況下，任務可能已設定預設延遲。如果您需要略過此延遲並派送任務以便立即處理，您可以使用 `withoutDelay` 方法：

```php
ProcessPodcast::dispatch($podcast)->withoutDelay();
```

> [!WARNING]
> Amazon SQS 佇列服務的最長延遲時間為 15 分鐘。

<a name="synchronous-dispatching"></a>
### 同步派送

如果您想立即（同步地）派送任務，您可以使用 `dispatchSync` 方法。使用這個方法時，任務不會被排入佇列，而是會立即在目前的處理程序中執行：

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Store a new podcast.
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatchSync($podcast);

        return redirect('/podcasts');
    }
}
```

<a name="deferred-dispatching"></a>
#### 延後派送

使用延後同步派送，您可以派送一個會在目前處理程序中處理、但在 HTTP 回應已傳送給使用者之後才執行的任務。這讓您可以同步處理「佇列」任務，而不會拖慢使用者的應用程式體驗。若要延後同步任務的執行，請將任務派送到 `deferred` 連線：

```php
RecordDelivery::dispatch($order)->onConnection('deferred');
```

`deferred` 連線也作為預設的[容錯移轉佇列](#queue-failover)。

同樣地，`background` 連線會在 HTTP 回應已傳送給使用者之後處理任務；不過，該任務是在另外啟動的 PHP 處理程序中處理，讓 PHP-FPM／應用程式工作者可以空出來處理另一個進來的 HTTP 請求：

```php
RecordDelivery::dispatch($order)->onConnection('background');
```

<a name="bulk-dispatching"></a>
### 大量派送

如果您需要一次派送許多獨立的任務，且不需要[批次](#job-batching)追蹤或回呼，您可以使用 `Bus` 門面的 `bulk` 方法。Laravel 會依任務所設定的佇列連線與佇列名稱將任務分組，並將每一組大量推送到適當的佇列：

```php
use App\Jobs\ProcessUser;
use Illuminate\Support\Facades\Bus;

Bus::bulk(
    $users->map(fn ($user) => new ProcessUser($user))
);
```

<a name="preparing-jobs-before-dispatch"></a>
### 派送前準備任務

如果任務在推入佇列之前需要準備或檢查其狀態，該任務可以實作 `Illuminate\Contracts\Queue\PreparesForDispatch` 介面。Laravel 會在派送任務之前叫用任務的 `prepareForDispatch` 方法。如果這個方法回傳 `false`，任務就不會被派送：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\PreparesForDispatch;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Support\Facades\Cache;

class SyncPodcasts implements PreparesForDispatch, ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public array $podcastIds,
    ) {}

    /**
     * Prepare the job before dispatching.
     */
    public function prepareForDispatch(): bool
    {
        return collect($this->podcastIds)
            ->reject(fn (int $id) => Cache::has("podcast-syncing:{$id}"))
            ->isNotEmpty();
    }
}
```

<a name="jobs-and-database-transactions"></a>
### 任務與資料庫交易

雖然在資料庫交易中派送任務是完全沒問題的，但您應該特別留意，確保任務實際上能夠成功執行。在交易中派送任務時，工作者可能會在父交易提交之前就處理該任務。發生這種情況時，您在資料庫交易期間對模型或資料庫記錄所做的任何更新，可能尚未反映在資料庫中。此外，在交易期間建立的任何模型或資料庫記錄，可能也還不存在於資料庫中。

幸運的是，Laravel 提供了幾種因應這個問題的方法。首先，您可以在佇列連線的設定陣列中設定 `after_commit` 連線選項：

```php
'redis' => [
    'driver' => 'redis',
    // ...
    'after_commit' => true,
],
```

當 `after_commit` 選項為 `true` 時，您可以在資料庫交易中派送任務；不過，Laravel 會等到開啟中的父資料庫交易都已提交之後，才實際派送該任務。當然，如果目前沒有開啟任何資料庫交易，任務就會立即被派送。

如果交易因為該交易期間發生的例外而回溯，則在該交易期間派送的任務將會被捨棄。

> [!NOTE]
> 將 `after_commit` 設定選項設為 `true` 也會讓任何佇列式事件監聽器、郵件、通知與廣播事件，在所有開啟中的資料庫交易提交之後才被派送。

<a name="specifying-commit-dispatch-behavior-inline"></a>
#### 內嵌指定提交派送行為

如果您沒有將 `after_commit` 佇列連線設定選項設為 `true`，您仍然可以指出某個特定任務應該在所有開啟中的資料庫交易提交之後才被派送。若要達成這點，您可以將 `afterCommit` 方法串接到您的派送操作上：

```php
use App\Jobs\ProcessPodcast;

ProcessPodcast::dispatch($podcast)->afterCommit();
```

同樣地，如果 `after_commit` 設定選項設為 `true`，您可以指出某個特定任務應該立即被派送，而不等待任何開啟中的資料庫交易提交：

```php
ProcessPodcast::dispatch($podcast)->beforeCommit();
```

<a name="job-chaining"></a>
### 任務串接

任務串接讓您可以指定一串佇列任務，在主要任務成功執行之後依序執行。如果序列中的某個任務失敗，其餘的任務就不會被執行。若要執行佇列任務鏈，您可以使用 `Bus` 門面提供的 `chain` 方法。Laravel 的命令匯流排是一個較低階的元件，佇列任務派送正是建構在它之上：

```php
use App\Jobs\OptimizePodcast;
use App\Jobs\ProcessPodcast;
use App\Jobs\ReleasePodcast;
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->dispatch();
```

除了串接任務類別執行個體之外，您也可以串接閉包：

```php
Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    function () {
        Podcast::update(/* ... */);
    },
])->dispatch();
```

> [!WARNING]
> 在任務內使用 `$this->delete()` 方法刪除任務，並不會阻止串接的任務被處理。只有在串接中的某個任務失敗時，該串接才會停止執行。

<a name="chain-connection-queue"></a>
#### 串接的連線與佇列

如果您想指定串接任務應該使用的連線與佇列，您可以使用 `onConnection` 與 `onQueue` 方法。除非佇列任務被明確指派不同的連線／佇列，否則這些方法會指定應該使用的佇列連線與佇列名稱：

```php
Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->onConnection('redis')->onQueue('podcasts')->dispatch();
```

<a name="adding-jobs-to-the-chain"></a>
#### 將任務加入串接

有時，您可能需要從串接中的另一個任務內，將任務前置或附加到現有的任務鏈。您可以使用 `prependToChain` 與 `appendToChain` 方法來達成：

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    // Prepend to the current chain, run job immediately after current job...
    $this->prependToChain(new TranscribePodcast);

    // Append to the current chain, run job at end of chain...
    $this->appendToChain(new TranscribePodcast);
}
```

<a name="chain-failures"></a>
#### 串接失敗

串接任務時，您可以使用 `catch` 方法來指定一個閉包，在串接中的某個任務失敗時被叫用。給定的回呼會收到造成任務失敗的 `Throwable` 執行個體：

```php
use Illuminate\Support\Facades\Bus;
use Throwable;

Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->catch(function (Throwable $e) {
    // A job within the chain has failed...
})->dispatch();
```

> [!WARNING]
> 由於串接回呼會被序列化，並在稍後由 Laravel 佇列執行，因此您不應在串接回呼內使用 `$this` 變數。

<a name="customizing-the-queue-and-connection"></a>
### 自訂佇列與連線

<a name="dispatching-to-a-particular-queue"></a>
#### 派送到特定佇列

透過將任務推送到不同的佇列，您可以「分類」您的佇列任務，甚至可以為指派給各個佇列的工作者數量排定優先順序。請記住，這並不會將任務推送到佇列設定檔所定義的不同佇列「連線」，而只是推送到單一連線內的特定佇列。若要指定佇列，請在派送任務時使用 `onQueue` 方法：

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Store a new podcast.
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatch($podcast)->onQueue('processing');

        return redirect('/podcasts');
    }
}
```

或者，您可以在任務的建構函式內呼叫 `onQueue` 方法來指定任務的佇列：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct()
    {
        $this->onQueue('processing');
    }
}
```

<a name="dispatching-to-a-particular-connection"></a>
#### 派送到特定連線

如果您的應用程式與多個佇列連線互動，您可以使用 `onConnection` 方法指定要將任務推送到哪個連線：

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Store a new podcast.
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatch($podcast)->onConnection('sqs');

        return redirect('/podcasts');
    }
}
```

您可以將 `onConnection` 與 `onQueue` 方法一起串接，以指定任務的連線與佇列：

```php
ProcessPodcast::dispatch($podcast)
    ->onConnection('sqs')
    ->onQueue('processing');
```

或者，您可以在任務的建構函式內呼叫 `onConnection` 方法來指定任務的連線：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct()
    {
        $this->onConnection('sqs');
    }
}
```

<a name="queue-routing"></a>
#### 佇列路由

您可以使用 `Queue` 門面的 `route` 方法，為特定任務類別定義預設的連線與佇列。當您想確保某些任務一律使用特定佇列，而不需要在任務上指定連線或佇列時，這會很有用。

除了路由特定任務類別之外，您也可以將介面、trait 或父類別傳給 `route` 方法。這樣做時，任何實作該介面、使用該 trait 或繼承該父類別的任務，都會自動使用所設定的連線與佇列。

通常，您應該在服務提供者的 `boot` 方法中呼叫 `route` 方法：

```php
use App\Concerns\RequiresVideo;
use App\Jobs\ProcessPodcast;
use App\Jobs\ProcessVideo;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Support\Facades\Queue;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Queue::route(ProcessPodcast::class, connection: 'redis', queue: 'podcasts');
    Queue::route(RequiresVideo::class, queue: 'video');
    Queue::route(ShouldBroadcast::class, queue: 'events');
}
```

當指定了連線但沒有指定佇列時，任務會被送往預設佇列：

```php
Queue::route(ProcessPodcast::class, connection: 'redis');
```

您也可以將陣列傳給 `route` 方法，一次路由多個任務類別：

```php
Queue::route([
    ProcessPodcast::class => ['redis', 'podcasts'], // Connection and queue
    ProcessVideo::class => 'videos', // Queue only (uses default connection)
]);
```

> [!NOTE]
> 佇列路由仍然可以被任務以個別任務為單位覆寫。

您可以使用 `forward` 方法將任務從一個佇列轉送到另一個佇列及／或連線。當您需要變更佇列基礎設施，而不修改個別任務或派送位置時，這會很有用：

```php
Queue::forward('reports', 'reports.fifo', 'sqs');
Queue::forward('payments', connection: 'sqs');
Queue::forward('updates', 'notifications');
```

您也可以傳入陣列，一次轉送多個佇列：

```php
Queue::forward([
    'reports' => 'reports.fifo',
    'emails' => 'emails.fifo',
], connection: 'sqs');
```

在任務上明確設定的連線優先於轉送的連線。

<a name="max-job-attempts-and-timeout"></a>
### 指定任務嘗試次數上限／逾時值

<a name="max-attempts"></a>
#### 嘗試次數上限

任務嘗試是 Laravel 佇列系統的核心概念，並支撐了許多進階功能。雖然它們一開始可能看起來令人困惑，但在修改預設設定之前，先了解它們如何運作是很重要的。

當任務被派送時，它會被推入佇列。接著工作者會取出它並嘗試執行它。這就是一次任務嘗試。

然而，一次嘗試不一定表示任務的 `handle` 方法已被執行。嘗試也可能以幾種方式被「消耗」：

<div class="content-list" markdown="1">

- 任務在執行期間遇到未處理的例外。
- 任務使用 `$this->release()` 被手動釋放回佇列。
- 像是 `WithoutOverlapping` 或 `RateLimited` 之類的中介層無法取得鎖定，因而釋放該任務。
- 任務逾時。
- 任務的 `handle` 方法執行並完成，且未擲出例外。

</div>

您大概不會希望無限期地持續嘗試某個任務。因此，Laravel 提供了各種方式來指定任務可以被嘗試多少次或多久。

> [!NOTE]
> 依預設，Laravel 只會嘗試任務一次。如果您的任務使用了像是 `WithoutOverlapping` 或 `RateLimited` 之類的中介層，或者您手動釋放任務，您可能需要透過 `tries` 選項提高允許的嘗試次數。

指定任務可被嘗試的次數上限的一種方式，是透過 Artisan 命令列上的 `--tries` 選項。這會套用到工作者處理的所有任務，除非正在處理的任務指定了它可以被嘗試的次數：

```shell
php artisan queue:work --tries=3
```

如果任務超過其嘗試次數上限，它就會被視為「失敗」的任務。有關處理失敗任務的更多資訊，請參閱[失敗任務說明文件](#dealing-with-failed-jobs)。如果將 `--tries=0` 提供給 `queue:work` 指令，任務就會無限期地重試。

您可以採取更細緻的做法，使用 `Tries` 屬性在任務類別本身定義任務可以被嘗試的次數上限。如果在任務上指定了嘗試次數上限，它會優先於命令列上提供的 `--tries` 值：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Tries;

#[Tries(5)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

如果您需要動態控制特定任務的嘗試次數上限，您可以在任務上定義 `tries` 方法：

```php
/**
 * Determine number of times the job may be attempted.
 */
public function tries(): int
{
    return 5;
}
```

<a name="time-based-attempts"></a>
#### 以時間為基礎的嘗試

除了定義任務在失敗前可以被嘗試多少次之外，您也可以定義任務不再被嘗試的時間。這讓任務可以在給定的時間範圍內被嘗試任意次數。若要定義任務不再被嘗試的時間，請在任務類別中新增 `retryUntil` 方法。這個方法應該回傳一個 `DateTime` 執行個體：

```php
use DateTime;

/**
 * Determine the time at which the job should timeout.
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 10);
}
```

如果同時定義了 `retryUntil` 與 `tries`，Laravel 會以 `retryUntil` 方法為優先。

或者，您可以使用任務類別上的 `RetryFor` 屬性定義相對的重試時間範圍：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\RetryFor;

#[RetryFor(hours: 1)]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;
}
```

第一個引數指定以秒為單位的持續時間，或者您可以傳入具名的 `minutes` 與 `hours` 引數：

```php
#[RetryFor(90)]
#[RetryFor(minutes: 10)]
#[RetryFor(hours: 4)]
#[RetryFor(hours: 1, minutes: 30)]
```

如果任務類別上定義了 `retryUntil` 方法或屬性，它會優先於 `RetryFor` 屬性。

> [!NOTE]
> 您也可以在[佇列式事件監聽器](/docs/{{version}}/events#queued-event-listeners)與[佇列式通知](/docs/{{version}}/notifications#queueing-notifications)上定義 `Tries` 或 `RetryFor` 屬性，或 `retryUntil` 方法。

<a name="max-exceptions"></a>
#### 例外次數上限

有時，您可能希望指定任務可以被嘗試許多次，但如果重試是由一定數量的未處理例外所觸發（而非直接由 `release` 方法釋放），任務就應該失敗。若要達成這點，您可以在任務類別上使用 `Tries` 與 `MaxExceptions` 屬性：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Support\Facades\Redis;

#[Tries(25)]
#[MaxExceptions(3)]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        Redis::throttle('key')->allow(10)->every(60)->then(function () {
            // Lock obtained, process the podcast...
        }, function () {
            // Unable to obtain lock...
            return $this->release(10);
        });
    }
}
```

在這個範例中，如果應用程式無法取得 Redis 鎖定，任務會被釋放十秒，並會持續重試最多 25 次。然而，如果任務擲出三個未處理的例外，該任務就會失敗。

依預設，因為工作者處理程序當掉或被終止（例如記憶體不足時）而結束的嘗試，不會計入任務的例外次數上限。如果您希望將這些嘗試也算作一次例外，您可以將 `CountCrashesAsExceptions` 屬性加入您的任務類別：

```php
use Illuminate\Queue\Attributes\CountCrashesAsExceptions;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;

#[Tries(25)]
#[MaxExceptions(3)]
#[CountCrashesAsExceptions]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

當這個屬性存在時，工作者會在任務處理期間於應用程式的快取中儲存一個標記。如果下次嘗試該任務時該標記仍然存在，先前的嘗試就會被計為一次例外。

<a name="stopping-retries-by-exception"></a>
#### 依例外停止重試

有時，某個例外表示佇列任務應該立即失敗，而不是被釋放以進行另一次嘗試。您可以在應用程式的 `bootstrap/app.php` 檔案中，使用 `dontRetry` 例外方法設定應該停止任務重試的例外類型：

```php
use App\Exceptions\InvalidPodcastSourceException;
use Illuminate\Foundation\Configuration\Exceptions;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontRetry([
        InvalidPodcastSourceException::class,
    ]);
})
```

如果您需要對何時停止重試有更多控制，您可以提供一個閉包給 `dontRetryWhen` 方法。當該閉包回傳 `true` 時，任務會被標記為失敗，且不會被重試：

```php
use App\Exceptions\PodcastProcessingException;
use Illuminate\Foundation\Configuration\Exceptions;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontRetryWhen(function (PodcastProcessingException $e) {
        return $e->reason() === 'Subscription expired';
    });
})
```

<a name="timeout"></a>
#### 逾時

通常，您大致知道自己預期佇列任務需要花多久時間。因此，Laravel 讓您可以指定一個「逾時」值。依預設，逾時值為 60 秒。如果任務的處理時間超過逾時值所指定的秒數，處理該任務的工作者就會以錯誤結束。通常，工作者會由[在伺服器上設定的處理程序管理員](#supervisor-configuration)自動重新啟動。

任務可以執行的最大秒數可以使用 Artisan 命令列上的 `--timeout` 選項來指定：

```shell
php artisan queue:work --timeout=30
```

如果任務因為持續逾時而超過其嘗試次數上限，它就會被標記為失敗。

您也可以使用任務類別上的 `Timeout` 屬性定義任務允許執行的最大秒數。如果在任務上指定了逾時，它會優先於命令列上指定的任何逾時：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Timeout;

#[Timeout(120)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

有時，IO 阻塞處理程序（例如通訊端或對外的 HTTP 連線）可能不會遵守您指定的逾時。因此，使用這些功能時，您應該一律嘗試同時透過它們的 API 指定逾時。例如，使用 [Guzzle](https://docs.guzzlephp.org) 時，您應該一律指定連線與請求的逾時值。

> [!WARNING]
> 必須安裝 [PCNTL](https://www.php.net/manual/en/book.pcntl.php) PHP 擴充功能，才能指定任務逾時。此外，任務的「逾時」值應該一律小於其[「重試間隔」](#job-expiration)值。否則，任務可能會在實際執行完成或逾時之前就被重新嘗試。當 `queue:work` 指令以 `--once` 選項叫用時，`--timeout` 選項沒有作用。

<a name="failing-on-timeout"></a>
#### 逾時時失敗

如果您想指出任務在逾時時應該被標記為[失敗](#dealing-with-failed-jobs)，您可以在任務類別上使用 `FailOnTimeout` 屬性：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\FailOnTimeout;

#[FailOnTimeout]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

> [!NOTE]
> 依預設，當任務逾時時，它會消耗一次嘗試並被釋放回佇列（如果允許重試）。不過，如果您將任務設定為逾時時失敗，它就不會被重試，不論 tries 設定的值為何。

<a name="sqs-fifo-and-fair-queues"></a>
### SQS FIFO 與公平佇列

Laravel 支援 [Amazon SQS FIFO（先進先出）](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html) 與[公平](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fair-queues.html)佇列。FIFO 佇列讓您可以依任務送出的確切順序來處理它們，同時透過訊息去重確保僅處理一次。

FIFO 佇列需要訊息群組 ID 來決定哪些任務可以並行處理。具有相同群組 ID 的任務會依序處理，而具有不同群組 ID 的訊息則可以同時處理。

Laravel 提供流暢的 `onGroup` 方法，讓您在派送任務時指定訊息群組 ID：

```php
ProcessOrder::dispatch($order)
    ->onGroup("customer-{$order->customer_id}");
```

如果您將任務派送到 SQS FIFO 佇列時沒有指定訊息群組，Laravel 會使用佇列名稱作為訊息群組 ID。

SQS FIFO 佇列支援訊息去重，以確保僅處理一次。在您的任務類別中實作 `deduplicationId` 方法，以提供自訂的去重 ID：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessSubscriptionRenewal implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Get the job's deduplication ID.
     */
    public function deduplicationId(): string
    {
        return "renewal-{$this->subscription->id}";
    }
}
```

<a name="fair-queues"></a>
#### 公平佇列

如果您使用的是 SQS 標準佇列，設定訊息群組會啟用公平佇列。換句話說，一旦您指派了群組，SQS 就會使用它們來維持各租戶／工作負載之間的公平傳遞。不需要額外的 Laravel 設定。

您也可以在任務上直接定義 `messageGroup` 方法，而不必在派送時呼叫 `onGroup`：

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessOrder implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Get the job's message group.
     */
    public function messageGroup(): string
    {
        return "customer-{$this->order->customer_id}";
    }
}
```

<a name="fifo-listeners-mail-and-notifications"></a>
#### FIFO 監聽器、郵件與通知

使用 FIFO 佇列時，您也需要在監聽器、郵件與通知上定義訊息群組。或者，您可以將這些物件的佇列執行個體派送到非 FIFO 的佇列。

若要為[佇列式事件監聽器](/docs/{{version}}/events#queued-event-listeners)定義訊息群組，請在監聽器上定義 `messageGroup` 方法。您也可以選擇性地定義 `deduplicator` 方法，它會收到事件，並應該回傳一個產生去除重複 ID 的閉包：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Closure;

class SendShipmentNotification
{
    // ...

    /**
     * Get the job's message group.
     */
    public function messageGroup(): string
    {
        return 'shipments';
    }

    /**
     * Get the job's deduplicator.
     */
    public function deduplicator(OrderShipped $event): Closure
    {
        return fn () => "shipment-notification-{$event->order->id}";
    }
}
```

當傳送將會排入 FIFO 佇列的[郵件訊息](/docs/{{version}}/mail)時，您應該在傳送時叫用 `onGroup` 方法，並可選擇性地叫用 `withDeduplicator` 方法：

```php
use App\Mail\InvoicePaid;
use Illuminate\Support\Facades\Mail;

$invoicePaid = (new InvoicePaid($invoice))
    ->onGroup('invoices')
    ->withDeduplicator(fn () => 'invoices-'.$invoice->id);

Mail::to($request->user())->send($invoicePaid);
```

當傳送將會排入 FIFO 佇列的[通知](/docs/{{version}}/notifications)時，您應該在傳送通知時叫用 `onGroup` 方法，並可選擇性地叫用 `withDeduplicator` 方法：

```php
use App\Notifications\InvoicePaid;

$invoicePaid = (new InvoicePaid($invoice))
    ->onGroup('invoices')
    ->withDeduplicator(fn () => 'invoices-'.$invoice->id);

$user->notify($invoicePaid);
```

<a name="queue-failover"></a>
### 佇列容錯移轉

`failover` 佇列驅動程式在將任務推送到佇列時提供自動容錯移轉功能。如果 `failover` 設定中的主要佇列連線因為任何原因而失敗，Laravel 會自動嘗試將任務推送到清單中下一個已設定的連線。這對於在佇列可靠性至關重要的正式環境中確保高可用性特別有用。

若要設定容錯移轉佇列連線，請指定 `failover` 驅動程式，並提供一個依序嘗試的連線名稱陣列。依預設，Laravel 會在您應用程式的 `config/queue.php` 設定檔中包含一個容錯移轉設定範例：

```php
'failover' => [
    'driver' => 'failover',
    'connections' => [
        'redis',
        'database',
        'sync',
    ],
],
```

設定好使用 `failover` 驅動程式的連線之後，您需要將該容錯移轉連線設為應用程式 `.env` 檔案中的預設佇列連線，才能使用容錯移轉功能：

```ini
QUEUE_CONNECTION=failover
```

接著，為容錯移轉連線清單中的每個連線啟動至少一個工作者：

```shell
php artisan queue:work redis
php artisan queue:work database
```

> [!NOTE]
> 您不需要為使用 `sync`、`background` 或 `deferred` 佇列驅動程式的連線執行工作者，因為這些驅動程式會在目前的 PHP 處理程序中處理任務。

當佇列連線操作失敗且容錯移轉被啟動時，Laravel 會派送 `Illuminate\Queue\Events\QueueFailedOver` 事件，讓您可以回報或記錄某個佇列連線已失敗。

> [!NOTE]
> 如果您使用 Laravel Horizon，請記住 Horizon 只管理 Redis 佇列。如果您的容錯移轉清單包含 `database`，您應該在 Horizon 之外另外執行一個一般的 `php artisan queue:work database` 處理程序。

<a name="error-handling"></a>
### 錯誤處理

如果任務在處理期間擲出例外，該任務會自動被釋放回佇列，以便再次被嘗試。任務會持續被釋放，直到已嘗試應用程式所允許的最大次數為止。嘗試次數上限是由 `queue:work` Artisan 指令所使用的 `--tries` 選項所定義。或者，嘗試次數上限也可以在任務類別本身定義。有關執行佇列工作者的更多資訊[可以在下方找到](#running-the-queue-worker)。

<a name="manually-releasing-a-job"></a>
#### 手動釋放任務

有時您可能希望手動將任務釋放回佇列，讓它可以在稍後再次被嘗試。您可以透過呼叫 `release` 方法來達成：

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    $this->release();
}
```

依預設，`release` 方法會將任務釋放回佇列以便立即處理。不過，您可以將整數或日期執行個體傳給 `release` 方法，指示佇列在經過指定的秒數之前不要讓該任務可供處理：

```php
$this->release(10);

$this->release(now()->plus(seconds: 10));
```

如果您的任務定義了[退避](#dealing-with-failed-jobs)，您可以使用 `releaseUsingBackoff` 方法，依其退避為目前嘗試指定的延遲來釋放該任務。當退避是陣列且任務已被嘗試的次數超過陣列的值數量時，會使用最後一個值。如果任務未定義退避，則會立即被釋放以便處理：

```php
use Illuminate\Queue\Attributes\Backoff;

#[Backoff([10, 30, 60])]
class CheckPaymentStatus implements ShouldQueue
{
    /**
     * Execute the job.
     */
    public function handle(): void
    {
        if ($this->payment->isPending()) {
            $this->releaseUsingBackoff();

            return;
        }

        // ...
    }
}
```

<a name="manually-failing-a-job"></a>
#### 手動讓任務失敗

有時您可能需要手動將任務標記為「失敗」。若要這麼做，您可以呼叫 `fail` 方法：

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    $this->fail();
}
```

如果您想因為自己捕捉到的例外而將任務標記為失敗，您可以將該例外傳給 `fail` 方法。或者，為了方便，您可以傳入一個字串錯誤訊息，它會自動被轉換為例外：

```php
$this->fail($exception);

$this->fail('Something went wrong.');
```

> [!NOTE]
> 有關失敗任務的更多資訊，請參閱[處理任務失敗的說明文件](#dealing-with-failed-jobs)。

<a name="fail-jobs-on-exceptions"></a>
#### 在特定例外時讓任務失敗

`FailOnException` [任務中介層](#job-middleware)讓您可以在擲出特定例外時提前中止重試。這讓您可以對暫時性的例外（例如外部 API 錯誤）進行重試，但對於持續性的例外（例如使用者的權限被撤銷）則讓任務永久失敗：

```php
<?php

namespace App\Jobs;

use App\Models\User;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\Middleware\FailOnException;
use Illuminate\Support\Facades\Http;

#[Tries(3)]
class SyncChatHistory implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public User $user,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        $this->user->authorize('sync-chat-history');

        $response = Http::throw()->get(
            "https://chat.laravel.test/?user={$this->user->uuid}"
        );

        // ...
    }

    /**
     * Get the middleware the job should pass through.
     */
    public function middleware(): array
    {
        return [
            new FailOnException([AuthorizationException::class])
        ];
    }
}
```

<a name="job-batching"></a>
## 任務批次

Laravel 的任務批次功能讓您可以輕鬆地並行執行一組任務，然後在整批任務執行完成時執行某些動作。

在開始之前，您應該建立一個資料庫遷移，以建置一個用來存放任務批次中繼資訊（例如其完成百分比）的資料表。這個遷移可以使用 `make:queue-batches-table` Artisan 指令來產生：

```shell
php artisan make:queue-batches-table

php artisan migrate
```

<a name="defining-batchable-jobs"></a>
### 定義可批次任務

若要定義可批次的任務，您應該照常[建立可排入佇列的任務](#creating-jobs)；不過，您應該將 `Illuminate\Bus\Batchable` trait 加入任務類別。這個 trait 提供對 `batch` 方法的存取，該方法可以用來取回任務目前正在其中執行的那個批次：

```php
<?php

namespace App\Jobs;

use Illuminate\Bus\Batchable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ImportCsv implements ShouldQueue
{
    use Batchable, Queueable;

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        if ($this->batch()->cancelled()) {
            // Determine if the batch has been cancelled...

            return;
        }

        // Import a portion of the CSV file...
    }
}
```

<a name="dispatching-batches"></a>
### 派送批次

若要派送一批任務，您應該使用 `Bus` 門面的 `batch` 方法。當然，批次主要是在搭配完成回呼時才有用。因此，您可以使用 `then`、`catch` 與 `finally` 方法來定義該批次的完成回呼。這些回呼在被叫用時，都會收到一個 `Illuminate\Bus\Batch` 執行個體。

執行多個佇列工作者時，批次中的任務會並行處理。因此，任務完成的順序可能與它們被加入批次的順序不同。有關如何依序執行一系列任務的資訊，請參閱我們關於[任務串接與批次](#chains-and-batches)的說明文件。

在這個範例中，我們假設要在佇列中排入一批任務，每個任務各自處理 CSV 檔案中指定數量的資料列：

```php
use App\Jobs\ImportCsv;
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;
use Throwable;

$batch = Bus::batch([
    new ImportCsv(1, 100),
    new ImportCsv(101, 200),
    new ImportCsv(201, 300),
    new ImportCsv(301, 400),
    new ImportCsv(401, 500),
])->before(function (Batch $batch) {
    // The batch has been created but no jobs have been added...
})->progress(function (Batch $batch) {
    // A single job has completed successfully...
})->then(function (Batch $batch) {
    // All jobs completed successfully...
})->catch(function (Batch $batch, Throwable $e) {
    // Batch job failure detected...
})->finally(function (Batch $batch) {
    // The batch has finished executing...
})->dispatch();

return $batch->id;
```

可以透過 `$batch->id` 屬性存取的批次 ID，可在批次派送之後用來[查詢 Laravel 命令匯流排](#inspecting-batches)，以取得關於該批次的資訊。

> [!WARNING]
> 由於批次回呼會被序列化，並在稍後由 Laravel 佇列執行，因此您不應在回呼內使用 `$this` 變數。此外，由於批次任務會被包裝在資料庫交易中，不應在任務內執行會觸發隱式提交的資料庫陳述式。

<a name="naming-batches"></a>
#### 為批次命名

有些工具（例如 [Laravel Horizon](/docs/{{version}}/horizon) 與 [Laravel Telescope](/docs/{{version}}/telescope)）在批次有命名時，可能會提供更友善的批次除錯資訊。若要為批次指派任意名稱，您可以在定義批次時呼叫 `name` 方法：

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // All jobs completed successfully...
})->name('Import CSV')->dispatch();
```

<a name="batch-connection-queue"></a>
#### 批次的連線與佇列

如果您想指定批次任務應該使用的連線與佇列，您可以使用 `onConnection` 與 `onQueue` 方法。所有批次任務都必須在同一個連線與佇列內執行：

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // All jobs completed successfully...
})->onConnection('redis')->onQueue('imports')->dispatch();
```

<a name="chains-and-batches"></a>
### 串接與批次

您可以將串接的任務放在陣列中，藉此在批次內定義一組[串接任務](#job-chaining)。例如，我們可以並行執行兩個任務鏈，並在兩個任務鏈都處理完成時執行回呼：

```php
use App\Jobs\ReleasePodcast;
use App\Jobs\SendPodcastReleaseNotification;
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;

Bus::batch([
    [
        new ReleasePodcast(1),
        new SendPodcastReleaseNotification(1),
    ],
    [
        new ReleasePodcast(2),
        new SendPodcastReleaseNotification(2),
    ],
])->then(function (Batch $batch) {
    // All jobs completed successfully...
})->dispatch();
```

反過來說，您也可以在[串接](#job-chaining)內定義批次，藉此在串接中執行多個任務批次。例如，您可以先執行一批任務來發佈多個 podcast，然後再執行一批任務來傳送發佈通知：

```php
use App\Jobs\FlushPodcastCache;
use App\Jobs\ReleasePodcast;
use App\Jobs\SendPodcastReleaseNotification;
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new FlushPodcastCache,
    Bus::batch([
        new ReleasePodcast(1),
        new ReleasePodcast(2),
    ]),
    Bus::batch([
        new SendPodcastReleaseNotification(1),
        new SendPodcastReleaseNotification(2),
    ]),
])->dispatch();
```

<a name="adding-jobs-to-batches"></a>
### 將任務加入批次

有時，從批次中的某個任務內將額外任務加入該批次可能會很有用。當您需要在一個 Web 請求期間派送數千個任務，而這可能耗時太久時，這個模式會很有用。因此，您也許會想改為派送一批初始的「載入」任務，讓它們為批次填入更多任務：

```php
$batch = Bus::batch([
    new LoadImportBatch,
    new LoadImportBatch,
    new LoadImportBatch,
])->then(function (Batch $batch) {
    // All jobs completed successfully...
})->name('Import Contacts')->dispatch();
```

在這個範例中，我們會使用 `LoadImportBatch` 任務來為批次填入額外的任務。若要達成這點，我們可以使用批次執行個體上的 `add` 方法，該執行個體可以透過任務的 `batch` 方法存取：

```php
use App\Jobs\ImportContacts;
use Illuminate\Support\Collection;

/**
 * Execute the job.
 */
public function handle(): void
{
    if ($this->batch()->cancelled()) {
        return;
    }

    $this->batch()->add(Collection::times(1000, function () {
        return new ImportContacts;
    }));
}
```

> [!WARNING]
> 您只能從屬於同一個批次的任務內，將任務加入該批次。

<a name="inspecting-batches"></a>
### 檢視批次

提供給批次完成回呼的 `Illuminate\Bus\Batch` 執行個體，有各種屬性與方法可協助您與指定的任務批次互動並檢視它：

```php
// The UUID of the batch...
$batch->id;

// The name of the batch (if applicable)...
$batch->name;

// The number of jobs assigned to the batch...
$batch->totalJobs;

// The number of jobs that have not been processed by the queue...
$batch->pendingJobs;

// The number of jobs that have failed...
$batch->failedJobs;

// The number of jobs that have been processed thus far...
$batch->processedJobs();

// The completion percentage of the batch (0-100)...
$batch->progress();

// Indicates if the batch has finished executing...
$batch->finished();

// Cancel the execution of the batch...
$batch->cancel();

// Indicates if the batch has been cancelled...
$batch->cancelled();
```

<a name="returning-batches-from-routes"></a>
#### 從路由回傳批次

所有 `Illuminate\Bus\Batch` 執行個體都可以序列化為 JSON，意思是您可以將它們直接從應用程式的其中一個路由回傳，以取得包含批次資訊（包括其完成進度）的 JSON 酬載。這讓您能夠方便地在應用程式的 UI 中顯示批次的完成進度資訊。

若要依 ID 取回批次，您可以使用 `Bus` 門面的 `findBatch` 方法：

```php
use Illuminate\Support\Facades\Bus;
use Illuminate\Support\Facades\Route;

Route::get('/batch/{batchId}', function (string $batchId) {
    return Bus::findBatch($batchId);
});
```

<a name="cancelling-batches"></a>
### 取消批次

有時您可能需要取消指定批次的執行。這可以透過呼叫 `Illuminate\Bus\Batch` 執行個體上的 `cancel` 方法來達成：

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    if ($this->user->exceedsImportLimit()) {
        $this->batch()->cancel();

        return;
    }

    if ($this->batch()->cancelled()) {
        return;
    }
}
```

如同您在前面範例中所注意到的，批次任務通常應該在繼續執行之前判斷其對應的批次是否已被取消。不過，為了方便，您可以改為將 `SkipIfBatchCancelled` [中介層](#job-middleware)指派給任務。如其名稱所示，這個中介層會指示 Laravel 在其對應批次已被取消時不處理該任務：

```php
use Illuminate\Queue\Middleware\SkipIfBatchCancelled;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [new SkipIfBatchCancelled];
}
```

<a name="batch-failures"></a>
### 批次失敗

當批次中的任務失敗時，`catch` 回呼（若有指派）會被叫用。這個回呼只會在批次中第一個失敗的任務發生時被叫用。

<a name="allowing-failures"></a>
#### 允許失敗

當批次中的某個任務失敗時，Laravel 會自動將該批次標記為「已取消」。如果您願意，您可以停用這個行為，讓任務失敗不會自動將批次標記為已取消。這可以在派送批次時呼叫 `allowFailures` 方法來達成：

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // All jobs completed successfully...
})->allowFailures()->dispatch();
```

您可以選擇性地提供一個閉包給 `allowFailures` 方法，它會在每次任務失敗時被執行：

```php
$batch = Bus::batch([
    // ...
])->allowFailures(function (Batch $batch, $exception) {
    // Handle individual job failures...
})->dispatch();
```

<a name="retrying-failed-batch-jobs"></a>
#### 重試失敗的批次任務

為了方便，Laravel 提供了一個 `queue:retry-batch` Artisan 指令，讓您可以輕鬆重試指定批次中所有失敗的任務。這個指令接受應該重試其失敗任務的批次 UUID：

```shell
php artisan queue:retry-batch 32dbc76c-4f82-4749-b610-a639fe0099b5
```

<a name="pruning-batches"></a>
### 修剪批次

如果不進行修剪，`job_batches` 資料表可能會非常快速地累積記錄。為了減緩這種情況，您應該[排程](/docs/{{version}}/scheduling) `queue:prune-batches` Artisan 指令每天執行：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches')->daily();
```

依預設，所有完成時間超過 24 小時的批次都會被修剪。您可以在呼叫指令時使用 `hours` 選項來決定批次資料要保留多久。例如，下列指令會刪除所有在超過 48 小時前完成的批次：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48')->daily();
```

有時，您的 `job_batches` 資料表可能會累積從未成功完成的批次記錄，例如其中某個任務失敗且該任務從未成功重試的批次。您可以使用 `unfinished` 選項，指示 `queue:prune-batches` 指令修剪這些未完成的批次記錄：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48 --unfinished=72')->daily();
```

同樣地，您的 `job_batches` 資料表也可能累積已取消批次的記錄。您可以使用 `cancelled` 選項，指示 `queue:prune-batches` 指令修剪這些已取消的批次記錄：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48 --cancelled=72')->daily();
```

<a name="storing-batches-in-dynamodb"></a>
### 將批次儲存在 DynamoDB

Laravel 也支援將批次中繼資訊儲存在 [DynamoDB](https://aws.amazon.com/dynamodb) 中，而不是關聯式資料庫。不過，您需要手動建立一個 DynamoDB 資料表來存放所有批次記錄。

通常，這個資料表應該命名為 `job_batches`，但您應該依據應用程式 `queue` 設定檔中的 `queue.batching.table` 設定值來命名該資料表。

<a name="dynamodb-batch-table-configuration"></a>
#### DynamoDB 批次資料表設定

`job_batches` 資料表應該有一個名為 `application` 的字串主分割區索引鍵，以及一個名為 `id` 的字串主排序索引鍵。索引鍵的 `application` 部分會包含您應用程式的名稱，該名稱由應用程式 `app` 設定檔中的 `name` 設定值所定義。由於應用程式名稱是 DynamoDB 資料表索引鍵的一部分，您可以使用同一個資料表來儲存多個 Laravel 應用程式的任務批次。

此外，如果您想利用[自動批次修剪](#pruning-batches-in-dynamodb)，您可以為資料表定義 `ttl` 屬性。

<a name="dynamodb-configuration"></a>
#### DynamoDB 設定

接著，安裝 AWS SDK，讓您的 Laravel 應用程式可以與 Amazon DynamoDB 通訊：

```shell
composer require aws/aws-sdk-php
```

然後，將 `queue.batching.driver` 設定選項的值設為 `dynamodb`。此外，您應該在 `batching` 設定陣列中定義 `key`、`secret` 與 `region` 設定選項。這些選項會用來向 AWS 進行身分驗證。使用 `dynamodb` 驅動程式時，`queue.batching.database` 設定選項並不需要：

```php
'batching' => [
    'driver' => env('QUEUE_BATCHING_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'job_batches',
],
```

<a name="pruning-batches-in-dynamodb"></a>
#### 在 DynamoDB 中修剪批次

當使用 [DynamoDB](https://aws.amazon.com/dynamodb) 儲存任務批次資訊時，通常用來修剪關聯式資料庫中所儲存批次的修剪指令將無法運作。取而代之的是，您可以使用 [DynamoDB 原生的 TTL 功能](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)來自動移除舊批次的記錄。

如果您為 DynamoDB 資料表定義了 `ttl` 屬性，您可以定義設定參數來指示 Laravel 如何修剪批次記錄。`queue.batching.ttl_attribute` 設定值定義了存放 TTL 的屬性名稱，而 `queue.batching.ttl` 設定值定義了相對於記錄最後一次更新時間，批次記錄在幾秒之後可以從 DynamoDB 資料表中移除：

```php
'batching' => [
    'driver' => env('QUEUE_BATCHING_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'job_batches',
    'ttl_attribute' => 'ttl',
    'ttl' => 60 * 60 * 24 * 7, // 7 days...
],
```

<a name="queueing-closures"></a>
## 將閉包排入佇列

除了將任務類別派送到佇列之外，您也可以派送閉包。這非常適合需要在目前請求週期之外執行的快速、簡單任務。將閉包派送到佇列時，閉包的程式碼內容會經過密碼學簽署，因此無法在傳輸途中被修改：

```php
use App\Models\Podcast;

$podcast = Podcast::find(1);

dispatch(function () use ($podcast) {
    $podcast->publish();
});
```

若要為佇列中的閉包指派名稱（可供佇列回報儀表板使用，並由 `queue:work` 指令顯示），您可以使用 `name` 方法：

```php
dispatch(function () {
    // ...
})->name('Publish Podcast');
```

使用 `catch` 方法，您可以提供一個閉包，在佇列中的閉包耗盡佇列[所設定的重試嘗試](#max-job-attempts-and-timeout)後仍未能成功完成時執行：

```php
use Throwable;

dispatch(function () use ($podcast) {
    $podcast->publish();
})->catch(function (Throwable $e) {
    // This job has failed...
});
```

> [!WARNING]
> 由於 `catch` 回呼會被序列化，並在稍後由 Laravel 佇列執行，因此您不應在 `catch` 回呼內使用 `$this` 變數。

<a name="running-the-queue-worker"></a>
## 執行佇列工作者

<a name="the-queue-work-command"></a>
### `queue:work` 指令

Laravel 內附一個 Artisan 指令，會啟動佇列工作者並在任務被推入佇列時處理新任務。您可以使用 `queue:work` Artisan 指令來執行工作者。請注意，一旦 `queue:work` 指令啟動，它就會持續執行，直到您手動停止或關閉終端機為止：

```shell
php artisan queue:work
```

> [!NOTE]
> 若要讓 `queue:work` 處理程序永久在背景執行，您應該使用像是 [Supervisor](#supervisor-configuration) 的處理程序監視器，以確保佇列工作者不會停止執行。

如果您希望指令的輸出包含已處理的任務 ID、連線名稱與佇列名稱，可以在叫用 `queue:work` 指令時加入 `-v` 旗標：

```shell
php artisan queue:work -v
```

請記住，佇列工作者是長時間存活的處理程序，會將應用程式啟動後的狀態儲存在記憶體中。因此，它們在啟動之後不會注意到程式碼庫的變更。所以，在部署過程中，請務必[重新啟動您的佇列工作者](#queue-workers-and-deployment)。此外，請記住，您的應用程式所建立或修改的任何靜態狀態，不會在任務之間自動重設。

或者，您可以執行 `queue:listen` 指令。使用 `queue:listen` 指令時，當您想重新載入更新後的程式碼或重設應用程式狀態時，不必手動重新啟動工作者；不過，這個指令的效率明顯低於 `queue:work` 指令：

```shell
php artisan queue:listen
```

<a name="running-multiple-queue-workers"></a>
#### 執行多個佇列工作者

若要將多個工作者指派給一個佇列並同時處理任務，您應該直接啟動多個 `queue:work` 處理程序。這可以在本機透過終端機中的多個分頁完成，或在生產環境中使用處理程序管理員的設定來完成。[使用 Supervisor 時](#supervisor-configuration)，您可以使用 `numprocs` 設定值。

<a name="specifying-the-connection-queue"></a>
#### 指定連線與佇列

您也可以指定工作者應該使用哪個佇列連線。傳給 `work` 指令的連線名稱應該對應到您 `config/queue.php` 設定檔中所定義的其中一個連線：

```shell
php artisan queue:work redis
```

依預設，`queue:work` 指令只會處理指定連線上預設佇列的任務。不過，您可以進一步自訂佇列工作者，讓它只處理指定連線的特定佇列。例如，如果您所有的電子郵件都在 `redis` 佇列連線的 `emails` 佇列中處理，您可以發出下列指令來啟動只處理該佇列的工作者：

```shell
php artisan queue:work redis --queue=emails
```

<a name="processing-a-specified-number-of-jobs"></a>
#### 處理指定數量的任務

`--once` 選項可以用來指示工作者只處理佇列中的單一任務：

```shell
php artisan queue:work --once
```

`--max-jobs` 選項可以用來指示工作者處理指定數量的任務後結束。這個選項搭配 [Supervisor](#supervisor-configuration) 時可能很有用，讓您的工作者在處理指定數量的任務後自動重新啟動，釋放它們可能已累積的記憶體：

```shell
php artisan queue:work --max-jobs=1000
```

<a name="processing-all-queued-jobs-then-exiting"></a>
#### 處理所有佇列任務後結束

`--stop-when-empty` 選項可以用來指示工作者處理所有任務後優雅地結束。如果您希望在佇列清空後關閉 Docker 容器，在 Docker 容器內處理 Laravel 佇列時，這個選項可能很有用：

```shell
php artisan queue:work --stop-when-empty
```

<a name="processing-jobs-for-a-given-number-of-seconds"></a>
#### 處理任務指定秒數

`--max-time` 選項可以用來指示工作者處理任務指定秒數後結束。這個選項搭配 [Supervisor](#supervisor-configuration) 時可能很有用，讓您的工作者在處理任務指定時間後自動重新啟動，釋放它們可能已累積的記憶體：

```shell
# Process jobs for one hour and then exit...
php artisan queue:work --max-time=3600
```

<a name="worker-sleep-duration"></a>
#### 工作者休眠時間

當佇列上有任務可用時，工作者會持續處理任務，任務之間沒有延遲。不過，`sleep` 選項決定了當沒有任務可用時，工作者會「休眠」幾秒。當然，在休眠期間，工作者不會處理任何新任務：

```shell
php artisan queue:work --sleep=3
```

<a name="maintenance-mode-queues"></a>
#### 維護模式與佇列

當您的應用程式處於[維護模式](/docs/{{version}}/configuration#maintenance-mode)時，不會處理任何佇列任務。一旦應用程式離開維護模式，任務就會照常繼續被處理。

若要強制佇列工作者即使在啟用維護模式時也處理任務，您可以使用 `--force` 選項：

```shell
php artisan queue:work --force
```

<a name="resource-considerations"></a>
#### 資源考量

`--memory` 選項指定工作者應該結束的記憶體上限（以 MB 為單位）。依預設，這個上限為 128 MB。您也可以指定 PHP 所設定 `memory_limit` 的百分比：

```shell
php artisan queue:work --memory=60%
```

以百分比為基礎的上限需要一個有限的 PHP `memory_limit`。如果 PHP 的記憶體上限是無限的（`-1`），請改用 MB 為單位的上限。像是 [Supervisor](#supervisor-configuration) 的處理程序監視器可以在工作者結束後自動重新啟動它。

常駐佇列工作者在處理每個任務之前不會「重新啟動」框架。因此，您應該在每個任務完成後釋放任何佔用大量資源的物件。例如，如果您正在使用 [GD 函式庫](https://www.php.net/manual/en/book.image.php)進行[圖片操作](/docs/{{version}}/images)，您應該在處理完圖片後使用 `imagedestroy` 釋放記憶體。

<a name="queue-priorities"></a>
### 佇列優先順序

有時您可能希望為佇列的處理方式排定優先順序。例如，在您的 `config/queue.php` 設定檔中，您可以將 `redis` 連線的預設 `queue` 設為 `low`。不過，有時您可能會想將任務推送到 `high` 優先順序的佇列，如下所示：

```php
dispatch((new Job)->onQueue('high'));
```

若要啟動一個會先確認所有 `high` 佇列任務都已處理完，才繼續處理 `low` 佇列中任何任務的工作者，請將以逗號分隔的佇列名稱清單傳給 `work` 指令：

```shell
php artisan queue:work --queue=high,low
```

<a name="queue-workers-and-deployment"></a>
### 佇列工作者與部署

由於佇列工作者是長時間存活的處理程序，如果沒有重新啟動，它們不會注意到您程式碼的變更。因此，部署使用佇列工作者的應用程式最簡單的方式，就是在部署過程中重新啟動工作者。您可以發出 `queue:restart` 指令來優雅地重新啟動所有工作者：

```shell
php artisan queue:restart
```

這個指令會指示所有佇列工作者在處理完目前的任務後優雅地結束，讓現有的任務不會遺失。由於佇列工作者會在 `queue:restart` 指令執行時結束，您應該執行像是 [Supervisor](#supervisor-configuration) 的處理程序管理員來自動重新啟動佇列工作者。

> [!NOTE]
> 佇列會使用[快取](/docs/{{version}}/cache)來儲存重新啟動訊號，因此在使用此功能之前，您應該確認應用程式的快取驅動程式已正確設定。

<a name="reacting-to-worker-signals"></a>
### 回應工作者訊號

當佇列工作者在處理任務時收到終止訊號（例如 `SIGQUIT`、`SIGTERM` 或 `SIGINT`），工作者會在結束之前完成目前的任務。然而，您的任務可能需要在處理程序被伺服器或容器協調器停止之前回應訊號。例如，長時間執行的匯入任務可能需要停止取得新記錄並儲存目前的進度。

若要從任務內回應工作者訊號，請實作 `Illuminate\Contracts\Queue\Interruptible` 介面，並在任務上定義 `interrupted` 方法。工作者收到的訊號編號會傳給 `interrupted` 方法：

```php
<?php

namespace App\Jobs;

use App\Models\Import;
use Illuminate\Contracts\Queue\Interruptible;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ImportProducts implements ShouldQueue, Interruptible
{
    use Queueable;

    protected bool $shouldStop = false;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public Import $import,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        foreach ($this->import->pendingRows() as $row) {
            if ($this->shouldStop) {
                break;
            }

            // Import the product row...
        }

        $this->import->saveProgress();
    }

    /**
     * Handle a signal received by the queue worker.
     */
    public function interrupted(int $signal): void
    {
        $this->shouldStop = true;
    }
}
```

只有在任務正在執行時工作者收到處理程序訊號，才會叫用 `interrupted` 方法。它不能取代[逾時](#worker-timeouts)或任務的 [`failed` 方法](#cleaning-up-after-failed-jobs)。

<a name="job-expirations-and-timeouts"></a>
### 任務到期與逾時

<a name="job-expiration"></a>
#### 任務到期

在您的 `config/queue.php` 設定檔中，每個佇列連線都定義了一個 `retry_after` 選項。這個選項指定佇列連線在重試一個正在處理的任務之前應該等待幾秒。例如，如果 `retry_after` 的值設為 `90`，而任務已處理 90 秒卻未被釋放或刪除，該任務就會被釋放回佇列。通常，您應該將 `retry_after` 值設為您的任務合理完成處理所需的最高秒數。

> [!WARNING]
> 唯一不包含 `retry_after` 值的佇列連線是 Amazon SQS。SQS 會依據在 AWS 主控台內管理的[預設可見性逾時](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html)來重試任務。

<a name="worker-timeouts"></a>
#### 工作者逾時

`queue:work` Artisan 指令提供一個 `--timeout` 選項。依預設，`--timeout` 值為 60 秒。如果任務的處理時間超過逾時值所指定的秒數，處理該任務的工作者就會以錯誤結束。通常，工作者會由[在伺服器上設定的處理程序管理器](#supervisor-configuration)自動重新啟動：

```shell
php artisan queue:work --timeout=60
```

`retry_after` 設定選項與 `--timeout` 命令列選項並不相同，但它們會共同運作，確保任務不會遺失，而且任務只會被成功處理一次。

> [!WARNING]
> `--timeout` 值應該一律比您的 `retry_after` 設定值至少短幾秒。這能確保處理凍結任務的工作者一定會在任務被重試之前被終止。如果您的 `--timeout` 選項比 `retry_after` 設定值更長，您的任務可能會被處理兩次。

<a name="pausing-and-resuming-queue-workers"></a>
### 暫停與恢復佇列工作者

有時您可能需要暫時防止佇列工作者處理新任務，而不完全停止該工作者。例如，您可能想在系統維護期間暫停任務處理。Laravel 提供 `queue:pause` 與 `queue:continue` Artisan 指令來暫停與恢復佇列工作者。

若要暫停特定佇列，請提供佇列連線名稱與佇列名稱：

```shell
php artisan queue:pause database:default
```

在這個範例中，`database` 是佇列連線名稱，而 `default` 是佇列名稱。一旦某個佇列被暫停，任何從該佇列處理任務的工作者都會繼續完成目前的任務，但在該佇列恢復之前不會再取用任何新任務。

若要暫停每個連線上每個佇列的任務處理，請使用 `--all` 選項：

```shell
php artisan queue:pause --all
```

若要恢復已暫停佇列上的任務處理，請使用 `queue:continue` 指令：

```shell
php artisan queue:continue database:default
```

若要恢復每個連線上每個佇列的任務處理，請將 `--all` 選項搭配 `queue:resume` 指令使用：

```shell
php artisan queue:resume --all
```

恢復佇列之後，工作者會立即開始處理該佇列的新任務。恢復所有佇列並不會恢復個別暫停的佇列。請注意，暫停佇列不會停止工作者處理程序本身——它只會防止工作者處理指定佇列的新任務。

<a name="worker-restart-and-pause-signals"></a>
#### 工作者重新啟動與暫停訊號

依預設，佇列工作者會在每次任務迭代時輪詢快取驅動程式，以取得重新啟動與暫停訊號。雖然這種輪詢對於回應 `queue:restart` 與 `queue:pause` 指令是不可或缺的，但它確實會帶來少許效能負擔。

如果您需要最佳化效能，且不需要這些中斷功能，您可以透過在 `Queue` 門面上呼叫 `withoutInterruptionPolling` 方法來全域停用這個輪詢。這通常應該在您的 `AppServiceProvider` 的 `boot` 方法中進行：

```php
use Illuminate\Support\Facades\Queue;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Queue::withoutInterruptionPolling();
}
```

或者，您可以透過在 `Illuminate\Queue\Worker` 類別上設定靜態的 `$restartable` 或 `$pausable` 屬性，個別停用重新啟動或暫停的輪詢：

```php
use Illuminate\Queue\Worker;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Worker::$restartable = false;
    Worker::$pausable = false;
}
```

> [!WARNING]
> 當中斷輪詢被停用時，工作者將不會回應 `queue:restart` 或 `queue:pause` 指令（取決於哪些功能被停用）。

<a name="supervisor-configuration"></a>
## Supervisor 設定

在正式環境中，您需要一種方式讓您的 `queue:work` 處理程序持續執行。`queue:work` 處理程序可能因為各種原因而停止執行，例如超出工作者逾時，或執行了 `queue:restart` 指令。

基於這個原因，您需要設定一個處理程序監視器，能夠偵測您的 `queue:work` 處理程序何時結束並自動重新啟動它們。此外，處理程序監視器還可以讓您指定想要同時執行多少個 `queue:work` 處理程序。Supervisor 是 Linux 環境中常用的處理程序監視器，我們將在下列說明文件中討論如何設定它。

<a name="installing-supervisor"></a>
#### 安裝 Supervisor

Supervisor 是 Linux 作業系統的處理程序監視器，會在您的 `queue:work` 處理程序失敗時自動重新啟動它們。若要在 Ubuntu 上安裝 Supervisor，您可以使用下列指令：

```shell
sudo apt-get install supervisor
```

> [!NOTE]
> 如果自行設定與管理 Supervisor 讓您覺得負擔沉重，不妨考慮使用 [Laravel Cloud](https://cloud.laravel.com)，它提供一個全代管平台來執行 Laravel 佇列工作者。

<a name="configuring-supervisor"></a>
#### 設定 Supervisor

Supervisor 設定檔通常儲存在 `/etc/supervisor/conf.d` 目錄中。在這個目錄內，您可以建立任意數量的設定檔，指示 supervisor 應該如何監控您的處理程序。例如，讓我們建立一個 `laravel-worker.conf` 檔案來啟動並監控 `queue:work` 處理程序：

```ini
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /home/forge/app.com/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=forge
numprocs=8
redirect_stderr=true
stdout_logfile=/home/forge/app.com/worker.log
stopwaitsecs=3600
```

在這個範例中，`numprocs` 指令會指示 Supervisor 執行八個 `queue:work` 處理程序並監控它們全部，在它們失敗時自動重新啟動。您應該變更設定中的 `command` 指令，以反映您想要的佇列連線與工作者選項。

> [!WARNING]
> 您應該確保 `stopwaitsecs` 的值大於您執行時間最長的任務所耗用的秒數。否則，Supervisor 可能會在任務處理完成之前就終止它。

<a name="starting-supervisor"></a>
#### 啟動 Supervisor

設定檔建立之後，您可以使用下列指令更新 Supervisor 設定並啟動這些處理程序：

```shell
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl start "laravel-worker:*"
```

有關 Supervisor 的更多資訊，請參閱 [Supervisor 說明文件](http://supervisord.org/index.html)。

<a name="dealing-with-failed-jobs"></a>
## 處理失敗的任務

有時您的佇列任務會失敗。別擔心，事情不總是照計畫進行！Laravel 內附一個便利的方式來[指定任務應該被嘗試的次數上限](#max-job-attempts-and-timeout)。當非同步任務超過這個嘗試次數後，它就會被插入 `failed_jobs` 資料表。[同步派送的任務](/docs/{{version}}/queues#synchronous-dispatching)若失敗，不會儲存在這個資料表中，其例外會立即由應用程式處理。

建立 `failed_jobs` 資料表的遷移通常已存在於新的 Laravel 應用程式中。不過，如果您的應用程式不包含這個資料表的遷移，您可以使用 `make:queue-failed-table` 指令來建立該遷移：

```shell
php artisan make:queue-failed-table

php artisan migrate
```

執行[佇列工作者](#running-the-queue-worker)處理程序時，您可以使用 `queue:work` 指令上的 `--tries` 選項來指定任務應該被嘗試的次數上限。如果您沒有為 `--tries` 選項指定值，任務只會被嘗試一次，或依任務類別的 `Tries` 屬性所指定的次數：

```shell
php artisan queue:work redis --tries=3
```

使用 `--backoff` 選項，您可以指定 Laravel 在重試遇到例外的任務之前應該等待幾秒。依預設，任務會立即被釋放回佇列，以便再次被嘗試：

```shell
php artisan queue:work redis --tries=3 --backoff=3
```

如果您想以個別任務為單位，設定 Laravel 在重試遇到例外的任務之前應該等待幾秒，您可以在任務類別上使用 `Backoff` 屬性：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Backoff;

#[Backoff(3)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

如果您需要更複雜的邏輯來決定任務的退避時間，您可以在任務類別上定義 `backoff` 方法：

```php
/**
 * Calculate the number of seconds to wait before retrying the job.
 */
public function backoff(): int
{
    return 3;
}
```

您可以透過定義退避值的陣列，輕鬆設定「指數型」退避。在這個範例中，第一次重試的延遲為 1 秒，第二次重試為 5 秒，第三次重試為 10 秒，如果還有剩餘的嘗試次數，之後每次重試都是 10 秒：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Backoff;

#[Backoff([1, 5, 10])]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

> [!NOTE]
> 使用 Amazon SQS 時，任務的退避時間最長可達 12 小時。

<a name="cleaning-up-after-failed-jobs"></a>
### 任務失敗後的清理

當某個任務失敗時，您可能想向使用者傳送警示，或還原該任務已部分完成的任何動作。若要達成這點，您可以在任務類別上定義 `failed` 方法。造成任務失敗的 `Throwable` 執行個體會傳給 `failed` 方法：

```php
<?php

namespace App\Jobs;

use App\Models\Podcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Throwable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new job instance.
     */
    public function __construct(
        public Podcast $podcast,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(AudioProcessor $processor): void
    {
        // Process uploaded podcast...
    }

    /**
     * Handle a job failure.
     */
    public function failed(?Throwable $exception): void
    {
        // Send user notification of failure, etc...
    }
}
```

> [!WARNING]
> 在叫用 `failed` 方法之前，會先具現化一個新的任務執行個體；因此，在 `handle` 方法內可能已發生的任何類別屬性修改都會遺失。

失敗的任務不一定是遇到未處理例外的任務。當任務已耗盡所有允許的嘗試次數時，也可能被視為失敗。這些嘗試可能以幾種方式被消耗：

<div class="content-list" markdown="1">

- 任務逾時。
- 任務在執行期間遇到未處理的例外。
- 任務被手動或由中介層釋放回佇列。

</div>

如果最後一次嘗試因為任務執行期間擲出的例外而失敗，該例外會被傳給任務的 `failed` 方法。不過，如果任務因為已達到允許的嘗試次數上限而失敗，`$exception` 會是 `Illuminate\Queue\MaxAttemptsExceededException` 的執行個體。同樣地，如果任務因為超過所設定的逾時而失敗，`$exception` 會是 `Illuminate\Queue\TimeoutExceededException` 的執行個體。

<a name="retrying-failed-jobs"></a>
### 重試失敗的任務

若要檢視已插入 `failed_jobs` 資料表的所有失敗任務，您可以使用 `queue:failed` Artisan 指令：

```shell
php artisan queue:failed
```

`queue:failed` 指令會列出任務 ID、連線、佇列、失敗時間以及關於該任務的其他資訊。任務 ID 可以用來重試該失敗的任務。例如，若要重試 ID 為 `ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece` 的失敗任務，請發出下列指令：

```shell
php artisan queue:retry ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece
```

如有需要，您可以將多個 ID 傳給該指令：

```shell
php artisan queue:retry ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece 91401d2c-0784-4f43-824c-34f94a33c24d
```

您也可以重試特定佇列的所有失敗任務：

```shell
php artisan queue:retry --queue=name
```

若要重試您所有的失敗任務，請執行 `queue:retry` 指令並將 `all` 作為 ID 傳入：

```shell
php artisan queue:retry all
```

如果您想刪除某個失敗的任務，您可以使用 `queue:forget` 指令：

```shell
php artisan queue:forget 91401d2c-0784-4f43-824c-34f94a33c24d
```

> [!NOTE]
> 使用 [Horizon](/docs/{{version}}/horizon) 時，您應該使用 `horizon:forget` 指令來刪除失敗的任務，而不是 `queue:forget` 指令。

若要從 `failed_jobs` 資料表刪除您所有的失敗任務，您可以使用 `queue:flush` 指令：

```shell
php artisan queue:flush
```

`queue:flush` 指令會從您的佇列中移除所有失敗任務記錄，不論該失敗任務有多舊。您可以使用 `--hours` 選項，只刪除在指定小時數之前或更早失敗的任務：

```shell
php artisan queue:flush --hours=48
```

<a name="ignoring-missing-models"></a>
### 忽略遺失的模型

將 Eloquent 模型注入任務時，該模型會在放入佇列之前自動被序列化，並在任務處理時從資料庫重新取回。不過，如果模型在任務等待工作者處理期間已被刪除，您的任務可能會以 `ModelNotFoundException` 失敗。

為了方便，您可以選擇在任務類別上使用 `DeleteWhenMissingModels` 屬性，自動刪除模型遺失的任務。當這個屬性存在時，Laravel 會悄悄地捨棄該任務，而不引發例外：

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\DeleteWhenMissingModels;

#[DeleteWhenMissingModels]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

<a name="pruning-failed-jobs"></a>
### 修剪失敗的任務

您可以透過叫用 `queue:prune-failed` Artisan 指令來修剪應用程式 `failed_jobs` 資料表中的記錄：

```shell
php artisan queue:prune-failed
```

依預設，所有超過 24 小時的失敗任務記錄都會被修剪。如果您將 `--hours` 選項提供給該指令，則只會保留在最近 N 小時內插入的失敗任務記錄。例如，下列指令會刪除所有在超過 48 小時前插入的失敗任務記錄：

```shell
php artisan queue:prune-failed --hours=48
```

<a name="storing-failed-jobs-in-dynamodb"></a>
### 將失敗的任務儲存在 DynamoDB

Laravel 也支援將您的失敗任務記錄儲存在 [DynamoDB](https://aws.amazon.com/dynamodb) 中，而不是關聯式資料庫資料表。不過，您必須手動建立一個 DynamoDB 資料表來存放所有失敗任務記錄。通常，這個資料表應該命名為 `failed_jobs`，但您應該依據應用程式 `queue` 設定檔中的 `queue.failed.table` 設定值來命名該資料表。

`failed_jobs` 資料表應該有一個名為 `application` 的字串主分割區索引鍵，以及一個名為 `uuid` 的字串主排序索引鍵。索引鍵的 `application` 部分會包含您應用程式的名稱，該名稱由應用程式 `app` 設定檔中的 `name` 設定值所定義。由於應用程式名稱是 DynamoDB 資料表索引鍵的一部分，您可以使用同一個資料表來儲存多個 Laravel 應用程式的失敗任務。

此外，請確保您已安裝 AWS SDK，讓您的 Laravel 應用程式可以與 Amazon DynamoDB 通訊：

```shell
composer require aws/aws-sdk-php
```

接著，將 `queue.failed.driver` 設定選項的值設為 `dynamodb`。此外，您應該在失敗任務設定陣列中定義 `key`、`secret` 與 `region` 設定選項。這些選項會用來向 AWS 進行身分驗證。使用 `dynamodb` 驅動程式時，`queue.failed.database` 設定選項並不需要：

```php
'failed' => [
    'driver' => env('QUEUE_FAILED_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'failed_jobs',
],
```

<a name="disabling-failed-job-storage"></a>
### 停用失敗任務儲存

您可以將 `queue.failed.driver` 設定選項的值設為 `null`，指示 Laravel 捨棄失敗任務而不儲存它們。通常，這可以透過 `QUEUE_FAILED_DRIVER` 環境變數來達成：

```ini
QUEUE_FAILED_DRIVER=null
```

<a name="failed-job-events"></a>
### 失敗任務事件

如果您想註冊一個會在任務失敗時被叫用的事件監聽器，您可以使用 `Queue` 門面的 `failing` 方法。例如，我們可以在 Laravel 內附的 `AppServiceProvider` 的 `boot` 方法中，將閉包附加到這個事件：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Queue;
use Illuminate\Support\ServiceProvider;
use Illuminate\Queue\Events\JobFailed;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Queue::failing(function (JobFailed $event) {
            // $event->connectionName
            // $event->job
            // $event->exception
        });
    }
}
```

<a name="clearing-jobs-from-queues"></a>
## 從佇列清除任務

> [!NOTE]
> 使用 [Horizon](/docs/{{version}}/horizon) 時，您應該使用 `horizon:clear` 指令來從佇列清除任務，而不是 `queue:clear` 指令。

如果您想從預設連線的預設佇列中刪除所有任務，您可以使用 `queue:clear` Artisan 指令來完成：

```shell
php artisan queue:clear
```

您也可以提供 `connection` 引數與 `queue` 選項，以從特定連線與佇列刪除任務：

```shell
php artisan queue:clear redis --queue=emails
```

> [!WARNING]
> 從佇列清除任務僅適用於 SQS、Redis 與 database 佇列驅動程式。此外，SQS 的訊息刪除程序最長需要 60 秒，因此您在清除佇列後 60 秒內送至 SQS 佇列的任務，也可能被一併刪除。

<a name="monitoring-your-queues"></a>
## 監控您的佇列

如果您的佇列突然湧入大量任務，它可能會不堪負荷，導致任務需要等待很長時間才能完成。如果您願意，Laravel 可以在佇列任務數量超過指定臨界值時警示您。

若要開始使用，您應該將 `queue:monitor` 指令[安排為每分鐘執行](/docs/{{version}}/scheduling)。這個指令接受您希望監控的佇列名稱，以及您想要的任務數量臨界值：

```shell
php artisan queue:monitor redis:default,redis:deployments --max=100
```

僅排程這個指令還不足以觸發通知來警示您佇列處於不堪負荷的狀態。當該指令遇到任務數量超過您臨界值的佇列時，會派送一個 `Illuminate\Queue\Events\QueueBusy` 事件。您可以在應用程式的 `AppServiceProvider` 中監聽這個事件，以便向您或您的開發團隊傳送通知：

```php
use App\Notifications\QueueHasLongWaitTime;
use Illuminate\Queue\Events\QueueBusy;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(function (QueueBusy $event) {
        Notification::route('mail', 'dev@example.com')
            ->notify(new QueueHasLongWaitTime(
                $event->connectionName,
                $event->queue,
                $event->size
            ));
    });
}
```

<a name="testing"></a>
## 測試

測試會派送任務的程式碼時，您可能希望指示 Laravel 不要實際執行任務本身，因為任務的程式碼可以直接且獨立於派送它的程式碼之外進行測試。當然，若要測試任務本身，您可以在測試中具現化任務執行個體並直接叫用 `handle` 方法。

您可以使用 `Queue` 門面的 `fake` 方法，防止佇列任務實際被推入佇列。在呼叫 `Queue` 門面的 `fake` 方法之後，您便可以斷言應用程式嘗試將任務推入佇列：

```php tab=Pest
<?php

use App\Jobs\AnotherJob;
use App\Jobs\ShipOrder;
use Illuminate\Support\Facades\Queue;

test('orders can be shipped', function () {
    Queue::fake();

    // Perform order shipping...

    // Assert that no jobs were pushed...
    Queue::assertNothingPushed();

    // Assert a job was pushed to a given queue...
    Queue::assertPushedOn('queue-name', ShipOrder::class);

    // Assert a job was pushed
    Queue::assertPushed(ShipOrder::class);

    // Assert a job was pushed exactly once...
    Queue::assertPushedOnce(ShipOrder::class);

    // Assert a job was pushed twice...
    Queue::assertPushedTimes(ShipOrder::class, 2);

    // Assert a job was not pushed...
    Queue::assertNotPushed(AnotherJob::class);

    // Assert that a closure was pushed to the queue...
    Queue::assertClosurePushed();

    // Assert that a closure was not pushed...
    Queue::assertClosureNotPushed();

    // Assert the total number of jobs that were pushed...
    Queue::assertCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Jobs\AnotherJob;
use App\Jobs\ShipOrder;
use Illuminate\Support\Facades\Queue;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Queue::fake();

        // Perform order shipping...

        // Assert that no jobs were pushed...
        Queue::assertNothingPushed();

        // Assert a job was pushed to a given queue...
        Queue::assertPushedOn('queue-name', ShipOrder::class);

        // Assert a job was pushed
        Queue::assertPushed(ShipOrder::class);

        // Assert a job was pushed exactly once...
        Queue::assertPushedOnce(ShipOrder::class);

        // Assert a job was pushed twice...
        Queue::assertPushedTimes(ShipOrder::class, 2);

        // Assert a job was not pushed...
        Queue::assertNotPushed(AnotherJob::class);

        // Assert that a closure was pushed to the queue...
        Queue::assertClosurePushed();

        // Assert that a closure was not pushed...
        Queue::assertClosureNotPushed();

        // Assert the total number of jobs that were pushed...
        Queue::assertCount(3);
    }
}
```

您可以將閉包傳給 `assertPushed`、`assertNotPushed`、`assertClosurePushed` 或 `assertClosureNotPushed` 方法，以斷言被推入的任務通過了給定的「真值測試」。如果至少有一個被推入的任務通過該真值測試，則斷言就會成功：

```php
use Illuminate\Queue\CallQueuedClosure;

Queue::assertPushed(function (ShipOrder $job) use ($order) {
    return $job->order->id === $order->id;
});

Queue::assertClosurePushed(function (CallQueuedClosure $job) {
    return $job->name === 'validate-order';
});
```

或者，您可以將預期屬性值的陣列作為第二個引數傳給 `assertPushed` 或 `assertNotPushed`，或作為第三個引數傳給 `assertPushedOn`：

```php
Queue::assertPushed(ShipOrder::class, ['order' => $order]);

Queue::assertPushedOn('shipping', ShipOrder::class, ['order' => $order]);
```

所有指定的屬性都必須相符。值的比較使用嚴格相等，而 Eloquent 模型則使用其 `is` 方法進行比較。`Bus` 門面的 `assertDispatched`、`assertNotDispatched`、`assertDispatchedSync` 與 `assertDispatchedAfterResponse` 方法也接受預期屬性值的陣列作為第二個引數。

<a name="faking-a-subset-of-jobs"></a>
### 模擬部分任務

如果您只需要模擬特定任務，而允許其他任務正常執行，您可以將應該模擬的任務類別名稱傳給 `fake` 方法：

```php tab=Pest
test('orders can be shipped', function () {
    Queue::fake([
        ShipOrder::class,
    ]);

    // Perform order shipping...

    // Assert a job was pushed twice...
    Queue::assertPushedTimes(ShipOrder::class, 2);
});
```

```php tab=PHPUnit
public function test_orders_can_be_shipped(): void
{
    Queue::fake([
        ShipOrder::class,
    ]);

    // Perform order shipping...

    // Assert a job was pushed twice...
    Queue::assertPushedTimes(ShipOrder::class, 2);
}
```

您可以使用 `except` 方法模擬所有任務，但排除一組指定的任務：

```php
Queue::fake()->except([
    ShipOrder::class,
]);
```

<a name="testing-job-chains"></a>
### 測試任務鏈

若要測試任務鏈，您需要使用 `Bus` 門面的模擬功能。`Bus` 門面的 `assertChained` 方法可以用來斷言某個[任務鏈](/docs/{{version}}/queues#job-chaining)已被派送。`assertChained` 方法接受串接任務的陣列作為第一個引數：

```php
use App\Jobs\RecordShipment;
use App\Jobs\ShipOrder;
use App\Jobs\UpdateInventory;
use Illuminate\Support\Facades\Bus;

Bus::fake();

// ...

Bus::assertChained([
    ShipOrder::class,
    RecordShipment::class,
    UpdateInventory::class
]);
```

如同您在上述範例中所見，串接任務的陣列可以是任務類別名稱的陣列。不過，您也可以提供實際任務執行個體的陣列。這樣做時，Laravel 會確保這些任務執行個體與應用程式所派送的串接任務屬於相同類別，並具有相同的屬性值：

```php
Bus::assertChained([
    new ShipOrder,
    new RecordShipment,
    new UpdateInventory,
]);
```

您可以使用 `assertDispatchedWithoutChain` 方法來斷言某個任務在沒有任務鏈的情況下被推入：

```php
Bus::assertDispatchedWithoutChain(ShipOrder::class);
```

<a name="testing-chain-modifications"></a>
#### 測試串接修改

如果串接中的某個任務[將任務前置或附加到現有的串接](#adding-jobs-to-the-chain)，您可以使用該任務的 `assertHasChain` 方法來斷言該任務具有預期的剩餘任務串接：

```php
$job = new ProcessPodcast;

$job->handle();

$job->assertHasChain([
    new TranscribePodcast,
    new OptimizePodcast,
    new ReleasePodcast,
]);
```

`assertDoesntHaveChain` 方法可以用來斷言該任務的剩餘串接為空：

```php
$job->assertDoesntHaveChain();
```

<a name="testing-chained-batches"></a>
#### 測試串接的批次

如果您的任務鏈[包含一批任務](#chains-and-batches)，您可以在串接斷言中插入一個 `Bus::chainedBatch` 定義，以斷言串接的批次符合您的預期：

```php
use App\Jobs\ShipOrder;
use App\Jobs\UpdateInventory;
use Illuminate\Bus\PendingBatch;
use Illuminate\Support\Facades\Bus;

Bus::assertChained([
    new ShipOrder,
    Bus::chainedBatch(function (PendingBatch $batch) {
        return $batch->jobs->count() === 3;
    }),
    new UpdateInventory,
]);
```

<a name="testing-job-batches"></a>
### 測試任務批次

`Bus` 門面的 `assertBatched` 方法可以用來斷言某個[任務批次](/docs/{{version}}/queues#job-batching)已被派送。提供給 `assertBatched` 方法的閉包會收到一個 `Illuminate\Bus\PendingBatch` 執行個體，該執行個體可以用來檢視批次內的任務：

```php
use Illuminate\Bus\PendingBatch;
use Illuminate\Support\Facades\Bus;

Bus::fake();

// ...

Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->name == 'Import CSV' &&
           $batch->jobs->count() === 10;
});
```

`hasJobs` 方法可以用在待處理批次上，以確認該批次包含預期的任務。這個方法接受任務執行個體、類別名稱或閉包的陣列：

```php
Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->hasJobs([
        new ProcessCsvRow(row: 1),
        new ProcessCsvRow(row: 2),
        new ProcessCsvRow(row: 3),
    ]);
});
```

使用閉包時，該閉包會收到任務執行個體。預期的任務類型會從閉包的型別提示推斷：

```php
Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->hasJobs([
        fn (ProcessCsvRow $job) => $job->row === 1,
        fn (ProcessCsvRow $job) => $job->row === 2,
        fn (ProcessCsvRow $job) => $job->row === 3,
    ]);
});
```

如果您只需要斷言某個指定任務是在批次內被派送，您可以使用 `assertBatchedJob` 方法。這個方法會搜尋每個已派送批次中的任務，包括串接中的任務。就像 `assertDispatched` 方法一樣，您可以傳入整數以斷言該任務被批次處理指定次數、傳入預期屬性值的陣列，或傳入一個會收到任務執行個體的閉包：

```php
Bus::assertBatchedJob(ProcessCsvRow::class, 3);

Bus::assertBatchedJob(ProcessCsvRow::class, ['row' => 1]);

Bus::assertBatchedJob(fn (ProcessCsvRow $job) => $job->row === 2);
```

您可以使用 `assertBatchCount` 方法來斷言指定數量的批次已被派送：

```php
Bus::assertBatchCount(3);
```

您可以使用 `assertNothingBatched` 來斷言沒有任何批次被派送：

```php
Bus::assertNothingBatched();
```

<a name="testing-job-batch-interaction"></a>
#### 測試任務／批次互動

此外，您有時可能需要測試個別任務與其底層批次的互動。例如，您可能需要測試某個任務是否取消了其批次的後續處理。若要達成這點，您需要透過 `withFakeBatch` 方法為該任務指派一個模擬批次。`withFakeBatch` 方法會回傳一個包含任務執行個體與模擬批次的元組：

```php
[$job, $batch] = (new ShipOrder)->withFakeBatch();

$job->handle();

$this->assertTrue($batch->cancelled());
$this->assertEmpty($batch->added);
```

<a name="testing-job-queue-interactions"></a>
### 測試任務／佇列互動

有時，您可能需要測試佇列任務[將自己釋放回佇列](#manually-releasing-a-job)。或者，您可能需要測試任務將自己刪除。您可以具現化該任務並叫用 `withFakeQueueInteractions` 方法來測試這些佇列互動。

一旦任務的佇列互動已被模擬，您可以在該任務上叫用 `handle` 方法。叫用該任務之後，便有各種斷言方法可用來驗證任務的佇列互動：

```php
use App\Exceptions\CorruptedAudioException;
use App\Jobs\ProcessPodcast;

$job = (new ProcessPodcast)->withFakeQueueInteractions();

$job->handle();

$job->assertReleased(delay: 30);
$job->assertDeleted();
$job->assertNotDeleted();
$job->assertFailed();
$job->assertFailedWith(CorruptedAudioException::class);
$job->assertNotFailed();
```

<a name="job-events"></a>
## 任務事件

使用 `Queue` [門面](/docs/{{version}}/facades)上的 `before` 與 `after` 方法，您可以指定在佇列任務被處理之前或之後執行的回呼。這些回呼是執行額外日誌記錄或為儀表板累計統計資料的絕佳機會。通常，您應該從[服務提供者](/docs/{{version}}/providers)的 `boot` 方法呼叫這些方法。例如，我們可以使用 Laravel 內附的 `AppServiceProvider`：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Queue;
use Illuminate\Support\ServiceProvider;
use Illuminate\Queue\Events\JobProcessed;
use Illuminate\Queue\Events\JobProcessing;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Queue::before(function (JobProcessing $event) {
            // $event->connectionName
            // $event->job
            // $event->job->payload()
        });

        Queue::after(function (JobProcessed $event) {
            // $event->connectionName
            // $event->job
            // $event->job->payload()
        });
    }
}
```

使用 `Queue` [門面](/docs/{{version}}/facades)上的 `looping` 方法，您可以指定在工作者嘗試從佇列取得任務之前執行的回呼。例如，您可能會註冊一個閉包，用來回溯先前失敗的任務所遺留下來的任何交易：

```php
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;

Queue::looping(function () {
    while (DB::transactionLevel() > 0) {
        DB::rollBack();
    }
});
```

當佇列工作者無法從佇列取得任務時，Laravel 也會派送一個 `Illuminate\Queue\Events\WorkerIdle` 事件：

```php
use Illuminate\Queue\Events\WorkerIdle;
use Illuminate\Support\Facades\Event;

Event::listen(function (WorkerIdle $event) {
    // $event->connectionName
    // $event->queue
    // $event->workerOptions
});
```
