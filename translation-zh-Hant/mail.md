# 郵件

- [簡介](#introduction)
    - [設定](#configuration)
    - [驅動程式前置需求](#driver-prerequisites)
    - [容錯移轉設定](#failover-configuration)
    - [Round Robin 設定](#round-robin-configuration)
- [產生 Mailable](#generating-mailables)
- [撰寫 Mailable](#writing-mailables)
    - [設定寄件者](#configuring-the-sender)
    - [設定視圖](#configuring-the-view)
    - [視圖資料](#view-data)
    - [附件](#attachments)
    - [內嵌附件](#inline-attachments)
    - [可附加物件](#attachable-objects)
    - [標頭](#headers)
    - [標籤與中繼資料](#tags-and-metadata)
    - [自訂 Symfony 訊息](#customizing-the-symfony-message)
- [Markdown Mailable](#markdown-mailables)
    - [產生 Markdown Mailable](#generating-markdown-mailables)
    - [撰寫 Markdown 訊息](#writing-markdown-messages)
    - [自訂元件](#customizing-the-components)
- [傳送郵件](#sending-mail)
    - [將郵件排入佇列](#queueing-mail)
- [渲染 Mailable](#rendering-mailables)
    - [在瀏覽器中預覽 Mailable](#previewing-mailables-in-the-browser)
- [在地化 Mailable](#localizing-mailables)
- [測試](#testing-mailables)
    - [測試 Mailable 內容](#testing-mailable-content)
    - [測試 Mailable 傳送](#testing-mailable-sending)
- [郵件與本機開發](#mail-and-local-development)
- [事件](#events)
- [自訂傳輸](#custom-transports)
    - [其他 Symfony 傳輸](#additional-symfony-transports)

<a name="introduction"></a>
## 簡介

傳送電子郵件不必複雜。Laravel 提供了一個簡潔、簡單的電子郵件 API，其背後由廣受歡迎的 [Symfony Mailer](https://symfony.com/doc/current/mailer.html) 元件所驅動。Laravel 與 Symfony Mailer 提供了可透過 SMTP、Cloudflare、Mailgun、Postmark、Resend、Amazon SES 與 `sendmail` 傳送電子郵件的驅動程式，讓您能夠快速開始透過自己選擇的本機或雲端服務來傳送郵件。

<a name="configuration"></a>
### 設定

Laravel 的電子郵件服務可透過應用程式的 `config/mail.php` 設定檔進行設定。此檔案中設定的每個郵件傳送器都可以有自己獨特的設定，甚至自己獨特的「傳輸」，讓您的應用程式可以使用不同的電子郵件服務來傳送特定的電子郵件訊息。例如，您的應用程式可能會使用 Postmark 傳送交易型電子郵件，同時使用 Amazon SES 傳送大量電子郵件。

在您的 `mail` 設定檔中，您會找到一個 `mailers` 設定陣列。此陣列包含了 Laravel 所支援的每個主要郵件驅動程式／傳輸的範例設定項目，而 `default` 設定值則決定了當您的應用程式需要傳送電子郵件訊息時，預設會使用哪個郵件傳送器。

<a name="driver-prerequisites"></a>
### 驅動程式／傳輸前置需求

以 API 為基礎的驅動程式（例如 Mailgun、Postmark 與 Resend）通常比透過 SMTP 伺服器傳送郵件更簡單且更快速。只要情況允許，我們建議您使用這類驅動程式之一。

<a name="cloudflare-driver"></a>
#### Cloudflare 驅動程式

若要使用 Cloudflare 驅動程式，請透過 Composer 安裝 Symfony 的 HTTP Client：

```shell
composer require symfony/http-client
```

接著，您需要在應用程式的 `config/mail.php` 設定檔中進行兩項變更。首先，將您的預設郵件傳送器設為 `cloudflare`：

```php
'default' => env('MAIL_MAILER', 'cloudflare'),
```

其次，將下列設定陣列加入您的 `mailers` 陣列：

```php
'cloudflare' => [
    'transport' => 'cloudflare',
],
```

設定好應用程式的預設郵件傳送器之後，請將下列選項加入您的 `config/services.php` 設定檔：

```php
'cloudflare' => [
    'account_id' => env('CLOUDFLARE_ACCOUNT_ID'),
    'key' => env('CLOUDFLARE_KEY'),
],
```

<a name="mailgun-driver"></a>
#### Mailgun 驅動程式

若要使用 Mailgun 驅動程式，請透過 Composer 安裝 Symfony 的 Mailgun Mailer 傳輸：

```shell
composer require symfony/mailgun-mailer symfony/http-client
```

接著，您需要在應用程式的 `config/mail.php` 設定檔中進行兩項變更。首先，將您的預設郵件傳送器設為 `mailgun`：

```php
'default' => env('MAIL_MAILER', 'mailgun'),
```

其次，將下列設定陣列加入您的 `mailers` 陣列：

```php
'mailgun' => [
    'transport' => 'mailgun',
    // 'client' => [
    //     'timeout' => 5,
    // ],
],
```

設定好應用程式的預設郵件傳送器之後，請將下列選項加入您的 `config/services.php` 設定檔：

```php
'mailgun' => [
    'domain' => env('MAILGUN_DOMAIN'),
    'secret' => env('MAILGUN_SECRET'),
    'endpoint' => env('MAILGUN_ENDPOINT', 'api.mailgun.net'),
    'scheme' => 'https',
],
```

如果您不是使用美國的 [Mailgun 區域](https://documentation.mailgun.com/docs/mailgun/api-reference/api-overview#mailgun-regions)，您可以在 `services` 設定檔中定義您所在區域的端點：

```php
'mailgun' => [
    'domain' => env('MAILGUN_DOMAIN'),
    'secret' => env('MAILGUN_SECRET'),
    'endpoint' => env('MAILGUN_ENDPOINT', 'api.eu.mailgun.net'),
    'scheme' => 'https',
],
```

<a name="postmark-driver"></a>
#### Postmark 驅動程式

若要使用 [Postmark](https://postmarkapp.com/) 驅動程式，請透過 Composer 安裝 Symfony 的 Postmark Mailer 傳輸：

```shell
composer require symfony/postmark-mailer symfony/http-client
```

接著，將應用程式 `config/mail.php` 設定檔中的 `default` 選項設為 `postmark`。設定好應用程式的預設郵件傳送器之後，請確認您的 `config/services.php` 設定檔包含下列選項：

```php
'postmark' => [
    'key' => env('POSTMARK_API_KEY'),
],
```

如果您想指定特定郵件傳送器應使用的 Postmark 訊息串流，您可以在該郵件傳送器的設定陣列中加上 `message_stream_id` 設定選項。此設定陣列位於應用程式的 `config/mail.php` 設定檔中：

```php
'postmark' => [
    'transport' => 'postmark',
    'message_stream_id' => env('POSTMARK_MESSAGE_STREAM_ID'),
    // 'client' => [
    //     'timeout' => 5,
    // ],
],
```

如此一來，您也能夠設定多個使用不同訊息串流的 Postmark 郵件傳送器。

<a name="resend-driver"></a>
#### Resend 驅動程式

若要使用 [Resend](https://resend.com/) 驅動程式，請透過 Composer 安裝 Resend 的 PHP SDK：

```shell
composer require resend/resend-php
```

接著，將應用程式 `config/mail.php` 設定檔中的 `default` 選項設為 `resend`。設定好應用程式的預設郵件傳送器之後，請確認您的 `config/services.php` 設定檔包含下列選項：

```php
'resend' => [
    'key' => env('RESEND_API_KEY'),
],
```

<a name="ses-driver"></a>
#### SES 驅動程式

若要使用 Amazon SES 驅動程式，您必須先安裝 Amazon 的 AWS SDK for PHP。您可以透過 Composer 套件管理員安裝此程式庫：

```shell
composer require aws/aws-sdk-php
```

接著，將您的 `config/mail.php` 設定檔中的 `default` 選項設為 `ses`，並確認您的 `config/services.php` 設定檔包含下列選項：

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
],
```

若要透過工作階段權杖使用 AWS 的[暫時憑證](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html)，您可以在應用程式的 SES 設定中加上 `token` 鍵：

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'token' => env('AWS_SESSION_TOKEN'),
],
```

若要使用 SES 的[訂閱管理功能](https://docs.aws.amazon.com/ses/latest/dg/sending-email-subscription-management.html)，您可以在郵件訊息的 [headers](#headers) 方法所回傳的陣列中，回傳 `X-Ses-List-Management-Options` 標頭：

```php
/**
 * Get the message headers.
 */
public function headers(): Headers
{
    return new Headers(
        text: [
            'X-Ses-List-Management-Options' => 'contactListName=MyContactList;topicName=MyTopic',
        ],
    );
}
```

若要透過 SES 的[租戶](https://docs.aws.amazon.com/ses/latest/dg/tenants.html)傳送電子郵件，您可以從 `headers` 方法回傳 `X-Ses-Tenant-Name` 標頭。Laravel 會在傳送訊息時，將該標頭值作為 `TenantName` 選項傳遞給 SES：

```php
public function headers(): Headers
{
    return new Headers(
        text: [
            'X-Ses-Tenant-Name' => 'tenant-id',
        ],
    );
}
```

如果您想定義[其他選項](https://docs.aws.amazon.com/aws-sdk-php/v3/api/api-sesv2-2019-09-27.html#sendemail)，讓 Laravel 在傳送電子郵件時傳遞給 AWS SDK 的 `SendEmail` 方法，您可以在您的 `ses` 設定中定義 `options` 陣列：

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'options' => [
        'ConfigurationSetName' => 'MyConfigurationSet',
        'EmailTags' => [
            ['Name' => 'foo', 'Value' => 'bar'],
        ],
    ],
],
```

<a name="failover-configuration"></a>
### 容錯移轉設定

有時，您設定用來傳送應用程式郵件的外部服務可能會無法使用。在這種情況下，定義一個或多個備援郵件傳遞設定，以便在主要傳遞驅動程式無法使用時使用，可能會很有幫助。

為此，您應該在應用程式的 `mail` 設定檔中定義一個使用 `failover` 傳輸的郵件傳送器。應用程式 `failover` 郵件傳送器的設定陣列應包含一個 `mailers` 陣列，用來指定選擇已設定郵件傳送器進行傳遞的順序：

```php
'mailers' => [
    'failover' => [
        'transport' => 'failover',
        'mailers' => [
            'postmark',
            'mailgun',
            'sendmail',
        ],
        'retry_after' => 60,
    ],

    // ...
],
```

設定好使用 `failover` 傳輸的郵件傳送器之後，您需要在應用程式的 `.env` 檔案中將容錯移轉郵件傳送器設為預設郵件傳送器，才能使用容錯移轉功能：

```ini
MAIL_MAILER=failover
```

<a name="round-robin-configuration"></a>
### Round Robin 設定

`roundrobin` 傳輸可讓您將郵件工作量分散到多個郵件傳送器。若要開始使用，請在應用程式的 `mail` 設定檔中定義一個使用 `roundrobin` 傳輸的郵件傳送器。應用程式 `roundrobin` 郵件傳送器的設定陣列應包含一個 `mailers` 陣列，用來指定應使用哪些已設定的郵件傳送器進行傳遞：

```php
'mailers' => [
    'roundrobin' => [
        'transport' => 'roundrobin',
        'mailers' => [
            'ses',
            'postmark',
        ],
        'retry_after' => 60,
    ],

    // ...
],
```

定義好 round robin 郵件傳送器之後，您應該在應用程式的 `mail` 設定檔中，將其名稱指定為 `default` 設定鍵的值，將此郵件傳送器設為應用程式所使用的預設郵件傳送器：

```php
'default' => env('MAIL_MAILER', 'roundrobin'),
```

round robin 傳輸會從已設定的郵件傳送器清單中隨機選取一個郵件傳送器，然後為每封後續的電子郵件切換到下一個可用的郵件傳送器。與有助於達成*[高可用性](https://en.wikipedia.org/wiki/High_availability)*的 `failover` 傳輸相反，`roundrobin` 傳輸提供的是*[負載平衡](https://en.wikipedia.org/wiki/Load_balancing_(computing))*。

<a name="generating-mailables"></a>
## 產生 Mailable

在建立 Laravel 應用程式時，應用程式所傳送的每種電子郵件都會以一個「mailable」類別來表示。這些類別存放在 `app/Mail` 目錄中。如果您在應用程式中看不到此目錄，請不用擔心，因為當您使用 `make:mail` Artisan 指令建立第一個 mailable 類別時，系統就會為您產生該目錄：

```shell
php artisan make:mail OrderShipped
```

<a name="writing-mailables"></a>
## 撰寫 Mailable

產生 mailable 類別之後，請開啟它，讓我們來看看它的內容。Mailable 類別的設定是在幾個方法中完成，包括 `envelope`、`content` 與 `attachments` 方法。

`envelope` 方法會回傳一個 `Illuminate\Mail\Mailables\Envelope` 物件，用來定義訊息的主旨，有時也定義訊息的收件者。`content` 方法則回傳一個 `Illuminate\Mail\Mailables\Content` 物件，用來定義將用於產生訊息內容的 [Blade 範本](/docs/{{version}}/blade)。

<a name="configuring-the-sender"></a>
### 設定寄件者

<a name="using-the-envelope"></a>
#### 使用 Envelope

首先，讓我們來看看如何設定電子郵件的寄件者。換句話說，就是這封電子郵件「來自」誰。設定寄件者有兩種方式。第一種，您可以在訊息的 envelope 上指定「from」位址：

```php
use Illuminate\Mail\Mailables\Address;
use Illuminate\Mail\Mailables\Envelope;

/**
 * Get the message envelope.
 */
public function envelope(): Envelope
{
    return new Envelope(
        from: new Address('jeffrey@example.com', 'Jeffrey Way'),
        subject: 'Order Shipped',
    );
}
```

如果您願意，也可以指定 `replyTo` 位址：

```php
return new Envelope(
    from: new Address('jeffrey@example.com', 'Jeffrey Way'),
    replyTo: [
        new Address('taylor@example.com', 'Taylor Otwell'),
    ],
    subject: 'Order Shipped',
);
```

<a name="using-a-global-from-address"></a>
#### 使用全域 `from` 位址

不過，如果您的應用程式所有電子郵件都使用相同的「from」位址，那麼為您產生的每個 mailable 類別都加上這個位址可能會很麻煩。取而代之的是，您可以在 `config/mail.php` 設定檔中指定一個全域的「from」位址。如果 mailable 類別中沒有指定其他「from」位址，就會使用此位址：

```php
'from' => [
    'address' => env('MAIL_FROM_ADDRESS', 'hello@example.com'),
    'name' => env('MAIL_FROM_NAME', 'Example'),
],
```

此外，您也可以在 `config/mail.php` 設定檔中定義一個全域的「reply_to」位址：

```php
'reply_to' => [
    'address' => 'example@example.com',
    'name' => 'App Name',
],
```

<a name="configuring-the-view"></a>
### 設定視圖

在 mailable 類別的 `content` 方法中，您可以定義 `view`，也就是在渲染電子郵件內容時應使用哪個範本。由於每封電子郵件通常都會使用 [Blade 範本](/docs/{{version}}/blade) 來渲染其內容，因此您在建立電子郵件的 HTML 時，可以完整運用 Blade 範本引擎的強大功能與便利性：

```php
/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        view: 'mail.orders.shipped',
    );
}
```

> [!NOTE]
> 您可能想建立一個 `resources/views/mail` 目錄來存放所有電子郵件範本；不過，您也可以自由地將它們放在 `resources/views` 目錄中的任何位置。

<a name="plain-text-emails"></a>
#### 純文字電子郵件

如果您想定義電子郵件的純文字版本，您可以在建立訊息的 `Content` 定義時指定純文字範本。與 `view` 參數類似，`text` 參數應該是一個範本名稱，用來渲染電子郵件的內容。您可以自由地同時定義訊息的 HTML 版本與純文字版本：

```php
/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        view: 'mail.orders.shipped',
        text: 'mail.orders.shipped-text'
    );
}
```

為了清楚起見，`html` 參數可作為 `view` 參數的別名使用：

```php
return new Content(
    html: 'mail.orders.shipped',
    text: 'mail.orders.shipped-text'
);
```

<a name="view-data"></a>
### 視圖資料

<a name="via-public-properties"></a>
#### 透過公開屬性

通常，您會想將一些資料傳遞給視圖，以便在渲染電子郵件的 HTML 時使用。您可以透過兩種方式讓資料可供視圖使用。第一種，mailable 類別上定義的任何公開屬性都會自動提供給視圖使用。因此，舉例來說，您可以將資料傳入 mailable 類別的建構函式，並將該資料設定到類別上定義的公開屬性：

```php
<?php

namespace App\Mail;

use App\Models\Order;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct(
        public Order $order,
    ) {}

    /**
     * Get the message content definition.
     */
    public function content(): Content
    {
        return new Content(
            view: 'mail.orders.shipped',
        );
    }
}
```

資料設定到公開屬性之後，就會自動在您的視圖中提供使用，因此您可以像存取 Blade 範本中任何其他資料一樣來存取它：

```blade
<div>
    Price: {{ $order->price }}
</div>
```

<a name="via-the-with-parameter"></a>
#### 透過 `with` 參數：

如果您想在電子郵件的資料傳送至範本之前自訂其格式，您可以透過 `Content` 定義的 `with` 參數，手動將資料傳遞給視圖。通常，您仍會透過 mailable 類別的建構函式傳遞資料；不過，您應該將此資料設定為 `protected` 或 `private` 屬性，這樣資料就不會自動提供給範本使用：

```php
<?php

namespace App\Mail;

use App\Models\Order;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct(
        protected Order $order,
    ) {}

    /**
     * Get the message content definition.
     */
    public function content(): Content
    {
        return new Content(
            view: 'mail.orders.shipped',
            with: [
                'orderName' => $this->order->name,
                'orderPrice' => $this->order->price,
            ],
        );
    }
}
```

透過 `with` 參數傳遞資料之後，資料就會自動在您的視圖中提供使用，因此您可以像存取 Blade 範本中任何其他資料一樣來存取它：

```blade
<div>
    Price: {{ $orderPrice }}
</div>
```

<a name="attachments"></a>
### 附件

若要為電子郵件加上附件，您會將附件加入訊息 `attachments` 方法所回傳的陣列。首先，您可以透過提供檔案路徑給 `Attachment` 類別所提供的 `fromPath` 方法，來加入附件：

```php
use Illuminate\Mail\Mailables\Attachment;

/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromPath('/path/to/file'),
    ];
}
```

將檔案附加到訊息時，您也可以使用 `as` 與 `withMime` 方法，指定附件的顯示名稱及／或 MIME 類型：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromPath('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="attaching-files-from-disk"></a>
#### 從磁碟附加檔案

如果您已將檔案存放在您的某個[檔案系統磁碟](/docs/{{version}}/filesystem)上，您可以使用 `fromStorage` 附件方法將它附加到電子郵件：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file'),
    ];
}
```

當然，您也可以指定附件的名稱與 MIME 類型：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

如果您需要指定預設磁碟以外的儲存磁碟，可以使用 `fromStorageDisk` 方法：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorageDisk('s3', '/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="raw-data-attachments"></a>
#### 原始資料附件

`fromData` 附件方法可用來附加原始位元組字串作為附件。例如，如果您已在記憶體中產生 PDF，並想將它附加到電子郵件而不寫入磁碟，您可能會使用此方法。`fromData` 方法接受一個閉包，該閉包會解析原始資料位元組，以及應指派給附件的名稱：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromData(fn () => $this->pdf, 'Report.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="inline-attachments"></a>
### 內嵌附件

將內嵌圖片嵌入電子郵件通常很麻煩；不過，Laravel 提供了一個便利的方式來將圖片附加到您的電子郵件。若要嵌入內嵌圖片，請在電子郵件範本中使用 `$message` 變數上的 `embed` 方法。Laravel 會自動讓 `$message` 變數可供所有電子郵件範本使用，因此您不需要擔心需要手動傳遞它：

```blade
<body>
    Here is an image:

    <img src="{{ $message->embed($pathToImage) }}">
</body>
```

> [!WARNING]
> `$message` 變數在純文字訊息範本中無法使用，因為純文字訊息不會使用內嵌附件。

<a name="embedding-raw-data-attachments"></a>
#### 嵌入原始資料附件

如果您已經有想嵌入電子郵件範本的原始圖片資料字串，您可以呼叫 `$message` 變數上的 `embedData` 方法。呼叫 `embedData` 方法時，您需要提供應指派給內嵌圖片的檔名：

```blade
<body>
    Here is an image from raw data:

    <img src="{{ $message->embedData($data, 'example-image.jpg') }}">
</body>
```

<a name="attachable-objects"></a>
### 可附加物件

雖然透過簡單的字串路徑將檔案附加到訊息通常已經足夠，但在許多情況下，應用程式中的可附加實體會以類別來表示。例如，如果您的應用程式要將照片附加到訊息，您的應用程式可能也有一個代表該照片的 `Photo` 模型。在這種情況下，直接將 `Photo` 模型傳遞給 `attach` 方法，豈不是更方便嗎？可附加物件可讓您做到這一點。

若要開始使用，請在將可附加到訊息的物件上實作 `Illuminate\Contracts\Mail\Attachable` 介面。此介面要求您的類別定義一個 `toMailAttachment` 方法，該方法會回傳 `Illuminate\Mail\Attachment` 執行個體：

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Mail\Attachable;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Mail\Attachment;

class Photo extends Model implements Attachable
{
    /**
     * Get the attachable representation of the model.
     */
    public function toMailAttachment(): Attachment
    {
        return Attachment::fromPath('/path/to/file');
    }
}
```

定義好可附加物件之後，您可以在建立電子郵件訊息時，從 `attachments` 方法回傳該物件的執行個體：

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [$this->photo];
}
```

當然，附件資料可能會存放在遠端檔案儲存服務上，例如 Amazon S3。因此，Laravel 也允許您從存放在應用程式某個[檔案系統磁碟](/docs/{{version}}/filesystem)上的資料來產生附件執行個體：

```php
// Create an attachment from a file on your default disk...
return Attachment::fromStorage($this->path);

// Create an attachment from a file on a specific disk...
return Attachment::fromStorageDisk('backblaze', $this->path);
```

此外，您也可以透過記憶體中的資料來建立附件執行個體。若要達成這一點，請提供一個閉包給 `fromData` 方法。該閉包應回傳代表附件的原始資料：

```php
return Attachment::fromData(fn () => $this->content, 'Photo Name');
```

Laravel 也提供其他方法，可供您用來自訂附件。例如，您可以使用 `as` 與 `withMime` 方法來自訂檔案名稱與 MIME 類型：

```php
return Attachment::fromPath('/path/to/file')
    ->as('Photo Name')
    ->withMime('image/jpeg');
```

<a name="headers"></a>
### 標頭

有時您可能需要為要送出的訊息加上額外的標頭。例如，您可能需要設定自訂的 `Message-Id` 或其他任意文字標頭。

為此，請在您的 mailable 上定義一個 `headers` 方法。`headers` 方法應回傳一個 `Illuminate\Mail\Mailables\Headers` 執行個體。此類別接受 `messageId`、`references` 與 `text` 參數。當然，您可以只提供您特定訊息所需的參數：

```php
use Illuminate\Mail\Mailables\Headers;

/**
 * Get the message headers.
 */
public function headers(): Headers
{
    return new Headers(
        messageId: 'custom-message-id@example.com',
        references: ['previous-message@example.com'],
        text: [
            'X-Custom-Header' => 'Custom Value',
        ],
    );
}
```

<a name="tags-and-metadata"></a>
### 標籤與中繼資料

某些第三方電子郵件提供者（例如 Mailgun 與 Postmark）支援訊息「標籤」與「中繼資料」，可用來將應用程式所傳送的電子郵件分組與追蹤。您可以透過 `Envelope` 定義，為電子郵件訊息加上標籤與中繼資料：

```php
use Illuminate\Mail\Mailables\Envelope;

/**
 * Get the message envelope.
 *
 * @return \Illuminate\Mail\Mailables\Envelope
 */
public function envelope(): Envelope
{
    return new Envelope(
        subject: 'Order Shipped',
        tags: ['shipment'],
        metadata: [
            'order_id' => $this->order->id,
        ],
    );
}
```

如果您的應用程式使用 Mailgun 驅動程式，您可以查閱 Mailgun 的說明文件，以深入了解[標籤](https://documentation.mailgun.com/docs/mailgun/user-manual/tracking-messages/#tags)與[中繼資料](https://documentation.mailgun.com/docs/mailgun/user-manual/sending-messages/#attaching-metadata-to-messages)。同樣地，您也可以查閱 Postmark 的說明文件，以深入了解他們對[標籤](https://postmarkapp.com/blog/tags-support-for-smtp)與[中繼資料](https://postmarkapp.com/support/article/1125-custom-metadata-faq)的支援。

如果您的應用程式使用 Amazon SES 傳送電子郵件，您應該使用 `metadata` 方法，將 [SES「標籤」](https://docs.aws.amazon.com/ses/latest/APIReference/API_MessageTag.html)附加到訊息。

<a name="customizing-the-symfony-message"></a>
### 自訂 Symfony 訊息

Laravel 的郵件功能由 Symfony Mailer 所驅動。Laravel 允許您註冊自訂的回呼，這些回呼會在傳送訊息之前，以 Symfony Message 執行個體來叫用。這讓您有機會在訊息送出之前深入自訂訊息。若要達成這一點，請在您的 `Envelope` 定義上定義一個 `using` 參數：

```php
use Illuminate\Mail\Mailables\Envelope;
use Symfony\Component\Mime\Email;

/**
 * Get the message envelope.
 */
public function envelope(): Envelope
{
    return new Envelope(
        subject: 'Order Shipped',
        using: [
            function (Email $message) {
                // ...
            },
        ]
    );
}
```

<a name="markdown-mailables"></a>
## Markdown Mailable

Markdown mailable 訊息讓您能夠在 mailable 中使用[郵件通知](/docs/{{version}}/notifications#mail-notifications)的預先建置範本與元件。由於訊息是以 Markdown 撰寫，Laravel 能夠為訊息渲染美觀、回應式的 HTML 範本，同時自動產生對應的純文字版本。

<a name="generating-markdown-mailables"></a>
### 產生 Markdown Mailable

若要產生帶有對應 Markdown 範本的 mailable，您可以使用 `make:mail` Artisan 指令的 `--markdown` 選項：

```shell
php artisan make:mail OrderShipped --markdown=mail.orders.shipped
```

接著，在其 `content` 方法中設定 mailable 的 `Content` 定義時，請使用 `markdown` 參數而非 `view` 參數：

```php
use Illuminate\Mail\Mailables\Content;

/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        markdown: 'mail.orders.shipped',
        with: [
            'url' => $this->orderUrl,
        ],
    );
}
```

<a name="writing-markdown-messages"></a>
### 撰寫 Markdown 訊息

Markdown mailable 結合了 Blade 元件與 Markdown 語法，讓您能夠輕鬆建構郵件訊息，同時運用 Laravel 預先建置的電子郵件 UI 元件：

```blade
<x-mail::message>
# Order Shipped

Your order has been shipped!

<x-mail::button :url="$url">
View Order
</x-mail::button>

Thanks,<br>
{{ config('app.name') }}
</x-mail::message>
```

> [!NOTE]
> 撰寫 Markdown 電子郵件時，請勿使用過多的縮排。根據 Markdown 標準，Markdown 解析器會將縮排的內容渲染為程式碼區塊。

> [!WARNING]
> Blade 的 `{{ }}` 輸出陳述式會跳脫 HTML，但不會跳脫 Markdown，因此使用者提供的資料中的 Markdown 語法（例如連結與圖片）將會在電子郵件中被渲染。若要跳脫連結與圖片語法，請在您的 `AppServiceProvider` 的 `boot` 方法中叫用 `Illuminate\Mail\Markdown::withSecuredEncoding()`。

<a name="button-component"></a>
#### 按鈕元件

按鈕元件會渲染一個置中的按鈕連結。此元件接受兩個引數，一個 `url` 與一個可選的 `color`。支援的顏色有 `primary`、`success` 與 `error`。您可以依需求在訊息中加入任意數量的按鈕元件：

```blade
<x-mail::button :url="$url" color="success">
View Order
</x-mail::button>
```

<a name="panel-component"></a>
#### 面板元件

面板元件會將指定的文字區塊渲染在一個面板中，其背景顏色與訊息其餘部分略有不同。這讓您能夠將注意力吸引到特定的文字區塊：

```blade
<x-mail::panel>
This is the panel content.
</x-mail::panel>
```

<a name="table-component"></a>
#### 表格元件

表格元件可讓您將 Markdown 表格轉換為 HTML 表格。此元件接受 Markdown 表格作為其內容。表格欄的對齊方式可透過預設的 Markdown 表格對齊語法來支援：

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

您可以將所有的 Markdown 郵件元件匯出到自己的應用程式以進行自訂。若要匯出元件，請使用 `vendor:publish` Artisan 指令發布 `laravel-mail` 資產標籤：

```shell
php artisan vendor:publish --tag=laravel-mail
```

此指令會將 Markdown 郵件元件發布到 `resources/views/vendor/mail` 目錄。`mail` 目錄會包含 `html` 與 `text` 目錄，各自包含每個可用元件的對應表示。您可以隨意自由自訂這些元件。

<a name="customizing-the-css"></a>
#### 自訂 CSS

匯出元件之後，`resources/views/vendor/mail/html/themes` 目錄會包含一個 `default.css` 檔案。您可以自訂此檔案中的 CSS，而您的樣式將會自動轉換為 Markdown 郵件訊息的 HTML 表示中的行內 CSS 樣式。

如果您想為 Laravel 的 Markdown 元件建立一個全新的主題，您可以將 CSS 檔案放在 `html/themes` 目錄中。為您的 CSS 檔案命名並儲存之後，請更新應用程式 `config/mail.php` 設定檔中的 `theme` 選項，使其符合新主題的名稱。

若要為個別 mailable 自訂主題，您可以將 mailable 類別的 `$theme` 屬性設為傳送該 mailable 時應使用的主題名稱。

<a name="sending-mail"></a>
## 傳送郵件

若要傳送訊息，請使用 `Mail` [門面](/docs/{{version}}/facades) 上的 `to` 方法。`to` 方法接受電子郵件地址、使用者執行個體或使用者集合。如果您傳遞的是物件或物件集合，郵件傳送器在決定電子郵件的收件者時，會自動使用其 `email` 與 `name` 屬性，因此請確保您的物件上可以使用這些屬性。指定好收件者之後，您可以將 mailable 類別的執行個體傳遞給 `send` 方法：

```php
<?php

namespace App\Http\Controllers;

use App\Mail\OrderShipped;
use App\Models\Order;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Mail;

class OrderShipmentController extends Controller
{
    /**
     * Ship the given order.
     */
    public function store(Request $request): RedirectResponse
    {
        $order = Order::findOrFail($request->order_id);

        // Ship the order...

        Mail::to($request->user())->send(new OrderShipped($order));

        return redirect('/orders');
    }
}
```

傳送訊息時，您不僅限於指定「to」收件者。您可以將各自的「to」、「cc」與「bcc」收件者方法串接在一起，自由設定這些收件者：

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->send(new OrderShipped($order));
```

<a name="looping-over-recipients"></a>
#### 對收件者進行迴圈

有時，您可能需要透過逐一迭代收件者／電子郵件地址陣列，將 mailable 傳送給收件者清單。不過，由於 `to` 方法會將電子郵件地址附加到 mailable 的收件者清單，因此每次迴圈迭代都會再寄一封電子郵件給所有先前的收件者。因此，您應始終為每個收件者重新建立 mailable 執行個體：

```php
foreach (['taylor@example.com', 'dries@example.com'] as $recipient) {
    Mail::to($recipient)->send(new OrderShipped($order));
}
```

<a name="sending-mail-via-a-specific-mailer"></a>
#### 透過特定郵件傳送器傳送郵件

根據預設，Laravel 會使用應用程式 `mail` 設定檔中設定為 `default` 郵件傳送器的郵件傳送器來傳送電子郵件。不過，您可以使用 `mailer` 方法來使用特定的郵件傳送器設定傳送訊息：

```php
Mail::mailer('postmark')
    ->to($request->user())
    ->send(new OrderShipped($order));
```

<a name="queueing-mail"></a>
### 將郵件排入佇列

<a name="queueing-a-mail-message"></a>
#### 將郵件訊息排入佇列

由於傳送電子郵件訊息可能會對應用程式的回應時間造成負面影響，許多開發人員會選擇將電子郵件訊息排入佇列以便在背景傳送。Laravel 透過其內建的[統一佇列 API](/docs/{{version}}/queues) 讓這件事變得輕鬆。若要將郵件訊息排入佇列，請在指定訊息的收件者之後，使用 `Mail` 門面的 `queue` 方法：

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->queue(new OrderShipped($order));
```

此方法會自動負責將任務推送到佇列，以便在背景傳送訊息。在使用此功能之前，您需要[設定您的佇列](/docs/{{version}}/queues)。

<a name="delayed-message-queueing"></a>
#### 延遲訊息佇列

如果您想延遲已排入佇列的電子郵件訊息之傳送，您可以使用 `later` 方法。`later` 方法的第一個引數接受一個 `DateTime` 執行個體，用來指出訊息應在何時傳送：

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->later(now()->plus(minutes: 10), new OrderShipped($order));
```

> [!WARNING]
> Amazon SQS 佇列服務的最大延遲時間為 15 分鐘。

<a name="pushing-to-specific-queues"></a>
#### 推送到特定佇列

由於使用 `make:mail` 指令產生的所有 mailable 類別都使用了 `Illuminate\Bus\Queueable` trait，您可以在任何 mailable 類別執行個體上呼叫 `onQueue` 與 `onConnection` 方法，讓您指定訊息的連線與佇列名稱：

```php
$message = (new OrderShipped($order))
    ->onConnection('sqs')
    ->onQueue('emails');

Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->queue($message);
```

或者，您可以在 mailable 類別上使用 `Connection` 與 `Queue` 屬性來指定連線與佇列：

```php
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Queue;

#[Connection('sqs')]
#[Queue('emails')]
class OrderShipped extends Mailable
{
    // ...
}
```

<a name="queueing-by-default"></a>
#### 預設排入佇列

如果您有希望一律排入佇列的 mailable 類別，您可以在該類別上實作 `ShouldQueue` 契約。現在，即使您在寄送郵件時呼叫 `send` 方法，由於該 mailable 實作了此契約，它仍然會被排入佇列：

```php
use Illuminate\Contracts\Queue\ShouldQueue;

class OrderShipped extends Mailable implements ShouldQueue
{
    // ...
}
```

<a name="queued-mailables-and-database-transactions"></a>
#### 已排入佇列的 Mailable 與資料庫交易

當已排入佇列的 mailable 在資料庫交易中被派送時，它們可能會在資料庫交易提交之前就被佇列處理。發生這種情況時，您在資料庫交易期間對模型或資料庫記錄所做的任何更新，可能尚未反映在資料庫中。此外，在交易期間建立的任何模型或資料庫記錄，也可能還不存在於資料庫中。如果您的 mailable 依賴這些模型，當處理傳送已排入佇列 mailable 的任務時，可能會發生非預期的錯誤。

如果您佇列連線的 `after_commit` 設定選項設為 `false`，您仍然可以在傳送郵件訊息時呼叫 `afterCommit` 方法，指出特定的已排入佇列 mailable 應在所有開啟中的資料庫交易提交之後才派送：

```php
Mail::to($request->user())->send(
    (new OrderShipped($order))->afterCommit()
);
```

或者，您也可以從您的 mailable 建構函式中呼叫 `afterCommit` 方法：

```php
<?php

namespace App\Mail;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable implements ShouldQueue
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct()
    {
        $this->afterCommit();
    }
}
```

> [!NOTE]
> 若想深入了解如何因應這些問題，請參閱關於[已排入佇列的任務與資料庫交易](/docs/{{version}}/queues#jobs-and-database-transactions)的說明文件。

<a name="queued-email-failures"></a>
#### 佇列郵件失敗

當已排入佇列的電子郵件失敗時，如果已排入佇列的 mailable 類別上已定義 `failed` 方法，該方法就會被叫用。導致該佇列電子郵件失敗的 `Throwable` 執行個體將會傳遞給 `failed` 方法：

```php
<?php

namespace App\Mail;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;
use Throwable;

class OrderDelayed extends Mailable implements ShouldQueue
{
    use SerializesModels;

    /**
     * Handle a queued email's failure.
     */
    public function failed(Throwable $exception): void
    {
        // ...
    }
}
```

<a name="rendering-mailables"></a>
## 渲染 Mailable

有時您可能想擷取 mailable 的 HTML 內容而不實際傳送它。若要達成這一點，您可以呼叫 mailable 的 `render` 方法。此方法會將 mailable 經評估後的 HTML 內容以字串形式回傳：

```php
use App\Mail\InvoicePaid;
use App\Models\Invoice;

$invoice = Invoice::find(1);

return (new InvoicePaid($invoice))->render();
```

<a name="previewing-mailables-in-the-browser"></a>
### 在瀏覽器中預覽 Mailable

在設計 mailable 的範本時，像一般的 Blade 範本一樣，在瀏覽器中快速預覽渲染後的 mailable 會很方便。因此，Laravel 允許您直接從路由閉包或控制器回傳任何 mailable。當回傳 mailable 時，它會被渲染並顯示在瀏覽器中，讓您能夠快速預覽其設計，而不需要將它傳送到實際的電子郵件地址：

```php
Route::get('/mailable', function () {
    $invoice = App\Models\Invoice::find(1);

    return new App\Mail\InvoicePaid($invoice);
});
```

<a name="localizing-mailables"></a>
## 在地化 Mailable

Laravel 允許您以不同於請求目前地區設定的地區設定來傳送 mailable，而且如果郵件被排入佇列，甚至會記住此地區設定。

若要達成這一點，`Mail` 門面提供了 `locale` 方法來設定想要的語言。當 mailable 的範本正在被評估時，應用程式會切換到此地區設定，並在評估完成後還原回先前的地區設定：

```php
Mail::to($request->user())->locale('es')->send(
    new OrderShipped($order)
);
```

<a name="user-preferred-locales"></a>
#### 使用者偏好的地區設定

有時，應用程式會儲存每位使用者偏好的地區設定。透過在您的一個或多個模型上實作 `HasLocalePreference` 契約，您可以指示 Laravel 在傳送郵件時使用這個已儲存的地區設定：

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

實作此介面之後，Laravel 在傳送 mailable 與通知給模型時，會自動使用偏好的地區設定。因此，使用此介面時不需要呼叫 `locale` 方法：

```php
Mail::to($request->user())->send(new OrderShipped($order));
```

<a name="testing-mailables"></a>
## 測試

<a name="testing-mailable-content"></a>
### 測試 Mailable 內容

Laravel 提供了多種方法來檢查 mailable 的結構。此外，Laravel 也提供了幾個便利的方法，用來測試您的 mailable 是否包含您預期的內容：

```php tab=Pest
use App\Mail\InvoicePaid;
use App\Models\User;

test('mailable content', function () {
    $user = User::factory()->create();

    $mailable = new InvoicePaid($user);

    $mailable->assertFrom('jeffrey@example.com');
    $mailable->assertTo('taylor@example.com');
    $mailable->assertHasCc('abigail@example.com');
    $mailable->assertHasBcc('victoria@example.com');
    $mailable->assertHasReplyTo('tyler@example.com');
    $mailable->assertHasSubject('Invoice Paid');
    $mailable->assertHasTag('example-tag');
    $mailable->assertHasMetadata('key', 'value');

    $mailable->assertSeeInHtml($user->email);
    $mailable->assertDontSeeInHtml('Invoice Not Paid');
    $mailable->assertSeeInOrderInHtml(['Invoice Paid', 'Thanks']);

    $mailable->assertSeeInText($user->email);
    $mailable->assertDontSeeInText('Invoice Not Paid');
    $mailable->assertSeeInOrderInText(['Invoice Paid', 'Thanks']);

    $mailable->assertHasAttachment('/path/to/file');
    $mailable->assertHasAttachment(Attachment::fromPath('/path/to/file'));
    $mailable->assertHasAttachedData($pdfData, 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorage('/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorageDisk('s3', '/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
});
```

```php tab=PHPUnit
use App\Mail\InvoicePaid;
use App\Models\User;

public function test_mailable_content(): void
{
    $user = User::factory()->create();

    $mailable = new InvoicePaid($user);

    $mailable->assertFrom('jeffrey@example.com');
    $mailable->assertTo('taylor@example.com');
    $mailable->assertHasCc('abigail@example.com');
    $mailable->assertHasBcc('victoria@example.com');
    $mailable->assertHasReplyTo('tyler@example.com');
    $mailable->assertHasSubject('Invoice Paid');
    $mailable->assertHasTag('example-tag');
    $mailable->assertHasMetadata('key', 'value');

    $mailable->assertSeeInHtml($user->email);
    $mailable->assertDontSeeInHtml('Invoice Not Paid');
    $mailable->assertSeeInOrderInHtml(['Invoice Paid', 'Thanks']);

    $mailable->assertSeeInText($user->email);
    $mailable->assertDontSeeInText('Invoice Not Paid');
    $mailable->assertSeeInOrderInText(['Invoice Paid', 'Thanks']);

    $mailable->assertHasAttachment('/path/to/file');
    $mailable->assertHasAttachment(Attachment::fromPath('/path/to/file'));
    $mailable->assertHasAttachedData($pdfData, 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorage('/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorageDisk('s3', '/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
}
```

如您所預期，「HTML」斷言會確認 mailable 的 HTML 版本包含指定的字串，而「text」斷言則會確認 mailable 的純文字版本包含指定的字串。

<a name="testing-mailable-sending"></a>
### 測試 Mailable 傳送

我們建議將 mailable 內容的測試，與斷言指定 mailable 已「傳送」給特定使用者的測試分開進行。通常，mailable 的內容與您正在測試的程式碼無關，只要斷言 Laravel 已被指示要傳送指定的 mailable 就足夠了。

您可以使用 `Mail` 門面的 `fake` 方法來防止郵件被實際傳送。呼叫 `Mail` 門面的 `fake` 方法之後，您就可以斷言 mailable 已被指示要傳送給使用者，甚至檢查 mailable 所接收到的資料：

```php tab=Pest
<?php

use App\Mail\OrderShipped;
use Illuminate\Support\Facades\Mail;

test('orders can be shipped', function () {
    Mail::fake();

    // Perform order shipping...

    // Assert that no mailables were sent...
    Mail::assertNothingSent();

    // Assert that a mailable was sent...
    Mail::assertSent(OrderShipped::class);

    // Assert a mailable was sent twice...
    Mail::assertSent(OrderShipped::class, 2);

    // Assert a mailable was sent to an email address...
    Mail::assertSent(OrderShipped::class, 'example@laravel.com');

    // Assert a mailable was sent to multiple email addresses...
    Mail::assertSent(OrderShipped::class, ['example@laravel.com', '...']);

    // Assert a mailable was not sent...
    Mail::assertNotSent(AnotherMailable::class);

    // Assert a mailable was sent twice...
    Mail::assertSentTimes(OrderShipped::class, 2);

    // Assert that a mailable was sent exactly once...
    Mail::assertSentOnce(OrderShipped::class);

    // Assert 3 total mailables were sent...
    Mail::assertSentCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Mail\OrderShipped;
use Illuminate\Support\Facades\Mail;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Mail::fake();

        // Perform order shipping...

        // Assert that no mailables were sent...
        Mail::assertNothingSent();

        // Assert that a mailable was sent...
        Mail::assertSent(OrderShipped::class);

        // Assert a mailable was sent twice...
        Mail::assertSent(OrderShipped::class, 2);

        // Assert a mailable was sent to an email address...
        Mail::assertSent(OrderShipped::class, 'example@laravel.com');

        // Assert a mailable was sent to multiple email addresses...
        Mail::assertSent(OrderShipped::class, ['example@laravel.com', '...']);

        // Assert a mailable was not sent...
        Mail::assertNotSent(AnotherMailable::class);

        // Assert a mailable was sent twice...
        Mail::assertSentTimes(OrderShipped::class, 2);

        // Assert that a mailable was sent exactly once...
        Mail::assertSentOnce(OrderShipped::class);

        // Assert 3 total mailables were sent...
        Mail::assertSentCount(3);
    }
}
```

如果您要將 mailable 排入佇列以便在背景傳送，您應該使用 `assertQueued` 方法而非 `assertSent`：

```php
Mail::assertQueued(OrderShipped::class);
Mail::assertQueuedOnce(OrderShipped::class);
Mail::assertNotQueued(OrderShipped::class);
Mail::assertNothingQueued();
Mail::assertQueuedCount(3);
```

您也可以使用 `assertOutgoingCount` 方法，斷言已傳送或已排入佇列的 mailable 總數：

```php
Mail::assertOutgoingCount(3);
```

您可以將閉包傳遞給 `assertSent`、`assertNotSent`、`assertQueued` 或 `assertNotQueued` 方法，以斷言某個已傳送的 mailable 通過指定的「真值測試」。如果至少有一個已傳送的 mailable 通過指定的真值測試，則該斷言就會成功：

```php
Mail::assertSent(function (OrderShipped $mail) use ($order) {
    return $mail->order->id === $order->id;
});
```

呼叫 `Mail` 門面的斷言方法時，所提供閉包接受的 mailable 執行個體會提供有用的方法來檢查該 mailable：

```php
Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) use ($user) {
    return $mail->hasTo($user->email) &&
           $mail->hasCc('...') &&
           $mail->hasBcc('...') &&
           $mail->hasReplyTo('...') &&
           $mail->hasFrom('...') &&
           $mail->hasSubject('...') &&
           $mail->hasMetadata('order_id', $mail->order->id) &&
           $mail->usesMailer('ses');
});
```

mailable 執行個體也包含幾個有用的方法，可用來檢查 mailable 上的附件：

```php
use Illuminate\Mail\Mailables\Attachment;

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) {
    return $mail->hasAttachment(
        Attachment::fromPath('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf')
    );
});

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) {
    return $mail->hasAttachment(
        Attachment::fromStorageDisk('s3', '/path/to/file')
    );
});

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) use ($pdfData) {
    return $mail->hasAttachment(
        Attachment::fromData(fn () => $pdfData, 'name.pdf')
    );
});
```

您可能已經注意到，有兩個方法用來斷言郵件未被傳送：`assertNotSent` 與 `assertNotQueued`。有時您可能希望斷言沒有任何郵件被傳送**或**排入佇列。若要達成這一點，您可以使用 `assertNothingOutgoing` 與 `assertNotOutgoing` 方法：

```php
Mail::assertNothingOutgoing();

Mail::assertNotOutgoing(function (OrderShipped $mail) use ($order) {
    return $mail->order->id === $order->id;
});
```

<a name="mail-and-local-development"></a>
## 郵件與本機開發

在開發會傳送電子郵件的應用程式時，您可能不想真的將電子郵件寄到實際的電子郵件地址。Laravel 提供了幾種方式，可在本機開發期間「停用」電子郵件的實際傳送。

<a name="log-driver"></a>
#### 日誌驅動程式

`log` 郵件驅動程式不會實際傳送您的電子郵件，而是會將所有電子郵件訊息寫入您的日誌檔案以便檢查。通常，此驅動程式只會在本機開發期間使用。如需深入了解如何依環境設定應用程式的更多資訊，請查看[設定說明文件](/docs/{{version}}/configuration#environment-configuration)。

<a name="mailtrap"></a>
#### HELO / Mailtrap Email Sandbox / Mailpit

或者，您可以使用像 [HELO](https://usehelo.com) 或 [Mailtrap Email Sandbox](https://mailtrap.io/email-sandbox/) 的服務，搭配 `smtp` 驅動程式，將您的電子郵件訊息傳送到一個「虛擬」信箱，您可以在真正的電子郵件用戶端中檢視這些訊息。這種方式的好處是讓您能夠在 Mailtrap Email Sandbox 的訊息檢視器中實際檢查最終的電子郵件。

如果您使用 [Laravel Sail](/docs/{{version}}/sail)，您可以使用 [Mailpit](https://github.com/axllent/mailpit) 來預覽您的訊息。當 Sail 正在執行時，您可以透過下列網址存取 Mailpit 介面：`http://localhost:8025`。

<a name="using-a-global-to-address"></a>
#### 使用全域 `to` 位址

最後，您可以透過叫用 `Mail` 門面提供的 `alwaysTo` 方法，指定一個全域的「to」位址。通常，此方法應從應用程式其中一個服務提供者的 `boot` 方法中呼叫：

```php
use Illuminate\Support\Facades\Mail;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    if ($this->app->environment('local')) {
        Mail::alwaysTo('taylor@example.com');
    }
}
```

使用 `alwaysTo` 方法時，郵件訊息上任何額外的「cc」或「bcc」位址都會被移除。

<a name="events"></a>
## 事件

Laravel 在傳送郵件訊息時會派送兩個事件。`MessageSending` 事件會在訊息傳送之前派送，而 `MessageSent` 事件則會在訊息傳送之後派送。請記住，這些事件是在郵件被*傳送*時派送，而不是在郵件被排入佇列時派送。您可以在應用程式中為這些事件建立[事件監聽器](/docs/{{version}}/events)：

```php
use Illuminate\Mail\Events\MessageSending;
// use Illuminate\Mail\Events\MessageSent;

class LogMessage
{
    /**
     * Handle the event.
     */
    public function handle(MessageSending $event): void
    {
        // ...
    }
}
```

<a name="custom-transports"></a>
## 自訂傳輸

Laravel 內含多種郵件傳輸；不過，您可能想自行撰寫傳輸，以透過 Laravel 預設不支援的其他服務來傳遞電子郵件。若要開始使用，請定義一個繼承 `Symfony\Component\Mailer\Transport\AbstractTransport` 類別的類別。接著，在您的傳輸上實作 `doSend` 與 `__toString` 方法：

```php
<?php

namespace App\Mail;

use MailchimpTransactional\ApiClient;
use Symfony\Component\Mailer\SentMessage;
use Symfony\Component\Mailer\Transport\AbstractTransport;
use Symfony\Component\Mime\Address;
use Symfony\Component\Mime\MessageConverter;

class MailchimpTransport extends AbstractTransport
{
    /**
     * Create a new Mailchimp transport instance.
     */
    public function __construct(
        protected ApiClient $client,
    ) {
        parent::__construct();
    }

    /**
     * {@inheritDoc}
     */
    protected function doSend(SentMessage $message): void
    {
        $email = MessageConverter::toEmail($message->getOriginalMessage());

        $this->client->messages->send(['message' => [
            'from_email' => $email->getFrom(),
            'to' => collect($email->getTo())->map(function (Address $email) {
                return ['email' => $email->getAddress(), 'type' => 'to'];
            })->all(),
            'subject' => $email->getSubject(),
            'text' => $email->getTextBody(),
        ]]);
    }

    /**
     * Get the string representation of the transport.
     */
    public function __toString(): string
    {
        return 'mailchimp';
    }
}
```

定義好自訂傳輸之後，您可以透過 `Mail` 門面提供的 `extend` 方法來註冊它。通常，這應該在應用程式的 `AppServiceProvider` 的 `boot` 方法中完成。傳遞給 `extend` 方法的閉包會收到一個 `$config` 引數。此引數會包含在應用程式 `config/mail.php` 設定檔中為該郵件傳送器定義的設定陣列：

```php
use App\Mail\MailchimpTransport;
use Illuminate\Support\Facades\Mail;
use MailchimpTransactional\ApiClient;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Mail::extend('mailchimp', function (array $config = []) {
        $client = new ApiClient;

        $client->setApiKey($config['key']);

        return new MailchimpTransport($client);
    });
}
```

定義並註冊好自訂傳輸之後，您可以在應用程式的 `config/mail.php` 設定檔中建立一個使用新傳輸的郵件傳送器定義：

```php
'mailchimp' => [
    'transport' => 'mailchimp',
    'key' => env('MAILCHIMP_API_KEY'),
    // ...
],
```

<a name="additional-symfony-transports"></a>
### 其他 Symfony 傳輸

Laravel 內含對某些現有 Symfony 維護的郵件傳輸（例如 Mailgun 與 Postmark）的支援。不過，您可能想擴充 Laravel 以支援更多 Symfony 維護的傳輸。您可以透過 Composer 安裝必要的 Symfony 郵件傳送器，並將該傳輸註冊到 Laravel 來達成。例如，您可以安裝並註冊「Brevo」（前身為「Sendinblue」）Symfony 郵件傳送器：

```shell
composer require symfony/brevo-mailer symfony/http-client
```

安裝 Brevo 郵件傳送器套件之後，您可以將 Brevo API 憑證的項目加入應用程式的 `services` 設定檔：

```php
'brevo' => [
    'key' => env('BREVO_API_KEY'),
],
```

接著，您可以使用 `Mail` 門面的 `extend` 方法將該傳輸註冊到 Laravel。通常，這應該在服務提供者的 `boot` 方法中完成：

```php
use Illuminate\Support\Facades\Mail;
use Symfony\Component\Mailer\Bridge\Brevo\Transport\BrevoTransportFactory;
use Symfony\Component\Mailer\Transport\Dsn;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Mail::extend('brevo', function () {
        return (new BrevoTransportFactory)->create(
            new Dsn(
                'brevo+api',
                'default',
                config('services.brevo.key')
            )
        );
    });
}
```

註冊好傳輸之後，您可以在應用程式的 `config/mail.php` 設定檔中建立一個使用新傳輸的郵件傳送器定義：

```php
'brevo' => [
    'transport' => 'brevo',
    // ...
],
```
