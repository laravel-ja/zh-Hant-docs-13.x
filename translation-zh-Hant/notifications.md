# 通知

- [簡介](#introduction)
- [產生通知](#generating-notifications)
- [傳送通知](#sending-notifications)
    - [使用 Notifiable trait](#using-the-notifiable-trait)
    - [使用 Notification 門面](#using-the-notification-facade)
    - [指定傳遞管道](#specifying-delivery-channels)
    - [將通知排入佇列](#queueing-notifications)
    - [隨選通知](#on-demand-notifications)
- [郵件通知](#mail-notifications)
    - [格式化郵件訊息](#formatting-mail-messages)
    - [自訂寄件者](#customizing-the-sender)
    - [自訂收件者](#customizing-the-recipient)
    - [自訂主旨](#customizing-the-subject)
    - [自訂郵件傳送器](#customizing-the-mailer)
    - [自訂範本](#customizing-the-templates)
    - [附件](#mail-attachments)
    - [新增標籤與中繼資料](#adding-tags-metadata)
    - [自訂 Symfony 訊息](#customizing-the-symfony-message)
    - [使用 Mailable](#using-mailables)
    - [預覽郵件通知](#previewing-mail-notifications)
- [Markdown 郵件通知](#markdown-mail-notifications)
    - [產生訊息](#generating-the-message)
    - [撰寫訊息](#writing-the-message)
    - [自訂元件](#customizing-the-components)
- [資料庫通知](#database-notifications)
    - [前置需求](#database-prerequisites)
    - [格式化資料庫通知](#formatting-database-notifications)
    - [存取通知](#accessing-the-notifications)
    - [將通知標記為已讀](#marking-notifications-as-read)
- [廣播通知](#broadcast-notifications)
    - [前置需求](#broadcast-prerequisites)
    - [格式化廣播通知](#formatting-broadcast-notifications)
    - [監聽通知](#listening-for-notifications)
- [SMS 通知](#sms-notifications)
    - [前置需求](#sms-prerequisites)
    - [格式化 SMS 通知](#formatting-sms-notifications)
    - [自訂「From」號碼](#customizing-the-from-number)
    - [新增用戶端參考](#adding-a-client-reference)
    - [路由 SMS 通知](#routing-sms-notifications)
- [Slack 通知](#slack-notifications)
    - [前置需求](#slack-prerequisites)
    - [格式化 Slack 通知](#formatting-slack-notifications)
    - [Slack 互動性](#slack-interactivity)
    - [路由 Slack 通知](#routing-slack-notifications)
    - [通知外部 Slack 工作區](#notifying-external-slack-workspaces)
- [將通知在地化](#localizing-notifications)
- [測試](#testing)
- [通知事件](#notification-events)
- [自訂管道](#custom-channels)

<a name="introduction"></a>
## 簡介

除了支援[傳送電子郵件](/docs/{{version}}/mail)之外，Laravel 還支援透過各種不同的傳遞管道傳送通知，包括電子郵件、SMS（透過 [Vonage](https://www.vonage.com/communications-apis/)，前身為 Nexmo）以及 [Slack](https://slack.com)。此外，也有各式各樣[由社群打造的通知管道](https://laravel-notification-channels.com/about/#suggesting-a-new-channel)，可透過數十種不同的管道傳送通知！通知也可以儲存在資料庫中，以便顯示在您的 Web 介面中。

一般而言，通知應該是簡短的資訊性訊息，用來告知使用者應用程式中發生了某些事情。例如，如果您正在撰寫帳務應用程式，可能會透過電子郵件與 SMS 管道，向您的使用者傳送「發票已付款」通知。

<a name="generating-notifications"></a>
## 產生通知

在 Laravel 中，每則通知都由單一類別表示，通常儲存在 `app/Notifications` 目錄中。如果您在應用程式中看不到這個目錄，請不用擔心 —— 當您執行 `make:notification` Artisan 指令時，系統就會為您建立該目錄：

```shell
php artisan make:notification InvoicePaid
```

這個指令會在您的 `app/Notifications` 目錄中放置一個全新的通知類別。每個通知類別都包含一個 `via` 方法，以及數量不定的訊息建構方法（例如 `toMail` 或 `toDatabase`），用來將通知轉換成針對該特定管道量身打造的訊息。

<a name="sending-notifications"></a>
## 傳送通知

<a name="using-the-notifiable-trait"></a>
### 使用 Notifiable trait

通知可以用兩種方式傳送：使用 `Notifiable` trait 的 `notify` 方法，或使用 `Notification` [門面](/docs/{{version}}/facades)。您的應用程式的 `App\Models\User` 模型預設已包含 `Notifiable` trait：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use Notifiable;
}
```

這個 trait 提供的 `notify` 方法會接收一個通知執行個體：

```php
use App\Notifications\InvoicePaid;

$user->notify(new InvoicePaid($invoice));
```

> [!NOTE]
> 請記得，您可以在任何模型上使用 `Notifiable` trait。並非只能將其包含在您的 `User` 模型上。

<a name="using-the-notification-facade"></a>
### 使用 Notification 門面

或者，您可以透過 `Notification` [門面](/docs/{{version}}/facades) 傳送通知。當您需要將通知傳送給多個可通知實體（例如一組使用者）時，這種方式就很有用。若要使用門面傳送通知，請將所有可通知實體與通知執行個體傳遞給 `send` 方法：

```php
use Illuminate\Support\Facades\Notification;

Notification::send($users, new InvoicePaid($invoice));
```

您也可以使用 `sendNow` 方法立即傳送通知。即使通知實作了 `ShouldQueue` 介面，這個方法仍會立即傳送通知：

```php
Notification::sendNow($developers, new DeploymentCompleted($deployment));
```

<a name="specifying-delivery-channels"></a>
### 指定傳遞管道

每個通知類別都有一個 `via` 方法，用來決定通知將透過哪些管道傳遞。通知可以透過 `mail`、`database`、`broadcast`、`vonage` 與 `slack` 管道傳送。

> [!NOTE]
> 如果您想使用其他傳遞管道（例如 Telegram 或 Pusher），請查看由社群維護的 [Laravel Notification Channels 網站](http://laravel-notification-channels.com)。

`via` 方法會接收一個 `$notifiable` 執行個體，它是通知即將傳送到的類別執行個體。您可以使用 `$notifiable` 來決定通知應傳遞到哪些管道：

```php
/**
 * Get the notification's delivery channels.
 *
 * @return array<int, string>
 */
public function via(object $notifiable): array
{
    return $notifiable->prefers_sms ? ['vonage'] : ['mail', 'database'];
}
```

<a name="queueing-notifications"></a>
### 將通知排入佇列

> [!WARNING]
> 在將通知排入佇列之前，您應該設定好佇列，並[啟動工作者](/docs/{{version}}/queues#running-the-queue-worker)。

傳送通知可能需要一些時間，特別是當管道需要呼叫外部 API 才能傳遞通知時。為了加快應用程式的回應時間，您可以將 `ShouldQueue` 介面與 `Queueable` trait 加入您的類別，讓通知排入佇列。透過 `make:notification` 指令產生的所有通知都已匯入這個介面與 trait，因此您可以立即將它們加入通知類別：

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    // ...
}
```

一旦將 `ShouldQueue` 介面加入通知，您就可以像平常一樣傳送通知。Laravel 會偵測類別上的 `ShouldQueue` 介面，並自動將通知的傳遞排入佇列：

```php
$user->notify(new InvoicePaid($invoice));
```

將通知排入佇列時，系統會為每個收件者與管道的組合建立一個佇列任務。例如，如果您的通知有三個收件者與兩個管道，就會派送六個任務到佇列中。

<a name="delaying-notifications"></a>
#### 延遲通知

如果您想延遲傳遞通知，可以在建立通知執行個體時串接 `delay` 方法：

```php
$delay = now()->plus(minutes: 10);

$user->notify((new InvoicePaid($invoice))->delay($delay));
```

您可以傳遞陣列給 `delay` 方法，為特定管道指定延遲時間：

```php
$user->notify((new InvoicePaid($invoice))->delay([
    'mail' => now()->plus(minutes: 5),
    'sms' => now()->plus(minutes: 10),
]));
```

或者，您也可以在通知類別本身定義 `withDelay` 方法。`withDelay` 方法應回傳一個包含管道名稱與延遲值的陣列：

```php
/**
 * Determine the notification's delivery delay.
 *
 * @return array<string, \Illuminate\Support\Carbon>
 */
public function withDelay(object $notifiable): array
{
    return [
        'mail' => now()->plus(minutes: 5),
        'sms' => now()->plus(minutes: 10),
    ];
}
```

> [!WARNING]
> Amazon SQS 佇列服務的最長延遲時間為 15 分鐘。

<a name="customizing-the-notification-queue-connection"></a>
#### 自訂通知佇列連線

預設情況下，已排入佇列的通知會使用應用程式的預設佇列連線排入佇列。如果您想為特定通知指定其他連線，可以在通知的建構函式中呼叫 `onConnection` 方法：

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new notification instance.
     */
    public function __construct()
    {
        $this->onConnection('redis');
    }
}
```

或者，如果您想為通知支援的每個通知管道指定特定的佇列連線，可以在通知上定義 `viaConnections` 方法。這個方法應回傳一個由管道名稱與佇列連線名稱組成的配對陣列：

```php
/**
 * Determine which connections should be used for each notification channel.
 *
 * @return array<string, string>
 */
public function viaConnections(): array
{
    return [
        'mail' => 'redis',
        'database' => 'sync',
    ];
}
```

<a name="customizing-notification-channel-queues"></a>
#### 自訂通知管道佇列

如果您想為通知支援的每個通知管道指定特定的佇列，可以在通知上定義 `viaQueues` 方法。這個方法應回傳一個由管道名稱與佇列名稱組成的配對陣列：

```php
/**
 * Determine which queues should be used for each notification channel.
 *
 * @return array<string, string>
 */
public function viaQueues(): array
{
    return [
        'mail' => 'mail-queue',
        'slack' => 'slack-queue',
    ];
}
```

<a name="customizing-queued-notification-job-properties"></a>
#### 自訂已排入佇列的通知任務屬性

您可以在通知類別上定義佇列屬性，以自訂底層佇列任務的行為。這些屬性會由傳送通知的佇列任務繼承：

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;
use Illuminate\Queue\Attributes\FailOnTimeout;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Timeout;
use Illuminate\Queue\Attributes\Tries;

#[Tries(5)]
#[Timeout(120)]
#[MaxExceptions(3)]
#[FailOnTimeout]
class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    // ...
}
```

如果您想透過[加密](/docs/{{version}}/encryption)確保已排入佇列通知之資料的隱私與完整性，請將 `ShouldBeEncrypted` 介面加入您的通知類別：

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue, ShouldBeEncrypted
{
    use Queueable;

    // ...
}
```

除了直接在通知類別上定義這些屬性之外，您也可以定義 `RetryFor` 屬性，或定義 `backoff` 與 `retryUntil` 方法，來指定佇列通知任務的退避策略與重試逾時時間：

```php
use DateTime;

/**
 * Calculate the number of seconds to wait before retrying the notification.
 */
public function backoff(): int
{
    return 3;
}

/**
 * Determine the time at which the notification should timeout.
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 5);
}
```

> [!NOTE]
> 有關這些任務屬性與方法的更多資訊，請參閱[佇列任務](/docs/{{version}}/queues#max-job-attempts-and-timeout)的說明文件。

<a name="queued-notification-middleware"></a>
#### 佇列通知中介層

已排入佇列的通知可以定義中介層，[就像佇列任務一樣](/docs/{{version}}/queues#job-middleware)。首先，請在通知類別上定義 `middleware` 方法。`middleware` 方法會接收 `$notifiable` 與 `$channel` 變數，讓您可以根據通知的目的地來自訂回傳的中介層：

```php
use Illuminate\Queue\Middleware\RateLimited;

/**
 * Get the middleware the notification job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(object $notifiable, string $channel)
{
    return match ($channel) {
        'mail' => [new RateLimited('postmark')],
        'slack' => [new RateLimited('slack')],
        default => [],
    };
}
```

<a name="queued-notifications-and-database-transactions"></a>
#### 佇列通知與資料庫交易

當已排入佇列的通知是在資料庫交易中派送時，佇列可能會在資料庫交易提交之前就處理這些通知。發生這種情況時，您在資料庫交易期間對模型或資料庫記錄所做的任何更新，可能尚未反映在資料庫中。此外，在交易期間建立的任何模型或資料庫記錄，也可能還不存在於資料庫中。如果您的通知依賴這些模型，那麼在處理傳送佇列通知的任務時，就可能發生非預期的錯誤。

如果佇列連線的 `after_commit` 設定選項設為 `false`，您仍然可以在傳送通知時呼叫 `afterCommit` 方法，表示特定的佇列通知應在所有開啟的資料庫交易提交之後才派送：

```php
use App\Notifications\InvoicePaid;

$user->notify((new InvoicePaid($invoice))->afterCommit());
```

或者，您也可以在通知的建構函式中呼叫 `afterCommit` 方法：

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    /**
     * Create a new notification instance.
     */
    public function __construct()
    {
        $this->afterCommit();
    }
}
```

> [!NOTE]
> 若要了解如何處理這些問題，請參閱有關[佇列任務與資料庫交易](/docs/{{version}}/queues#jobs-and-database-transactions)的說明文件。

<a name="determining-if-the-queued-notification-should-be-sent"></a>
#### 判斷是否應傳送佇列通知

已排入佇列的通知派送到佇列進行背景處理之後，通常會被佇列工作者接收，並傳送給預定的收件者。

然而，如果您想在佇列工作者處理佇列通知之後，才做最後決定是否傳送該通知，可以在通知類別上定義 `shouldSend` 方法。如果這個方法回傳 `false`，通知就不會被傳送：

```php
/**
 * Determine if the notification should be sent.
 */
public function shouldSend(object $notifiable, string $channel): bool
{
    return $this->invoice->isPaid();
}
```

<a name="after-sending-notifications"></a>
#### 傳送通知之後

如果您想在通知傳送完成之後執行程式碼，可以在通知類別上定義 `afterSending` 方法。這個方法會接收可通知實體、管道名稱，以及該管道回應的結果：

```php
/**
 * Handle the notification after it has been sent.
 */
public function afterSending(object $notifiable, string $channel, mixed $response): void
{
    // ...
}
```

<a name="on-demand-notifications"></a>
### 隨選通知

有時您可能需要將通知傳送給未儲存為應用程式「使用者」的物件。使用 `Notification` 門面的 `route` 方法，您可以在傳送通知之前指定臨時的通知路由資訊：

```php
use Illuminate\Broadcasting\Channel;
use Illuminate\Support\Facades\Notification;

Notification::route('mail', 'taylor@example.com')
    ->route('vonage', '5555555555')
    ->route('slack', '#slack-channel')
    ->route('broadcast', [new Channel('channel-name')])
    ->notify(new InvoicePaid($invoice));
```

如果您想在透過 `mail` 路由傳送隨選通知時提供收件者的名稱，可以提供一個陣列，以電子郵件地址作為鍵，並將名稱作為陣列第一個元素的值：

```php
Notification::route('mail', [
    'barrett@example.com' => 'Barrett Blair',
])->notify(new InvoicePaid($invoice));
```

使用 `routes` 方法，您可以一次為多個通知管道提供臨時的路由資訊：

```php
Notification::routes([
    'mail' => ['barrett@example.com' => 'Barrett Blair'],
    'vonage' => '5555555555',
])->notify(new InvoicePaid($invoice));
```

<a name="mail-notifications"></a>
## 郵件通知

<a name="formatting-mail-messages"></a>
### 格式化郵件訊息

如果通知支援以電子郵件傳送，您應該在通知類別上定義 `toMail` 方法。這個方法會接收 `$notifiable` 實體，並應回傳一個 `Illuminate\Notifications\Messages\MailMessage` 執行個體。

`MailMessage` 類別包含幾個簡單的方法，可協助您建構交易式電子郵件訊息。郵件訊息可以包含文字行，以及「行動呼籲」。讓我們看一個 `toMail` 方法的範例：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    $url = url('/invoice/'.$this->invoice->id);

    return (new MailMessage)
        ->greeting('Hello!')
        ->line('One of your invoices has been paid!')
        ->lineIf($this->amount > 0, "Amount paid: {$this->amount}")
        ->action('View Invoice', $url)
        ->line('Thank you for using our application!');
}
```

> [!NOTE]
> 請注意，我們在 `toMail` 方法中使用了 `$this->invoice->id`。您可以將通知產生訊息所需的任何資料傳入通知的建構函式。

在這個範例中，我們註冊了問候語、一行文字、行動呼籲，然後再一行文字。`MailMessage` 物件提供的這些方法，讓格式化小型交易式電子郵件變得簡單又快速。接著，mail 管道會將這些訊息元件轉換成美觀、響應式的 HTML 電子郵件範本，並附上一份純文字版本。以下是 `mail` 管道產生的電子郵件範例：

<img src="https://laravel.com/img/docs/notification-example-2.png">

> [!NOTE]
> 傳送郵件通知時，請務必在 `config/app.php` 設定檔中設定 `name` 設定選項。這個值會用於郵件通知訊息的頁首與頁尾。

<a name="error-messages"></a>
#### 錯誤訊息

有些通知會告知使用者錯誤，例如發票付款失敗。您可以在建構訊息時呼叫 `error` 方法，表示郵件訊息與錯誤有關。在郵件訊息上使用 `error` 方法時，行動呼籲按鈕會變成紅色而不是黑色：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->error()
        ->subject('Invoice Payment Failed')
        ->line('...');
}
```

<a name="other-mail-notification-formatting-options"></a>
#### 其他郵件通知格式化選項

您可以不在通知類別中定義文字「行」，而是使用 `view` 方法來指定用於呈現通知電子郵件的自訂範本：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)->view(
        'mail.invoice.paid', ['invoice' => $this->invoice]
    );
}
```

您可以將檢視名稱作為傳遞給 `view` 方法之陣列的第二個元素，為郵件訊息指定純文字檢視：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)->view(
        ['mail.invoice.paid', 'mail.invoice.paid-text'],
        ['invoice' => $this->invoice]
    );
}
```

或者，如果您的訊息只有純文字檢視，可以使用 `text` 方法：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)->text(
        'mail.invoice.paid-text', ['invoice' => $this->invoice]
    );
}
```

<a name="customizing-the-sender"></a>
### 自訂寄件者

預設情況下，電子郵件的寄件者／寄件地址定義在 `config/mail.php` 設定檔中。不過，您可以使用 `from` 方法為特定通知指定寄件地址：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->from('barrett@example.com', 'Barrett Blair')
        ->line('...');
}
```

<a name="customizing-the-recipient"></a>
### 自訂收件者

透過 `mail` 管道傳送通知時，通知系統會自動在您的可通知實體上尋找 `email` 屬性。您可以透過在可通知實體上定義 `routeNotificationForMail` 方法，自訂用於傳遞通知的電子郵件地址：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Route notifications for the mail channel.
     *
     * @return  array<string, string>|string
     */
    public function routeNotificationForMail(Notification $notification): array|string
    {
        // Return email address only...
        return $this->email_address;

        // Return email address and name...
        return [$this->email_address => $this->name];
    }
}
```

<a name="customizing-the-subject"></a>
### 自訂主旨

預設情況下，電子郵件的主旨是格式化為「標題大小寫」的通知類別名稱。因此，如果您的通知類別命名為 `InvoicePaid`，電子郵件的主旨就會是 `Invoice Paid`。如果您想為訊息指定不同的主旨，可以在建構訊息時呼叫 `subject` 方法：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->subject('Notification Subject')
        ->line('...');
}
```

<a name="customizing-the-mailer"></a>
### 自訂郵件傳送器

預設情況下，電子郵件通知會使用 `config/mail.php` 設定檔中定義的預設郵件傳送器來傳送。不過，您可以在建構訊息時呼叫 `mailer` 方法，在執行階段指定不同的郵件傳送器：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->mailer('postmark')
        ->line('...');
}
```

<a name="customizing-the-templates"></a>
### 自訂範本

您可以透過發佈通知套件的資源，修改郵件通知所使用的 HTML 與純文字範本。執行這個指令之後，郵件通知範本會位於 `resources/views/vendor/notifications` 目錄中：

```shell
php artisan vendor:publish --tag=laravel-notifications
```

<a name="mail-attachments"></a>
### 附件

若要為電子郵件通知新增附件，請在建構訊息時使用 `attach` 方法。`attach` 方法的第一個引數接受檔案的絕對路徑：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attach('/path/to/file');
}
```

> [!NOTE]
> 通知郵件訊息提供的 `attach` 方法也接受[可附加物件](/docs/{{version}}/mail#attachable-objects)。請參閱完整的[可附加物件說明文件](/docs/{{version}}/mail#attachable-objects)以進一步了解。

將檔案附加到訊息時，您也可以將 `array` 作為 `attach` 方法的第二個引數傳入，以指定顯示名稱及／或 MIME 類型：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attach('/path/to/file', [
            'as' => 'name.pdf',
            'mime' => 'application/pdf',
        ]);
}
```

如有需要，可以使用 `attachMany` 方法將多個檔案附加到訊息：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attachMany([
            '/path/to/forge.svg',
            '/path/to/vapor.svg' => [
                'as' => 'Logo.svg',
                'mime' => 'image/svg+xml',
            ],
        ]);
}
```

您可以使用 `attachFromStorageDisk` 方法，附加位於特定[檔案系統磁碟](/docs/{{version}}/filesystem)上的檔案。這個方法接受磁碟名稱以及該磁碟上檔案的路徑：

```php
use App\Mail\InvoicePaid as InvoicePaidMailable;

/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): Mailable
{
    return (new InvoicePaidMailable($this->invoice))
        ->to($notifiable->email)
        ->attachFromStorageDisk('s3', '/path/to/file', 'invoice.pdf', [
            'mime' => 'application/pdf',
        ]);
}
```

<a name="raw-data-attachments"></a>
#### 原始資料附件

`attachData` 方法可用於將原始位元組字串附加為附件。呼叫 `attachData` 方法時，您應該提供要指派給附件的檔案名稱：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attachData($this->pdf, 'name.pdf', [
            'mime' => 'application/pdf',
        ]);
}
```

<a name="adding-tags-metadata"></a>
### 新增標籤與中繼資料

某些第三方電子郵件提供者（例如 Mailgun 與 Postmark）支援訊息「標籤」與「中繼資料」，可用來將應用程式傳送的電子郵件分組並追蹤。您可以透過 `tag` 與 `metadata` 方法，為電子郵件訊息新增標籤與中繼資料：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Comment Upvoted!')
        ->tag('upvote')
        ->metadata('comment_id', $this->comment->id);
}
```

如果您的應用程式使用 Mailgun 驅動程式，可以查閱 Mailgun 的說明文件，以取得有關[標籤](https://documentation.mailgun.com/docs/mailgun/user-manual/tracking-messages/#tags)與[中繼資料](https://documentation.mailgun.com/docs/mailgun/user-manual/sending-messages/#attaching-metadata-to-messages)的更多資訊。同樣地，您也可以查閱 Postmark 的說明文件，以了解其對[標籤](https://postmarkapp.com/blog/tags-support-for-smtp)與[中繼資料](https://postmarkapp.com/support/article/1125-custom-metadata-faq)的支援。

如果您的應用程式使用 Amazon SES 傳送電子郵件，應該使用 `metadata` 方法將 [SES「標籤」](https://docs.aws.amazon.com/ses/latest/APIReference/API_MessageTag.html)附加到訊息。

<a name="customizing-the-symfony-message"></a>
### 自訂 Symfony 訊息

`MailMessage` 類別的 `withSymfonyMessage` 方法可讓您註冊一個閉包，在傳送訊息之前會以 Symfony Message 執行個體叫用該閉包。這讓您有機會在訊息傳遞之前深入自訂訊息：

```php
use Symfony\Component\Mime\Email;

/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->withSymfonyMessage(function (Email $message) {
            $message->getHeaders()->addTextHeader(
                'Custom-Header', 'Header Value'
            );
        });
}
```

<a name="using-mailables"></a>
### 使用 Mailable

如有需要，您可以從通知的 `toMail` 方法回傳完整的 [Mailable 物件](/docs/{{version}}/mail)。當回傳的是 `Mailable` 而不是 `MailMessage` 時，您需要使用 Mailable 物件的 `to` 方法來指定訊息的收件者：

```php
use App\Mail\InvoicePaid as InvoicePaidMailable;
use Illuminate\Mail\Mailable;

/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): Mailable
{
    return (new InvoicePaidMailable($this->invoice))
        ->to($notifiable->email);
}
```

<a name="mailables-and-on-demand-notifications"></a>
#### Mailable 與隨選通知

如果您正在傳送[隨選通知](#on-demand-notifications)，傳遞給 `toMail` 方法的 `$notifiable` 執行個體會是 `Illuminate\Notifications\AnonymousNotifiable` 的執行個體，它提供了一個 `routeNotificationFor` 方法，可用來擷取隨選通知應傳送到的電子郵件地址：

```php
use App\Mail\InvoicePaid as InvoicePaidMailable;
use Illuminate\Notifications\AnonymousNotifiable;
use Illuminate\Mail\Mailable;

/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): Mailable
{
    $address = $notifiable instanceof AnonymousNotifiable
        ? $notifiable->routeNotificationFor('mail')
        : $notifiable->email;

    return (new InvoicePaidMailable($this->invoice))
        ->to($address);
}
```

<a name="previewing-mail-notifications"></a>
### 預覽郵件通知

在設計郵件通知範本時，若能像一般 Blade 範本一樣，在瀏覽器中快速預覽呈現後的郵件訊息，會非常方便。基於這個原因，Laravel 允許您直接從路由閉包或控制器回傳郵件通知產生的任何郵件訊息。當回傳 `MailMessage` 時，它會被呈現並顯示在瀏覽器中，讓您快速預覽其設計，而無需傳送給實際的電子郵件地址：

```php
use App\Models\Invoice;
use App\Notifications\InvoicePaid;

Route::get('/notification', function () {
    $invoice = Invoice::find(1);

    return (new InvoicePaid($invoice))
        ->toMail($invoice->user);
});
```

<a name="markdown-mail-notifications"></a>
## Markdown 郵件通知

Markdown 郵件通知可讓您善用郵件通知的預建範本，同時讓您更自由地撰寫更長、更自訂的訊息。由於訊息是以 Markdown 撰寫，Laravel 能夠為訊息呈現美觀、響應式的 HTML 範本，同時自動產生純文字版本。

<a name="generating-the-message"></a>
### 產生訊息

若要產生附帶對應 Markdown 範本的通知，您可以使用 `make:notification` Artisan 指令的 `--markdown` 選項：

```shell
php artisan make:notification InvoicePaid --markdown=mail.invoice.paid
```

與所有其他郵件通知一樣，使用 Markdown 範本的通知應該在其通知類別上定義 `toMail` 方法。不過，請不要使用 `line` 與 `action` 方法來建構通知，而是使用 `markdown` 方法來指定應使用的 Markdown 範本名稱。您希望提供給範本的資料陣列，可以作為該方法的第二個引數傳入：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    $url = url('/invoice/'.$this->invoice->id);

    return (new MailMessage)
        ->subject('Invoice Paid')
        ->markdown('mail.invoice.paid', ['url' => $url]);
}
```

<a name="writing-the-message"></a>
### 撰寫訊息

Markdown 郵件通知結合了 Blade 元件與 Markdown 語法，讓您可以輕鬆建構通知，同時善用 Laravel 預先製作好的通知元件：

```blade
<x-mail::message>
# Invoice Paid

Your invoice has been paid!

<x-mail::button :url="$url">
View Invoice
</x-mail::button>

Thanks,<br>
{{ config('app.name') }}
</x-mail::message>
```

> [!NOTE]
> 撰寫 Markdown 電子郵件時，請不要使用過多的縮排。根據 Markdown 標準，Markdown 解析器會將縮排的內容呈現為程式碼區塊。

<a name="button-component"></a>
#### 按鈕元件

按鈕元件會呈現一個置中的按鈕連結。這個元件接受兩個引數：`url` 與選用的 `color`。支援的顏色有 `primary`、`green` 與 `red`。您可以依需要在通知中新增任意數量的按鈕元件：

```blade
<x-mail::button :url="$url" color="green">
View Invoice
</x-mail::button>
```

<a name="panel-component"></a>
#### 面板元件

面板元件會將指定的文字區塊呈現在一個面板中，其背景顏色與通知其他部分略有不同。這讓您可以突顯特定的文字區塊：

```blade
<x-mail::panel>
This is the panel content.
</x-mail::panel>
```

<a name="table-component"></a>
#### 表格元件

表格元件可讓您將 Markdown 表格轉換為 HTML 表格。這個元件以其內容接受 Markdown 表格。表格欄位的對齊方式可使用預設的 Markdown 表格對齊語法來支援：

```blade
<x-mail::table>
| Laravel       | Table         | Example       |
| ------------- | :-----------: | ------------: |
| Col 2 is      | Centered      | $10           |
| Col 3 is      | Right-Aligned | $20           |
</x-mail::table>
```

<a name="customizing-the-components"></a>
### 自訂元件

您可以將所有 Markdown 通知元件匯出到自己的應用程式中進行自訂。若要匯出元件，請使用 `vendor:publish` Artisan 指令發佈 `laravel-mail` 資源標籤：

```shell
php artisan vendor:publish --tag=laravel-mail
```

這個指令會將 Markdown 郵件元件發佈到 `resources/views/vendor/mail` 目錄。`mail` 目錄會包含 `html` 與 `text` 目錄，各自包含所有可用元件的對應呈現方式。您可以隨意自訂這些元件。

<a name="customizing-the-css"></a>
#### 自訂 CSS

匯出元件之後，`resources/views/vendor/mail/html/themes` 目錄會包含一個 `default.css` 檔案。您可以自訂這個檔案中的 CSS，您的樣式會自動內嵌到 Markdown 通知的 HTML 呈現中。

如果您想為 Laravel 的 Markdown 元件建立全新的主題，可以將 CSS 檔案放在 `html/themes` 目錄中。為 CSS 檔案命名並儲存之後，請更新 `mail` 設定檔的 `theme` 選項，使其與新主題的名稱相符。

若要為個別通知自訂主題，您可以在建構通知的郵件訊息時呼叫 `theme` 方法。`theme` 方法接受傳送通知時應使用的主題名稱：

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->theme('invoice')
        ->subject('Invoice Paid')
        ->markdown('mail.invoice.paid', ['url' => $url]);
}
```

<a name="database-notifications"></a>
## 資料庫通知

<a name="database-prerequisites"></a>
### 前置需求

`database` 通知管道會將通知資訊儲存在資料庫資料表中。這個資料表會包含通知類型等資訊，以及描述通知的 JSON 資料結構。

您可以查詢這個資料表，在應用程式的使用者介面中顯示通知。不過，在您可以這麼做之前，需要先建立一個資料庫資料表來存放通知。您可以使用 `make:notifications-table` 指令來產生具有正確資料表結構描述的[遷移](/docs/{{version}}/migrations)：

```shell
php artisan make:notifications-table

php artisan migrate
```

> [!NOTE]
> 如果您的可通知模型使用 [UUID 或 ULID 主鍵](/docs/{{version}}/eloquent#uuid-and-ulid-keys)，您應該在通知資料表遷移中，將 `morphs` 方法取代為 [uuidMorphs](/docs/{{version}}/migrations#column-method-uuidMorphs) 或 [ulidMorphs](/docs/{{version}}/migrations#column-method-ulidMorphs)。

<a name="formatting-database-notifications"></a>
### 格式化資料庫通知

如果通知支援儲存在資料庫資料表中，您應該在通知類別上定義 `toDatabase` 或 `toArray` 方法。這個方法會接收 `$notifiable` 實體，並應回傳一個純 PHP 陣列。回傳的陣列會編碼為 JSON，並儲存在 `notifications` 資料表的 `data` 欄中。讓我們看一個 `toArray` 方法的範例：

```php
/**
 * Get the array representation of the notification.
 *
 * @return array<string, mixed>
 */
public function toArray(object $notifiable): array
{
    return [
        'invoice_id' => $this->invoice->id,
        'amount' => $this->invoice->amount,
    ];
}
```

當通知儲存在應用程式的資料庫中時，`type` 欄預設會設為通知的類別名稱，而 `read_at` 欄會是 `null`。不過，您可以透過在通知類別中定義 `databaseType` 與 `initialDatabaseReadAtValue` 方法來自訂這個行為：

```php
use Illuminate\Support\Carbon;

/**
 * Get the notification's database type.
 */
public function databaseType(object $notifiable): string
{
    return 'invoice-paid';
}

/**
 * Get the initial value for the "read_at" column.
 */
public function initialDatabaseReadAtValue(): ?Carbon
{
    return null;
}
```

<a name="todatabase-vs-toarray"></a>
#### `toDatabase` 與 `toArray` 的差異

`toArray` 方法也會被 `broadcast` 管道用來決定要廣播哪些資料給您由 JavaScript 驅動的前端。如果您希望為 `database` 與 `broadcast` 管道提供兩種不同的陣列表示法，應該定義 `toDatabase` 方法，而不是 `toArray` 方法。

<a name="accessing-the-notifications"></a>
### 存取通知

通知儲存在資料庫之後，您需要一種方便的方式從可通知實體存取它們。Laravel 預設的 `App\Models\User` 模型所包含的 `Illuminate\Notifications\Notifiable` trait，包含一個 `notifications` [Eloquent 關聯](/docs/{{version}}/eloquent-relationships)，會回傳該實體的通知。若要擷取通知，您可以像存取其他 Eloquent 關聯一樣存取這個方法。預設情況下，通知會依 `created_at` 時間戳記排序，最新的通知會位於集合的開頭：

```php
$user = App\Models\User::find(1);

foreach ($user->notifications as $notification) {
    echo $notification->type;
}
```

如果您只想擷取「未讀」通知，可以使用 `unreadNotifications` 關聯。同樣地，這些通知會依 `created_at` 時間戳記排序，最新的通知會位於集合的開頭：

```php
$user = App\Models\User::find(1);

foreach ($user->unreadNotifications as $notification) {
    echo $notification->type;
}
```

如果您只想擷取「已讀」通知，可以使用 `readNotifications` 關聯：

```php
$user = App\Models\User::find(1);

foreach ($user->readNotifications as $notification) {
    echo $notification->type;
}
```

> [!NOTE]
> 若要從您的 JavaScript 用戶端存取通知，您應該為應用程式定義一個通知控制器，負責回傳某個可通知實體（例如目前的使用者）的通知。接著，您就可以從 JavaScript 用戶端向該控制器的 URL 發出 HTTP 請求。

<a name="marking-notifications-as-read"></a>
### 將通知標記為已讀

通常，您會希望在使用者檢視通知時，將通知標記為「已讀」。`Illuminate\Notifications\Notifiable` trait 提供了 `markAsRead` 方法，會更新通知資料庫記錄上的 `read_at` 欄：

```php
$user = App\Models\User::find(1);

foreach ($user->unreadNotifications as $notification) {
    $notification->markAsRead();
}
```

不過，您可以不用逐一迴圈處理每則通知，而是直接在通知集合上使用 `markAsRead` 方法：

```php
$user->unreadNotifications->markAsRead();
```

您也可以使用大量更新查詢，在不必從資料庫擷取通知的情況下，將所有通知標記為已讀：

```php
$user = App\Models\User::find(1);

$user->unreadNotifications()->update(['read_at' => now()]);
```

您可以 `delete` 通知，將它們從資料表中完全移除：

```php
$user->notifications()->delete();
```

<a name="broadcast-notifications"></a>
## 廣播通知

<a name="broadcast-prerequisites"></a>
### 前置需求

在廣播通知之前，您應該設定好並熟悉 Laravel 的[事件廣播](/docs/{{version}}/broadcasting)服務。事件廣播提供了一種方式，讓您由 JavaScript 驅動的前端可以回應伺服器端的 Laravel 事件。

<a name="formatting-broadcast-notifications"></a>
### 格式化廣播通知

`broadcast` 管道會使用 Laravel 的[事件廣播](/docs/{{version}}/broadcasting)服務來廣播通知，讓您由 JavaScript 驅動的前端能即時接收通知。如果通知支援廣播，您可以在通知類別上定義 `toBroadcast` 方法。這個方法會接收 `$notifiable` 實體，並應回傳一個 `BroadcastMessage` 執行個體。如果 `toBroadcast` 方法不存在，系統會使用 `toArray` 方法來收集應廣播的資料。回傳的資料會編碼為 JSON，並廣播給您由 JavaScript 驅動的前端。讓我們看一個 `toBroadcast` 方法的範例：

```php
use Illuminate\Notifications\Messages\BroadcastMessage;

/**
 * Get the broadcastable representation of the notification.
 */
public function toBroadcast(object $notifiable): BroadcastMessage
{
    return new BroadcastMessage([
        'invoice_id' => $this->invoice->id,
        'amount' => $this->invoice->amount,
    ]);
}
```

<a name="broadcast-queue-configuration"></a>
#### 廣播佇列設定

所有廣播通知都會排入佇列等待廣播。如果您想設定用於將廣播操作排入佇列的佇列連線或佇列名稱，可以使用 `BroadcastMessage` 的 `onConnection` 與 `onQueue` 方法：

```php
return (new BroadcastMessage($data))
    ->onConnection('sqs')
    ->onQueue('broadcasts');
```

<a name="customizing-the-notification-type"></a>
#### 自訂通知類型

除了您指定的資料之外，所有廣播通知也都有一個 `type` 欄位，其中包含通知的完整類別名稱。如果您想自訂通知的 `type`，可以在通知類別上定義 `broadcastType` 方法：

```php
/**
 * Get the type of the notification being broadcast.
 */
public function broadcastType(): string
{
    return 'broadcast.message';
}
```

<a name="listening-for-notifications"></a>
### 監聽通知

通知會在私人頻道上廣播，頻道名稱採用 `{notifiable}.{id}` 慣例格式化。因此，如果您要將通知傳送給 ID 為 `1` 的 `App\Models\User` 執行個體，通知會在 `App.Models.User.1` 私人頻道上廣播。使用 [Laravel Echo](/docs/{{version}}/broadcasting#client-side-installation) 時，您可以使用 `notification` 方法輕鬆在頻道上監聽通知：

```js
Echo.private('App.Models.User.' + userId)
    .notification((notification) => {
        console.log(notification.type);
    });
```

<a name="using-react-or-vue"></a>
#### 使用 React、Vue 或 Svelte

Laravel Echo 包含 React、Vue 與 Svelte 的 hook，讓監聽通知變得輕鬆簡單。首先，請叫用 `useEchoNotification` hook，它用於監聽通知。當使用它的元件卸載時，`useEchoNotification` hook 會自動離開頻道：

```js tab=React
import { useEchoNotification } from "@laravel/echo-react";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoNotification } from "@laravel/echo-vue";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEchoNotification } from "@laravel/echo-svelte";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
);
</script>
```

預設情況下，這個 hook 會監聽所有通知。若要指定您想監聽的通知類型，可以將字串或類型陣列提供給 `useEchoNotification`：

```js tab=React
import { useEchoNotification } from "@laravel/echo-react";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoNotification } from "@laravel/echo-vue";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
</script>
```

```svelte tab=Svelte
<script>
import { useEchoNotification } from "@laravel/echo-svelte";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
</script>
```

您也可以指定通知酬載資料的結構，提供更高的類型安全與編輯便利性：

```ts
type InvoicePaidNotification = {
    invoice_id: number;
    created_at: string;
};

useEchoNotification<InvoicePaidNotification>(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.invoice_id);
        console.log(notification.created_at);
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
```

<a name="customizing-the-notification-channel"></a>
#### 自訂通知頻道

如果您想自訂實體的廣播通知會在哪個頻道上廣播，可以在可通知實體上定義 `receivesBroadcastNotificationsOn` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * The channels the user receives notification broadcasts on.
     */
    public function receivesBroadcastNotificationsOn(): string
    {
        return 'users.'.$this->id;
    }
}
```

<a name="sms-notifications"></a>
## SMS 通知

<a name="sms-prerequisites"></a>
### 前置需求

Laravel 中的 SMS 通知傳送功能是由 [Vonage](https://www.vonage.com/)（前身為 Nexmo）提供。在您可以透過 Vonage 傳送通知之前，需要安裝 `laravel/vonage-notification-channel` 與 `guzzlehttp/guzzle` 套件：

```shell
composer require laravel/vonage-notification-channel guzzlehttp/guzzle
```

這個套件包含一個[設定檔](https://github.com/laravel/vonage-notification-channel/blob/3.x/config/vonage.php)。不過，您不需要將這個設定檔匯出到自己的應用程式。您可以直接使用 `VONAGE_KEY` 與 `VONAGE_SECRET` 環境變數來定義您的 Vonage 公開金鑰與密鑰。

定義金鑰之後，您應該設定 `VONAGE_SMS_FROM` 環境變數，定義您的 SMS 訊息預設應從哪個電話號碼傳送。您可以在 Vonage 控制面板中產生這個電話號碼：

```ini
VONAGE_SMS_FROM=15556666666
```

<a name="formatting-sms-notifications"></a>
### 格式化 SMS 通知

如果通知支援以 SMS 傳送，您應該在通知類別上定義 `toVonage` 方法。這個方法會接收 `$notifiable` 實體，並應回傳一個 `Illuminate\Notifications\Messages\VonageMessage` 執行個體：

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->content('Your SMS message content');
}
```

<a name="unicode-content"></a>
#### Unicode 內容

如果您的 SMS 訊息會包含 Unicode 字元，您應該在建構 `VonageMessage` 執行個體時呼叫 `unicode` 方法：

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->content('Your unicode message')
        ->unicode();
}
```

<a name="customizing-the-from-number"></a>
### 自訂「From」號碼

如果您想從與 `VONAGE_SMS_FROM` 環境變數所指定電話號碼不同的電話號碼傳送某些通知，可以在 `VonageMessage` 執行個體上呼叫 `from` 方法：

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->content('Your SMS message content')
        ->from('15554443333');
}
```

<a name="adding-a-client-reference"></a>
### 新增用戶端參考

如果您想追蹤每位使用者、團隊或用戶端的費用，可以為通知新增「用戶端參考」。Vonage 可讓您使用這個用戶端參考產生報表，以便更了解特定客戶的 SMS 使用情況。用戶端參考可以是任何最長 40 個字元的字串：

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->clientReference((string) $notifiable->id)
        ->content('Your SMS message content');
}
```

<a name="routing-sms-notifications"></a>
### 路由 SMS 通知

若要將 Vonage 通知路由到正確的電話號碼，請在可通知實體上定義一個 `routeNotificationForVonage` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Route notifications for the Vonage channel.
     */
    public function routeNotificationForVonage(Notification $notification): string
    {
        return $this->phone_number;
    }
}
```

<a name="slack-notifications"></a>
## Slack 通知

<a name="slack-prerequisites"></a>
### 前置需求

在傳送 Slack 通知之前，您應該透過 Composer 安裝 Slack 通知管道：

```shell
composer require laravel/slack-notification-channel
```

此外，您必須為您的 Slack 工作區建立一個 [Slack 應用程式](https://api.slack.com/apps?new_app=1)。

如果您只需要將通知傳送到建立應用程式的同一個 Slack 工作區，您應該確保您的應用程式具有 `chat:write`、`chat:write.public` 與 `chat:write.customize` 範圍。這些範圍可以在 Slack 中的「OAuth & Permissions」應用程式管理分頁中新增。

接著，複製應用程式的「Bot User OAuth Token」，並將其放入應用程式 `services.php` 設定檔中的 `slack` 設定陣列中。這個權杖可以在 Slack 中的「OAuth & Permissions」分頁中找到：

```php
'slack' => [
    'notifications' => [
        'bot_user_oauth_token' => env('SLACK_BOT_USER_OAUTH_TOKEN'),
        'channel' => env('SLACK_BOT_USER_DEFAULT_CHANNEL'),
    ],
],
```

<a name="slack-app-distribution"></a>
#### 應用程式發佈

如果您的應用程式要將通知傳送到由應用程式使用者擁有的外部 Slack 工作區，您需要透過 Slack「發佈」您的應用程式。應用程式發佈可以在 Slack 中應用程式的「Manage Distribution」分頁管理。應用程式發佈之後，您可以使用 [Socialite](/docs/{{version}}/socialite) 代表應用程式的使用者[取得 Slack Bot 權杖](/docs/{{version}}/socialite#slack-bot-scopes)。

<a name="formatting-slack-notifications"></a>
### 格式化 Slack 通知

如果通知支援以 Slack 訊息傳送，您應該在通知類別上定義 `toSlack` 方法。這個方法會接收 `$notifiable` 實體，並應回傳一個 `Illuminate\Notifications\Slack\SlackMessage` 執行個體。您可以使用 [Slack 的 Block Kit API](https://api.slack.com/block-kit) 建構豐富的通知。以下範例可以在 [Slack 的 Block Kit builder](https://app.slack.com/block-kit-builder/T01KWS6K23Z#%7B%22blocks%22:%5B%7B%22type%22:%22header%22,%22text%22:%7B%22type%22:%22plain_text%22,%22text%22:%22Invoice%20Paid%22%7D%7D,%7B%22type%22:%22context%22,%22elements%22:%5B%7B%22type%22:%22plain_text%22,%22text%22:%22Customer%20%231234%22%7D%5D%7D,%7B%22type%22:%22section%22,%22text%22:%7B%22type%22:%22plain_text%22,%22text%22:%22An%20invoice%20has%20been%20paid.%22%7D,%22fields%22:%5B%7B%22type%22:%22mrkdwn%22,%22text%22:%22*Invoice%20No:*%5Cn1000%22%7D,%7B%22type%22:%22mrkdwn%22,%22text%22:%22*Invoice%20Recipient:*%5Cntaylor@laravel.com%22%7D%5D%7D,%7B%22type%22:%22divider%22%7D,%7B%22type%22:%22section%22,%22text%22:%7B%22type%22:%22plain_text%22,%22text%22:%22Congratulations!%22%7D%7D%5D%7D) 中預覽：

```php
use Illuminate\Notifications\Slack\BlockKit\Blocks\ContextBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\SectionBlock;
use Illuminate\Notifications\Slack\SlackMessage;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    return (new SlackMessage)
        ->text('One of your invoices has been paid!')
        ->headerBlock('Invoice Paid')
        ->contextBlock(function (ContextBlock $block) {
            $block->text('Customer #1234');
        })
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('An invoice has been paid.');
            $block->field("*Invoice No:*\n1000")->markdown();
            $block->field("*Invoice Recipient:*\ntaylor@laravel.com")->markdown();
        })
        ->dividerBlock()
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('Congratulations!');
        });
}
```

<a name="using-slacks-block-kit-builder-template"></a>
#### 使用 Slack 的 Block Kit Builder 範本

您可以使用 Slack 的 Block Kit Builder 產生的原始 JSON 酬載傳遞給 `usingBlockKitTemplate` 方法，而不使用流暢的訊息建構方法來建構您的 Block Kit 訊息：

```php
use Illuminate\Notifications\Slack\SlackMessage;
use Illuminate\Support\Str;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    $template = <<<JSON
        {
          "blocks": [
            {
              "type": "header",
              "text": {
                "type": "plain_text",
                "text": "Team Announcement"
              }
            },
            {
              "type": "section",
              "text": {
                "type": "plain_text",
                "text": "We are hiring!"
              }
            }
          ]
        }
    JSON;

    return (new SlackMessage)
        ->usingBlockKitTemplate($template);
}
```

<a name="slack-interactivity"></a>
### Slack 互動性

Slack 的 Block Kit 通知系統提供了強大的功能來[處理使用者互動](https://api.slack.com/interactivity/handling)。若要使用這些功能，您的 Slack 應用程式應啟用「Interactivity」，並設定「Request URL」指向應用程式提供的 URL。這些設定可以在 Slack 中的「Interactivity & Shortcuts」應用程式管理分頁管理。

在以下使用 `actionsBlock` 方法的範例中，Slack 會將 `POST` 請求傳送到您的「Request URL」，並附上包含點擊按鈕的 Slack 使用者、所點擊按鈕的 ID 等資訊的酬載。接著，您的應用程式可以根據酬載決定要採取的動作。您也應該[驗證請求](https://api.slack.com/authentication/verifying-requests-from-slack)確實來自 Slack：

```php
use Illuminate\Notifications\Slack\BlockKit\Blocks\ActionsBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\ContextBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\SectionBlock;
use Illuminate\Notifications\Slack\SlackMessage;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    return (new SlackMessage)
        ->text('One of your invoices has been paid!')
        ->headerBlock('Invoice Paid')
        ->contextBlock(function (ContextBlock $block) {
            $block->text('Customer #1234');
        })
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('An invoice has been paid.');
        })
        ->actionsBlock(function (ActionsBlock $block) {
             // ID defaults to "button_acknowledge_invoice"...
            $block->button('Acknowledge Invoice')->primary();

            // Manually configure the ID...
            $block->button('Deny')->danger()->id('deny_invoice');
        });
}
```

<a name="slack-confirmation-modals"></a>
#### 確認強制回應視窗

如果您希望使用者在執行動作之前必須先確認，可以在定義按鈕時叫用 `confirm` 方法。`confirm` 方法接受一個訊息，以及一個接收 `ConfirmObject` 執行個體的閉包：

```php
use Illuminate\Notifications\Slack\BlockKit\Blocks\ActionsBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\ContextBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\SectionBlock;
use Illuminate\Notifications\Slack\BlockKit\Composites\ConfirmObject;
use Illuminate\Notifications\Slack\SlackMessage;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    return (new SlackMessage)
        ->text('One of your invoices has been paid!')
        ->headerBlock('Invoice Paid')
        ->contextBlock(function (ContextBlock $block) {
            $block->text('Customer #1234');
        })
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('An invoice has been paid.');
        })
        ->actionsBlock(function (ActionsBlock $block) {
            $block->button('Acknowledge Invoice')
                ->primary()
                ->confirm(
                    'Acknowledge the payment and send a thank you email?',
                    function (ConfirmObject $dialog) {
                        $dialog->confirm('Yes');
                        $dialog->deny('No');
                    }
                );
        });
}
```

<a name="inspecting-slack-blocks"></a>
#### 檢查 Slack 區塊

如果您想快速檢查您正在建構的區塊，可以在 `SlackMessage` 執行個體上叫用 `dd` 方法。`dd` 方法會產生並傾印一個指向 Slack [Block Kit Builder](https://app.slack.com/block-kit-builder/) 的 URL，該工具會在瀏覽器中顯示酬載與通知的預覽。您可以傳遞 `true` 給 `dd` 方法來傾印原始酬載：

```php
return (new SlackMessage)
    ->text('One of your invoices has been paid!')
    ->headerBlock('Invoice Paid')
    ->dd();
```

<a name="routing-slack-notifications"></a>
### 路由 Slack 通知

若要將 Slack 通知導向適當的 Slack 團隊與頻道，請在可通知模型上定義 `routeNotificationForSlack` 方法。這個方法可以回傳下列三種值之一：

- `null` - 表示將路由交由通知本身所設定的頻道處理。您可以在建構 `SlackMessage` 時使用 `to` 方法，在通知內設定頻道。
- 一個指定要將通知傳送到的 Slack 頻道的字串，例如 `#support-channel`。
- 一個 `SlackRoute` 執行個體，可讓您指定 OAuth 權杖與頻道名稱，例如 `SlackRoute::make($this->slack_channel, $this->slack_token)`。若要將通知傳送到外部工作區，就應該使用這個方法。

例如，從 `routeNotificationForSlack` 方法回傳 `#support-channel`，會將通知傳送到與應用程式 `services.php` 設定檔中 Bot User OAuth 權杖相關聯之工作區裡的 `#support-channel` 頻道：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Route notifications for the Slack channel.
     */
    public function routeNotificationForSlack(Notification $notification): mixed
    {
        return '#support-channel';
    }
}
```

<a name="notifying-external-slack-workspaces"></a>
### 通知外部 Slack 工作區

> [!NOTE]
> 在將通知傳送到外部 Slack 工作區之前，您的 Slack 應用程式必須先[發佈](#slack-app-distribution)。

當然，您經常會想將通知傳送到應用程式使用者所擁有的 Slack 工作區。這麼做時，您首先需要為該使用者取得 Slack OAuth 權杖。幸運的是，[Laravel Socialite](/docs/{{version}}/socialite) 包含 Slack 驅動程式，讓您可以輕鬆使用 Slack 驗證應用程式的使用者，並[取得 Bot 權杖](/docs/{{version}}/socialite#slack-bot-scopes)。

取得 Bot 權杖並將其儲存在應用程式的資料庫之後，您可以使用 `SlackRoute::make` 方法將通知路由到該使用者的工作區。此外，您的應用程式可能還需要提供機會，讓使用者指定通知應傳送到哪個頻道：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;
use Illuminate\Notifications\Slack\SlackRoute;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Route notifications for the Slack channel.
     */
    public function routeNotificationForSlack(Notification $notification): mixed
    {
        return SlackRoute::make($this->slack_channel, $this->slack_token);
    }
}
```

<a name="localizing-notifications"></a>
## 將通知在地化

Laravel 可讓您以 HTTP 請求目前地區設定以外的地區設定來傳送通知，而且如果通知已排入佇列，甚至會記住這個地區設定。

為了達成這一點，`Illuminate\Notifications\Notification` 類別提供了一個 `locale` 方法來設定所需的語言。當通知被評估時，應用程式會切換到這個地區設定，並在評估完成後回復到先前的地區設定：

```php
$user->notify((new InvoicePaid($invoice))->locale('es'));
```

多個可通知項目的在地化也可以透過 `Notification` 門面來實現：

```php
Notification::locale('es')->send(
    $users, new InvoicePaid($invoice)
);
```

<a name="user-preferred-locales"></a>
#### 使用者偏好的地區設定

有時應用程式會儲存每位使用者偏好的地區設定。透過在可通知模型上實作 `HasLocalePreference` 契約，您可以指示 Laravel 在傳送通知時使用這個儲存的地區設定：

```php
use Illuminate\Contracts\Translation\HasLocalePreference;

class User extends Model implements HasLocalePreference
{
    /**
     * Get the user's preferred locale.
     */
    public function preferredLocale(): string
    {
        return $this->locale;
    }
}
```

實作這個介面之後，Laravel 在傳送通知與 Mailable 給模型時，會自動使用偏好的地區設定。因此，使用這個介面時不需要呼叫 `locale` 方法：

```php
$user->notify(new InvoicePaid($invoice));
```

<a name="testing"></a>
## 測試

您可以使用 `Notification` 門面的 `fake` 方法來防止通知被傳送。通常，傳送通知與您實際測試的程式碼無關。大多數情況下，只要斷言 Laravel 被指示要傳送某則通知就足夠了。

呼叫 `Notification` 門面的 `fake` 方法之後，您可以接著斷言通知已被指示傳送給使用者，甚至檢查通知收到的資料：

```php tab=Pest
<?php

use App\Notifications\OrderShipped;
use Illuminate\Support\Facades\Notification;

test('orders can be shipped', function () {
    Notification::fake();

    // Perform order shipping...

    // Assert that no notifications were sent...
    Notification::assertNothingSent();

    // Assert a notification was sent to the given users...
    Notification::assertSentTo(
        [$user], OrderShipped::class
    );

    // Assert a notification was not sent...
    Notification::assertNotSentTo(
        [$user], AnotherNotification::class
    );

    // Assert a notification was sent twice...
    Notification::assertSentTimes(WeeklyReminder::class, 2);

    // Assert that a notification was sent to a user exactly once...
    Notification::assertSentToOnce($user, OrderShipped::class);

    // Assert that a given number of notifications were sent...
    Notification::assertCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Notifications\OrderShipped;
use Illuminate\Support\Facades\Notification;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Notification::fake();

        // Perform order shipping...

        // Assert that no notifications were sent...
        Notification::assertNothingSent();

        // Assert a notification was sent to the given users...
        Notification::assertSentTo(
            [$user], OrderShipped::class
        );

        // Assert a notification was not sent...
        Notification::assertNotSentTo(
            [$user], AnotherNotification::class
        );

        // Assert a notification was sent twice...
        Notification::assertSentTimes(WeeklyReminder::class, 2);

        // Assert that a notification was sent to a user exactly once...
        Notification::assertSentToOnce($user, OrderShipped::class);

        // Assert that a given number of notifications were sent...
        Notification::assertCount(3);
    }
}
```

您可以傳遞一個閉包給 `assertSentTo` 或 `assertNotSentTo` 方法，以斷言某則通過特定「真值測試」的通知已被傳送。如果至少有一則通知通過指定的真值測試而被傳送，那麼斷言就會成功：

```php
Notification::assertSentTo(
    $user,
    function (OrderShipped $notification, array $channels) use ($order) {
        return $notification->order->id === $order->id;
    }
);
```

或者，您可以將預期屬性值的陣列作為第三個引數傳遞給 `assertSentTo` 或 `assertNotSentTo`：

```php
Notification::assertSentTo($user, OrderShipped::class, ['order' => $order]);
```

所有指定的屬性都必須相符。數值會以嚴格相等來比較，而 Eloquent 模型則使用其 `is` 方法來比較。您也可以將預期屬性值的陣列作為第二個引數傳遞給 `assertSentOnDemand`。

<a name="testing-on-demand-notifications"></a>
#### 隨選通知

如果您測試的程式碼會傳送[隨選通知](#on-demand-notifications)，您可以使用 `assertSentOnDemand` 方法測試該隨選通知已被傳送：

```php
Notification::assertSentOnDemand(OrderShipped::class);
Notification::assertSentOnDemandOnce(OrderShipped::class);
```

透過將閉包作為第二個引數傳遞給 `assertSentOnDemand` 方法，您可以判斷隨選通知是否已傳送到正確的「路由」地址：

```php
Notification::assertSentOnDemand(
    OrderShipped::class,
    function (OrderShipped $notification, array $channels, object $notifiable) use ($user) {
        return $notifiable->routes['mail'] === $user->email;
    }
);
```

<a name="notification-events"></a>
## 通知事件

<a name="notification-sending-event"></a>
#### 通知傳送事件

當通知正在傳送時，通知系統會派送 `Illuminate\Notifications\Events\NotificationSending` 事件。這個事件包含「可通知」實體以及通知執行個體本身。您可以在應用程式中為這個事件建立[事件監聽器](/docs/{{version}}/events)：

```php
use Illuminate\Notifications\Events\NotificationSending;

class CheckNotificationStatus
{
    /**
     * Handle the event.
     */
    public function handle(NotificationSending $event): void
    {
        // ...
    }
}
```

如果 `NotificationSending` 事件的事件監聽器從其 `handle` 方法回傳 `false`，通知就不會被傳送：

```php
/**
 * Handle the event.
 */
public function handle(NotificationSending $event): bool
{
    return false;
}
```

在事件監聽器中，您可以存取事件上的 `notifiable`、`notification` 與 `channel` 屬性，以進一步了解通知收件者或通知本身：

```php
/**
 * Handle the event.
 */
public function handle(NotificationSending $event): void
{
    // $event->channel
    // $event->notifiable
    // $event->notification
}
```

<a name="notification-sent-event"></a>
#### 通知已傳送事件

當通知已傳送時，通知系統會派送 `Illuminate\Notifications\Events\NotificationSent` [事件](/docs/{{version}}/events)。這個事件包含「可通知」實體以及通知執行個體本身。您可以在應用程式中為這個事件建立[事件監聽器](/docs/{{version}}/events)：

```php
use Illuminate\Notifications\Events\NotificationSent;

class LogNotification
{
    /**
     * Handle the event.
     */
    public function handle(NotificationSent $event): void
    {
        // ...
    }
}
```

在事件監聽器中，您可以存取事件上的 `notifiable`、`notification`、`channel` 與 `response` 屬性，以進一步了解通知收件者或通知本身：

```php
/**
 * Handle the event.
 */
public function handle(NotificationSent $event): void
{
    // $event->channel
    // $event->notifiable
    // $event->notification
    // $event->response
}
```

<a name="custom-channels"></a>
## 自訂管道

Laravel 內建了少數幾個通知管道，但您可能需要撰寫自己的驅動程式來透過其他管道傳送通知。Laravel 讓這件事變得簡單。首先，請定義一個包含 `send` 方法的類別。這個方法應接收兩個引數：`$notifiable` 與 `$notification`。

在 `send` 方法中，您可以呼叫通知上的方法來取得您的管道可以理解的訊息物件，然後依您想要的方式將通知傳送給 `$notifiable` 執行個體：

```php
<?php

namespace App\Notifications;

use Illuminate\Notifications\Notification;

class VoiceChannel
{
    /**
     * Send the given notification.
     */
    public function send(object $notifiable, Notification $notification): void
    {
        $message = $notification->toVoice($notifiable);

        // Send notification to the $notifiable instance...
    }
}
```

定義好通知管道類別之後，您可以在任何通知的 `via` 方法中回傳該類別名稱。在這個範例中，通知的 `toVoice` 方法可以回傳您選擇用來表示語音訊息的任何物件。例如，您可能會定義自己的 `VoiceMessage` 類別來表示這些訊息：

```php
<?php

namespace App\Notifications;

use App\Notifications\Messages\VoiceMessage;
use App\Notifications\VoiceChannel;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification
{
    use Queueable;

    /**
     * Get the notification channels.
     */
    public function via(object $notifiable): string
    {
        return VoiceChannel::class;
    }

    /**
     * Get the voice representation of the notification.
     */
    public function toVoice(object $notifiable): VoiceMessage
    {
        // ...
    }
}
```
