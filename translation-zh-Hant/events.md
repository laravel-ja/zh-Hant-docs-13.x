# 事件

- [簡介](#introduction)
- [產生事件與監聽器](#generating-events-and-listeners)
- [註冊事件與監聽器](#registering-events-and-listeners)
    - [事件探索](#event-discovery)
    - [手動註冊事件](#manually-registering-events)
    - [閉包監聽器](#closure-listeners)
- [定義事件](#defining-events)
- [定義監聽器](#defining-listeners)
- [佇列事件監聽器](#queued-event-listeners)
    - [手動與佇列互動](#manually-interacting-with-the-queue)
    - [佇列事件監聽器與資料庫交易](#queued-event-listeners-and-database-transactions)
    - [佇列監聽器中介層](#queued-listener-middleware)
    - [加密的佇列監聽器](#encrypted-queued-listeners)
    - [唯一事件監聽器](#unique-event-listeners)
        - [讓監聽器在開始處理前保持唯一](#keeping-listeners-unique-until-processing-begins)
        - [唯一監聽器鎖定](#unique-listener-locks)
    - [去抖事件監聽器](#debounced-event-listeners)
    - [處理失敗的任務](#handling-failed-jobs)
- [派送事件](#dispatching-events)
    - [在資料庫交易之後派送事件](#dispatching-events-after-database-transactions)
    - [延後事件](#deferring-events)
- [事件訂閱者](#event-subscribers)
    - [撰寫事件訂閱者](#writing-event-subscribers)
    - [註冊事件訂閱者](#registering-event-subscribers)
- [測試](#testing)
    - [模擬部分事件](#faking-a-subset-of-events)
    - [限定範圍的事件模擬](#scoped-event-fakes)

<a name="introduction"></a>
## 簡介

Laravel 的事件提供了簡單的觀察者模式實作，讓您可以訂閱並監聽應用程式內發生的各種事件。事件類別通常儲存在 `app/Events` 目錄中，而它們的監聽器則儲存在 `app/Listeners` 中。如果您在應用程式中看不到這些目錄，請別擔心，當您使用 Artisan 主控台指令產生事件與監聽器時，系統就會為您建立這些目錄。

事件是將應用程式各個面向解耦的絕佳方式，因為單一事件可以擁有多個彼此互不依賴的監聽器。例如，每當訂單出貨時，您可能希望傳送 Slack 通知給您的使用者。您無須將訂單處理程式碼與 Slack 通知程式碼緊密耦合，只要觸發一個 `App\Events\OrderShipped` 事件，監聽器便會接收該事件並用它來派送 Slack 通知。

<a name="generating-events-and-listeners"></a>
## 產生事件與監聽器

若要快速產生事件與監聽器，您可以使用 `make:event` 與 `make:listener` Artisan 指令：

```shell
php artisan make:event PodcastProcessed

php artisan make:listener SendPodcastNotification --event=PodcastProcessed
```

為了方便起見，您也可以在不帶任何額外引數的情況下呼叫 `make:event` 與 `make:listener` Artisan 指令。這麼做時，Laravel 會自動提示您輸入類別名稱；在建立監聽器時，也會提示您輸入它應該監聽的事件：

```shell
php artisan make:event

php artisan make:listener
```

<a name="registering-events-and-listeners"></a>
## 註冊事件與監聽器

<a name="event-discovery"></a>
### 事件探索

根據預設，Laravel 會掃描您應用程式的 `Listeners` 目錄，自動尋找並註冊您的事件監聽器。當 Laravel 找到任何以 `handle` 或 `__invoke` 開頭的監聽器類別方法時，Laravel 會將這些方法註冊為事件監聽器，並對應到方法簽章中標示型別提示的事件：

```php
use App\Events\PodcastProcessed;

class SendPodcastNotification
{
    /**
     * Handle the event.
     */
    public function handle(PodcastProcessed $event): void
    {
        // ...
    }
}
```

您可以使用 PHP 的聯合型別來監聽多個事件：

```php
/**
 * Handle the event.
 */
public function handle(PodcastProcessed|PodcastPublished $event): void
{
    // ...
}
```

如果您打算將監聽器儲存在不同的目錄或多個目錄中，您可以在應用程式的 `bootstrap/app.php` 檔案中使用 `withEvents` 方法，指示 Laravel 掃描這些目錄：

```php
->withEvents(discover: [
    __DIR__.'/../app/Domain/Orders/Listeners',
])
```

您可以使用 `*` 字元作為萬用字元，掃描多個類似的目錄以尋找監聽器：

```php
->withEvents(discover: [
    __DIR__.'/../app/Domain/*/Listeners',
])
```

`event:list` 指令可用來列出應用程式內註冊的所有監聽器：

```shell
php artisan event:list
```

<a name="event-discovery-in-production"></a>
#### 正式環境中的事件探索

為了提升應用程式的速度，您應該使用 `optimize` 或 `event:cache` Artisan 指令來快取應用程式所有監聽器的資訊清單。通常，此指令應作為應用程式[部署程序](/docs/{{version}}/deployment#optimization)的一部分來執行。框架會使用此資訊清單來加速事件註冊程序。`event:clear` 指令則可用來銷毀事件快取。

<a name="dynamic-event-discovery"></a>
#### 動態事件探索

若要動態控制某個監聽器是否被探索，您可以在監聽器類別上實作 `ShouldBeDiscovered` 介面，並定義會傳回布林值的 `shouldBeDiscovered` 方法。如果該方法傳回 `false`，事件探索期間就不會註冊此監聽器：

```php
use Illuminate\Contracts\Events\ShouldBeDiscovered;

class SendPodcastNotification implements ShouldBeDiscovered
{
    /**
     * Handle the event.
     */
    public function handle(PodcastProcessed $event): void
    {
        // ...
    }

    /**
     * Determine if the listener should be discovered.
     */
    public static function shouldBeDiscovered(): bool
    {
        return app()->environment('production');
    }
}
```

<a name="manually-registering-events"></a>
### 手動註冊事件

使用 `Event` 門面，您可以在應用程式 `AppServiceProvider` 的 `boot` 方法中手動註冊事件及其對應的監聽器：

```php
use App\Domain\Orders\Events\PodcastProcessed;
use App\Domain\Orders\Listeners\SendPodcastNotification;
use Illuminate\Support\Facades\Event;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(
        PodcastProcessed::class,
        SendPodcastNotification::class,
    );
}
```

`event:list` 指令可用來列出應用程式內註冊的所有監聽器：

```shell
php artisan event:list
```

<a name="closure-listeners"></a>
### 閉包監聽器

通常，監聽器會定義為類別；不過，您也可以在應用程式 `AppServiceProvider` 的 `boot` 方法中手動註冊以閉包為基礎的事件監聽器：

```php
use App\Events\PodcastProcessed;
use Illuminate\Support\Facades\Event;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(function (PodcastProcessed $event) {
        // ...
    });
}
```

<a name="queueable-anonymous-event-listeners"></a>
#### 可排入佇列的匿名事件監聽器

註冊以閉包為基礎的事件監聽器時，您可以將監聽器閉包包裝在 `Illuminate\Events\queueable` 函式中，指示 Laravel 使用[佇列](/docs/{{version}}/queues)執行該監聽器：

```php
use App\Events\PodcastProcessed;
use function Illuminate\Events\queueable;
use Illuminate\Support\Facades\Event;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(queueable(function (PodcastProcessed $event) {
        // ...
    }));
}
```

如同佇列任務，您可以使用 `onConnection`、`onQueue` 與 `delay` 方法來自訂佇列監聽器的執行方式：

```php
Event::listen(queueable(function (PodcastProcessed $event) {
    // ...
})->onConnection('redis')->onQueue('podcasts')->delay(now()->plus(seconds: 10)));
```

如果您想要處理匿名佇列監聽器的失敗，您可以在定義 `queueable` 監聽器時，提供一個閉包給 `catch` 方法。這個閉包會接收事件執行個體，以及造成監聽器失敗的 `Throwable` 執行個體：

```php
use App\Events\PodcastProcessed;
use function Illuminate\Events\queueable;
use Illuminate\Support\Facades\Event;
use Throwable;

Event::listen(queueable(function (PodcastProcessed $event) {
    // ...
})->catch(function (PodcastProcessed $event, Throwable $e) {
    // The queued listener failed...
}));
```

<a name="wildcard-event-listeners"></a>
#### 萬用字元事件監聽器

您也可以使用 `*` 字元作為萬用字元參數來註冊監聽器，讓同一個監聽器能夠捕捉多個事件。萬用字元監聽器會將事件名稱作為第一個引數，並將完整的事件資料陣列作為第二個引數：

```php
Event::listen('event.*', function (string $eventName, array $data) {
    // ...
});
```

<a name="defining-events"></a>
## 定義事件

事件類別本質上是一個資料容器，用來保存與該事件相關的資訊。例如，假設有一個 `App\Events\OrderShipped` 事件會接收 [Eloquent ORM](/docs/{{version}}/eloquent) 物件：

```php
<?php

namespace App\Events;

use App\Models\Order;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class OrderShipped
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    /**
     * Create a new event instance.
     */
    public function __construct(
        public Order $order,
    ) {}
}
```

如您所見，這個事件類別不包含任何邏輯。它是已購買的 `App\Models\Order` 執行個體的容器。事件所使用的 `SerializesModels` trait 會在事件物件使用 PHP 的 `serialize` 函式序列化時（例如使用[佇列監聽器](#queued-event-listeners)時），妥善地序列化任何 Eloquent 模型。

<a name="defining-listeners"></a>
## 定義監聽器

接下來，讓我們看看範例事件的監聽器。事件監聽器會在其 `handle` 方法中接收事件執行個體。當以 `--event` 選項叫用 `make:listener` Artisan 指令時，它會自動匯入正確的事件類別，並在 `handle` 方法中對事件進行型別提示。在 `handle` 方法內，您可以執行任何回應此事件所需的動作：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;

class SendShipmentNotification
{
    /**
     * Create the event listener.
     */
    public function __construct() {}

    /**
     * Handle the event.
     */
    public function handle(OrderShipped $event): void
    {
        // Access the order using $event->order...
    }
}
```

> [!NOTE]
> 您的事件監聽器也可以在它們的建構子上對所需的任何相依性進行型別提示。所有事件監聽器都會透過 Laravel 的[服務容器](/docs/{{version}}/container)解析，因此相依性會自動注入。

<a name="stopping-the-propagation-of-an-event"></a>
#### 停止事件傳播

有時，您可能希望停止將事件傳播給其他監聽器。您可以從監聽器的 `handle` 方法傳回 `false` 來達成此目的。

<a name="queued-event-listeners"></a>
## 佇列事件監聽器

如果您的監聽器要執行耗時的任務（例如傳送電子郵件或發出 HTTP 請求），將監聽器排入佇列可能會很有幫助。在使用佇列監聽器之前，請務必[設定您的佇列](/docs/{{version}}/queues)，並在您的伺服器或本機開發環境中啟動佇列工作者。

若要指定監聽器應排入佇列，請將 `ShouldQueue` 介面加入監聽器類別。由 `make:listener` Artisan 指令產生的監聽器已經將此介面匯入目前的命名空間，因此您可以立即使用：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;

class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

就是這樣！現在，當此監聽器所處理的事件被派送時，事件派送器會使用 Laravel 的[佇列系統](/docs/{{version}}/queues)自動將監聽器排入佇列。如果佇列執行監聽器時沒有擲出任何例外，該佇列任務會在處理完成後自動刪除。

<a name="customizing-the-queue-connection-queue-name"></a>
#### 自訂佇列連線、名稱與延遲

如果您想要自訂事件監聽器的佇列連線、佇列名稱或佇列延遲時間，您可以在監聽器類別上使用 `Connection`、`Queue` 與 `Delay` 屬性：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Delay;
use Illuminate\Queue\Attributes\Queue;

#[Connection('sqs')]
#[Queue('listeners')]
#[Delay(60)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```
如果您想要在執行階段定義監聽器的佇列連線、佇列名稱或延遲，您可以在監聽器上定義 `viaConnection`、`viaQueue` 或 `withDelay` 方法：

```php
/**
 * Get the name of the listener's queue connection.
 */
public function viaConnection(): string
{
    return 'sqs';
}

/**
 * Get the name of the listener's queue.
 */
public function viaQueue(): string
{
    return 'listeners';
}

/**
 * Get the number of seconds before the job should be processed.
 */
public function withDelay(OrderShipped $event): int
{
    return $event->highPriority ? 0 : 60;
}
```

如果您希望所有佇列監聽器都使用相同的佇列，而不想逐一自訂每個監聽器類別，您可以改為[將 `ShouldQueue` 契約路由到佇列](/docs/{{version}}/queues#queue-routing)。

<a name="conditionally-queueing-listeners"></a>
#### 有條件地將監聽器排入佇列

有時，您可能需要根據只能在執行階段取得的資料，判斷監聽器是否應該排入佇列。為此，您可以將 `shouldQueue` 方法加入監聽器，以判斷監聽器是否應該排入佇列。如果 `shouldQueue` 方法傳回 `false`，該監聽器就不會排入佇列：

```php
<?php

namespace App\Listeners;

use App\Events\OrderCreated;
use Illuminate\Contracts\Queue\ShouldQueue;

class RewardGiftCard implements ShouldQueue
{
    /**
     * Reward a gift card to the customer.
     */
    public function handle(OrderCreated $event): void
    {
        // ...
    }

    /**
     * Determine whether the listener should be queued.
     */
    public function shouldQueue(OrderCreated $event): bool
    {
        return $event->order->subtotal >= 5000;
    }
}
```

<a name="manually-interacting-with-the-queue"></a>
### 手動與佇列互動

如果您需要手動存取監聽器基礎佇列任務的 `delete` 與 `release` 方法，您可以使用 `Illuminate\Queue\InteractsWithQueue` trait 來達成。產生的監聽器預設會匯入此 trait，並提供對這些方法的存取：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    /**
     * Handle the event.
     */
    public function handle(OrderShipped $event): void
    {
        if ($condition) {
            $this->release(30);
        }
    }
}
```

<a name="queued-event-listeners-and-database-transactions"></a>
### 佇列事件監聽器與資料庫交易

當佇列監聽器在資料庫交易內被派送時，佇列可能會在資料庫交易提交之前就處理它們。發生這種情況時，您在資料庫交易期間對模型或資料庫記錄所做的任何更新，可能尚未反映在資料庫中。此外，在交易內建立的任何模型或資料庫記錄，可能還不存在於資料庫中。如果您的監聽器相依於這些模型，處理派送佇列監聽器的任務時就可能發生非預期的錯誤。

如果您佇列連線的 `after_commit` 設定選項設為 `false`，您仍然可以在監聽器類別上實作 `ShouldQueueAfterCommit` 介面，以表示特定的佇列監聽器應在所有開啟的資料庫交易提交之後才派送：

```php
<?php

namespace App\Listeners;

use Illuminate\Contracts\Queue\ShouldQueueAfterCommit;
use Illuminate\Queue\InteractsWithQueue;

class SendShipmentNotification implements ShouldQueueAfterCommit
{
    use InteractsWithQueue;
}
```

> [!NOTE]
> 若要進一步了解如何因應這些問題，請查看關於[佇列任務與資料庫交易](/docs/{{version}}/queues#jobs-and-database-transactions)的說明文件。

<a name="queued-listener-middleware"></a>
### 佇列監聽器中介層

佇列監聽器也可以運用[任務中介層](/docs/{{version}}/queues#job-middleware)。任務中介層讓您可以將自訂邏輯包裝在佇列監聽器的執行周圍，減少監聽器本身的樣板程式碼。建立任務中介層之後，您可以從監聽器的 `middleware` 方法傳回它們，將它們附加到監聽器：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use App\Jobs\Middleware\RateLimited;
use Illuminate\Contracts\Queue\ShouldQueue;

class SendShipmentNotification implements ShouldQueue
{
    /**
     * Handle the event.
     */
    public function handle(OrderShipped $event): void
    {
        // Process the event...
    }

    /**
     * Get the middleware the listener should pass through.
     *
     * @return array<int, object>
     */
    public function middleware(OrderShipped $event): array
    {
        return [new RateLimited];
    }
}
```

<a name="encrypted-queued-listeners"></a>
#### 加密的佇列監聽器

Laravel 讓您可以透過[加密](/docs/{{version}}/encryption)確保佇列監聽器資料的隱私與完整性。開始使用時，只需將 `ShouldBeEncrypted` 介面加入監聽器類別。一旦將此介面加入類別，Laravel 就會在將監聽器推入佇列之前自動加密它：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;

class SendShipmentNotification implements ShouldQueue, ShouldBeEncrypted
{
    // ...
}
```

<a name="unique-event-listeners"></a>
### 唯一事件監聽器

> [!WARNING]
> 唯一監聽器需要支援[鎖定](/docs/{{version}}/cache#atomic-locks)的快取驅動程式。目前，`memcached`、`redis`、`dynamodb`、`database`、`file` 與 `array` 快取驅動程式都支援原子鎖定。

有時，您可能想要確保在任何時間點，佇列上都只有某個特定監聽器的一個執行個體。您可以透過在監聽器類別上實作 `ShouldBeUnique` 介面來達成：

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Contracts\Queue\ShouldQueue;

class AcquireProductKey implements ShouldQueue, ShouldBeUnique
{
    public function __invoke(LicenseSaved $event): void
    {
        // ...
    }
}
```

在上面的範例中，`AcquireProductKey` 監聽器是唯一的。因此，如果佇列上已經有該監聽器的另一個執行個體且尚未完成處理，此監聽器就不會排入佇列。這確保每份授權只會取得一個產品金鑰，即使授權在短時間內被儲存多次也一樣。

在某些情況下，您可能想要定義一個特定的「鍵」讓監聽器保持唯一，或者您可能想要指定一個逾時時間，超過此時間後監聽器就不再保持唯一。為此，您可以在監聽器類別上定義 `uniqueId` 與 `uniqueFor` 屬性或是方法。這些方法會接收事件執行個體，讓您可以使用事件資料來建構傳回值：

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Contracts\Queue\ShouldQueue;

class AcquireProductKey implements ShouldQueue, ShouldBeUnique
{
    /**
     * The number of seconds after which the listener's unique lock will be released.
     *
     * @var int
     */
    public $uniqueFor = 3600;

    public function __invoke(LicenseSaved $event): void
    {
        // ...
    }

    /**
     * Get the unique ID for the listener.
     */
    public function uniqueId(LicenseSaved $event): string
    {
        return 'listener:'.$event->license->id;
    }
}
```

在上面的範例中，`AcquireProductKey` 監聽器依授權 ID 保持唯一。因此，針對相同授權對該監聽器的任何新派送都會被忽略，直到現有的監聽器完成處理為止。這可以防止為同一授權重複取得產品金鑰。此外，如果現有的監聽器在一小時內未被處理，唯一鎖定就會被釋放，並可將具有相同唯一鍵的另一個監聽器排入佇列。

> [!WARNING]
> 如果您的應用程式從多部 Web 伺服器或容器派送事件，您應該確保所有伺服器都與同一個中央快取伺服器通訊，讓 Laravel 能準確判斷監聽器是否唯一。

<a name="keeping-listeners-unique-until-processing-begins"></a>
#### 讓監聽器在開始處理前保持唯一

根據預設，唯一監聽器會在監聽器完成處理或所有重試嘗試都失敗之後才「解除鎖定」。不過，有些情況下您可能希望監聽器在處理之前立即解除鎖定。為此，您的監聽器應實作 `ShouldBeUniqueUntilProcessing` 契約，而不是 `ShouldBeUnique` 契約：

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Queue\ShouldBeUniqueUntilProcessing;
use Illuminate\Contracts\Queue\ShouldQueue;

class AcquireProductKey implements ShouldQueue, ShouldBeUniqueUntilProcessing
{
    // ...
}
```

<a name="unique-listener-locks"></a>
#### 唯一監聽器鎖定

在幕後，當派送 `ShouldBeUnique` 監聽器時，Laravel 會嘗試使用 `uniqueId` 鍵來取得[鎖定](/docs/{{version}}/cache#atomic-locks)。如果鎖定已被持有，則不會派送該監聽器。此鎖定會在監聽器完成處理或所有重試嘗試都失敗時釋放。根據預設，Laravel 會使用預設的快取驅動程式來取得此鎖定。不過，如果您希望使用其他驅動程式來取得鎖定，您可以定義 `uniqueVia` 方法，傳回應使用的快取驅動程式：

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

class AcquireProductKey implements ShouldQueue, ShouldBeUnique
{
    // ...

    /**
     * Get the cache driver for the unique listener lock.
     */
    public function uniqueVia(LicenseSaved $event): Repository
    {
        return Cache::driver('redis');
    }
}
```

> [!NOTE]
> 如果您只需要限制監聽器的並行處理，請改用 [WithoutOverlapping](/docs/{{version}}/queues#preventing-job-overlaps) 任務中介層。

<a name="debounced-event-listeners"></a>
### 去抖事件監聽器

有時，您可能只想處理在短時間內反覆派送的事件的最新執行個體。您可以將 `DebounceFor` 屬性加入佇列監聽器來達成：

```php
<?php

namespace App\Listeners;

use App\Events\ProductUpdated;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\DebounceFor;

#[DebounceFor(30)]
class UpdateProductSearchIndex implements ShouldQueue
{
    /**
     * Handle the event.
     */
    public function handle(ProductUpdated $event): void
    {
        // Update the product's search index...
    }

    /**
     * Get the debounce ID for the listener.
     */
    public function debounceId(ProductUpdated $event): string
    {
        return (string) $event->product->getKey();
    }
}
```

在上面的範例中，在 `30` 秒內為同一產品反覆派送 `ProductUpdated` 事件，會對監聽器進行去抖，讓只有最新的事件被處理。不同的去抖 ID 會獨立處理。

如果您想要限制頻繁派送的事件可以延後監聽器的時間長度，您可以將 `maxWait` 引數提供給 `DebounceFor` 屬性：

```php
#[DebounceFor(30, maxWait: 120)]
class UpdateProductSearchIndex implements ShouldQueue
{
    // ...
}
```

您可以透過在監聽器上定義 `debounceVia` 方法，自訂用於追蹤去抖的快取存放區。此方法會接收事件執行個體，並應傳回快取儲存庫：

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

public function debounceVia(ProductUpdated $event): Repository
{
    return Cache::driver('redis');
}
```

去抖監聽器與唯一監聽器彼此互斥。使用 `DebounceFor` 屬性的監聽器不應實作 `ShouldBeUnique`。

> [!WARNING]
> 如果您的應用程式從多部 Web 伺服器或容器派送事件，您應該確保所有伺服器都與同一個中央快取伺服器通訊。

<a name="handling-failed-jobs"></a>
### 處理失敗的任務

有時，您的佇列事件監聽器可能會失敗。如果佇列監聽器超過佇列工作者定義的最大嘗試次數，就會在您的監聽器上呼叫 `failed` 方法。`failed` 方法會接收事件執行個體，以及造成失敗的 `Throwable`：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;
use Throwable;

class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    /**
     * Handle the event.
     */
    public function handle(OrderShipped $event): void
    {
        // ...
    }

    /**
     * Handle a job failure.
     */
    public function failed(OrderShipped $event, Throwable $exception): void
    {
        // ...
    }
}
```

<a name="specifying-queued-listener-maximum-attempts"></a>
#### 指定佇列監聽器最大嘗試次數

如果您的某個佇列監聽器發生錯誤，您可能不希望它無限期地持續重試。因此，Laravel 提供了多種方式，讓您指定監聽器可以嘗試的次數或時間長度。

您可以在監聽器類別上使用 `Tries` 屬性，指定監聽器在被視為失敗之前可以嘗試多少次：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\InteractsWithQueue;

#[Tries(5)]
class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    // ...
}
```

除了定義監聽器在失敗前可以嘗試多少次之外，您也可以定義監聽器不再被嘗試的時間。這讓監聽器可以在給定的時間範圍內被嘗試任意次數。若要定義監聽器不再被嘗試的時間，請在監聽器類別中加入 `retryUntil` 方法。此方法應傳回 `DateTimeInterface` 執行個體：

```php
use DateTimeInterface;

/**
 * Determine the time at which the listener should timeout.
 */
public function retryUntil(): DateTimeInterface
{
    return now()->plus(minutes: 5);
}
```

如果同時定義了 `retryUntil` 與 `tries`，Laravel 會優先採用 `retryUntil` 方法。

或者，您可以在監聽器類別上使用 `RetryFor` 屬性來定義相對的重試時間範圍：

```php
use Illuminate\Queue\Attributes\RetryFor;

#[RetryFor(minutes: 5)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

<a name="specifying-queued-listener-backoff"></a>
#### 指定佇列監聽器退避

如果您想要設定 Laravel 在重試遇到例外的監聽器之前應等待多少秒，您可以在監聽器類別上使用 `Backoff` 屬性：

```php
<?php

namespace App\Listeners;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Backoff;

#[Backoff(3)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

如果您需要更複雜的邏輯來判斷監聽器的退避時間，您可以在監聽器類別上定義 `backoff` 方法：

```php
/**
 * Calculate the number of seconds to wait before retrying the queued listener.
 */
public function backoff(OrderShipped $event): int
{
    return 3;
}
```

您可以從 `backoff` 方法傳回退避值的陣列，輕鬆設定「指數型」退避。在此範例中，第一次重試的延遲會是 1 秒，第二次重試為 5 秒，第三次重試為 10 秒，如果還有剩餘的嘗試次數，之後每次重試都是 10 秒：

```php
/**
 * Calculate the number of seconds to wait before retrying the queued listener.
 *
 * @return list<int>
 */
public function backoff(OrderShipped $event): array
{
    return [1, 5, 10];
}
```

<a name="specifying-queued-listener-max-exceptions"></a>
#### 指定佇列監聽器最大例外次數

有時您可能希望指定佇列監聽器可以嘗試多次，但如果重試是由一定數量的未處理例外所觸發（相對於直接由 `release` 方法釋放），則應失敗。為此，您可以在監聽器類別上使用 `Tries` 與 `MaxExceptions` 屬性：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\InteractsWithQueue;

#[Tries(25)]
#[MaxExceptions(3)]
class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    /**
     * Handle the event.
     */
    public function handle(OrderShipped $event): void
    {
        // Process the event...
    }
}
```

在此範例中，監聽器最多會重試 25 次。不過，如果監聽器擲出三個未處理的例外，監聽器就會失敗。

<a name="specifying-queued-listener-timeout"></a>
#### 指定佇列監聽器逾時

通常，您大致知道佇列監聽器預期需要多久的時間。因此，Laravel 允許您指定「逾時」值。如果監聽器的處理時間超過逾時值所指定的秒數，處理該監聽器的工作者就會以錯誤結束。您可以在監聽器類別上使用 `Timeout` 屬性，定義監聽器允許執行的最大秒數：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Timeout;

#[Timeout(120)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

如果您想要表示監聽器在逾時時應標記為失敗，您可以在監聽器類別上使用 `FailOnTimeout` 屬性：

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\FailOnTimeout;

#[FailOnTimeout]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

<a name="dispatching-events"></a>
## 派送事件

若要派送事件，您可以呼叫事件上的靜態 `dispatch` 方法。此方法是由 `Illuminate\Foundation\Events\Dispatchable` trait 提供給事件的。傳遞給 `dispatch` 方法的任何引數都會傳遞給事件的建構子：

```php
<?php

namespace App\Http\Controllers;

use App\Events\OrderShipped;
use App\Models\Order;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class OrderShipmentController extends Controller
{
    /**
     * Ship the given order.
     */
    public function store(Request $request): RedirectResponse
    {
        $order = Order::findOrFail($request->order_id);

        // Order shipment logic...

        OrderShipped::dispatch($order);

        return redirect('/orders');
    }
}
```

如果您想要有條件地派送事件，您可以使用 `dispatchIf` 與 `dispatchUnless` 方法：

```php
OrderShipped::dispatchIf($condition, $order);

OrderShipped::dispatchUnless($condition, $order);
```

> [!NOTE]
> 在測試時，斷言某些事件已被派送而不實際觸發其監聽器，可能會很有幫助。Laravel 的[內建測試輔助函式](#testing)讓這變得輕而易舉。

<a name="dispatching-events-after-database-transactions"></a>
### 在資料庫交易之後派送事件

有時，您可能想要指示 Laravel 只在作用中的資料庫交易提交之後才派送事件。若要這麼做，您可以在事件類別上實作 `ShouldDispatchAfterCommit` 介面。

此介面會指示 Laravel 在目前的資料庫交易提交之前不要派送事件。如果交易失敗，事件就會被捨棄。如果派送事件時沒有進行中的資料庫交易，事件會立即派送：

```php
<?php

namespace App\Events;

use App\Models\Order;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class OrderShipped implements ShouldDispatchAfterCommit
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    /**
     * Create a new event instance.
     */
    public function __construct(
        public Order $order,
    ) {}
}
```

<a name="deferring-events"></a>
### 延後事件

延後事件讓您可以將模型事件的派送與事件監聽器的執行，延遲到特定程式碼區塊完成之後。當您需要確保所有相關記錄都在事件監聽器被觸發之前建立時，這特別有用。

若要延後事件，請將閉包提供給 `Event::defer()` 方法：

```php
use App\Models\User;
use Illuminate\Support\Facades\Event;

Event::defer(function () {
    $user = User::create(['name' => 'Victoria Otwell']);

    $user->posts()->create(['title' => 'My first post!']);
});
```

在閉包內觸發的所有事件都會在閉包執行之後才派送。這確保事件監聽器可以存取在延後執行期間建立的所有相關記錄。如果閉包內發生例外，延後的事件就不會被派送。

若要只延後特定事件，請將事件陣列作為第二個引數傳遞給 `defer` 方法：

```php
use App\Models\User;
use Illuminate\Support\Facades\Event;

Event::defer(function () {
    $user = User::create(['name' => 'Victoria Otwell']);

    $user->posts()->create(['title' => 'My first post!']);
}, ['eloquent.created: '.User::class]);
```

<a name="event-subscribers"></a>
## 事件訂閱者

<a name="writing-event-subscribers"></a>
### 撰寫事件訂閱者

事件訂閱者是可以在訂閱者類別本身內訂閱多個事件的類別，讓您可以在單一類別中定義數個事件處理常式。訂閱者應定義 `subscribe` 方法，該方法會接收事件派送器執行個體。您可以在傳入的派送器上呼叫 `listen` 方法來註冊事件監聽器：

```php
<?php

namespace App\Listeners;

use Illuminate\Auth\Events\Login;
use Illuminate\Auth\Events\Logout;
use Illuminate\Events\Dispatcher;

class UserEventSubscriber
{
    /**
     * Handle user login events.
     */
    public function handleUserLogin(Login $event): void {}

    /**
     * Handle user logout events.
     */
    public function handleUserLogout(Logout $event): void {}

    /**
     * Register the listeners for the subscriber.
     */
    public function subscribe(Dispatcher $events): void
    {
        $events->listen(
            Login::class,
            [UserEventSubscriber::class, 'handleUserLogin']
        );

        $events->listen(
            Logout::class,
            [UserEventSubscriber::class, 'handleUserLogout']
        );
    }
}
```

如果您的事件監聽器方法定義在訂閱者本身內，您可能會發現從訂閱者的 `subscribe` 方法傳回事件與方法名稱的陣列會更方便。Laravel 在註冊事件監聽器時會自動判斷訂閱者的類別名稱：

```php
<?php

namespace App\Listeners;

use Illuminate\Auth\Events\Login;
use Illuminate\Auth\Events\Logout;
use Illuminate\Events\Dispatcher;

class UserEventSubscriber
{
    /**
     * Handle user login events.
     */
    public function handleUserLogin(Login $event): void {}

    /**
     * Handle user logout events.
     */
    public function handleUserLogout(Logout $event): void {}

    /**
     * Register the listeners for the subscriber.
     *
     * @return array<string, string>
     */
    public function subscribe(Dispatcher $events): array
    {
        return [
            Login::class => 'handleUserLogin',
            Logout::class => 'handleUserLogout',
        ];
    }
}
```

<a name="registering-event-subscribers"></a>
### 註冊事件訂閱者

撰寫訂閱者之後，如果訂閱者內的處理常式方法遵循 Laravel 的[事件探索慣例](#event-discovery)，Laravel 會自動註冊這些方法。否則，您可以使用 `Event` 門面的 `subscribe` 方法手動註冊您的訂閱者。通常，這應該在應用程式 `AppServiceProvider` 的 `boot` 方法中進行：

```php
<?php

namespace App\Providers;

use App\Listeners\UserEventSubscriber;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Event::subscribe(UserEventSubscriber::class);
    }
}
```

<a name="testing"></a>
## 測試

測試會派送事件的程式碼時，您可能希望指示 Laravel 不要實際執行事件的監聽器，因為監聽器的程式碼可以直接測試，並與派送對應事件的程式碼分開測試。當然，若要測試監聽器本身，您可以在測試中建立監聽器執行個體並直接叫用 `handle` 方法。

使用 `Event` 門面的 `fake` 方法，您可以防止監聽器執行、執行受測程式碼，然後使用 `assertDispatched`、`assertNotDispatched` 與 `assertNothingDispatched` 方法，斷言您的應用程式派送了哪些事件：

```php tab=Pest
<?php

use App\Events\OrderFailedToShip;
use App\Events\OrderShipped;
use Illuminate\Support\Facades\Event;

test('orders can be shipped', function () {
    Event::fake();

    // Perform order shipping...

    // Assert that an event was dispatched...
    Event::assertDispatched(OrderShipped::class);

    // Assert an event was dispatched twice...
    Event::assertDispatched(OrderShipped::class, 2);

    // Assert an event was dispatched once...
    Event::assertDispatchedOnce(OrderShipped::class);

    // Assert an event was not dispatched...
    Event::assertNotDispatched(OrderFailedToShip::class);

    // Assert that no events were dispatched...
    Event::assertNothingDispatched();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Events\OrderFailedToShip;
use App\Events\OrderShipped;
use Illuminate\Support\Facades\Event;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * Test order shipping.
     */
    public function test_orders_can_be_shipped(): void
    {
        Event::fake();

        // Perform order shipping...

        // Assert that an event was dispatched...
        Event::assertDispatched(OrderShipped::class);

        // Assert an event was dispatched twice...
        Event::assertDispatched(OrderShipped::class, 2);

        // Assert an event was dispatched once...
        Event::assertDispatchedOnce(OrderShipped::class);

        // Assert an event was not dispatched...
        Event::assertNotDispatched(OrderFailedToShip::class);

        // Assert that no events were dispatched...
        Event::assertNothingDispatched();
    }
}
```

您可以將閉包傳遞給 `assertDispatched` 或 `assertNotDispatched` 方法，以斷言某個事件已派送並通過指定的「真值測試」。如果至少有一個已派送的事件通過指定的真值測試，斷言就會成功：

```php
Event::assertDispatched(function (OrderShipped $event) use ($order) {
    return $event->order->id === $order->id;
});
```

或者，您可以將預期屬性值的陣列作為第二個引數傳遞給 `assertDispatched` 或 `assertNotDispatched`：

```php
Event::assertDispatched(OrderShipped::class, ['order' => $order]);
```

所有指定的屬性都必須相符。值的比較使用嚴格相等，而 Eloquent 模型則使用其 `is` 方法進行比較。

如果您只想斷言某個事件監聽器正在監聽指定的事件，您可以使用 `assertListening` 方法：

```php
Event::assertListening(
    OrderShipped::class,
    SendShipmentNotification::class
);
```

> [!WARNING]
> 呼叫 `Event::fake()` 之後，不會執行任何事件監聽器。因此，如果您的測試使用依賴事件的模型工廠（例如在模型的 `creating` 事件期間建立 UUID），您應該在使用模型工廠**之後**再呼叫 `Event::fake()`。

<a name="faking-a-subset-of-events"></a>
### 模擬部分事件

如果您只想為特定的一組事件模擬事件監聽器，您可以將它們傳遞給 `fake` 或 `fakeFor` 方法：

```php tab=Pest
test('orders can be processed', function () {
    Event::fake([
        OrderCreated::class,
    ]);

    $order = Order::factory()->create();

    Event::assertDispatched(OrderCreated::class);

    // Other events are dispatched as normal...
    $order->update([
        // ...
    ]);
});
```

```php tab=PHPUnit
/**
 * Test order process.
 */
public function test_orders_can_be_processed(): void
{
    Event::fake([
        OrderCreated::class,
    ]);

    $order = Order::factory()->create();

    Event::assertDispatched(OrderCreated::class);

    // Other events are dispatched as normal...
    $order->update([
        // ...
    ]);
}
```

您可以使用 `except` 方法模擬所有事件，但排除指定的某些事件：

```php
Event::fake()->except([
    OrderCreated::class,
]);
```

<a name="scoped-event-fakes"></a>
### 限定範圍的事件模擬

如果您只想在測試的一部分中模擬事件監聽器，您可以使用 `fakeFor` 方法：

```php tab=Pest
<?php

use App\Events\OrderCreated;
use App\Models\Order;
use Illuminate\Support\Facades\Event;

test('orders can be processed', function () {
    $order = Event::fakeFor(function () {
        $order = Order::factory()->create();

        Event::assertDispatched(OrderCreated::class);

        return $order;
    });

    // Events are dispatched as normal and observers will run...
    $order->update([
        // ...
    ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Events\OrderCreated;
use App\Models\Order;
use Illuminate\Support\Facades\Event;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * Test order process.
     */
    public function test_orders_can_be_processed(): void
    {
        $order = Event::fakeFor(function () {
            $order = Order::factory()->create();

            Event::assertDispatched(OrderCreated::class);

            return $order;
        });

        // Events are dispatched as normal and observers will run...
        $order->update([
            // ...
        ]);
    }
}
```
