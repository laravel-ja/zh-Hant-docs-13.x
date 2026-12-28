# 檔案儲存

- [簡介](#introduction)
- [設定](#configuration)
    - [本機驅動程式](#the-local-driver)
    - [公開磁碟](#the-public-disk)
    - [驅動程式先決條件](#driver-prerequisites)
    - [限定範圍、唯讀與讀穿式檔案系統](#scoped-and-read-only-filesystems)
    - [Amazon S3 相容檔案系統](#amazon-s3-compatible-filesystems)
- [取得磁碟執行個體](#obtaining-disk-instances)
    - [隨選磁碟](#on-demand-disks)
- [擷取檔案](#retrieving-files)
    - [下載檔案](#downloading-files)
    - [檔案 URL](#file-urls)
    - [暫時性 URL](#temporary-urls)
    - [檔案中繼資料](#file-metadata)
- [儲存檔案](#storing-files)
    - [前置與附加至檔案](#prepending-appending-to-files)
    - [複製與移動檔案](#copying-moving-files)
    - [自動串流](#automatic-streaming)
    - [檔案上傳](#file-uploads)
    - [檔案可見性](#file-visibility)
    - [圖片處理](#image-manipulation)
- [刪除檔案](#deleting-files)
- [目錄](#directories)
- [測試](#testing)
- [自訂檔案系統](#custom-filesystems)

<a name="introduction"></a>
## 簡介

拜 Frank de Jonge 所開發的優秀 [Flysystem](https://github.com/thephpleague/flysystem) PHP 套件之賜，Laravel 提供了強大的檔案系統抽象層。Laravel 的 Flysystem 整合為操作本機檔案系統、SFTP 與 Amazon S3 提供了簡單的驅動程式。更棒的是，由於每個系統的 API 都維持不變，在您的本機開發機器與正式伺服器之間切換這些儲存選項可說是非常簡單。

<a name="configuration"></a>
## 設定

Laravel 的檔案系統設定檔位於 `config/filesystems.php`。在此檔案中，您可以設定所有的檔案系統「磁碟」。每個磁碟代表特定的儲存驅動程式與儲存位置。設定檔中包含了每個支援的驅動程式的設定範例，以便您修改設定來反映您的儲存偏好與認證資料。

`local` 驅動程式會與儲存在執行 Laravel 應用程式之伺服器上的本機檔案互動，而 `sftp` 儲存驅動程式則用於以 SSH 金鑰為基礎的 FTP。`s3` 驅動程式用於寫入 Amazon 的 S3 雲端儲存服務。

> [!NOTE]
> 您可以設定任意數量的磁碟，甚至可以有多個使用相同驅動程式的磁碟。

<a name="the-local-driver"></a>
### 本機驅動程式

使用 `local` 驅動程式時，所有的檔案操作都相對於您在 `filesystems` 設定檔中定義的 `root` 目錄。根據預設，此值會設為 `storage/app/private` 目錄。因此，下列方法會寫入 `storage/app/private/example.txt`：

```php
use Illuminate\Support\Facades\Storage;

Storage::disk('local')->put('example.txt', 'Contents');
```

<a name="the-public-disk"></a>
### 公開磁碟

應用程式 `filesystems` 設定檔中所包含的 `public` 磁碟，是用於將來要供大眾公開存取的檔案。根據預設，`public` 磁碟會使用 `local` 驅動程式，並將其檔案儲存在 `storage/app/public` 中。

如果您的 `public` 磁碟使用 `local` 驅動程式，而您想讓這些檔案可從網頁存取，您應該建立從來源目錄 `storage/app/public` 指向目標目錄 `public/storage` 的符號連結：

若要建立符號連結，您可以使用 `storage:link` Artisan 指令：

```shell
php artisan storage:link
```

檔案儲存且符號連結建立完成之後，您可以使用 `asset` 輔助函式建立檔案的 URL：

```php
echo asset('storage/file.txt');
```

您可以在您的 `filesystems` 設定檔中設定其他符號連結。當您執行 `storage:link` 指令時，每個已設定的連結都會被建立：

```php
'links' => [
    public_path('storage') => storage_path('app/public'),
    public_path('images') => storage_path('app/images'),
],
```

`storage:unlink` 指令可用來移除您已設定的符號連結：

```shell
php artisan storage:unlink
```

<a name="driver-prerequisites"></a>
### 驅動程式先決條件

<a name="s3-driver-configuration"></a>
#### S3 驅動程式設定

在使用 S3 驅動程式之前，您需要透過 Composer 套件管理員安裝 Flysystem S3 套件：

```shell
composer require league/flysystem-aws-s3-v3 "^3.0" --with-all-dependencies
```

`config/filesystems.php` 設定檔中包含了 S3 磁碟的設定陣列。一般而言，您應該使用下列由 `config/filesystems.php` 設定檔所參照的環境變數來設定您的 S3 資訊與認證資料：

```ini
AWS_ACCESS_KEY_ID=<your-key-id>
AWS_SECRET_ACCESS_KEY=<your-secret-access-key>
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=<your-bucket-name>
AWS_USE_PATH_STYLE_ENDPOINT=false
```

為了方便起見，這些環境變數符合 AWS CLI 所使用的命名慣例。

<a name="ftp-driver-configuration"></a>
#### FTP 驅動程式設定

在使用 FTP 驅動程式之前，您需要透過 Composer 套件管理員安裝 Flysystem FTP 套件：

```shell
composer require league/flysystem-ftp "^3.0"
```

Laravel 的 Flysystem 整合與 FTP 搭配良好；不過，框架預設的 `config/filesystems.php` 設定檔中並未包含設定範例。如果您需要設定 FTP 檔案系統，可以使用下列設定範例：

```php
'ftp' => [
    'driver' => 'ftp',
    'host' => env('FTP_HOST'),
    'username' => env('FTP_USERNAME'),
    'password' => env('FTP_PASSWORD'),

    // Optional FTP Settings...
    // 'port' => env('FTP_PORT', 21),
    // 'root' => env('FTP_ROOT'),
    // 'passive' => true,
    // 'ssl' => true,
    // 'timeout' => 30,
],
```

<a name="sftp-driver-configuration"></a>
#### SFTP 驅動程式設定

在使用 SFTP 驅動程式之前，您需要透過 Composer 套件管理員安裝 Flysystem SFTP 套件：

```shell
composer require league/flysystem-sftp-v3 "^3.0"
```

Laravel 的 Flysystem 整合與 SFTP 搭配良好；不過，框架預設的 `config/filesystems.php` 設定檔中並未包含設定範例。如果您需要設定 SFTP 檔案系統，可以使用下列設定範例：

```php
'sftp' => [
    'driver' => 'sftp',
    'host' => env('SFTP_HOST'),

    // Settings for basic authentication...
    'username' => env('SFTP_USERNAME'),
    'password' => env('SFTP_PASSWORD'),

    // Settings for SSH key-based authentication with encryption password...
    'privateKey' => env('SFTP_PRIVATE_KEY'),
    'passphrase' => env('SFTP_PASSPHRASE'),

    // Settings for file / directory permissions...
    'visibility' => 'private', // `private` = 0600, `public` = 0644
    'directory_visibility' => 'private', // `private` = 0700, `public` = 0755

    // Optional SFTP Settings...
    // 'hostFingerprint' => env('SFTP_HOST_FINGERPRINT'),
    // 'maxTries' => 4,
    // 'passphrase' => env('SFTP_PASSPHRASE'),
    // 'port' => (int) env('SFTP_PORT', 22),
    // 'root' => env('SFTP_ROOT', ''),
    // 'timeout' => 30,
    // 'useAgent' => true,
],
```

<a name="scoped-and-read-only-filesystems"></a>
### 限定範圍、唯讀與讀穿式檔案系統

限定範圍磁碟可讓您定義一個檔案系統，其中所有路徑都會自動加上指定的路徑前綴。在建立限定範圍的檔案系統磁碟之前，您需要透過 Composer 套件管理員安裝額外的 Flysystem 套件：

```shell
composer require league/flysystem-path-prefixing "^3.0"
```

您可以透過定義使用 `scoped` 驅動程式的磁碟，為任何現有的檔案系統磁碟建立路徑限定範圍的執行個體。例如，您可以建立一個磁碟，將現有的 `s3` 磁碟限制在特定的路徑前綴，如此一來，使用您限定範圍磁碟的每個檔案操作都會使用該指定前綴：

```php
's3-videos' => [
    'driver' => 'scoped',
    'disk' => 's3',
    'prefix' => 'path/to/videos',
],
```

「唯讀」磁碟可讓您建立不允許寫入操作的檔案系統磁碟。在使用 `read-only` 設定選項之前，您需要透過 Composer 套件管理員安裝額外的 Flysystem 套件：

```shell
composer require league/flysystem-read-only "^3.0"
```

接著，您可以在一個或多個磁碟的設定陣列中包含 `read-only` 設定選項：

```php
's3-videos' => [
    'driver' => 's3',
    // ...
    'read-only' => true,
],
```

讀穿式磁碟可讓您在磁碟之間遷移檔案而不需停機。讀取檔案時，Laravel 會先檢查主要磁碟。如果檔案只存在於備援磁碟上，Laravel 會從備援磁碟讀取該檔案，並將其複製到主要磁碟以供未來的請求使用：

```php
'assets' => [
    'driver' => 'read-through',
    'primary' => 's3',
    'fallback' => 'legacy-s3',
],
```

寫入與目錄列表會以主要磁碟為目標。檔案是否存在與中繼資料的檢查則會使用任一個磁碟，而不會將檔案複製到主要磁碟。如果將備援檔案複製到主要磁碟失敗，根據預設讀取仍會成功。若要改為擲出例外，請將 `throw_on_promotion_failure` 設定選項設為 `true`。

<a name="amazon-s3-compatible-filesystems"></a>
### Amazon S3 相容檔案系統

根據預設，應用程式的 `filesystems` 設定檔會包含 `s3` 磁碟的磁碟設定。除了使用此磁碟與 [Amazon S3](https://aws.amazon.com/s3/) 互動之外，您還可以用它與任何相容於 S3 的檔案儲存服務互動，例如 [RustFS](https://github.com/rustfs/rustfs)、[DigitalOcean Spaces](https://www.digitalocean.com/products/spaces/)、[Vultr Object Storage](https://www.vultr.com/products/object-storage/)、[Cloudflare R2](https://www.cloudflare.com/developer-platform/products/r2/) 或 [Hetzner Cloud Storage](https://www.hetzner.com/storage/object-storage/)。

一般而言，在將磁碟的認證資料更新為與您打算使用的服務認證資料相符之後，您只需要更新 `endpoint` 設定選項的值即可。此選項的值通常是透過 `AWS_ENDPOINT` 環境變數定義：

```php
'endpoint' => env('AWS_ENDPOINT', 'https://rustfs:9000'),
```

<a name="obtaining-disk-instances"></a>
## 取得磁碟執行個體

`Storage` 門面可用來與您設定的任何磁碟互動。例如，您可以使用門面上的 `put` 方法，在預設磁碟上儲存頭像。如果您在呼叫 `Storage` 門面上的方法時未先呼叫 `disk` 方法，該方法呼叫會自動轉發至預設磁碟：

```php
use Illuminate\Support\Facades\Storage;

Storage::put('avatars/1', $content);
```

如果您的應用程式會與多個磁碟互動，您可以使用 `Storage` 門面上的 `disk` 方法來操作特定磁碟上的檔案：

```php
Storage::disk('s3')->put('avatars/1', $content);
```

<a name="on-demand-disks"></a>
### 隨選磁碟

有時您可能希望在執行階段使用指定的設定來建立磁碟，而不必讓該設定實際存在於應用程式的 `filesystems` 設定檔中。若要達成此目的，您可以將設定陣列傳遞給 `Storage` 門面的 `build` 方法：

```php
use Illuminate\Support\Facades\Storage;

$disk = Storage::build([
    'driver' => 'local',
    'root' => '/path/to/root',
]);

$disk->put('image.jpg', $content);
```

<a name="retrieving-files"></a>
## 擷取檔案

`get` 方法可用來擷取檔案的內容。此方法會傳回檔案的原始字串內容。請記住，所有檔案路徑都應該相對於磁碟的「root」位置指定：

```php
$contents = Storage::get('file.jpg');
```

如果您要擷取的檔案包含 JSON，您可以使用 `json` 方法擷取檔案並解碼其內容：

```php
$orders = Storage::json('orders.json');
```

`exists` 方法可用來判斷檔案是否存在於磁碟上：

```php
if (Storage::disk('s3')->exists('file.jpg')) {
    // ...
}
```

`missing` 方法可用來判斷檔案是否不存在於磁碟上：

```php
if (Storage::disk('s3')->missing('file.jpg')) {
    // ...
}
```

<a name="downloading-files"></a>
### 下載檔案

`download` 方法可用來產生回應，強制使用者的瀏覽器下載指定路徑的檔案。`download` 方法接受檔名作為方法的第二個引數，此檔名會決定使用者在檔案下載時所看到的檔名。最後，您可以將 HTTP 標頭的陣列傳遞給方法的第三個引數：

```php
return Storage::download('file.jpg');

return Storage::download('file.jpg', $name, $headers);
```

<a name="file-urls"></a>
### 檔案 URL

您可以使用 `url` 方法取得指定檔案的 URL。如果您使用 `local` 驅動程式，通常這只會在指定路徑前加上 `/storage`，並傳回檔案的相對 URL。如果您使用 `s3` 驅動程式，則會傳回完整的遠端 URL：

```php
use Illuminate\Support\Facades\Storage;

$url = Storage::url('file.jpg');
```

使用 `local` 驅動程式時，所有應供公開存取的檔案都應放在 `storage/app/public` 目錄中。此外，您應該在 `public/storage` 建立[符號連結](#the-public-disk)，指向 `storage/app/public` 目錄。

> [!WARNING]
> 使用 `local` 驅動程式時，`url` 的傳回值不會進行 URL 編碼。因此，我們建議您儲存檔案時一律使用可產生有效 URL 的名稱。

<a name="url-host-customization"></a>
#### 自訂 URL 主機

如果您想修改使用 `Storage` 門面所產生之 URL 的主機，您可以在磁碟的設定陣列中新增或變更 `url` 選項：

```php
'public' => [
    'driver' => 'local',
    'root' => storage_path('app/public'),
    'url' => env('APP_URL').'/storage',
    'visibility' => 'public',
    'throw' => false,
],
```

<a name="temporary-urls"></a>
### 暫時性 URL

使用 `temporaryUrl` 方法，您可以為使用 `local` 與 `s3` 驅動程式儲存的檔案建立暫時性 URL。此方法接受一個路徑與一個 `DateTime` 執行個體，用來指定 URL 應該到期的時間：

```php
use Illuminate\Support\Facades\Storage;

$url = Storage::temporaryUrl(
    'file.jpg', now()->plus(minutes: 5)
);
```

<a name="enabling-local-temporary-urls"></a>
#### 啟用本機暫時性 URL

如果您在 `local` 驅動程式支援暫時性 URL 之前就已開始開發應用程式，您可能需要啟用本機暫時性 URL。若要這麼做，請在 `config/filesystems.php` 設定檔中的 `local` 磁碟設定陣列內加上 `serve` 選項：

```php
'local' => [
    'driver' => 'local',
    'root' => storage_path('app/private'),
    'serve' => true, // [tl! add]
    'throw' => false,
],
```

<a name="s3-request-parameters"></a>
#### S3 請求參數

如果您需要指定額外的 [S3 請求參數](https://docs.aws.amazon.com/AmazonS3/latest/API/RESTObjectGET.html#RESTObjectGET-requests)，您可以將請求參數的陣列傳遞給 `temporaryUrl` 方法的第三個引數：

```php
$url = Storage::temporaryUrl(
    'file.jpg',
    now()->plus(minutes: 5),
    [
        'ResponseContentType' => 'application/octet-stream',
        'ResponseContentDisposition' => 'attachment; filename=file2.jpg',
    ]
);
```

<a name="customizing-temporary-urls"></a>
#### 自訂暫時性 URL

如果您需要自訂特定儲存磁碟建立暫時性 URL 的方式，您可以使用 `buildTemporaryUrlsUsing` 方法。例如，當您有控制器可讓您下載透過通常不支援暫時性 URL 的磁碟所儲存的檔案時，這會很有用。通常，此方法應該從服務提供者的 `boot` 方法中呼叫：

```php
<?php

namespace App\Providers;

use DateTime;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Facades\URL;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Storage::disk('local')->buildTemporaryUrlsUsing(
            function (string $path, DateTime $expiration, array $options) {
                return URL::temporarySignedRoute(
                    'files.download',
                    $expiration,
                    array_merge($options, ['path' => $path])
                );
            }
        );
    }
}
```

<a name="temporary-upload-urls"></a>
#### 暫時性上傳 URL

> [!WARNING]
> 只有 `s3` 與 `local` 驅動程式支援產生暫時性上傳 URL 的能力。

如果您需要產生暫時性 URL，用來直接從用戶端應用程式上傳檔案，您可以使用 `temporaryUploadUrl` 方法。此方法接受一個路徑與一個 `DateTime` 執行個體，用來指定 URL 應該到期的時間。`temporaryUploadUrl` 方法會傳回關聯陣列，該陣列可以被解構為上傳 URL 以及應包含在上傳請求中的標頭：

```php
use Illuminate\Support\Facades\Storage;

['url' => $url, 'headers' => $headers] = Storage::temporaryUploadUrl(
    'file.jpg', now()->plus(minutes: 5)
);
```

此方法主要適用於無伺服器環境，這類環境要求用戶端應用程式直接將檔案上傳到雲端儲存系統（例如 Amazon S3）。

<a name="file-metadata"></a>
### 檔案中繼資料

除了讀取與寫入檔案之外，Laravel 也可以提供檔案本身的資訊。例如，`size` 方法可用來取得檔案的大小（以位元組為單位）：

```php
use Illuminate\Support\Facades\Storage;

$size = Storage::size('file.jpg');
```

`lastModified` 方法會傳回檔案最後一次修改的 UNIX 時間戳記：

```php
$time = Storage::lastModified('file.jpg');
```

指定檔案的 MIME 類型可以透過 `mimeType` 方法取得：

```php
$mime = Storage::mimeType('file.jpg');
```

<a name="file-paths"></a>
#### 檔案路徑

您可以使用 `path` 方法取得指定檔案的路徑。如果您使用 `local` 驅動程式，這會傳回檔案的絕對路徑。如果您使用 `s3` 驅動程式，此方法會傳回檔案在 S3 儲存桶中的相對路徑：

```php
use Illuminate\Support\Facades\Storage;

$path = Storage::path('file.jpg');
```

<a name="storing-files"></a>
## 儲存檔案

`put` 方法可用來將檔案內容儲存在磁碟上。您也可以傳遞 PHP `resource` 給 `put` 方法，它會使用 Flysystem 底層的串流支援。請記住，所有檔案路徑都應該相對於為磁碟設定的「root」位置指定：

```php
use Illuminate\Support\Facades\Storage;

Storage::put('file.jpg', $contents);

Storage::put('file.jpg', $resource);
```

<a name="failed-writes"></a>
#### 寫入失敗

如果 `put` 方法（或其他「寫入」操作）無法將檔案寫入磁碟，則會傳回 `false`：

```php
if (! Storage::put('file.jpg', $contents)) {
    // The file could not be written to disk...
}
```

如果您願意，您可以在檔案系統磁碟的設定陣列中定義 `throw` 選項。當此選項定義為 `true` 時，像是 `put` 之類的「寫入」方法會在寫入操作失敗時擲出 `League\Flysystem\UnableToWriteFile` 的執行個體：

```php
'public' => [
    'driver' => 'local',
    // ...
    'throw' => true,
],
```

或者，您可以在檔案系統磁碟的設定陣列中定義 `report` 選項。當此選項定義為 `true` 時，Laravel 會在「寫入」操作失敗時使用應用程式的例外處理常式記錄底層例外，而不會擲出例外或中斷寫入操作的傳回值：

```php
'public' => [
    'driver' => 'local',
    // ...
    'report' => true,
],
```

如果 `throw` 與 `report` 選項都未定義，磁碟會在失敗時默默傳回 `false`，而底層例外也不會被擲出或記錄。

<a name="prepending-appending-to-files"></a>
### 前置與附加至檔案

`prepend` 與 `append` 方法可讓您在檔案的開頭或結尾寫入：

```php
Storage::prepend('file.log', 'Prepended Text');

Storage::append('file.log', 'Appended Text');
```

<a name="copying-moving-files"></a>
### 複製與移動檔案

`copy` 方法可用來將現有的檔案複製到磁碟上的新位置，而 `move` 方法則可用來重新命名現有檔案或將其移動到新位置：

```php
Storage::copy('old/file.jpg', 'new/file.jpg');

Storage::move('old/file.jpg', 'new/file.jpg');
```

您可以使用 `copyToDisk` 與 `moveToDisk` 方法將檔案複製或移動到另一個磁碟。除非您提供第三個引數，否則目的地磁碟上會使用來源檔案的路徑：

```php
Storage::disk('local')->copyToDisk('s3', 'reports/report.csv');

Storage::disk('local')->moveToDisk(
    's3', 'reports/report.csv', 'archive/report.csv'
);
```

如果您需要為目的地磁碟上的檔案指定[可見性](#file-visibility)或驅動程式特定的選項（例如 S3 的 `CacheControl` 標頭），您可以將它們作為第四個引數傳遞。您可以提供字串來只指定可見性，或提供選項陣列：

```php
Storage::disk('local')->moveToDisk('s3', 'tmp/avatar.jpg', 'avatars/1.jpg', 'public');

Storage::disk('local')->copyToDisk('s3', 'tmp/report.pdf', 'reports/report.pdf', [
    'visibility' => 'private',
    'CacheControl' => 'max-age=31536000',
]);
```

<a name="automatic-streaming"></a>
### 自動串流

將檔案串流到儲存位置可大幅減少記憶體使用量。如果您希望 Laravel 自動管理將指定檔案串流到您的儲存位置，您可以使用 `putFile` 或 `putFileAs` 方法。此方法接受 `Illuminate\Http\File` 或 `Illuminate\Http\UploadedFile` 執行個體，並會自動將檔案串流到您想要的位置：

```php
use Illuminate\Http\File;
use Illuminate\Support\Facades\Storage;

// Automatically generate a unique ID for filename...
$path = Storage::putFile('photos', new File('/path/to/photo'));

// Manually specify a filename...
$path = Storage::putFileAs('photos', new File('/path/to/photo'), 'photo.jpg');
```

關於 `putFile` 方法，有幾件重要的事需要注意。請注意，我們只指定了目錄名稱，而沒有指定檔名。根據預設，`putFile` 方法會產生唯一的 ID 作為檔名。檔案的副檔名會透過檢查檔案的 MIME 類型來決定。`putFile` 方法會傳回檔案的路徑，以便您將包含所產生檔名的路徑儲存在資料庫中。

`putFile` 與 `putFileAs` 方法也接受一個引數來指定所儲存檔案的「可見性」。如果您將檔案儲存在像是 Amazon S3 的雲端磁碟上，並希望該檔案可透過產生的 URL 公開存取，這會特別有用：

```php
Storage::putFile('photos', new File('/path/to/photo'), 'public');
```

<a name="file-uploads"></a>
### 檔案上傳

在網頁應用程式中，儲存檔案最常見的用途之一，就是儲存使用者上傳的檔案，例如照片與文件。Laravel 讓您能非常輕鬆地使用上傳檔案執行個體上的 `store` 方法來儲存上傳的檔案。請呼叫 `store` 方法並傳入您希望儲存上傳檔案的路徑：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class UserAvatarController extends Controller
{
    /**
     * Update the avatar for the user.
     */
    public function update(Request $request): string
    {
        $path = $request->file('avatar')->store('avatars');

        return $path;
    }
}
```

關於此範例，有幾件重要的事需要注意。請注意，我們只指定了目錄名稱，而沒有指定檔名。根據預設，`store` 方法會產生唯一的 ID 作為檔名。檔案的副檔名會透過檢查檔案的 MIME 類型來決定。`store` 方法會傳回檔案的路徑，以便您將包含所產生檔名的路徑儲存在資料庫中。

您也可以在 `Storage` 門面上呼叫 `putFile` 方法，以執行與上述範例相同的檔案儲存操作：

```php
$path = Storage::putFile('avatars', $request->file('avatar'));
```

<a name="specifying-a-file-name"></a>
#### 指定檔名

如果您不希望自動為所儲存的檔案指派檔名，您可以使用 `storeAs` 方法，它接受路徑、檔名以及（選填的）磁碟作為其引數：

```php
$path = $request->file('avatar')->storeAs(
    'avatars', $request->user()->id
);
```

您也可以在 `Storage` 門面上使用 `putFileAs` 方法，它會執行與上述範例相同的檔案儲存操作：

```php
$path = Storage::putFileAs(
    'avatars', $request->file('avatar'), $request->user()->id
);
```

> [!WARNING]
> 切勿從使用者提供的輸入推導 `storeAs` 或 `putFileAs` 的檔名引數。攻擊者可能提供像是 `shell.php` 的名稱，導致所儲存的檔案在可從網頁存取時被當作 PHP 執行。請使用 `hashName()` 或系統產生的識別碼作為所儲存的檔名，並在需要顯示原始名稱時另行保存它。

> [!WARNING]
> 無法列印與無效的 Unicode 字元會自動從檔案路徑中移除。因此，您可能希望在將檔案路徑傳遞給 Laravel 的檔案儲存方法之前先進行清理。檔案路徑會使用 `League\Flysystem\WhitespacePathNormalizer::normalizePath` 方法進行正規化。

<a name="specifying-a-disk"></a>
#### 指定磁碟

根據預設，此上傳檔案的 `store` 方法會使用您的預設磁碟。如果您想指定另一個磁碟，請將磁碟名稱作為第二個引數傳遞給 `store` 方法：

```php
$path = $request->file('avatar')->store(
    'avatars/'.$request->user()->id, 's3'
);
```

如果您使用 `storeAs` 方法，您可以將磁碟名稱作為方法的第三個引數傳遞：

```php
$path = $request->file('avatar')->storeAs(
    'avatars',
    $request->user()->id,
    's3'
);
```

<a name="other-uploaded-file-information"></a>
#### 其他上傳檔案資訊

如果您想取得上傳檔案的原始名稱與副檔名，您可以使用 `getClientOriginalName` 與 `getClientOriginalExtension` 方法：

```php
$file = $request->file('avatar');

$name = $file->getClientOriginalName();
$extension = $file->getClientOriginalExtension();
```

不過，請記住，`getClientOriginalName` 與 `getClientOriginalExtension` 方法被認為是不安全的，因為檔名與副檔名可能會被惡意使用者竄改。因此，您通常應該偏好使用 `hashName` 與 `extension` 方法來取得指定檔案上傳的名稱與副檔名：

```php
$file = $request->file('avatar');

$name = $file->hashName(); // Generate a unique, random name...
$extension = $file->extension(); // Determine the file's extension based on the file's MIME type...
```

<a name="file-visibility"></a>
### 檔案可見性

在 Laravel 的 Flysystem 整合中，「可見性」是跨多個平台的檔案權限的抽象概念。檔案可以宣告為 `public` 或 `private`。當檔案宣告為 `public` 時，您表示該檔案通常應該可供其他人存取。例如，使用 S3 驅動程式時，您可以擷取 `public` 檔案的 URL。

您可以透過 `put` 方法在寫入檔案時設定可見性：

```php
use Illuminate\Support\Facades\Storage;

Storage::put('file.jpg', $contents, 'public');
```

如果檔案已經儲存，其可見性可以透過 `getVisibility` 與 `setVisibility` 方法取得與設定：

```php
$visibility = Storage::getVisibility('file.jpg');

Storage::setVisibility('file.jpg', 'public');
```

與上傳檔案互動時，您可以使用 `storePublicly` 與 `storePubliclyAs` 方法，以 `public` 可見性儲存上傳的檔案：

```php
$path = $request->file('avatar')->storePublicly('avatars', 's3');

$path = $request->file('avatar')->storePubliclyAs(
    'avatars',
    $request->user()->id,
    's3'
);
```

<a name="image-manipulation"></a>
### 圖片處理

如果您需要在儲存上傳的圖片之前調整大小、裁剪或轉換格式，您可以使用 Laravel 的[圖片處理功能](/docs/{{version}}/images)：

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->toWebp()
    ->storePublicly('avatars', 'public');
```

您也可以從已儲存在您的某個檔案系統磁碟上的檔案建立圖片執行個體：

```php
$image = Storage::disk('public')->image('avatars/photo.jpg');
```

<a name="local-files-and-visibility"></a>
#### 本機檔案與可見性

使用 `local` 驅動程式時，`public` [可見性](#file-visibility)會對應到目錄的 `0755` 權限與檔案的 `0644` 權限。您可以修改應用程式 `filesystems` 設定檔中的權限對應：

```php
'local' => [
    'driver' => 'local',
    'root' => storage_path('app'),
    'permissions' => [
        'file' => [
            'public' => 0644,
            'private' => 0600,
        ],
        'dir' => [
            'public' => 0755,
            'private' => 0700,
        ],
    ],
    'throw' => false,
],
```

<a name="deleting-files"></a>
## 刪除檔案

`delete` 方法接受單一檔名或要刪除的檔案陣列：

```php
use Illuminate\Support\Facades\Storage;

Storage::delete('file.jpg');

Storage::delete(['file.jpg', 'file2.jpg']);
```

如有需要，您可以指定應從哪個磁碟刪除檔案：

```php
use Illuminate\Support\Facades\Storage;

Storage::disk('s3')->delete('path/file.jpg');
```

<a name="directories"></a>
## 目錄

<a name="get-all-files-within-a-directory"></a>
#### 取得目錄內的所有檔案

`files` 方法會傳回指定目錄內所有檔案的陣列。如果您想擷取指定目錄內包含子目錄在內的所有檔案清單，您可以使用 `allFiles` 方法：

```php
use Illuminate\Support\Facades\Storage;

$files = Storage::files($directory);

$files = Storage::allFiles($directory);
```

<a name="get-all-directories-within-a-directory"></a>
#### 取得目錄內的所有目錄

`directories` 方法會傳回指定目錄內所有目錄的陣列。如果您想擷取指定目錄內包含子目錄在內的所有目錄清單，您可以使用 `allDirectories` 方法：

```php
$directories = Storage::directories($directory);

$directories = Storage::allDirectories($directory);
```

<a name="create-a-directory"></a>
#### 建立目錄

`makeDirectory` 方法會建立指定的目錄，包括任何所需的子目錄：

```php
Storage::makeDirectory($directory);
```

<a name="delete-a-directory"></a>
#### 刪除目錄

最後，`deleteDirectory` 方法可用來移除目錄及其所有的檔案：

```php
Storage::deleteDirectory($directory);
```

<a name="testing"></a>
## 測試

`Storage` 門面的 `fake` 方法可讓您輕鬆地產生模擬磁碟，搭配 `Illuminate\Http\UploadedFile` 類別的檔案產生公用程式，可大幅簡化檔案上傳的測試。例如：

```php tab=Pest
<?php

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

test('albums can be uploaded', function () {
    Storage::fake('photos');

    $response = $this->json('POST', '/photos', [
        UploadedFile::fake()->image('photo1.jpg'),
        UploadedFile::fake()->image('photo2.jpg')
    ]);

    // Assert one or more files were stored...
    Storage::disk('photos')->assertExists('photo1.jpg');
    Storage::disk('photos')->assertExists(['photo1.jpg', 'photo2.jpg']);

    // Assert one or more files were not stored...
    Storage::disk('photos')->assertMissing('missing.jpg');
    Storage::disk('photos')->assertMissing(['missing.jpg', 'non-existing.jpg']);

    // Assert that the number of files in a given directory matches the expected count...
    Storage::disk('photos')->assertCount('/wallpapers', 2);

    // Assert that a given directory is empty...
    Storage::disk('photos')->assertDirectoryEmpty('/wallpapers');

    // Assert that the disk contains no files...
    Storage::disk('photos')->assertEmpty();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_albums_can_be_uploaded(): void
    {
        Storage::fake('photos');

        $response = $this->json('POST', '/photos', [
            UploadedFile::fake()->image('photo1.jpg'),
            UploadedFile::fake()->image('photo2.jpg')
        ]);

        // Assert one or more files were stored...
        Storage::disk('photos')->assertExists('photo1.jpg');
        Storage::disk('photos')->assertExists(['photo1.jpg', 'photo2.jpg']);

        // Assert one or more files were not stored...
        Storage::disk('photos')->assertMissing('missing.jpg');
        Storage::disk('photos')->assertMissing(['missing.jpg', 'non-existing.jpg']);

        // Assert that the number of files in a given directory matches the expected count...
        Storage::disk('photos')->assertCount('/wallpapers', 2);

        // Assert that a given directory is empty...
        Storage::disk('photos')->assertDirectoryEmpty('/wallpapers');

        // Assert that the disk contains no files...
        Storage::disk('photos')->assertEmpty();
    }
}
```

根據預設，`fake` 方法會刪除其暫存目錄中的所有檔案。如果您想保留這些檔案，可以改用「persistentFake」方法。如需測試檔案上傳的更多資訊，您可以參閱 [HTTP 測試說明文件中有關檔案上傳的資訊](/docs/{{version}}/http-tests#testing-file-uploads)。

> [!WARNING]
> `image` 方法需要 [GD 擴充功能](https://www.php.net/manual/en/book.image.php)。

<a name="custom-filesystems"></a>
## 自訂檔案系統

Laravel 的 Flysystem 整合內建支援數個「驅動程式」；不過，Flysystem 並不限於這些，它還擁有適用於許多其他儲存系統的介面卡。如果您想在 Laravel 應用程式中使用其中一個額外的介面卡，您可以建立自訂驅動程式。

為了定義自訂檔案系統，您將需要一個 Flysystem 介面卡。讓我們將由社群維護的 Dropbox 介面卡加入我們的專案：

```shell
composer require spatie/flysystem-dropbox
```

接著，您可以在應用程式的其中一個[服務提供者](/docs/{{version}}/providers)的 `boot` 方法中註冊驅動程式。若要達成此目的，您應該使用 `Storage` 門面的 `extend` 方法：

```php
<?php

namespace App\Providers;

use Illuminate\Contracts\Foundation\Application;
use Illuminate\Filesystem\FilesystemAdapter;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\ServiceProvider;
use League\Flysystem\Filesystem;
use Spatie\Dropbox\Client as DropboxClient;
use Spatie\FlysystemDropbox\DropboxAdapter;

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
        Storage::extend('dropbox', function (Application $app, array $config) {
            $adapter = new DropboxAdapter(new DropboxClient(
                $config['authorization_token']
            ));

            return new FilesystemAdapter(
                new Filesystem($adapter, $config),
                $adapter,
                $config
            );
        });
    }
}
```

`extend` 方法的第一個引數是驅動程式的名稱，第二個是接收 `$app` 與 `$config` 變數的閉包。該閉包必須傳回 `Illuminate\Filesystem\FilesystemAdapter` 的執行個體。`$config` 變數包含在 `config/filesystems.php` 中為指定磁碟所定義的值。

一旦您建立並註冊了該擴充功能的服務提供者，您就可以在 `config/filesystems.php` 設定檔中使用 `dropbox` 驅動程式。
