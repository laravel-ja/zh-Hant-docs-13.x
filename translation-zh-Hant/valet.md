# Laravel Valet

- [簡介](#introduction)
- [安裝](#installation)
    - [升級 Valet](#upgrading-valet)
- [提供網站服務](#serving-sites)
    - [「park」指令](#the-park-command)
    - [「link」指令](#the-link-command)
    - [使用 TLS 保護網站](#securing-sites)
    - [提供預設網站](#serving-a-default-site)
    - [個別網站的 PHP 版本](#per-site-php-versions)
- [分享網站](#sharing-sites)
    - [在區域網路上分享網站](#sharing-sites-on-your-local-network)
- [網站專屬環境變數](#site-specific-environment-variables)
- [代理服務](#proxying-services)
- [自訂 Valet 驅動程式](#custom-valet-drivers)
    - [本機驅動程式](#local-drivers)
- [其他 Valet 指令](#other-valet-commands)
- [Valet 目錄與檔案](#valet-directories-and-files)
    - [磁碟存取](#disk-access)

<a name="introduction"></a>
## 簡介

> [!NOTE]
> 正在尋找在 macOS 或 Windows 上更輕鬆開發 Laravel 應用程式的方法嗎？請查看 [Laravel Herd](https://herd.laravel.com)。Herd 包含開始進行 Laravel 開發所需的一切，包括 Valet、PHP 與 Composer。

[Laravel Valet](https://github.com/laravel/valet) 是為 macOS 極簡主義者打造的開發環境。Laravel Valet 會設定您的 Mac，使其在機器啟動時一律於背景執行 [Nginx](https://www.nginx.com/)。接著，Valet 會使用 [DnsMasq](https://en.wikipedia.org/wiki/Dnsmasq)，代理 `*.test` 網域上的所有請求，使其指向您本機上安裝的網站。

換句話說，Valet 是個速度極快的 Laravel 開發環境，僅使用約 7 MB 的記憶體。Valet 並非 [Sail](/docs/{{version}}/sail) 或 [Homestead](/docs/{{version}}/homestead) 的完整替代品，但如果您想要靈活的基本功能、偏好極致的速度，或是在記憶體有限的機器上工作，它提供了一個絕佳的替代方案。

開箱即用，Valet 支援的項目包括但不限於：

<style>
    #valet-support > ul {
        column-count: 3; -moz-column-count: 3; -webkit-column-count: 3;
        line-height: 1.9;
    }
</style>

<div id="valet-support" markdown="1">

- [Laravel](https://laravel.com)
- [Bedrock](https://roots.io/bedrock/)
- [CakePHP 3](https://cakephp.org)
- [ConcreteCMS](https://www.concretecms.com/)
- [Contao](https://contao.org/en/)
- [Craft](https://craftcms.com)
- [Drupal](https://www.drupal.org/)
- [ExpressionEngine](https://www.expressionengine.com/)
- [Jigsaw](https://jigsaw.tighten.co)
- [Joomla](https://www.joomla.org/)
- [Katana](https://github.com/themsaid/katana)
- [Kirby](https://getkirby.com/)
- [Magento](https://magento.com/)
- [OctoberCMS](https://octobercms.com/)
- [Sculpin](https://sculpin.io/)
- [Slim](https://www.slimframework.com)
- [Statamic](https://statamic.com)
- 靜態 HTML
- [Symfony](https://symfony.com)
- [WordPress](https://wordpress.org)
- [Zend](https://framework.zend.com)

</div>

不過，您可以使用自己的[自訂驅動程式](#custom-valet-drivers)來擴充 Valet。

<a name="installation"></a>
## 安裝

> [!WARNING]
> Valet 需要 macOS 與 [Homebrew](https://brew.sh/)。安裝前，您應確保沒有其他程式（例如 Apache 或 Nginx）正繫結到您本機的 80 連接埠。

開始之前，您首先需要確保 Homebrew 為最新版本，請使用 `update` 指令：

```shell
brew update
```

接著，您應使用 Homebrew 安裝 PHP：

```shell
brew install php
```

安裝 PHP 之後，您就可以安裝 [Composer 套件管理員](https://getcomposer.org)了。此外，您應確認 `$HOME/.composer/vendor/bin` 目錄位於您系統的「PATH」中。Composer 安裝完成後，您可以將 Laravel Valet 安裝為全域 Composer 套件：

```shell
composer global require laravel/valet
```

最後，您可以執行 Valet 的 `install` 指令。這會設定並安裝 Valet 與 DnsMasq。此外，Valet 所依賴的常駐程式也會設定為在系統開機時一併啟動：

```shell
valet install
```

Valet 安裝完成後，請在終端機中使用類似 `ping foobar.test` 的指令，嘗試 ping 任何 `*.test` 網域。如果 Valet 安裝正確，您應該會看到該網域在 `127.0.0.1` 上回應。

每次機器開機時，Valet 都會自動啟動其所需的服務。

<a name="php-versions"></a>
#### PHP 版本

> [!NOTE]
> 除了修改全域 PHP 版本外，您也可以透過 `isolate` [指令](#per-site-php-versions)，指示 Valet 使用個別網站的 PHP 版本。

Valet 可讓您使用 `valet use php@version` 指令切換 PHP 版本。如果指定的 PHP 版本尚未安裝，Valet 會透過 Homebrew 進行安裝：

```shell
valet use php@8.2

valet use php
```

您也可以在專案的根目錄建立 `.valetrc` 檔案。`.valetrc` 檔案應包含該網站應使用的 PHP 版本：

```shell
php=php@8.2
```

建立此檔案後，您只需執行 `valet use` 指令，該指令便會透過讀取此檔案來判斷網站偏好的 PHP 版本。

> [!WARNING]
> 即使您安裝了多個 PHP 版本，Valet 一次也只會提供一個 PHP 版本的服務。

<a name="database"></a>
#### 資料庫

如果您的應用程式需要資料庫，請參考 [DBngin](https://dbngin.com)，它提供免費、一體成形的資料庫管理工具，包含 MySQL、PostgreSQL 與 Redis。安裝 DBngin 之後，您可以使用 `root` 使用者名稱，並以空字串作為密碼，連線至 `127.0.0.1` 上的資料庫。

<a name="resetting-your-installation"></a>
#### 重設您的安裝

如果您在讓 Valet 安裝正常運作時遇到問題，執行 `composer global require laravel/valet` 指令，接著執行 `valet install`，將會重設您的安裝，並可解決各種問題。在罕見的情況下，可能需要執行 `valet uninstall --force` 後再執行 `valet install`，以對 Valet 進行「強制重設」。

<a name="upgrading-valet"></a>
### 升級 Valet

您可以在終端機中執行 `composer global require laravel/valet` 指令來更新 Valet 安裝。升級後，建議執行 `valet install` 指令，以便 Valet 在必要時對您的設定檔進行其他升級。

<a name="upgrading-to-valet-4"></a>
#### 升級至 Valet 4

如果您要從 Valet 3 升級至 Valet 4，請採取以下步驟，以正確升級您的 Valet 安裝：

<div class="content-list" markdown="1">

- 如果您曾新增 `.valetphprc` 檔案來自訂網站的 PHP 版本，請將每個 `.valetphprc` 檔案重新命名為 `.valetrc`。然後，在 `.valetrc` 檔案的現有內容前面加上 `php=`。
- 更新任何自訂驅動程式，使其符合新驅動程式系統的命名空間、副檔名、型別提示與傳回型別提示。您可以參考 Valet 的 [SampleValetDriver](https://github.com/laravel/valet/blob/d7787c025e60abc24a5195dc7d4c5c6f2d984339/cli/stubs/SampleValetDriver.php) 作為範例。
- 如果您使用 PHP 7.1 - 7.4 來為網站提供服務，請確保您仍使用 Homebrew 安裝 8.0 或更高版本的 PHP，因為 Valet 會使用此版本（即使它不是您主要連結的版本）來執行它的一些指令碼。

</div>

<a name="serving-sites"></a>
## 提供網站服務

Valet 安裝完成後，您就可以開始為 Laravel 應用程式提供服務了。Valet 提供兩個指令來協助您為應用程式提供服務：`park` 與 `link`。

<a name="the-park-command"></a>
### `park` 指令

`park` 指令會在您的機器上註冊一個包含您應用程式的目錄。目錄一旦以 Valet 完成「停放」後，該目錄內的所有目錄都可以在網頁瀏覽器中透過 `http://<directory-name>.test` 存取：

```shell
cd ~/Sites

valet park
```

就是這麼簡單。現在，您在「已停放」目錄內建立的任何應用程式，都會自動使用 `http://<directory-name>.test` 的命名慣例來提供服務。因此，如果您的已停放目錄包含一個名為「laravel」的目錄，該目錄內的應用程式即可透過 `http://laravel.test` 存取。此外，Valet 也會自動允許您使用萬用字元子網域（`http://foo.laravel.test`）存取該網站。

<a name="the-link-command"></a>
### `link` 指令

`link` 指令也可以用來為您的 Laravel 應用程式提供服務。如果您想為目錄中的單一網站提供服務，而不是整個目錄，這個指令會很有用：

```shell
cd ~/Sites/laravel

valet link
```

使用 `link` 指令將應用程式連結至 Valet 之後，您可以使用其目錄名稱來存取該應用程式。因此，上述範例中連結的網站可以透過 `http://laravel.test` 存取。此外，Valet 也會自動允許您使用萬用字元子網域（`http://foo.laravel.test`）存取該網站。

如果您想在不同的主機名稱上為應用程式提供服務，可以將主機名稱傳遞給 `link` 指令。例如，您可以執行以下指令，讓應用程式可以透過 `http://application.test` 使用：

```shell
cd ~/Sites/laravel

valet link application
```

當然，您也可以使用 `link` 指令在子網域上為應用程式提供服務：

```shell
valet link api.application
```

您可以執行 `links` 指令來顯示所有已連結目錄的清單：

```shell
valet links
```

`unlink` 指令可用來移除網站的符號連結：

```shell
cd ~/Sites/laravel

valet unlink
```

<a name="securing-sites"></a>
### 使用 TLS 保護網站

根據預設，Valet 會透過 HTTP 為網站提供服務。不過，如果您想使用 HTTP/2 透過加密的 TLS 為網站提供服務，可以使用 `secure` 指令。例如，如果您的網站正由 Valet 在 `laravel.test` 網域上提供服務，您應該執行以下指令來保護它：

```shell
valet secure laravel
```

若要「取消保護」網站並還原為透過純 HTTP 提供其流量，請使用 `unsecure` 指令。與 `secure` 指令一樣，此指令接受您想要取消保護的主機名稱：

```shell
valet unsecure laravel
```

<a name="serving-a-default-site"></a>
### 提供預設網站

有時，您可能希望將 Valet 設定為在造訪未知的 `test` 網域時提供一個「預設」網站，而不是 `404`。若要達成此目的，您可以在 `~/.config/valet/config.json` 設定檔中新增一個 `default` 選項，其中包含應作為預設網站的網站路徑：

    "default": "/Users/Sally/Sites/example-site",

<a name="per-site-php-versions"></a>
### 個別網站的 PHP 版本

根據預設，Valet 會使用您全域的 PHP 安裝來為網站提供服務。不過，如果您需要在不同網站之間支援多個 PHP 版本，可以使用 `isolate` 指令來指定特定網站應使用哪個 PHP 版本。`isolate` 指令會設定 Valet，為位於您目前工作目錄中的網站使用指定的 PHP 版本：

```shell
cd ~/Sites/example-site

valet isolate php@8.0
```

如果您的網站名稱與包含它的目錄名稱不符，您可以使用 `--site` 選項指定網站名稱：

```shell
valet isolate php@8.0 --site="site-name"
```

為了方便起見，您可以使用 `valet php`、`composer` 與 `which-php` 指令，根據網站設定的 PHP 版本，將呼叫代理至適當的 PHP CLI 或工具：

```shell
valet php
valet composer
valet which-php
```

您可以執行 `isolated` 指令來顯示所有已隔離網站及其 PHP 版本的清單：

```shell
valet isolated
```

若要將網站還原為 Valet 全域安裝的 PHP 版本，您可以從網站的根目錄叫用 `unisolate` 指令：

```shell
valet unisolate
```

<a name="sharing-sites"></a>
## 分享網站

Valet 包含一個指令，可將您的本機網站分享到全世界，提供一種簡單的方式在行動裝置上測試網站，或與團隊成員及客戶分享。

開箱即用，Valet 支援透過 ngrok 或 Expose 分享您的網站。在分享網站之前，您應該使用 `share-tool` 指令更新 Valet 設定，指定 `ngrok`、`expose` 或 `cloudflared`：

```shell
valet share-tool ngrok
```

如果您選擇了某個工具，但尚未透過 Homebrew（適用於 ngrok 與 cloudflared）或 Composer（適用於 Expose）安裝它，Valet 會自動提示您安裝。當然，這兩個工具都要求您先驗證您的 ngrok 或 Expose 帳戶，才能開始分享網站。

若要分享網站，請在終端機中切換到該網站的目錄，並執行 Valet 的 `share` 指令。可公開存取的 URL 會被放入您的剪貼簿中，準備好直接貼到瀏覽器或與團隊分享：

```shell
cd ~/Sites/laravel

valet share
```

若要停止分享您的網站，您可以按下 `Control + C`。

> [!WARNING]
> 如果您使用自訂的 DNS 伺服器（例如 `1.1.1.1`），ngrok 分享可能無法正常運作。如果您的機器發生這種情況，請開啟 Mac 的系統設定，前往網路設定，開啟進階設定，然後前往 DNS 分頁，並將 `127.0.0.1` 新增為您的第一個 DNS 伺服器。

<a name="sharing-sites-via-ngrok"></a>
#### 透過 Ngrok 分享網站

使用 ngrok 分享網站需要您[建立 ngrok 帳戶](https://dashboard.ngrok.com/signup)並[設定驗證權杖](https://dashboard.ngrok.com/get-started/your-authtoken)。取得驗證權杖後，您可以使用該權杖更新您的 Valet 設定：

```shell
valet set-ngrok-token YOUR_TOKEN_HERE
```

> [!NOTE]
> 您可以將額外的 ngrok 參數傳遞給 share 指令，例如 `valet share --region=eu`。如需更多資訊，請參閱 [ngrok 說明文件](https://ngrok.com/docs)。

<a name="sharing-sites-via-expose"></a>
#### 透過 Expose 分享網站

使用 Expose 分享網站需要您[建立 Expose 帳戶](https://expose.dev/register)並[透過驗證權杖與 Expose 進行驗證](https://expose.dev/docs/getting-started/authentication)。

您可以參閱 [Expose 說明文件](https://expose.dev/docs)，以了解其支援的其他命令列參數。

<a name="sharing-sites-on-your-local-network"></a>
### 在區域網路上分享網站

根據預設，Valet 會將傳入流量限制在內部 `127.0.0.1` 介面，以免您的開發機器暴露在來自網際網路的安全風險中。

如果您希望讓區域網路上的其他裝置透過您機器的 IP 位址（例如：`192.168.1.10/application.test`）存取您機器上的 Valet 網站，您需要手動編輯該網站適當的 Nginx 設定檔，以移除 `listen` 指令上的限制。您應該移除連接埠 80 與 443 的 `listen` 指令上的 `127.0.0.1:` 前綴。

如果您尚未對專案執行 `valet secure`，您可以透過編輯 `/usr/local/etc/nginx/valet/valet.conf` 檔案，為所有非 HTTPS 網站開啟網路存取。不過，如果您是透過 HTTPS 為專案網站提供服務（您已為該網站執行 `valet secure`），則應編輯 `~/.config/valet/Nginx/app-name.test` 檔案。

更新 Nginx 設定後，請執行 `valet restart` 指令以套用設定變更。

<a name="site-specific-environment-variables"></a>
## 網站專屬環境變數

某些使用其他框架的應用程式可能依賴伺服器環境變數，但未提供在專案內設定這些變數的方法。Valet 可讓您在專案根目錄中新增 `.valet-env.php` 檔案，以設定網站專屬環境變數。此檔案應傳回一個網站／環境變數成對項目的陣列，這些項目會新增到每個指定網站的全域 `$_SERVER` 陣列中：

```php
<?php

return [
    // Set $_SERVER['key'] to "value" for the laravel.test site...
    'laravel' => [
        'key' => 'value',
    ],

    // Set $_SERVER['key'] to "value" for all sites...
    '*' => [
        'key' => 'value',
    ],
];
```

<a name="proxying-services"></a>
## 代理服務

有時您可能想將 Valet 網域代理到本機上的另一個服務。例如，您可能偶爾需要在執行 Valet 的同時執行 Docker 中的獨立網站；然而，Valet 與 Docker 無法同時繫結到 80 連接埠。

為了解決這個問題，您可以使用 `proxy` 指令來產生代理。例如，您可以將來自 `http://elasticsearch.test` 的所有流量代理到 `http://127.0.0.1:9200`：

```shell
# Proxy over HTTP...
valet proxy elasticsearch http://127.0.0.1:9200

# Proxy over TLS + HTTP/2...
valet proxy elasticsearch http://127.0.0.1:9200 --secure
```

您可以使用 `unproxy` 指令移除代理：

```shell
valet unproxy elasticsearch
```

您可以使用 `proxies` 指令列出所有已代理的網站設定：

```shell
valet proxies
```

<a name="custom-valet-drivers"></a>
## 自訂 Valet 驅動程式

您可以自行撰寫 Valet「驅動程式」，為 Valet 原生不支援的框架或 CMS 上執行的 PHP 應用程式提供服務。安裝 Valet 時，會建立一個 `~/.config/valet/Drivers` 目錄，其中包含 `SampleValetDriver.php` 檔案。此檔案包含範例驅動程式實作，示範如何撰寫自訂驅動程式。撰寫驅動程式只需要實作三個方法：`serves`、`isStaticFile` 與 `frontControllerPath`。

這三個方法都會接收 `$sitePath`、`$siteName` 與 `$uri` 值作為引數。`$sitePath` 是您機器上正在提供服務之網站的完整路徑，例如 `/Users/Lisa/Sites/my-project`。`$siteName` 是網域的「主機」／「網站名稱」部分（`my-project`）。`$uri` 是傳入的請求 URI（`/foo/bar`）。

完成自訂 Valet 驅動程式後，請依照 `FrameworkValetDriver.php` 的命名慣例，將其放置於 `~/.config/valet/Drivers` 目錄中。例如，如果您要為 WordPress 撰寫自訂 valet 驅動程式，您的檔名應為 `WordPressValetDriver.php`。

讓我們來看看您的自訂 Valet 驅動程式應實作的每個方法的範例實作。

<a name="the-serves-method"></a>
#### `serves` 方法

`serves` 方法應在您的驅動程式應處理傳入請求時傳回 `true`。否則，該方法應傳回 `false`。因此，在此方法內，您應嘗試判斷指定的 `$sitePath` 是否包含您試圖提供服務之類型的專案。

例如，假設我們正在撰寫一個 `WordPressValetDriver`。我們的 `serves` 方法可能如下所示：

```php
/**
 * Determine if the driver serves the request.
 */
public function serves(string $sitePath, string $siteName, string $uri): bool
{
    return is_dir($sitePath.'/wp-admin');
}
```

<a name="the-isstaticfile-method"></a>
#### `isStaticFile` 方法

`isStaticFile` 應判斷傳入的請求是否針對「靜態」檔案，例如圖片或樣式表。如果檔案是靜態的，該方法應傳回磁碟上靜態檔案的完整路徑。如果傳入的請求不是針對靜態檔案，該方法應傳回 `false`：

```php
/**
 * Determine if the incoming request is for a static file.
 *
 * @return string|false
 */
public function isStaticFile(string $sitePath, string $siteName, string $uri)
{
    if (file_exists($staticFilePath = $sitePath.'/public/'.$uri)) {
        return $staticFilePath;
    }

    return false;
}
```

> [!WARNING]
> `isStaticFile` 方法只會在 `serves` 方法對傳入請求傳回 `true` 且請求 URI 不是 `/` 時才會被呼叫。

<a name="the-frontcontrollerpath-method"></a>
#### `frontControllerPath` 方法

`frontControllerPath` 方法應傳回應用程式「前端控制器」的完整路徑，通常是一個 "index.php" 檔案或等效檔案：

```php
/**
 * Get the fully resolved path to the application's front controller.
 */
public function frontControllerPath(string $sitePath, string $siteName, string $uri): string
{
    return $sitePath.'/public/index.php';
}
```

<a name="local-drivers"></a>
### 本機驅動程式

如果您想為單一應用程式定義自訂 Valet 驅動程式，請在應用程式的根目錄中建立 `LocalValetDriver.php` 檔案。您的自訂驅動程式可以繼承基礎的 `ValetDriver` 類別，或繼承現有的應用程式專屬驅動程式，例如 `LaravelValetDriver`：

```php
use Valet\Drivers\LaravelValetDriver;

class LocalValetDriver extends LaravelValetDriver
{
    /**
     * Determine if the driver serves the request.
     */
    public function serves(string $sitePath, string $siteName, string $uri): bool
    {
        return true;
    }

    /**
     * Get the fully resolved path to the application's front controller.
     */
    public function frontControllerPath(string $sitePath, string $siteName, string $uri): string
    {
        return $sitePath.'/public_html/index.php';
    }
}
```

<a name="other-valet-commands"></a>
## 其他 Valet 指令

<div class="overflow-auto">

| 指令 | 說明 |
| --- | --- |
| `valet list` | 顯示所有 Valet 指令的清單。 |
| `valet diagnose` | 輸出診斷資訊，協助偵錯 Valet。 |
| `valet directory-listing` | 判斷目錄清單的行為。預設為「off」，會為目錄顯示 404 頁面。 |
| `valet forget` | 從「已停放」的目錄中執行此指令，將它從已停放目錄清單中移除。 |
| `valet log` | 檢視 Valet 服務所寫入的日誌清單。 |
| `valet paths` | 檢視您所有「已停放」的路徑。 |
| `valet restart` | 重新啟動 Valet 常駐程式。 |
| `valet start` | 啟動 Valet 常駐程式。 |
| `valet stop` | 停止 Valet 常駐程式。 |
| `valet trust` | 為 Brew 與 Valet 新增 sudoers 檔案，允許執行 Valet 指令時不需要提示您的密碼。 |
| `valet uninstall` | 解除安裝 Valet：顯示手動解除安裝的指示。傳遞 `--force` 選項以強制刪除所有 Valet 資源。 |

</div>

<a name="valet-directories-and-files"></a>
## Valet 目錄與檔案

在疑難排解 Valet 環境的問題時，以下目錄與檔案資訊可能有所幫助：

#### `~/.config/valet`

包含 Valet 的所有設定。您可能希望保留此目錄的備份。

#### `~/.config/valet/dnsmasq.d/`

此目錄包含 DNSMasq 的設定。

#### `~/.config/valet/Drivers/`

此目錄包含 Valet 的驅動程式。驅動程式決定特定框架／CMS 如何提供服務。

#### `~/.config/valet/Nginx/`

此目錄包含 Valet 的所有 Nginx 網站設定。執行 `install` 與 `secure` 指令時會重建這些檔案。

#### `~/.config/valet/Sites/`

此目錄包含您所有[已連結專案](#the-link-command)的符號連結。

#### `~/.config/valet/config.json`

此檔案是 Valet 的主要設定檔。

#### `~/.config/valet/valet.sock`

此檔案是 Valet 的 Nginx 安裝所使用的 PHP-FPM 通訊端。僅在 PHP 正常執行時才會存在。

#### `~/.config/valet/Log/fpm-php.www.log`

此檔案是 PHP 錯誤的使用者日誌。

#### `~/.config/valet/Log/nginx-error.log`

此檔案是 Nginx 錯誤的使用者日誌。

#### `/usr/local/var/log/php-fpm.log`

此檔案是 PHP-FPM 錯誤的系統日誌。

#### `/usr/local/var/log/nginx`

此目錄包含 Nginx 的存取與錯誤日誌。

#### `/usr/local/etc/php/X.X/conf.d`

此目錄包含用於各種 PHP 設定選項的 `*.ini` 檔案。

#### `/usr/local/etc/php/X.X/php-fpm.d/valet-fpm.conf`

此檔案是 PHP-FPM 集區設定檔。

#### `~/.composer/vendor/laravel/valet/cli/stubs/secure.valet.conf`

此檔案是用於為您的網站建置 SSL 憑證的預設 Nginx 設定。

<a name="disk-access"></a>
### 磁碟存取

自 macOS 10.14 起，[部分檔案與目錄的存取預設受到限制](https://manuals.info.apple.com/MANUALS/1000/MA1902/en_US/apple-platform-security-guide.pdf)。這些限制包括「桌面」、「文件」與「下載」目錄。此外，網路磁碟區與可卸除式磁碟區的存取也受到限制。因此，Valet 建議您的網站資料夾應位於這些受保護的位置之外。

不過，如果您想從其中一個位置內為網站提供服務，您需要為 Nginx 授予「完整磁碟存取權」。否則，您可能會遇到伺服器錯誤，或 Nginx 出現其他不可預期的行為，尤其是在提供靜態資源服務時。通常，macOS 會自動提示您授予 Nginx 對這些位置的完整存取權。或者，您也可以透過 `System Preferences` > `Security & Privacy` > `Privacy` 並選取 `Full Disk Access`，手動完成此操作。接著，在主視窗窗格中啟用任何 `nginx` 項目。
