# 目錄結構

- [簡介](#introduction)
- [根目錄](#the-root-directory)
    - [`app` 目錄](#the-root-app-directory)
    - [`bootstrap` 目錄](#the-bootstrap-directory)
    - [`config` 目錄](#the-config-directory)
    - [`database` 目錄](#the-database-directory)
    - [`public` 目錄](#the-public-directory)
    - [`resources` 目錄](#the-resources-directory)
    - [`routes` 目錄](#the-routes-directory)
    - [`storage` 目錄](#the-storage-directory)
    - [`tests` 目錄](#the-tests-directory)
    - [`vendor` 目錄](#the-vendor-directory)
- [App 目錄](#the-app-directory)
    - [`Broadcasting` 目錄](#the-broadcasting-directory)
    - [`Console` 目錄](#the-console-directory)
    - [`Events` 目錄](#the-events-directory)
    - [`Exceptions` 目錄](#the-exceptions-directory)
    - [`Http` 目錄](#the-http-directory)
    - [`Jobs` 目錄](#the-jobs-directory)
    - [`Listeners` 目錄](#the-listeners-directory)
    - [`Mail` 目錄](#the-mail-directory)
    - [`Models` 目錄](#the-models-directory)
    - [`Notifications` 目錄](#the-notifications-directory)
    - [`Policies` 目錄](#the-policies-directory)
    - [`Providers` 目錄](#the-providers-directory)
    - [`Rules` 目錄](#the-rules-directory)

<a name="introduction"></a>
## 簡介

Laravel 的預設應用程式結構旨在為大型與小型應用程式提供極佳的起點。不過，您可以自由依照自己的喜好組織應用程式。Laravel 對於任何特定類別的位置幾乎沒有限制——只要 Composer 能夠自動載入該類別即可。

<a name="the-root-directory"></a>
## 根目錄

<a name="the-root-app-directory"></a>
### App 目錄

`app` 目錄包含您應用程式的核心程式碼。我們很快就會更詳細地探討此目錄；不過，您應用程式中幾乎所有的類別都會位於這個目錄中。

<a name="the-bootstrap-directory"></a>
### Bootstrap 目錄

`bootstrap` 目錄包含用於啟動框架的 `app.php` 檔案。此目錄也包含一個 `cache` 目錄，其中存放由框架產生、用於效能最佳化的檔案，例如路由與服務快取檔案。

<a name="the-config-directory"></a>
### Config 目錄

顧名思義，`config` 目錄包含您應用程式的所有設定檔。建議您閱讀所有這些檔案，熟悉所有可用的選項。

<a name="the-database-directory"></a>
### Database 目錄

`database` 目錄包含您的資料庫遷移、模型工廠與種子資料。如果您願意，也可以使用此目錄來存放 SQLite 資料庫。

<a name="the-public-directory"></a>
### Public 目錄

`public` 目錄包含 `index.php` 檔案，它是所有進入您應用程式之請求的進入點，並會設定自動載入。此目錄也存放您的資源，例如圖片、JavaScript 與 CSS。

<a name="the-resources-directory"></a>
### Resources 目錄

`resources` 目錄包含您的[視圖](/docs/{{version}}/views)，以及原始、未編譯的資源，例如 CSS 或 JavaScript。

<a name="the-routes-directory"></a>
### Routes 目錄

`routes` 目錄包含您應用程式的所有路由定義。根據預設，Laravel 包含兩個路由檔案：`web.php` 與 `console.php`。

`web.php` 檔案包含 Laravel 放入 `web` 中介層群組的路由，該群組提供工作階段狀態、CSRF 保護與 Cookie 加密。如果您的應用程式不提供無狀態的 RESTful API，那麼您的所有路由很可能都會定義在 `web.php` 檔案中。

`console.php` 檔案是您定義所有以閉包為基礎的主控台指令的地方。每個閉包都會繫結到一個指令執行個體，讓您可以透過簡單的方式與各個指令的 IO 方法互動。即使此檔案不定義 HTTP 路由，它仍定義了以主控台為基礎、進入您應用程式的進入點（路由）。您也可以在 `console.php` 檔案中[排程](/docs/{{version}}/scheduling)任務。

或者，您也可以透過 `install:api` 與 `install:broadcasting` Artisan 指令，安裝額外的路由檔案，用於 API 路由（`api.php`）與廣播頻道（`channels.php`）。

`api.php` 檔案包含設計為無狀態的路由，因此透過這些路由進入應用程式的請求，預期會[透過權杖](/docs/{{version}}/sanctum)進行身分驗證，且無法存取工作階段狀態。

`channels.php` 檔案是您註冊應用程式所支援之所有[事件廣播](/docs/{{version}}/broadcasting)頻道的地方。

<a name="the-storage-directory"></a>
### Storage 目錄

`storage` 目錄包含您的日誌、編譯後的 Blade 範本、以檔案為基礎的工作階段、檔案快取，以及由框架產生的其他檔案。此目錄劃分為 `app`、`framework` 與 `logs` 目錄。`app` 目錄可用於存放應用程式產生的任何檔案。`framework` 目錄用於存放框架產生的檔案與快取。最後，`logs` 目錄包含您應用程式的日誌檔案。

`storage/app/public` 目錄可用於存放使用者產生的檔案，例如個人檔案頭像，這些檔案應可供公開存取。您應該在 `public/storage` 建立指向此目錄的符號連結。您可以使用 `php artisan storage:link` Artisan 指令來建立該連結。

<a name="the-tests-directory"></a>
### Tests 目錄

`tests` 目錄包含您的自動化測試。內建提供範例 [Pest](https://pestphp.com) 或 [PHPUnit](https://phpunit.de/) 單元測試與功能測試。每個測試類別都應加上 `Test` 後綴。您可以使用 `/vendor/bin/pest` 或 `/vendor/bin/phpunit` 指令來執行測試。或者，如果您想要更詳細且美觀的測試結果呈現方式，可以使用 `php artisan test` Artisan 指令來執行測試。

<a name="the-vendor-directory"></a>
### Vendor 目錄

`vendor` 目錄包含您的 [Composer](https://getcomposer.org) 相依性。

<a name="the-app-directory"></a>
## App 目錄

您應用程式的大部分內容都位於 `app` 目錄中。根據預設，此目錄的命名空間為 `App`，並由 Composer 使用 [PSR-4 自動載入標準](https://www.php-fig.org/psr/psr-4/) 進行自動載入。

根據預設，`app` 目錄包含 `Http`、`Models` 與 `Providers` 目錄。不過，隨著時間推移，當您使用 make Artisan 指令產生類別時，app 目錄內將會產生各種其他目錄。例如，在您執行 `make:command` Artisan 指令以產生指令類別之前，`app/Console` 目錄不會存在。

`Console` 與 `Http` 目錄都會在下方的各自章節中進一步說明，但您可以將 `Console` 與 `Http` 目錄視為提供通往您應用程式核心的 API。HTTP 協定與 CLI 都是用來與您的應用程式互動的機制，但它們實際上並不包含應用程式邏輯。換句話說，它們是對您的應用程式下達指令的兩種方式。`Console` 目錄包含您所有的 Artisan 指令，而 `Http` 目錄則包含您的控制器、中介層與請求。

> [!NOTE]
> `app` 目錄中的許多類別都可以透過 Artisan 指令產生。若要檢視可用的指令，請在您的終端機中執行 `php artisan list make` 指令。

<a name="the-broadcasting-directory"></a>
### Broadcasting 目錄

`Broadcasting` 目錄包含您應用程式的所有廣播頻道類別。這些類別是使用 `make:channel` 指令產生的。此目錄預設不存在，但會在您建立第一個頻道時為您建立。若要進一步瞭解頻道，請參閱[事件廣播](/docs/{{version}}/broadcasting)的說明文件。

<a name="the-console-directory"></a>
### Console 目錄

`Console` 目錄包含您應用程式的所有自訂 Artisan 指令。這些指令可以使用 `make:command` 指令產生。

<a name="the-events-directory"></a>
### Events 目錄

此目錄預設不存在，但會由 `event:generate` 與 `make:event` Artisan 指令為您建立。`Events` 目錄收納[事件類別](/docs/{{version}}/events)。事件可用來通知您應用程式的其他部分某項動作已經發生，提供極大的彈性與解耦。

<a name="the-exceptions-directory"></a>
### Exceptions 目錄

`Exceptions` 目錄包含您應用程式的所有自訂例外。這些例外可以使用 `make:exception` 指令產生。

<a name="the-http-directory"></a>
### Http 目錄

`Http` 目錄包含您的控制器、中介層與表單請求。幾乎所有處理進入您應用程式之請求的邏輯，都會放在此目錄中。

<a name="the-jobs-directory"></a>
### Jobs 目錄

此目錄預設不存在，但會在您執行 `make:job` Artisan 指令時為您建立。`Jobs` 目錄收納您應用程式的[可排入佇列的任務](/docs/{{version}}/queues)。任務可以由您的應用程式排入佇列，或在目前的請求生命週期內同步執行。在目前的請求期間同步執行的任務，有時會被稱為「指令」，因為它們是[指令模式](https://en.wikipedia.org/wiki/Command_pattern)的一種實作。

<a name="the-listeners-directory"></a>
### Listeners 目錄

此目錄預設不存在，但會在您執行 `event:generate` 或 `make:listener` Artisan 指令時為您建立。`Listeners` 目錄包含處理您[事件](/docs/{{version}}/events)的類別。事件監聽器會接收事件執行個體，並在事件被觸發時執行對應的邏輯。例如，`UserRegistered` 事件可能會由 `SendWelcomeEmail` 監聽器處理。

<a name="the-mail-directory"></a>
### Mail 目錄

此目錄預設不存在，但會在您執行 `make:mail` Artisan 指令時為您建立。`Mail` 目錄包含您應用程式所傳送之所有[代表電子郵件的類別](/docs/{{version}}/mail)。郵件物件讓您可以將建構電子郵件的所有邏輯封裝在一個簡單的類別中，並可使用 `Mail::send` 方法傳送。

<a name="the-models-directory"></a>
### Models 目錄

`Models` 目錄包含您所有的 [Eloquent 模型類別](/docs/{{version}}/eloquent)。Laravel 內附的 Eloquent ORM 提供了美觀、簡單的 ActiveRecord 實作，用於與您的資料庫互動。每個資料表都有一個對應的「模型」，用來與該資料表互動。模型讓您可以查詢資料表中的資料，也可以將新記錄插入資料表中。

<a name="the-notifications-directory"></a>
### Notifications 目錄

此目錄預設不存在，但會在您執行 `make:notification` Artisan 指令時為您建立。`Notifications` 目錄包含您應用程式所傳送的所有「交易式」[通知](/docs/{{version}}/notifications)，例如關於應用程式內所發生事件的簡單通知。Laravel 的通知功能會將透過電子郵件、Slack、簡訊等各種驅動程式傳送通知，或將通知儲存在資料庫中的作業加以抽象化。

<a name="the-policies-directory"></a>
### Policies 目錄

此目錄預設不存在，但會在您執行 `make:policy` Artisan 指令時為您建立。`Policies` 目錄包含您應用程式的[授權原則類別](/docs/{{version}}/authorization)。原則用來判斷使用者是否可以針對某項資源執行特定動作。

<a name="the-providers-directory"></a>
### Providers 目錄

`Providers` 目錄包含您應用程式的所有[服務提供者](/docs/{{version}}/providers)。服務提供者會在服務容器中繫結服務、註冊事件，或執行任何其他讓應用程式為接收請求做好準備的工作，藉此啟動您的應用程式。

在全新的 Laravel 應用程式中，此目錄已經包含 `AppServiceProvider`。您可以隨時視需要將自己的服務提供者加入此目錄。

<a name="the-rules-directory"></a>
### Rules 目錄

此目錄預設不存在，但會在您執行 `make:rule` Artisan 指令時為您建立。`Rules` 目錄包含您應用程式的自訂驗證規則物件。規則用來將複雜的驗證邏輯封裝在簡單的物件中。如需更多資訊，請參閱[驗證說明文件](/docs/{{version}}/validation)。
