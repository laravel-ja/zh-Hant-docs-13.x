# 設定

- [簡介](#introduction)
- [環境設定](#environment-configuration)
    - [環境變數類型](#environment-variable-types)
    - [擷取環境設定](#retrieving-environment-configuration)
    - [判斷目前的環境](#determining-the-current-environment)
    - [加密環境檔案](#encrypting-environment-files)
- [存取設定值](#accessing-configuration-values)
- [設定快取](#configuration-caching)
- [設定發佈](#configuration-publishing)
- [除錯模式](#debug-mode)
- [維護模式](#maintenance-mode)

<a name="introduction"></a>
## 簡介

Laravel 框架的所有設定檔都存放在 `config` 目錄中。每個選項都有文件說明，因此請隨意瀏覽這些檔案，熟悉可用的選項。

這些設定檔可讓您設定資料庫連線資訊、郵件伺服器資訊，以及各種其他核心設定值，例如應用程式 URL 與加密金鑰。

<a name="the-about-command"></a>
#### `about` 指令

Laravel 可以透過 `about` Artisan 指令顯示應用程式設定、驅動程式與環境的概覽。

```shell
php artisan about
```

如果您只對應用程式概覽輸出中的特定區段感興趣，可以使用 `--only` 選項篩選該區段：

```shell
php artisan about --only=environment
```

或者，若要詳細檢視特定設定檔的值，您可以使用 `config:show` Artisan 指令：

```shell
php artisan config:show database
```

<a name="environment-configuration"></a>
## 環境設定

根據應用程式執行所在的環境，使用不同的設定值通常很有幫助。例如，您可能希望在本機使用的快取驅動程式與正式環境伺服器上使用的不同。

為了讓這件事變得輕而易舉，Laravel 使用了 [DotEnv](https://github.com/vlucas/phpdotenv) PHP 程式庫。在全新安裝的 Laravel 中，應用程式的根目錄會包含一個 `.env.example` 檔案，定義了許多常見的環境變數。在 Laravel 安裝過程中，此檔案會自動複製為 `.env`。

Laravel 預設的 `.env` 檔案包含一些常見的設定值，這些值可能會因應用程式是在本機或正式環境網頁伺服器上執行而有所不同。接著，`config` 目錄中的設定檔會使用 Laravel 的 `env` 函式讀取這些值。

如果您與團隊一起開發，您可能希望繼續將 `.env.example` 檔案納入應用程式並加以更新。在範例設定檔中放入預留位置的值，團隊中的其他開發人員就能清楚看出執行應用程式需要哪些環境變數。

> [!NOTE]
> 您的 `.env` 檔案中的任何變數都可以被外部環境變數覆寫，例如伺服器層級或系統層級的環境變數。

<a name="environment-file-security"></a>
#### 環境檔案安全性

您的 `.env` 檔案不應提交到應用程式的版本控制中，因為每位使用您應用程式的開發人員／伺服器可能需要不同的環境設定。此外，如果入侵者取得您版本控制儲存庫的存取權，這會構成安全風險，因為任何機密的認證資料都會外洩。

不過，您可以使用 Laravel 內建的[環境加密](#encrypting-environment-files)功能來加密您的環境檔案。加密的環境檔案可以安全地放入版本控制中。

<a name="additional-environment-files"></a>
#### 其他環境檔案

在載入應用程式的環境變數之前，Laravel 會判斷是否已從外部提供 `APP_ENV` 環境變數，或是否已指定 `--env` CLI 引數。若是如此，Laravel 會嘗試載入 `.env.[APP_ENV]` 檔案（如果存在）。如果該檔案不存在，則會載入預設的 `.env` 檔案。

<a name="environment-variable-types"></a>
### 環境變數類型

`.env` 檔案中的所有變數通常都會解析為字串，因此建立了一些保留值，讓您可以從 `env()` 函式傳回更多種類的型別：

<div class="overflow-auto">

| `.env` Value | `env()` Value |
| ------------ | ------------- |
| true         | (bool) true   |
| (true)       | (bool) true   |
| false        | (bool) false  |
| (false)      | (bool) false  |
| empty        | (string) ''   |
| (empty)      | (string) ''   |
| null         | (null) null   |
| (null)       | (null) null   |

</div>

如果您需要定義含有空格值的環境變數，可以將值以雙引號括住：

```ini
APP_NAME="My Application"
```

<a name="retrieving-environment-configuration"></a>
### 擷取環境設定

當您的應用程式收到請求時，`.env` 檔案中列出的所有變數都會載入到 PHP 的超全域變數 `$_ENV` 中。不過，您可以在設定檔中使用 `env` 函式從這些變數擷取值。事實上，如果您檢閱 Laravel 的設定檔，會發現許多選項已經在使用此函式：

```php
'debug' => (bool) env('APP_DEBUG', false),
```

傳遞給 `env` 函式的第二個值是「預設值」。如果指定的索引鍵沒有對應的環境變數存在，就會傳回此值。

<a name="determining-the-current-environment"></a>
### 判斷目前的環境

目前的應用程式環境是透過 `.env` 檔案中的 `APP_ENV` 變數來判斷。您可以透過 `App` [門面](/docs/{{version}}/facades)上的 `environment` 方法存取此值：

```php
use Illuminate\Support\Facades\App;

$environment = App::environment();
```

您也可以將引數傳遞給 `environment` 方法，以判斷環境是否符合指定的值。如果環境符合任何指定的值，該方法會傳回 `true`：

```php
if (App::environment('local')) {
    // The environment is local
}

if (App::environment(['local', 'staging'])) {
    // The environment is either local OR staging...
}
```

> [!NOTE]
> 定義伺服器層級的 `APP_ENV` 環境變數，即可覆寫目前應用程式環境的偵測結果。

<a name="encrypting-environment-files"></a>
### 加密環境檔案

未加密的環境檔案絕不應儲存在版本控制中。不過，Laravel 允許您加密環境檔案，以便將它們與應用程式的其餘部分一起安全地加入版本控制。

<a name="encryption"></a>
#### 加密

若要加密環境檔案，您可以使用 `env:encrypt` 指令：

```shell
php artisan env:encrypt
```

執行 `env:encrypt` 指令會加密您的 `.env` 檔案，並將加密後的內容放入 `.env.encrypted` 檔案中。解密金鑰會顯示在指令的輸出中，並應儲存在安全的密碼管理工具中。如果您想提供自己的加密金鑰，可以在叫用指令時使用 `--key` 選項：

```shell
php artisan env:encrypt --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

> [!NOTE]
> 所提供金鑰的長度應與所使用的加密演算法所需的金鑰長度相符。根據預設，Laravel 會使用 `AES-256-CBC` 加密演算法，它需要 32 個字元的金鑰。您可以自由使用 Laravel [加密器](/docs/{{version}}/encryption)支援的任何加密演算法，只需在叫用指令時傳遞 `--cipher` 選項即可。

如果您的應用程式有多個環境檔案，例如 `.env` 與 `.env.staging`，您可以透過 `--env` 選項提供環境名稱，指定應加密的環境檔案：

```shell
php artisan env:encrypt --env=staging
```

<a name="readable-variable-names"></a>
#### 可讀的變數名稱

加密環境檔案時，您可以使用 `--readable` 選項保留可見的變數名稱，同時加密它們的值：

```shell
php artisan env:encrypt --readable
```

這會產生下列格式的加密檔案：

```ini
APP_NAME=eyJpdiI6...
APP_ENV=eyJpdiI6...
APP_KEY=eyJpdiI6...
APP_DEBUG=eyJpdiI6...
APP_URL=eyJpdiI6...
```

使用可讀格式可讓您看出存在哪些環境變數，而不會暴露機密資料。它也讓審查 Pull Request 變得更容易，因為您可以看到新增、移除或重新命名的變數，而無需解密檔案。

解密環境檔案時，Laravel 會自動偵測所使用的格式，因此 `env:decrypt` 指令不需要任何額外選項。

> [!NOTE]
> 使用 `--readable` 選項時，原始環境檔案中的註解與空白行不會包含在加密輸出中。

<a name="updating-readable-environment-files"></a>
#### 更新可讀的環境檔案

更新可讀的加密環境檔案時，Laravel 會保留未變更的值，並移除來源環境檔案中已不存在的變數：

```shell
php artisan env:encrypt --readable --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

如果加密檔案不存在，將會建立它。更新現有檔案時，請提供建立該檔案時使用的相同加密金鑰與加密演算法。如果無法解密該檔案，指令將會失敗，且不會覆寫該檔案。

若要重新加密所有值，請使用 `--force` 選項。這可讓您變更加密金鑰，或取代無效的加密檔案：

```shell
php artisan env:encrypt --readable --force --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

<a name="decryption"></a>
#### 解密

若要解密環境檔案，您可以使用 `env:decrypt` 指令。此指令需要解密金鑰，Laravel 會從 `LARAVEL_ENV_ENCRYPTION_KEY` 環境變數擷取該金鑰：

```shell
php artisan env:decrypt
```

或者，可以透過 `--key` 選項直接將金鑰提供給指令：

```shell
php artisan env:decrypt --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

叫用 `env:decrypt` 指令時，Laravel 會解密 `.env.encrypted` 檔案的內容，並將解密後的內容放入 `.env` 檔案中。

可以將 `--cipher` 選項提供給 `env:decrypt` 指令，以便使用自訂的加密演算法：

```shell
php artisan env:decrypt --key=qUWuNRdfuImXcKxZ --cipher=AES-128-CBC
```

如果您的應用程式有多個環境檔案，例如 `.env` 與 `.env.staging`，您可以透過 `--env` 選項提供環境名稱，指定應解密的環境檔案：

```shell
php artisan env:decrypt --env=staging
```

若要覆寫現有的環境檔案，您可以將 `--force` 選項提供給 `env:decrypt` 指令：

```shell
php artisan env:decrypt --force
```

<a name="accessing-configuration-values"></a>
## 存取設定值

您可以在應用程式的任何位置，使用 `Config` 門面或全域 `config` 函式輕鬆存取設定值。設定值可以使用「點」語法存取，其中包含您想存取的檔案名稱與選項。您也可以指定預設值，如果設定選項不存在，就會傳回該預設值：

```php
use Illuminate\Support\Facades\Config;

$value = Config::get('app.timezone');

$value = config('app.timezone');

// Retrieve a default value if the configuration value does not exist...
$value = config('app.timezone', 'Asia/Seoul');
```

若要在執行階段設定設定值，可以叫用 `Config` 門面的 `set` 方法，或將陣列傳遞給 `config` 函式：

```php
Config::set('app.timezone', 'America/Chicago');

config(['app.timezone' => 'America/Chicago']);
```

為了協助靜態分析，`Config` 門面也提供具型別的設定擷取方法。如果擷取到的設定值與預期的型別不符，將會擲出例外：

```php
Config::string('config-key');
Config::integer('config-key');
Config::float('config-key');
Config::boolean('config-key');
Config::array('config-key');
Config::collection('config-key');
```

<a name="configuration-caching"></a>
## 設定快取

為了提升應用程式的速度，您應該使用 `config:cache` Artisan 指令將所有設定檔快取到單一檔案中。這會將應用程式的所有設定選項合併成一個檔案，讓框架可以快速載入。

您通常應該在正式環境部署流程中執行 `php artisan config:cache` 指令。此指令不應在本機開發期間執行，因為在應用程式開發過程中，設定選項經常需要變更。

一旦設定被快取，框架在處理請求或執行 Artisan 指令時就不會載入應用程式的 `.env` 檔案；因此，`env` 函式只會傳回外部的系統層級環境變數。

因此，您應該確保只從應用程式的設定（`config`）檔案內部呼叫 `env` 函式。您可以檢視 Laravel 的預設設定檔，看到許多相關範例。您可以在應用程式的任何位置，使用[上述](#accessing-configuration-values)的 `config` 函式存取設定值。

`config:clear` 指令可用於清除已快取的設定：

```shell
php artisan config:clear
```

> [!WARNING]
> 如果您在部署過程中執行 `config:cache` 指令，請務必確保只從設定檔內部呼叫 `env` 函式。一旦設定被快取，`.env` 檔案就不會被載入；因此，`env` 函式只會傳回外部的系統層級環境變數。

<a name="configuration-publishing"></a>
## 設定發佈

Laravel 的大部分設定檔已經發佈到應用程式的 `config` 目錄中；不過，某些設定檔（例如 `cors.php` 與 `view.php`）預設不會發佈，因為大多數應用程式永遠不需要修改它們。

不過，您可以使用 `config:publish` Artisan 指令發佈任何預設未發佈的設定檔：

```shell
php artisan config:publish

php artisan config:publish --all
```

<a name="debug-mode"></a>
## 除錯模式

`config/app.php` 設定檔中的 `debug` 選項決定實際上向使用者顯示多少有關錯誤的資訊。根據預設，此選項會設定為依照 `APP_DEBUG` 環境變數的值，該變數儲存在您的 `.env` 檔案中。

> [!WARNING]
> 在本機開發時，您應該將 `APP_DEBUG` 環境變數設為 `true`。**在您的正式環境中，此值應一律為 `false`。如果該變數在正式環境中設為 `true`，您將承擔向應用程式終端使用者暴露機密設定值的風險。**

<a name="maintenance-mode"></a>
## 維護模式

當您的應用程式處於維護模式時，所有進入應用程式的請求都會顯示自訂視圖。這讓您能夠在應用程式更新或執行維護時輕鬆地「停用」應用程式。應用程式的預設中介層堆疊中已包含維護模式檢查。如果應用程式處於維護模式，將會擲出狀態碼為 503 的 `Symfony\Component\HttpKernel\Exception\HttpException` 執行個體。

若要啟用維護模式，請執行 `down` Artisan 指令：

```shell
php artisan down
```

如果您希望所有維護模式回應都傳送 `Refresh` HTTP 標頭，可以在叫用 `down` 指令時提供 `refresh` 選項。`Refresh` 標頭會指示瀏覽器在指定的秒數後自動重新整理頁面：

```shell
php artisan down --refresh=15
```

您也可以將 `retry` 選項提供給 `down` 指令，它會設定為 `Retry-After` HTTP 標頭的值，不過瀏覽器通常會忽略此標頭：

```shell
php artisan down --retry=60
```

<a name="bypassing-maintenance-mode"></a>
#### 略過維護模式

若要允許使用密鑰權杖略過維護模式，您可以使用 `secret` 選項指定維護模式略過權杖：

```shell
php artisan down --secret="1630542a-246b-4b66-afa1-dd72a4c43515"
```

將應用程式置於維護模式後，您可以瀏覽至與此權杖相符的應用程式 URL，Laravel 會向您的瀏覽器發出維護模式略過 Cookie：

```shell
https://example.com/1630542a-246b-4b66-afa1-dd72a4c43515
```

如果您希望 Laravel 為您產生密鑰權杖，可以使用 `with-secret` 選項。一旦應用程式進入維護模式，密鑰就會顯示給您：

```shell
php artisan down --with-secret
```

當您存取此隱藏路由時，將會重新導向至應用程式的 `/` 路由。一旦 Cookie 已發送到您的瀏覽器，您就能像應用程式未處於維護模式時一樣正常瀏覽應用程式。

> [!NOTE]
> 您的維護模式密鑰通常應由英數字元組成，並可選擇性地包含連字號。您應避免使用在 URL 中具有特殊意義的字元，例如 `?` 或 `&`。

<a name="maintenance-mode-on-multiple-servers"></a>
#### 在多部伺服器上使用維護模式

根據預設，Laravel 會使用以檔案為基礎的系統來判斷您的應用程式是否處於維護模式。這表示若要啟用維護模式，必須在代管您應用程式的每部伺服器上執行 `php artisan down` 指令。

或者，Laravel 提供以快取為基礎的方法來處理維護模式。此方法只需要在一部伺服器上執行 `php artisan down` 指令。若要使用此方法，請修改應用程式 `.env` 檔案中的維護模式變數。您應該選擇所有伺服器都能存取的快取 `store`。這可確保每部伺服器上的維護模式狀態保持一致：

```ini
APP_MAINTENANCE_DRIVER=cache
APP_MAINTENANCE_STORE=database
```

<a name="pre-rendering-the-maintenance-mode-view"></a>
#### 預先渲染維護模式視圖

如果您在部署期間使用 `php artisan down` 指令，當您的 Composer 相依套件或其他基礎結構元件正在更新時，使用者存取應用程式仍可能偶爾遇到錯誤。會發生這種情況，是因為 Laravel 框架必須啟動相當大部分，才能判斷您的應用程式是否處於維護模式，並使用範本引擎渲染維護模式視圖。

因此，Laravel 允許您預先渲染維護模式視圖，該視圖會在請求週期一開始時傳回。此視圖會在應用程式的任何相依套件載入之前渲染。您可以使用 `down` 指令的 `render` 選項預先渲染您選擇的範本：

```shell
php artisan down --render="errors::503"
```

<a name="redirecting-maintenance-mode-requests"></a>
#### 重新導向維護模式請求

在維護模式期間，Laravel 會針對使用者嘗試存取的所有應用程式 URL 顯示維護模式視圖。如果您願意，可以指示 Laravel 將所有請求重新導向至特定 URL。這可以使用 `redirect` 選項來完成。例如，您可能希望將所有請求重新導向至 `/` URI：

```shell
php artisan down --redirect=/
```

<a name="disabling-maintenance-mode"></a>
#### 停用維護模式

若要停用維護模式，請使用 `up` 指令：

```shell
php artisan up
```

> [!NOTE]
> 您可以在 `resources/views/errors/503.blade.php` 定義自己的範本，以自訂預設的維護模式範本。

<a name="maintenance-mode-queues"></a>
#### 維護模式與佇列

當您的應用程式處於維護模式時，不會處理任何[佇列中的任務](/docs/{{version}}/queues)。一旦應用程式離開維護模式，任務就會照常繼續被處理。

<a name="alternatives-to-maintenance-mode"></a>
#### 維護模式的替代方案

由於維護模式需要您的應用程式停機數秒鐘，請考慮在像是 [Laravel Cloud](https://cloud.laravel.com) 這樣的全代管平台上執行您的應用程式，以達成使用 Laravel 的零停機部署。
