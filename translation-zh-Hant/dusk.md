# Laravel Dusk

- [簡介](#introduction)
- [安裝](#installation)
    - [管理 ChromeDriver 安裝](#managing-chromedriver-installations)
    - [使用其他瀏覽器](#using-other-browsers)
- [入門](#getting-started)
    - [產生測試](#generating-tests)
    - [在每個測試後重設資料庫](#resetting-the-database-after-each-test)
    - [執行測試](#running-tests)
    - [環境處理](#environment-handling)
- [瀏覽器基礎](#browser-basics)
    - [建立瀏覽器](#creating-browsers)
    - [導覽](#navigation)
    - [調整瀏覽器視窗大小](#resizing-browser-windows)
    - [瀏覽器巨集](#browser-macros)
    - [身分驗證](#authentication)
    - [Cookie](#cookies)
    - [執行 JavaScript](#executing-javascript)
    - [拍攝螢幕擷取畫面](#taking-a-screenshot)
    - [將主控台輸出儲存到磁碟](#storing-console-output-to-disk)
    - [將頁面原始碼儲存到磁碟](#storing-page-source-to-disk)
- [與元素互動](#interacting-with-elements)
    - [Dusk 選擇器](#dusk-selectors)
    - [文字、值與屬性](#text-values-and-attributes)
    - [與表單互動](#interacting-with-forms)
    - [附加檔案](#attaching-files)
    - [按下按鈕](#pressing-buttons)
    - [點擊連結](#clicking-links)
    - [使用鍵盤](#using-the-keyboard)
    - [使用滑鼠](#using-the-mouse)
    - [JavaScript 對話方塊](#javascript-dialogs)
    - [與內嵌框架互動](#interacting-with-iframes)
    - [限定選擇器範圍](#scoping-selectors)
    - [等待元素](#waiting-for-elements)
    - [將元素捲動至可見範圍](#scrolling-an-element-into-view)
- [可用的斷言](#available-assertions)
- [頁面](#pages)
    - [產生頁面](#generating-pages)
    - [設定頁面](#configuring-pages)
    - [導覽至頁面](#navigating-to-pages)
    - [簡寫選擇器](#shorthand-selectors)
    - [頁面方法](#page-methods)
- [元件](#components)
    - [產生元件](#generating-components)
    - [使用元件](#using-components)
- [持續整合](#continuous-integration)
    - [Heroku CI](#running-tests-on-heroku-ci)
    - [Travis CI](#running-tests-on-travis-ci)
    - [GitHub Actions](#running-tests-on-github-actions)
    - [Chipper CI](#running-tests-on-chipper-ci)

<a name="introduction"></a>
## 簡介

> [!WARNING]
> [Pest 4](https://pestphp.com/) 現在包含自動化瀏覽器測試，相較於 Laravel Dusk，提供顯著的效能與易用性改進。對於新專案，我們建議使用 Pest 進行瀏覽器測試。

[Laravel Dusk](https://github.com/laravel/dusk) 提供具表達力且易於使用的瀏覽器自動化與測試 API。預設情況下，Dusk 不需要您在個人電腦上安裝 JDK 或 Selenium。取而代之的是，Dusk 使用獨立的 [ChromeDriver](https://sites.google.com/chromium.org/driver) 安裝。不過，您也可以自由使用任何其他與 Selenium 相容的驅動程式。

<a name="installation"></a>
## 安裝

若要開始使用，您應該安裝 [Google Chrome](https://www.google.com/chrome)，並將 `laravel/dusk` Composer 相依套件加入您的專案：

```shell
composer require laravel/dusk --dev
```

> [!WARNING]
> 如果您是手動註冊 Dusk 的服務提供者，您**絕對不該**在正式環境中註冊它，因為這麼做可能導致任意使用者能夠向您的應用程式進行身分驗證。

安裝 Dusk 套件後，請執行 `dusk:install` Artisan 指令。`dusk:install` 指令會建立 `tests/Browser` 目錄、一個範例 Dusk 測試，並為您的作業系統安裝 Chrome Driver 二進位檔：

```shell
php artisan dusk:install
```

接著，在應用程式的 `.env` 檔案中設定 `APP_URL` 環境變數。此值應與您在瀏覽器中存取應用程式時使用的 URL 相符。

> [!NOTE]
> 如果您使用 [Laravel Sail](/docs/{{version}}/sail) 來管理本機開發環境，請同時參閱 Sail 說明文件中關於[設定與執行 Dusk 測試](/docs/{{version}}/sail#laravel-dusk)的內容。

<a name="managing-chromedriver-installations"></a>
### 管理 ChromeDriver 安裝

如果您想安裝與 Laravel Dusk 透過 `dusk:install` 指令所安裝版本不同的 ChromeDriver，您可以使用 `dusk:chrome-driver` 指令：

```shell
# Install the latest version of ChromeDriver for your OS...
php artisan dusk:chrome-driver

# Install a given version of ChromeDriver for your OS...
php artisan dusk:chrome-driver 86

# Install a given version of ChromeDriver for all supported OSs...
php artisan dusk:chrome-driver --all

# Install the version of ChromeDriver that matches the detected version of Chrome / Chromium for your OS...
php artisan dusk:chrome-driver --detect
```

> [!WARNING]
> Dusk 需要 `chromedriver` 二進位檔具有可執行權限。如果您在執行 Dusk 時遇到問題，您應該使用下列指令確保這些二進位檔可執行：`chmod -R 0755 vendor/laravel/dusk/bin/`。

<a name="using-other-browsers"></a>
### 使用其他瀏覽器

預設情況下，Dusk 使用 Google Chrome 與獨立的 [ChromeDriver](https://sites.google.com/chromium.org/driver) 安裝來執行您的瀏覽器測試。不過，您可以啟動自己的 Selenium 伺服器，並針對您想要的任何瀏覽器執行測試。

若要開始使用，請開啟您的 `tests/DuskTestCase.php` 檔案，這是應用程式的 Dusk 基底測試案例。在此檔案中，您可以移除對 `startChromeDriver` 方法的呼叫。這會阻止 Dusk 自動啟動 ChromeDriver：

```php
/**
 * Prepare for Dusk test execution.
 *
 * @beforeClass
 */
public static function prepare(): void
{
    // static::startChromeDriver();
}
```

接著，您可以修改 `driver` 方法，以連線至您選擇的 URL 與連接埠。此外，您也可以修改應傳遞給 WebDriver 的「所需能力」：

```php
use Facebook\WebDriver\Remote\RemoteWebDriver;

/**
 * Create the RemoteWebDriver instance.
 */
protected function driver(): RemoteWebDriver
{
    return RemoteWebDriver::create(
        'http://localhost:4444/wd/hub', DesiredCapabilities::phantomjs()
    );
}
```

<a name="getting-started"></a>
## 入門

<a name="generating-tests"></a>
### 產生測試

若要產生 Dusk 測試，請使用 `dusk:make` Artisan 指令。產生的測試會放在 `tests/Browser` 目錄中：

```shell
php artisan dusk:make LoginTest
```

<a name="resetting-the-database-after-each-test"></a>
### 在每個測試後重設資料庫

您撰寫的大多數測試會與從應用程式資料庫擷取資料的頁面互動；然而，您的 Dusk 測試絕對不應使用 `RefreshDatabase` trait。`RefreshDatabase` trait 利用資料庫交易，而這些交易無法跨 HTTP 請求套用或使用。取而代之的是，您有兩個選項：`DatabaseMigrations` trait 與 `DatabaseTruncation` trait。

<a name="reset-migrations"></a>
#### 使用資料庫遷移

`DatabaseMigrations` trait 會在每個測試之前執行您的資料庫遷移。然而，為每個測試卸除並重新建立資料庫資料表通常比清空資料表更慢：

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\DatabaseMigrations;

pest()->use(DatabaseMigrations::class);

//
```

```php tab=PHPUnit
<?php

namespace Tests\Browser;

use Illuminate\Foundation\Testing\DatabaseMigrations;
use Laravel\Dusk\Browser;
use Tests\DuskTestCase;

class ExampleTest extends DuskTestCase
{
    use DatabaseMigrations;

    //
}
```

> [!WARNING]
> 執行 Dusk 測試時，不可使用 SQLite 記憶體資料庫。由於瀏覽器在其自己的處理程序中執行，它將無法存取其他處理程序的記憶體資料庫。

<a name="reset-truncation"></a>
#### 使用資料庫清空

`DatabaseTruncation` trait 會在第一個測試時遷移您的資料庫，以確保資料庫資料表已正確建立。然而，在後續測試中，資料庫的資料表只會被清空 - 相較於重新執行所有資料庫遷移，能提供速度上的提升：

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\DatabaseTruncation;

pest()->use(DatabaseTruncation::class);

//
```

```php tab=PHPUnit
<?php

namespace Tests\Browser;

use App\Models\User;
use Illuminate\Foundation\Testing\DatabaseTruncation;
use Laravel\Dusk\Browser;
use Tests\DuskTestCase;

class ExampleTest extends DuskTestCase
{
    use DatabaseTruncation;

    //
}
```

預設情況下，此 trait 會清空除了 `migrations` 資料表以外的所有資料表。如果您想自訂應清空的資料表，您可以在測試類別上定義 `$tablesToTruncate` 屬性：

> [!NOTE]
> 如果您使用 Pest，您應該在基底 `DuskTestCase` 類別或測試檔案所繼承的任何類別上定義屬性與方法。

```php
/**
 * Indicates which tables should be truncated.
 *
 * @var array
 */
protected $tablesToTruncate = ['users'];
```

或者，您可以在測試類別上定義 `$exceptTables` 屬性，以指定哪些資料表應排除在清空之外：

```php
/**
 * Indicates which tables should be excluded from truncation.
 *
 * @var array
 */
protected $exceptTables = ['users'];
```

若要指定應清空其資料表的資料庫連線，您可以在測試類別上定義 `$connectionsToTruncate` 屬性：

```php
/**
 * Indicates which connections should have their tables truncated.
 *
 * @var array
 */
protected $connectionsToTruncate = ['mysql'];
```

如果您想在執行資料庫清空之前或之後執行程式碼，您可以在測試類別上定義 `beforeTruncatingDatabase` 或 `afterTruncatingDatabase` 方法：

```php
/**
 * Perform any work that should take place before the database has started truncating.
 */
protected function beforeTruncatingDatabase(): void
{
    //
}

/**
 * Perform any work that should take place after the database has finished truncating.
 */
protected function afterTruncatingDatabase(): void
{
    //
}
```

<a name="running-tests"></a>
### 執行測試

若要執行瀏覽器測試，請執行 `dusk` Artisan 指令：

```shell
php artisan dusk
```

如果上次執行 `dusk` 指令時有測試失敗，您可以先使用 `dusk:fails` 指令重新執行失敗的測試，以節省時間：

```shell
php artisan dusk:fails
```

`dusk` 指令接受 Pest / PHPUnit 測試執行器通常接受的任何引數，例如讓您只執行特定 [群組](https://docs.phpunit.de/en/10.5/annotations.html#group) 的測試：

```shell
php artisan dusk --group=foo
```

> [!NOTE]
> 如果您使用 [Laravel Sail](/docs/{{version}}/sail) 來管理本機開發環境，請參閱 Sail 說明文件中關於[設定與執行 Dusk 測試](/docs/{{version}}/sail#laravel-dusk)的內容。

<a name="manually-starting-chromedriver"></a>
#### 手動啟動 ChromeDriver

預設情況下，Dusk 會自動嘗試啟動 ChromeDriver。如果這在您的特定系統上無法運作，您可以在執行 `dusk` 指令之前手動啟動 ChromeDriver。如果您選擇手動啟動 ChromeDriver，您應該將 `tests/DuskTestCase.php` 檔案中的下列一行註解掉：

```php
/**
 * Prepare for Dusk test execution.
 *
 * @beforeClass
 */
public static function prepare(): void
{
    // static::startChromeDriver();
}
```

此外，如果您在 9515 以外的連接埠啟動 ChromeDriver，您應該修改同一類別的 `driver` 方法，以對應正確的連接埠：

```php
use Facebook\WebDriver\Remote\RemoteWebDriver;

/**
 * Create the RemoteWebDriver instance.
 */
protected function driver(): RemoteWebDriver
{
    return RemoteWebDriver::create(
        'http://localhost:9515', DesiredCapabilities::chrome()
    );
}
```

<a name="environment-handling"></a>
### 環境處理

若要強制 Dusk 在執行測試時使用其自己的環境檔案，請在專案根目錄建立 `.env.dusk.{environment}` 檔案。例如，如果您會從 `local` 環境啟動 `dusk` 指令，您應該建立 `.env.dusk.local` 檔案。

執行測試時，Dusk 會備份您的 `.env` 檔案，並將您的 Dusk 環境檔案重新命名為 `.env`。測試完成後，您的 `.env` 檔案將會還原。

<a name="browser-basics"></a>
## 瀏覽器基礎

<a name="creating-browsers"></a>
### 建立瀏覽器

若要開始使用，讓我們撰寫一個測試，驗證我們可以登入應用程式。產生測試後，我們可以修改它，導覽至登入頁面、輸入一些認證資料，並點擊「Login」按鈕。若要建立瀏覽器執行個體，您可以在 Dusk 測試中呼叫 `browse` 方法：

```php tab=Pest
<?php

use App\Models\User;
use Illuminate\Foundation\Testing\DatabaseMigrations;

pest()->use(DatabaseMigrations::class);

test('basic example', function () {
    $user = User::factory()->create([
        'email' => 'taylor@laravel.com',
    ]);

    $this->browse(function (Browser $browser) use ($user) {
        $browser->visit('/login')
            ->type('email', $user->email)
            ->type('password', 'password')
            ->press('Login')
            ->assertPathIs('/home');
    });
});
```

```php tab=PHPUnit
<?php

namespace Tests\Browser;

use App\Models\User;
use Illuminate\Foundation\Testing\DatabaseMigrations;
use Laravel\Dusk\Browser;
use Tests\DuskTestCase;

class ExampleTest extends DuskTestCase
{
    use DatabaseMigrations;

    /**
     * A basic browser test example.
     */
    public function test_basic_example(): void
    {
        $user = User::factory()->create([
            'email' => 'taylor@laravel.com',
        ]);

        $this->browse(function (Browser $browser) use ($user) {
            $browser->visit('/login')
                ->type('email', $user->email)
                ->type('password', 'password')
                ->press('Login')
                ->assertPathIs('/home');
        });
    }
}
```

如您在上面的範例中所見，`browse` 方法接受一個閉包。Dusk 會自動將瀏覽器執行個體傳遞給此閉包，而它是用於與應用程式互動及對其進行斷言的主要物件。

<a name="creating-multiple-browsers"></a>
#### 建立多個瀏覽器

有時您可能需要多個瀏覽器才能正確地執行測試。例如，可能需要多個瀏覽器來測試與 WebSocket 互動的聊天畫面。若要建立多個瀏覽器，只要在傳遞給 `browse` 方法的閉包簽章中加入更多瀏覽器引數即可：

```php
$this->browse(function (Browser $first, Browser $second) {
    $first->loginAs(User::find(1))
        ->visit('/home')
        ->waitForText('Message');

    $second->loginAs(User::find(2))
        ->visit('/home')
        ->waitForText('Message')
        ->type('message', 'Hey Taylor')
        ->press('Send');

    $first->waitForText('Hey Taylor')
        ->assertSee('Jeffrey Way');
});
```

<a name="navigation"></a>
### 導覽

`visit` 方法可用於導覽至應用程式中的指定 URI：

```php
$browser->visit('/login');
```

您可以使用 `visitRoute` 方法導覽至[具名路由](/docs/{{version}}/routing#named-routes)：

```php
$browser->visitRoute($routeName, $parameters);
```

您可以使用 `back` 與 `forward` 方法導覽「上一頁」與「下一頁」：

```php
$browser->back();

$browser->forward();
```

您可以使用 `refresh` 方法重新整理頁面：

```php
$browser->refresh();
```

<a name="resizing-browser-windows"></a>
### 調整瀏覽器視窗大小

您可以使用 `resize` 方法調整瀏覽器視窗的大小：

```php
$browser->resize(1920, 1080);
```

`maximize` 方法可用於將瀏覽器視窗最大化：

```php
$browser->maximize();
```

`fitContent` 方法會調整瀏覽器視窗大小，以符合其內容的大小：

```php
$browser->fitContent();
```

當測試失敗時，Dusk 會在拍攝螢幕擷取畫面之前自動調整瀏覽器大小以符合內容。您可以在測試中呼叫 `disableFitOnFailure` 方法來停用此功能：

```php
$browser->disableFitOnFailure();
```

您可以使用 `move` 方法將瀏覽器視窗移動到螢幕上的不同位置：

```php
$browser->move($x = 100, $y = 100);
```

<a name="browser-macros"></a>
### 瀏覽器巨集

如果您想定義一個可在各種測試中重複使用的自訂瀏覽器方法，您可以使用 `Browser` 類別上的 `macro` 方法。通常，您應該從[服務提供者](/docs/{{version}}/providers)的 `boot` 方法呼叫此方法：

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Laravel\Dusk\Browser;

class DuskServiceProvider extends ServiceProvider
{
    /**
     * Register Dusk's browser macros.
     */
    public function boot(): void
    {
        Browser::macro('scrollToElement', function (string $element = null) {
            $this->script("$('html, body').animate({ scrollTop: $('$element').offset().top }, 0);");

            return $this;
        });
    }
}
```

`macro` 函式接受名稱作為第一個引數，並接受閉包作為第二個引數。當將巨集作為 `Browser` 執行個體上的方法呼叫時，巨集的閉包將會執行：

```php
$this->browse(function (Browser $browser) use ($user) {
    $browser->visit('/pay')
        ->scrollToElement('#credit-card-details')
        ->assertSee('Enter Credit Card Details');
});
```

<a name="authentication"></a>
### 身分驗證

您經常會測試需要身分驗證的頁面。您可以使用 Dusk 的 `loginAs` 方法，以避免在每個測試期間與應用程式的登入畫面互動。`loginAs` 方法接受與您的可驗證模型相關聯的主鍵，或一個可驗證的模型執行個體：

```php
use App\Models\User;
use Laravel\Dusk\Browser;

$this->browse(function (Browser $browser) {
    $browser->loginAs(User::find(1))
        ->visit('/home');
});
```

> [!WARNING]
> 使用 `loginAs` 方法之後，使用者工作階段將會在檔案內的所有測試中維持。

<a name="cookies"></a>
### Cookie

您可以使用 `cookie` 方法取得或設定加密 Cookie 的值。預設情況下，Laravel 建立的所有 Cookie 都會加密：

```php
$browser->cookie('name');

$browser->cookie('name', 'Taylor');
```

您可以使用 `plainCookie` 方法取得或設定未加密 Cookie 的值：

```php
$browser->plainCookie('name');

$browser->plainCookie('name', 'Taylor');
```

您可以使用 `deleteCookie` 方法刪除指定的 Cookie：

```php
$browser->deleteCookie('name');
```

<a name="executing-javascript"></a>
### 執行 JavaScript

您可以使用 `script` 方法在瀏覽器內執行任意 JavaScript 陳述式：

```php
$browser->script('document.documentElement.scrollTop = 0');

$browser->script([
    'document.body.scrollTop = 0',
    'document.documentElement.scrollTop = 0',
]);

$output = $browser->script('return window.location.pathname');
```

<a name="taking-a-screenshot"></a>
### 拍攝螢幕擷取畫面

您可以使用 `screenshot` 方法拍攝螢幕擷取畫面，並以指定的檔名儲存。所有螢幕擷取畫面都會儲存在 `tests/Browser/screenshots` 目錄中：

```php
$browser->screenshot('filename');
```

`responsiveScreenshots` 方法可用於在各種中斷點拍攝一系列螢幕擷取畫面：

```php
$browser->responsiveScreenshots('filename');
```

`screenshotElement` 方法可用於拍攝頁面上特定元素的螢幕擷取畫面：

```php
$browser->screenshotElement('#selector', 'filename');
```

<a name="storing-console-output-to-disk"></a>
### 將主控台輸出儲存到磁碟

您可以使用 `storeConsoleLog` 方法，以指定的檔名將目前瀏覽器的主控台輸出寫入磁碟。主控台輸出會儲存在 `tests/Browser/console` 目錄中：

```php
$browser->storeConsoleLog('filename');
```

<a name="storing-page-source-to-disk"></a>
### 將頁面原始碼儲存到磁碟

您可以使用 `storeSource` 方法，以指定的檔名將目前頁面的原始碼寫入磁碟。頁面原始碼會儲存在 `tests/Browser/source` 目錄中：

```php
$browser->storeSource('filename');
```

<a name="interacting-with-elements"></a>
## 與元素互動

<a name="dusk-selectors"></a>
### Dusk 選擇器

選擇良好的 CSS 選擇器來與元素互動，是撰寫 Dusk 測試最困難的部分之一。隨著時間推移，前端變更可能導致像下列這樣的 CSS 選擇器使您的測試失敗：

```html
// HTML...

<button>Login</button>
```

```php
// Test...

$browser->click('.login-page .container div > button');
```

Dusk 選擇器讓您可以專注於撰寫有效的測試，而不必記住 CSS 選擇器。若要定義選擇器，請在 HTML 元素上加入 `dusk` 屬性。接著，在與 Dusk 瀏覽器互動時，在選擇器前面加上 `@`，即可在測試中操作附加的元素：

```html
// HTML...

<button dusk="login-button">Login</button>
```

```php
// Test...

$browser->click('@login-button');
```

如有需要，您可以透過 `selectorHtmlAttribute` 方法自訂 Dusk 選擇器所使用的 HTML 屬性。通常，您應該從應用程式的 `AppServiceProvider` 的 `boot` 方法呼叫此方法：

```php
use Laravel\Dusk\Dusk;

Dusk::selectorHtmlAttribute('data-dusk');
```

<a name="text-values-and-attributes"></a>
### 文字、值與屬性

<a name="retrieving-setting-values"></a>
#### 擷取與設定值

Dusk 提供數個方法來與頁面上元素的目前值、顯示文字與屬性互動。例如，若要取得符合指定 CSS 或 Dusk 選擇器的元素之「值」，請使用 `value` 方法：

```php
// Retrieve the value...
$value = $browser->value('selector');

// Set the value...
$browser->value('selector', 'value');
```

您可以使用 `inputValue` 方法取得具有指定欄位名稱的輸入元素之「值」：

```php
$value = $browser->inputValue('field');
```

<a name="retrieving-text"></a>
#### 擷取文字

`text` 方法可用於擷取符合指定選擇器的元素之顯示文字：

```php
$text = $browser->text('selector');
```

<a name="retrieving-attributes"></a>
#### 擷取屬性

最後，`attribute` 方法可用於擷取符合指定選擇器的元素之屬性值：

```php
$attribute = $browser->attribute('selector', 'value');
```

<a name="interacting-with-forms"></a>
### 與表單互動

<a name="typing-values"></a>
#### 輸入值

Dusk 提供各種方法來與表單及輸入元素互動。首先，讓我們看一個在輸入欄位中輸入文字的範例：

```php
$browser->type('email', 'taylor@laravel.com');
```

請注意，雖然此方法在必要時可以接受一個 CSS 選擇器，但我們並非一定要將 CSS 選擇器傳遞給 `type` 方法。如果未提供 CSS 選擇器，Dusk 會搜尋具有指定 `name` 屬性的 `input` 或 `textarea` 欄位。

若要將文字附加至欄位而不清除其內容，您可以使用 `append` 方法：

```php
$browser->type('tags', 'foo')
    ->append('tags', ', bar, baz');
```

您可以使用 `clear` 方法清除輸入的值：

```php
$browser->clear('email');
```

您可以使用 `typeSlowly` 方法指示 Dusk 緩慢輸入。預設情況下，Dusk 會在按鍵之間暫停 100 毫秒。若要自訂按鍵之間的時間長度，您可以將適當的毫秒數作為第三個引數傳遞給該方法：

```php
$browser->typeSlowly('mobile', '+1 (202) 555-5555');

$browser->typeSlowly('mobile', '+1 (202) 555-5555', 300);
```

您可以使用 `appendSlowly` 方法緩慢附加文字：

```php
$browser->type('tags', 'foo')
    ->appendSlowly('tags', ', bar, baz');
```

<a name="dropdowns"></a>
#### 下拉式選單

若要選取 `select` 元素上可用的值，您可以使用 `select` 方法。與 `type` 方法一樣，`select` 方法不需要完整的 CSS 選擇器。將值傳遞給 `select` 方法時，您應該傳遞選項的實際值，而不是顯示文字：

```php
$browser->select('size', 'Large');
```

您可以省略第二個引數來隨機選取一個選項：

```php
$browser->select('size');
```

藉由提供陣列作為 `select` 方法的第二個引數，您可以指示該方法選取多個選項：

```php
$browser->select('categories', ['Art', 'Music']);
```

<a name="checkboxes"></a>
#### 核取方塊

若要「勾選」核取方塊輸入，您可以使用 `check` 方法。與許多其他輸入相關方法一樣，不需要完整的 CSS 選擇器。如果找不到符合的 CSS 選擇器，Dusk 會搜尋具有相符 `name` 屬性的核取方塊：

```php
$browser->check('terms');
```

`uncheck` 方法可用於「取消勾選」核取方塊輸入：

```php
$browser->uncheck('terms');
```

<a name="radio-buttons"></a>
#### 單選按鈕

若要「選取」`radio` 輸入選項，您可以使用 `radio` 方法。與許多其他輸入相關方法一樣，不需要完整的 CSS 選擇器。如果找不到符合的 CSS 選擇器，Dusk 會搜尋具有相符 `name` 與 `value` 屬性的 `radio` 輸入：

```php
$browser->radio('size', 'large');
```

<a name="attaching-files"></a>
### 附加檔案

`attach` 方法可用於將檔案附加至 `file` 輸入元素。與許多其他輸入相關方法一樣，不需要完整的 CSS 選擇器。如果找不到符合的 CSS 選擇器，Dusk 會搜尋具有相符 `name` 屬性的 `file` 輸入：

```php
$browser->attach('photo', __DIR__.'/photos/mountains.png');
```

> [!WARNING]
> attach 函式需要您的伺服器上已安裝並啟用 `Zip` PHP 擴充功能。

<a name="pressing-buttons"></a>
### 按下按鈕

`press` 方法可用於點擊頁面上的按鈕元素。傳遞給 `press` 方法的引數可以是按鈕的顯示文字，或 CSS / Dusk 選擇器：

```php
$browser->press('Login');
```

提交表單時，許多應用程式會在按下表單的提交按鈕後將其停用，然後在表單提交的 HTTP 請求完成時重新啟用該按鈕。若要按下按鈕並等待按鈕重新啟用，您可以使用 `pressAndWaitFor` 方法：

```php
// Press the button and wait a maximum of 5 seconds for it to be enabled...
$browser->pressAndWaitFor('Save');

// Press the button and wait a maximum of 1 second for it to be enabled...
$browser->pressAndWaitFor('Save', 1);
```

<a name="clicking-links"></a>
### 點擊連結

若要點擊連結，您可以在瀏覽器執行個體上使用 `clickLink` 方法。`clickLink` 方法會點擊具有指定顯示文字的連結：

```php
$browser->clickLink($linkText);
```

您可以使用 `seeLink` 方法判斷頁面上是否顯示具有指定顯示文字的連結：

```php
if ($browser->seeLink($linkText)) {
    // ...
}
```

> [!WARNING]
> 這些方法會與 jQuery 互動。如果頁面上沒有 jQuery，Dusk 會自動將其注入頁面，使其在測試期間可用。

<a name="using-the-keyboard"></a>
### 使用鍵盤

`keys` 方法可讓您向指定元素提供比 `type` 方法一般所允許的更複雜的輸入序列。例如，您可以指示 Dusk 在輸入值時按住修飾鍵。在此範例中，當 `taylor` 輸入至符合指定選擇器的元素時，將會按住 `shift` 鍵。輸入 `taylor` 之後，會在未按任何修飾鍵的情況下輸入 `swift`：

```php
$browser->keys('selector', ['{shift}', 'taylor'], 'swift');
```

`keys` 方法的另一個實用用途是將「鍵盤快速鍵」組合傳送給應用程式的主要 CSS 選擇器：

```php
$browser->keys('.app', ['{command}', 'j']);
```

> [!NOTE]
> 所有修飾鍵（例如 `{command}`）都會以 `{}` 字元包覆，並符合 `Facebook\WebDriver\WebDriverKeys` 類別中定義的常數，這些常數可以[在 GitHub 上找到](https://github.com/php-webdriver/php-webdriver/blob/master/lib/WebDriverKeys.php)。

<a name="fluent-keyboard-interactions"></a>
#### 流暢鍵盤互動

Dusk 也提供 `withKeyboard` 方法，讓您可以透過 `Laravel\Dusk\Keyboard` 類別流暢地執行複雜的鍵盤互動。`Keyboard` 類別提供 `press`、`release`、`type` 與 `pause` 方法：

```php
use Laravel\Dusk\Keyboard;

$browser->withKeyboard(function (Keyboard $keyboard) {
    $keyboard->press('c')
        ->pause(1000)
        ->release('c')
        ->type(['c', 'e', 'o']);
});
```

<a name="keyboard-macros"></a>
#### 鍵盤巨集

如果您想定義可在整個測試套件中輕鬆重複使用的自訂鍵盤互動，您可以使用 `Keyboard` 類別提供的 `macro` 方法。通常，您應該從[服務提供者](/docs/{{version}}/providers)的 `boot` 方法呼叫此方法：

```php
<?php

namespace App\Providers;

use Facebook\WebDriver\WebDriverKeys;
use Illuminate\Support\ServiceProvider;
use Laravel\Dusk\Keyboard;
use Laravel\Dusk\OperatingSystem;

class DuskServiceProvider extends ServiceProvider
{
    /**
     * Register Dusk's browser macros.
     */
    public function boot(): void
    {
        Keyboard::macro('copy', function (string $element = null) {
            $this->type([
                OperatingSystem::onMac() ? WebDriverKeys::META : WebDriverKeys::CONTROL, 'c',
            ]);

            return $this;
        });

        Keyboard::macro('paste', function (string $element = null) {
            $this->type([
                OperatingSystem::onMac() ? WebDriverKeys::META : WebDriverKeys::CONTROL, 'v',
            ]);

            return $this;
        });
    }
}
```

`macro` 函式接受名稱作為第一個引數，並接受閉包作為第二個引數。當將巨集作為 `Keyboard` 執行個體上的方法呼叫時，巨集的閉包將會執行：

```php
$browser->click('@textarea')
    ->withKeyboard(fn (Keyboard $keyboard) => $keyboard->copy())
    ->click('@another-textarea')
    ->withKeyboard(fn (Keyboard $keyboard) => $keyboard->paste());
```

<a name="using-the-mouse"></a>
### 使用滑鼠

<a name="clicking-on-elements"></a>
#### 點擊元素

`click` 方法可用於點擊符合指定 CSS 或 Dusk 選擇器的元素：

```php
$browser->click('.selector');
```

`clickAtXPath` 方法可用於點擊符合指定 XPath 運算式的元素：

```php
$browser->clickAtXPath('//div[@class = "selector"]');
```

`clickAtPoint` 方法可用於點擊瀏覽器可見區域中指定座標組上最上層的元素：

```php
$browser->clickAtPoint($x = 0, $y = 0);
```

`doubleClick` 方法可用於模擬滑鼠雙擊：

```php
$browser->doubleClick();

$browser->doubleClick('.selector');
```

`rightClick` 方法可用於模擬點擊滑鼠右鍵：

```php
$browser->rightClick();

$browser->rightClick('.selector');
```

`clickAndHold` 方法可用於模擬按住滑鼠按鍵。隨後呼叫 `releaseMouse` 方法將會復原此行為並放開滑鼠按鍵：

```php
$browser->clickAndHold('.selector');

$browser->clickAndHold()
    ->pause(1000)
    ->releaseMouse();
```

`controlClick` 方法可用於在瀏覽器內模擬 `ctrl+click` 事件：

```php
$browser->controlClick();

$browser->controlClick('.selector');
```

`clickWhenVisible` 或 `clickWhenEnabled` 方法可用於等待元素準備就緒，然後只點擊它一次：

```php
$browser->clickWhenVisible('@save-button');
$browser->clickWhenEnabled('@submit-button');
```

<a name="mouseover"></a>
#### 滑鼠移入

當您需要將滑鼠移至符合指定 CSS 或 Dusk 選擇器的元素上方時，可以使用 `mouseover` 方法：

```php
$browser->mouseover('.selector');
```

<a name="drag-drop"></a>
#### 拖放

`drag` 方法可用於將符合指定選擇器的元素拖曳至另一個元素：

```php
$browser->drag('.from-selector', '.to-selector');
```

或者，您可以往單一方向拖曳元素：

```php
$browser->dragLeft('.selector', $pixels = 10);
$browser->dragRight('.selector', $pixels = 10);
$browser->dragUp('.selector', $pixels = 10);
$browser->dragDown('.selector', $pixels = 10);
```

最後，您可以依指定的位移量拖曳元素：

```php
$browser->dragOffset('.selector', $x = 10, $y = 10);
```

<a name="javascript-dialogs"></a>
### JavaScript 對話方塊

Dusk 提供各種方法來與 JavaScript 對話方塊互動。例如，您可以使用 `waitForDialog` 方法等待 JavaScript 對話方塊出現。此方法接受一個選擇性引數，指出要等待對話方塊出現的秒數：

```php
$browser->waitForDialog($seconds = null);
```

`assertDialogOpened` 方法可用於斷言對話方塊已顯示並包含指定的訊息：

```php
$browser->assertDialogOpened('Dialog message');
```

如果 JavaScript 對話方塊包含輸入提示，您可以使用 `typeInDialog` 方法在提示中輸入值：

```php
$browser->typeInDialog('Hello World');
```

若要透過點擊「OK」按鈕關閉開啟的 JavaScript 對話方塊，您可以叫用 `acceptDialog` 方法：

```php
$browser->acceptDialog();
```

若要透過點擊「Cancel」按鈕關閉開啟的 JavaScript 對話方塊，您可以叫用 `dismissDialog` 方法：

```php
$browser->dismissDialog();
```

<a name="interacting-with-iframes"></a>
### 與內嵌框架互動

如果您需要與 iframe 內的元素互動，您可以使用 `withinFrame` 方法。在提供給 `withinFrame` 方法的閉包內進行的所有元素互動，都將限定在指定 iframe 的情境範圍內：

```php
$browser->withinFrame('#credit-card-details', function ($browser) {
    $browser->type('input[name="cardnumber"]', '4242424242424242')
        ->type('input[name="exp-date"]', '1224')
        ->type('input[name="cvc"]', '123')
        ->press('Pay');
});
```

<a name="scoping-selectors"></a>
### 限定選擇器範圍

有時您可能希望在指定選擇器的範圍內執行數個操作。例如，您可能希望斷言某些文字只存在於資料表中，然後點擊該資料表內的按鈕。您可以使用 `with` 方法來完成此操作。在提供給 `with` 方法的閉包內執行的所有操作，都會限定在原始選擇器的範圍內：

```php
$browser->with('.table', function (Browser $table) {
    $table->assertSee('Hello World')
        ->clickLink('Delete');
});
```

您偶爾可能需要在目前範圍之外執行斷言。您可以使用 `elsewhere` 與 `elsewhereWhenAvailable` 方法來完成此操作：

```php
$browser->with('.table', function (Browser $table) {
    // Current scope is `body .table`...

    $browser->elsewhere('.page-title', function (Browser $title) {
        // Current scope is `body .page-title`...
        $title->assertSee('Hello World');
    });

    $browser->elsewhereWhenAvailable('.page-title', function (Browser $title) {
        // Current scope is `body .page-title`...
        $title->assertSee('Hello World');
    });
});
```

<a name="waiting-for-elements"></a>
### 等待元素

測試大量使用 JavaScript 的應用程式時，通常必須「等待」特定元素或資料可用後，才能繼續測試。Dusk 讓這件事變得輕而易舉。使用各種方法，您可以等待元素在頁面上變為可見，甚至可以等到指定的 JavaScript 運算式評估為 `true`。

<a name="waiting"></a>
#### 等待

如果您只需要將測試暫停指定的毫秒數，請使用 `pause` 方法：

```php
$browser->pause(1000);
```

如果您需要在指定條件為 `true` 時才暫停測試，請使用 `pauseIf` 方法：

```php
$browser->pauseIf(App::environment('production'), 1000);
```

同樣地，如果您需要在指定條件不為 `true` 時暫停測試，您可以使用 `pauseUnless` 方法：

```php
$browser->pauseUnless(App::environment('testing'), 1000);
```

<a name="waiting-for-selectors"></a>
#### 等待選擇器

`waitFor` 方法可用於暫停測試的執行，直到符合指定 CSS 或 Dusk 選擇器的元素顯示在頁面上。預設情況下，這會最多將測試暫停五秒，然後擲出例外。如有需要，您可以將自訂的逾時臨界值作為第二個引數傳遞給該方法：

```php
// Wait a maximum of five seconds for the selector...
$browser->waitFor('.selector');

// Wait a maximum of one second for the selector...
$browser->waitFor('.selector', 1);
```

您也可以等待直到符合指定選擇器的元素包含指定的文字：

```php
// Wait a maximum of five seconds for the selector to contain the given text...
$browser->waitForTextIn('.selector', 'Hello World');

// Wait a maximum of one second for the selector to contain the given text...
$browser->waitForTextIn('.selector', 'Hello World', 1);
```

您也可以等待直到符合指定選擇器的元素從頁面上消失：

```php
// Wait a maximum of five seconds until the selector is missing...
$browser->waitUntilMissing('.selector');

// Wait a maximum of one second until the selector is missing...
$browser->waitUntilMissing('.selector', 1);
```

或者，您可以等待直到符合指定選擇器的元素變為啟用或停用：

```php
// Wait a maximum of five seconds until the selector is enabled...
$browser->waitUntilEnabled('.selector');

// Wait a maximum of one second until the selector is enabled...
$browser->waitUntilEnabled('.selector', 1);

// Wait a maximum of five seconds until the selector is disabled...
$browser->waitUntilDisabled('.selector');

// Wait a maximum of one second until the selector is disabled...
$browser->waitUntilDisabled('.selector', 1);
```

<a name="scoping-selectors-when-available"></a>
#### 在可用時限定選擇器範圍

您偶爾可能希望等待符合指定選擇器的元素出現，然後與該元素互動。例如，您可能希望等到強制回應視窗可用，然後按下強制回應視窗內的「OK」按鈕。您可以使用 `whenAvailable` 方法來完成此操作。在指定閉包內執行的所有元素操作都會限定在原始選擇器的範圍內：

```php
$browser->whenAvailable('.modal', function (Browser $modal) {
    $modal->assertSee('Hello World')
        ->press('OK');
});
```

<a name="waiting-for-text"></a>
#### 等待文字

`waitForText` 方法可用於等待直到指定文字顯示在頁面上：

```php
// Wait a maximum of five seconds for the text...
$browser->waitForText('Hello World');

// Wait a maximum of one second for the text...
$browser->waitForText('Hello World', 1);
```

您可以使用 `waitUntilMissingText` 方法等待直到顯示的文字已從頁面上移除：

```php
// Wait a maximum of five seconds for the text to be removed...
$browser->waitUntilMissingText('Hello World');

// Wait a maximum of one second for the text to be removed...
$browser->waitUntilMissingText('Hello World', 1);
```

<a name="waiting-for-links"></a>
#### 等待連結

`waitForLink` 方法可用於等待直到指定的連結文字顯示在頁面上：

```php
// Wait a maximum of five seconds for the link...
$browser->waitForLink('Create');

// Wait a maximum of one second for the link...
$browser->waitForLink('Create', 1);
```

<a name="waiting-for-inputs"></a>
#### 等待輸入

`waitForInput` 方法可用於等待直到指定的輸入欄位在頁面上變為可見：

```php
// Wait a maximum of five seconds for the input...
$browser->waitForInput($field);

// Wait a maximum of one second for the input...
$browser->waitForInput($field, 1);
```

<a name="waiting-on-the-page-location"></a>
#### 等待頁面位置

進行路徑斷言（例如 `$browser->assertPathIs('/home')`）時，如果 `window.location.pathname` 正以非同步方式更新，斷言可能會失敗。您可以使用 `waitForLocation` 方法等待位置變成指定的值：

```php
$browser->waitForLocation('/secret');
```

`waitForLocation` 方法也可以用於等待目前視窗位置成為完整的 URL：

```php
$browser->waitForLocation('https://example.com/path');
```

您也可以等待[具名路由](/docs/{{version}}/routing#named-routes)的位置：

```php
$browser->waitForRoute($routeName, $parameters);
```

<a name="waiting-for-page-reloads"></a>
#### 等待頁面重新載入

如果您需要在執行動作後等待頁面重新載入，請使用 `waitForReload` 方法：

```php
use Laravel\Dusk\Browser;

$browser->waitForReload(function (Browser $browser) {
    $browser->press('Submit');
})
->assertSee('Success!');
```

由於等待頁面重新載入的需求通常發生在點擊按鈕之後，您可以使用 `clickAndWaitForReload` 方法以方便操作：

```php
$browser->clickAndWaitForReload('.selector')
    ->assertSee('something');
```

<a name="waiting-on-javascript-expressions"></a>
#### 等待 JavaScript 運算式

有時您可能希望暫停測試的執行，直到指定的 JavaScript 運算式評估為 `true`。您可以使用 `waitUntil` 方法輕鬆完成此操作。將運算式傳遞給此方法時，您不需要包含 `return` 關鍵字或結尾的分號：

```php
// Wait a maximum of five seconds for the expression to be true...
$browser->waitUntil('App.data.servers.length > 0');

// Wait a maximum of one second for the expression to be true...
$browser->waitUntil('App.data.servers.length > 0', 1);
```

<a name="waiting-on-vue-expressions"></a>
#### 等待 Vue 運算式

`waitUntilVue` 與 `waitUntilVueIsNot` 方法可用於等待直到 [Vue 元件](https://vuejs.org)屬性具有指定的值：

```php
// Wait until the component attribute contains the given value...
$browser->waitUntilVue('user.name', 'Taylor', '@user');

// Wait until the component attribute doesn't contain the given value...
$browser->waitUntilVueIsNot('user.name', null, '@user');
```

<a name="waiting-for-javascript-events"></a>
#### 等待 JavaScript 事件

`waitForEvent` 方法可用於暫停測試的執行，直到 JavaScript 事件發生：

```php
$browser->waitForEvent('load');
```

事件監聽器會附加到目前範圍，預設為 `body` 元素。使用限定範圍的選擇器時，事件監聽器會附加到符合的元素：

```php
$browser->with('iframe', function (Browser $iframe) {
    // Wait for the iframe's load event...
    $iframe->waitForEvent('load');
});
```

您也可以提供選擇器作為 `waitForEvent` 方法的第二個引數，以將事件監聽器附加到特定元素：

```php
$browser->waitForEvent('load', '.selector');
```

您也可以等待 `document` 與 `window` 物件上的事件：

```php
// Wait until the document is scrolled...
$browser->waitForEvent('scroll', 'document');

// Wait a maximum of five seconds until the window is resized...
$browser->waitForEvent('resize', 'window', 5);
```

<a name="waiting-with-a-callback"></a>
#### 使用回呼等待

Dusk 中許多「等待」方法都依賴底層的 `waitUsing` 方法。您可以直接使用此方法來等待指定閉包傳回 `true`。`waitUsing` 方法接受等待的最大秒數、評估閉包的間隔時間、閉包，以及選擇性的失敗訊息：

```php
$browser->waitUsing(10, 1, function () use ($something) {
    return $something->isReady();
}, "Something wasn't ready in time.");
```

<a name="scrolling-an-element-into-view"></a>
### 將元素捲動至可見範圍

有時您可能因為元素位於瀏覽器可見區域之外而無法點擊它。`scrollIntoView` 方法會捲動瀏覽器視窗，直到指定選擇器的元素位於可見範圍內：

```php
$browser->scrollIntoView('.selector')
    ->click('.selector');
```

<a name="available-assertions"></a>
## 可用的斷言

Dusk 提供各種您可以對應用程式進行的斷言。所有可用的斷言都記錄在下列清單中：

<style>
    .collection-method-list > p {
        columns: 10.8em 3; -moz-columns: 10.8em 3; -webkit-columns: 10.8em 3;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
</style>

<div class="collection-method-list" markdown="1">

[assertTitle](#assert-title)
[assertTitleContains](#assert-title-contains)
[assertUrlIs](#assert-url-is)
[assertSchemeIs](#assert-scheme-is)
[assertSchemeIsNot](#assert-scheme-is-not)
[assertHostIs](#assert-host-is)
[assertHostIsNot](#assert-host-is-not)
[assertPortIs](#assert-port-is)
[assertPortIsNot](#assert-port-is-not)
[assertPathBeginsWith](#assert-path-begins-with)
[assertPathEndsWith](#assert-path-ends-with)
[assertPathContains](#assert-path-contains)
[assertPathIs](#assert-path-is)
[assertPathIsNot](#assert-path-is-not)
[assertRouteIs](#assert-route-is)
[assertQueryStringHas](#assert-query-string-has)
[assertQueryStringMissing](#assert-query-string-missing)
[assertFragmentIs](#assert-fragment-is)
[assertFragmentBeginsWith](#assert-fragment-begins-with)
[assertFragmentIsNot](#assert-fragment-is-not)
[assertHasCookie](#assert-has-cookie)
[assertHasPlainCookie](#assert-has-plain-cookie)
[assertCookieMissing](#assert-cookie-missing)
[assertPlainCookieMissing](#assert-plain-cookie-missing)
[assertCookieValue](#assert-cookie-value)
[assertPlainCookieValue](#assert-plain-cookie-value)
[assertSee](#assert-see)
[assertDontSee](#assert-dont-see)
[assertSeeIn](#assert-see-in)
[assertDontSeeIn](#assert-dont-see-in)
[assertSeeAnythingIn](#assert-see-anything-in)
[assertSeeNothingIn](#assert-see-nothing-in)
[assertCount](#assert-count)
[assertScript](#assert-script)
[assertSourceHas](#assert-source-has)
[assertSourceMissing](#assert-source-missing)
[assertSeeLink](#assert-see-link)
[assertDontSeeLink](#assert-dont-see-link)
[assertInputValue](#assert-input-value)
[assertInputValueIsNot](#assert-input-value-is-not)
[assertChecked](#assert-checked)
[assertNotChecked](#assert-not-checked)
[assertIndeterminate](#assert-indeterminate)
[assertRadioSelected](#assert-radio-selected)
[assertRadioNotSelected](#assert-radio-not-selected)
[assertSelected](#assert-selected)
[assertNotSelected](#assert-not-selected)
[assertSelectHasOptions](#assert-select-has-options)
[assertSelectMissingOptions](#assert-select-missing-options)
[assertSelectHasOption](#assert-select-has-option)
[assertSelectMissingOption](#assert-select-missing-option)
[assertValue](#assert-value)
[assertValueIsNot](#assert-value-is-not)
[assertAttribute](#assert-attribute)
[assertAttributeMissing](#assert-attribute-missing)
[assertAttributeContains](#assert-attribute-contains)
[assertAttributeDoesntContain](#assert-attribute-doesnt-contain)
[assertAriaAttribute](#assert-aria-attribute)
[assertDataAttribute](#assert-data-attribute)
[assertVisible](#assert-visible)
[assertPresent](#assert-present)
[assertNotPresent](#assert-not-present)
[assertMissing](#assert-missing)
[assertInputPresent](#assert-input-present)
[assertInputMissing](#assert-input-missing)
[assertDialogOpened](#assert-dialog-opened)
[assertEnabled](#assert-enabled)
[assertDisabled](#assert-disabled)
[assertButtonEnabled](#assert-button-enabled)
[assertButtonDisabled](#assert-button-disabled)
[assertFocused](#assert-focused)
[assertNotFocused](#assert-not-focused)
[assertAuthenticated](#assert-authenticated)
[assertGuest](#assert-guest)
[assertAuthenticatedAs](#assert-authenticated-as)
[assertVue](#assert-vue)
[assertVueIsNot](#assert-vue-is-not)
[assertVueContains](#assert-vue-contains)
[assertVueDoesntContain](#assert-vue-doesnt-contain)

</div>

<a name="assert-title"></a>
#### assertTitle

斷言頁面標題符合指定的文字：

```php
$browser->assertTitle($title);
```

<a name="assert-title-contains"></a>
#### assertTitleContains

斷言頁面標題包含指定的文字：

```php
$browser->assertTitleContains($title);
```

<a name="assert-url-is"></a>
#### assertUrlIs

斷言目前的 URL（不含查詢字串）符合指定的字串：

```php
$browser->assertUrlIs($url);
```

<a name="assert-scheme-is"></a>
#### assertSchemeIs

斷言目前的 URL 配置符合指定的配置：

```php
$browser->assertSchemeIs($scheme);
```

<a name="assert-scheme-is-not"></a>
#### assertSchemeIsNot

斷言目前的 URL 配置不符合指定的配置：

```php
$browser->assertSchemeIsNot($scheme);
```

<a name="assert-host-is"></a>
#### assertHostIs

斷言目前的 URL 主機符合指定的主機：

```php
$browser->assertHostIs($host);
```

<a name="assert-host-is-not"></a>
#### assertHostIsNot

斷言目前的 URL 主機不符合指定的主機：

```php
$browser->assertHostIsNot($host);
```

<a name="assert-port-is"></a>
#### assertPortIs

斷言目前的 URL 連接埠符合指定的連接埠：

```php
$browser->assertPortIs($port);
```

<a name="assert-port-is-not"></a>
#### assertPortIsNot

斷言目前的 URL 連接埠不符合指定的連接埠：

```php
$browser->assertPortIsNot($port);
```

<a name="assert-path-begins-with"></a>
#### assertPathBeginsWith

斷言目前的 URL 路徑以指定的路徑開頭：

```php
$browser->assertPathBeginsWith('/home');
```

<a name="assert-path-ends-with"></a>
#### assertPathEndsWith

斷言目前的 URL 路徑以指定的路徑結尾：

```php
$browser->assertPathEndsWith('/home');
```

<a name="assert-path-contains"></a>
#### assertPathContains

斷言目前的 URL 路徑包含指定的路徑：

```php
$browser->assertPathContains('/home');
```

<a name="assert-path-is"></a>
#### assertPathIs

斷言目前的路徑符合指定的路徑：

```php
$browser->assertPathIs('/home');
```

<a name="assert-path-is-not"></a>
#### assertPathIsNot

斷言目前的路徑不符合指定的路徑：

```php
$browser->assertPathIsNot('/home');
```

<a name="assert-route-is"></a>
#### assertRouteIs

斷言目前的 URL 符合指定[具名路由](/docs/{{version}}/routing#named-routes)的 URL：

```php
$browser->assertRouteIs($name, $parameters);
```

<a name="assert-query-string-has"></a>
#### assertQueryStringHas

斷言指定的查詢字串參數存在：

```php
$browser->assertQueryStringHas($name);
```

斷言指定的查詢字串參數存在且具有指定的值：

```php
$browser->assertQueryStringHas($name, $value);
```

<a name="assert-query-string-missing"></a>
#### assertQueryStringMissing

斷言指定的查詢字串參數不存在：

```php
$browser->assertQueryStringMissing($name);
```

<a name="assert-fragment-is"></a>
#### assertFragmentIs

斷言 URL 目前的雜湊片段符合指定的片段：

```php
$browser->assertFragmentIs('anchor');
```

<a name="assert-fragment-begins-with"></a>
#### assertFragmentBeginsWith

斷言 URL 目前的雜湊片段以指定的片段開頭：

```php
$browser->assertFragmentBeginsWith('anchor');
```

<a name="assert-fragment-is-not"></a>
#### assertFragmentIsNot

斷言 URL 目前的雜湊片段不符合指定的片段：

```php
$browser->assertFragmentIsNot('anchor');
```

<a name="assert-has-cookie"></a>
#### assertHasCookie

斷言指定的加密 Cookie 存在：

```php
$browser->assertHasCookie($name);
```

<a name="assert-has-plain-cookie"></a>
#### assertHasPlainCookie

斷言指定的未加密 Cookie 存在：

```php
$browser->assertHasPlainCookie($name);
```

<a name="assert-cookie-missing"></a>
#### assertCookieMissing

斷言指定的加密 Cookie 不存在：

```php
$browser->assertCookieMissing($name);
```

<a name="assert-plain-cookie-missing"></a>
#### assertPlainCookieMissing

斷言指定的未加密 Cookie 不存在：

```php
$browser->assertPlainCookieMissing($name);
```

<a name="assert-cookie-value"></a>
#### assertCookieValue

斷言加密 Cookie 具有指定的值：

```php
$browser->assertCookieValue($name, $value);
```

<a name="assert-plain-cookie-value"></a>
#### assertPlainCookieValue

斷言未加密 Cookie 具有指定的值：

```php
$browser->assertPlainCookieValue($name, $value);
```

<a name="assert-see"></a>
#### assertSee

斷言指定的文字存在於頁面上：

```php
$browser->assertSee($text);
```

<a name="assert-dont-see"></a>
#### assertDontSee

斷言指定的文字不存在於頁面上：

```php
$browser->assertDontSee($text);
```

<a name="assert-see-in"></a>
#### assertSeeIn

斷言指定的文字存在於選擇器內：

```php
$browser->assertSeeIn($selector, $text);
```

<a name="assert-dont-see-in"></a>
#### assertDontSeeIn

斷言指定的文字不存在於選擇器內：

```php
$browser->assertDontSeeIn($selector, $text);
```

<a name="assert-see-anything-in"></a>
#### assertSeeAnythingIn

斷言選擇器內有任何文字存在：

```php
$browser->assertSeeAnythingIn($selector);
```

<a name="assert-see-nothing-in"></a>
#### assertSeeNothingIn

斷言選擇器內沒有任何文字存在：

```php
$browser->assertSeeNothingIn($selector);
```

<a name="assert-count"></a>
#### assertCount

斷言符合指定選擇器的元素出現指定的次數：

```php
$browser->assertCount($selector, $count);
```

<a name="assert-script"></a>
#### assertScript

斷言指定的 JavaScript 運算式評估為指定的值：

```php
$browser->assertScript('window.isLoaded')
    ->assertScript('document.readyState', 'complete');
```

<a name="assert-source-has"></a>
#### assertSourceHas

斷言指定的原始碼存在於頁面上：

```php
$browser->assertSourceHas($code);
```

<a name="assert-source-missing"></a>
#### assertSourceMissing

斷言指定的原始碼不存在於頁面上：

```php
$browser->assertSourceMissing($code);
```

<a name="assert-see-link"></a>
#### assertSeeLink

斷言指定的連結存在於頁面上：

```php
$browser->assertSeeLink($linkText);
```

<a name="assert-dont-see-link"></a>
#### assertDontSeeLink

斷言指定的連結不存在於頁面上：

```php
$browser->assertDontSeeLink($linkText);
```

<a name="assert-input-value"></a>
#### assertInputValue

斷言指定的輸入欄位具有指定的值：

```php
$browser->assertInputValue($field, $value);
```

<a name="assert-input-value-is-not"></a>
#### assertInputValueIsNot

斷言指定的輸入欄位不具有指定的值：

```php
$browser->assertInputValueIsNot($field, $value);
```

<a name="assert-checked"></a>
#### assertChecked

斷言指定的核取方塊已勾選：

```php
$browser->assertChecked($field);
```

<a name="assert-not-checked"></a>
#### assertNotChecked

斷言指定的核取方塊未勾選：

```php
$browser->assertNotChecked($field);
```

<a name="assert-indeterminate"></a>
#### assertIndeterminate

斷言指定的核取方塊處於不確定的狀態：

```php
$browser->assertIndeterminate($field);
```

<a name="assert-radio-selected"></a>
#### assertRadioSelected

斷言指定的單選按鈕欄位已選取：

```php
$browser->assertRadioSelected($field, $value);
```

<a name="assert-radio-not-selected"></a>
#### assertRadioNotSelected

斷言指定的單選按鈕欄位未選取：

```php
$browser->assertRadioNotSelected($field, $value);
```

<a name="assert-selected"></a>
#### assertSelected

斷言指定的下拉式選單已選取指定的值：

```php
$browser->assertSelected($field, $value);
```

<a name="assert-not-selected"></a>
#### assertNotSelected

斷言指定的下拉式選單未選取指定的值：

```php
$browser->assertNotSelected($field, $value);
```

<a name="assert-select-has-options"></a>
#### assertSelectHasOptions

斷言指定的值陣列可供選取：

```php
$browser->assertSelectHasOptions($field, $values);
```

<a name="assert-select-missing-options"></a>
#### assertSelectMissingOptions

斷言指定的值陣列不可供選取：

```php
$browser->assertSelectMissingOptions($field, $values);
```

<a name="assert-select-has-option"></a>
#### assertSelectHasOption

斷言指定的值在指定欄位上可供選取：

```php
$browser->assertSelectHasOption($field, $value);
```

<a name="assert-select-missing-option"></a>
#### assertSelectMissingOption

斷言指定的值不可供選取：

```php
$browser->assertSelectMissingOption($field, $value);
```

<a name="assert-value"></a>
#### assertValue

斷言符合指定選擇器的元素具有指定的值：

```php
$browser->assertValue($selector, $value);
```

<a name="assert-value-is-not"></a>
#### assertValueIsNot

斷言符合指定選擇器的元素不具有指定的值：

```php
$browser->assertValueIsNot($selector, $value);
```

<a name="assert-attribute"></a>
#### assertAttribute

斷言符合指定選擇器的元素在所提供屬性中具有指定的值：

```php
$browser->assertAttribute($selector, $attribute, $value);
```

<a name="assert-attribute-missing"></a>
#### assertAttributeMissing

斷言符合指定選擇器的元素缺少所提供的屬性：

```php
$browser->assertAttributeMissing($selector, $attribute);
```

<a name="assert-attribute-contains"></a>
#### assertAttributeContains

斷言符合指定選擇器的元素在所提供屬性中包含指定的值：

```php
$browser->assertAttributeContains($selector, $attribute, $value);
```

<a name="assert-attribute-doesnt-contain"></a>
#### assertAttributeDoesntContain

斷言符合指定選擇器的元素在所提供屬性中不包含指定的值：

```php
$browser->assertAttributeDoesntContain($selector, $attribute, $value);
```

<a name="assert-aria-attribute"></a>
#### assertAriaAttribute

斷言符合指定選擇器的元素在所提供 aria 屬性中具有指定的值：

```php
$browser->assertAriaAttribute($selector, $attribute, $value);
```

例如，假設標記為 `<button aria-label="Add"></button>`，您就可以像這樣對 `aria-label` 屬性進行斷言：

```php
$browser->assertAriaAttribute('button', 'label', 'Add');
```

<a name="assert-data-attribute"></a>
#### assertDataAttribute

斷言符合指定選擇器的元素在所提供 data 屬性中具有指定的值：

```php
$browser->assertDataAttribute($selector, $attribute, $value);
```

例如，假設標記為 `<tr id="row-1" data-content="attendees"></tr>`，您就可以像這樣對 `data-content` 屬性進行斷言：

```php
$browser->assertDataAttribute('#row-1', 'content', 'attendees');
```

<a name="assert-visible"></a>
#### assertVisible

斷言符合指定選擇器的元素是可見的：

```php
$browser->assertVisible($selector);
```

<a name="assert-present"></a>
#### assertPresent

斷言符合指定選擇器的元素存在於原始碼中：

```php
$browser->assertPresent($selector);
```

<a name="assert-not-present"></a>
#### assertNotPresent

斷言符合指定選擇器的元素不存在於原始碼中：

```php
$browser->assertNotPresent($selector);
```

<a name="assert-missing"></a>
#### assertMissing

斷言符合指定選擇器的元素不可見：

```php
$browser->assertMissing($selector);
```

<a name="assert-input-present"></a>
#### assertInputPresent

斷言存在具有指定名稱的輸入欄位：

```php
$browser->assertInputPresent($name);
```

<a name="assert-input-missing"></a>
#### assertInputMissing

斷言具有指定名稱的輸入欄位不存在於原始碼中：

```php
$browser->assertInputMissing($name);
```

<a name="assert-dialog-opened"></a>
#### assertDialogOpened

斷言具有指定訊息的 JavaScript 對話方塊已開啟：

```php
$browser->assertDialogOpened($message);
```

<a name="assert-enabled"></a>
#### assertEnabled

斷言指定的欄位已啟用：

```php
$browser->assertEnabled($field);
```

<a name="assert-disabled"></a>
#### assertDisabled

斷言指定的欄位已停用：

```php
$browser->assertDisabled($field);
```

<a name="assert-button-enabled"></a>
#### assertButtonEnabled

斷言指定的按鈕已啟用：

```php
$browser->assertButtonEnabled($button);
```

<a name="assert-button-disabled"></a>
#### assertButtonDisabled

斷言指定的按鈕已停用：

```php
$browser->assertButtonDisabled($button);
```

<a name="assert-focused"></a>
#### assertFocused

斷言指定的欄位已取得焦點：

```php
$browser->assertFocused($field);
```

<a name="assert-not-focused"></a>
#### assertNotFocused

斷言指定的欄位未取得焦點：

```php
$browser->assertNotFocused($field);
```

<a name="assert-authenticated"></a>
#### assertAuthenticated

斷言使用者已通過身分驗證：

```php
$browser->assertAuthenticated();
```

<a name="assert-guest"></a>
#### assertGuest

斷言使用者未通過身分驗證：

```php
$browser->assertGuest();
```

<a name="assert-authenticated-as"></a>
#### assertAuthenticatedAs

斷言使用者已以指定使用者的身分通過身分驗證：

```php
$browser->assertAuthenticatedAs($user);
```

<a name="assert-vue"></a>
#### assertVue

Dusk 甚至允許您對 [Vue 元件](https://vuejs.org)資料的狀態進行斷言。例如，假設您的應用程式包含下列 Vue 元件：

    // HTML...

    <profile dusk="profile-component"></profile>

    // Component Definition...

    Vue.component('profile', {
        template: '<div>{{ user.name }}</div>',

        data: function () {
            return {
                user: {
                    name: 'Taylor'
                }
            };
        }
    });

您可以像這樣對 Vue 元件的狀態進行斷言：

```php tab=Pest
test('vue', function () {
    $this->browse(function (Browser $browser) {
        $browser->visit('/')
            ->assertVue('user.name', 'Taylor', '@profile-component');
    });
});
```

```php tab=PHPUnit
/**
 * A basic Vue test example.
 */
public function test_vue(): void
{
    $this->browse(function (Browser $browser) {
        $browser->visit('/')
            ->assertVue('user.name', 'Taylor', '@profile-component');
    });
}
```

<a name="assert-vue-is-not"></a>
#### assertVueIsNot

斷言指定的 Vue 元件資料屬性不符合指定的值：

```php
$browser->assertVueIsNot($property, $value, $componentSelector = null);
```

<a name="assert-vue-contains"></a>
#### assertVueContains

斷言指定的 Vue 元件資料屬性是陣列且包含指定的值：

```php
$browser->assertVueContains($property, $value, $componentSelector = null);
```

<a name="assert-vue-doesnt-contain"></a>
#### assertVueDoesntContain

斷言指定的 Vue 元件資料屬性是陣列且不包含指定的值：

```php
$browser->assertVueDoesntContain($property, $value, $componentSelector = null);
```

<a name="pages"></a>
## 頁面

有時，測試需要依序執行數個複雜的動作。這可能會使您的測試更難閱讀與理解。Dusk 頁面讓您可以定義具表達力的動作，之後便能透過單一方法在指定頁面上執行。頁面也讓您可以為應用程式或單一頁面定義常用選擇器的捷徑。

<a name="generating-pages"></a>
### 產生頁面

若要產生頁面物件，請執行 `dusk:page` Artisan 指令。所有頁面物件都會放在應用程式的 `tests/Browser/Pages` 目錄中：

```shell
php artisan dusk:page Login
```

<a name="configuring-pages"></a>
### 設定頁面

預設情況下，頁面有三個方法：`url`、`assert` 與 `elements`。我們現在會討論 `url` 與 `assert` 方法。`elements` 方法將會[在下方更詳細地討論](#shorthand-selectors)。

<a name="the-url-method"></a>
#### `url` 方法

`url` 方法應傳回代表該頁面的 URL 路徑。Dusk 在瀏覽器中導覽至該頁面時會使用此 URL：

```php
/**
 * Get the URL for the page.
 */
public function url(): string
{
    return '/login';
}
```

<a name="the-assert-method"></a>
#### `assert` 方法

`assert` 方法可以進行任何必要的斷言，以驗證瀏覽器確實位於指定頁面上。實際上不需要在此方法內放置任何內容；不過，如果您願意，可以自由進行這些斷言。當導覽至該頁面時，這些斷言將會自動執行：

```php
/**
 * Assert that the browser is on the page.
 */
public function assert(Browser $browser): void
{
    $browser->assertPathIs($this->url());
}
```

<a name="navigating-to-pages"></a>
### 導覽至頁面

定義頁面之後，您可以使用 `visit` 方法導覽至該頁面：

```php
use Tests\Browser\Pages\Login;

$browser->visit(new Login);
```

有時您可能已經位於指定頁面上，並需要將該頁面的選擇器與方法「載入」到目前的測試情境中。當按下按鈕並重新導向至某個頁面而未明確導覽至該頁面時，這種情況很常見。在這種情況下，您可以使用 `on` 方法來載入該頁面：

```php
use Tests\Browser\Pages\CreatePlaylist;

$browser->visit('/dashboard')
    ->clickLink('Create Playlist')
    ->on(new CreatePlaylist)
    ->assertSee('@create');
```

<a name="shorthand-selectors"></a>
### 簡寫選擇器

頁面類別中的 `elements` 方法讓您可以為頁面上的任何 CSS 選擇器定義快速且容易記住的捷徑。例如，讓我們為應用程式登入頁面的「email」輸入欄位定義一個捷徑：

```php
/**
 * Get the element shortcuts for the page.
 *
 * @return array<string, string>
 */
public function elements(): array
{
    return [
        '@email' => 'input[name=email]',
    ];
}
```

定義捷徑之後，您可以在通常會使用完整 CSS 選擇器的任何地方使用簡寫選擇器：

```php
$browser->type('@email', 'taylor@laravel.com');
```

<a name="global-shorthand-selectors"></a>
#### 全域簡寫選擇器

安裝 Dusk 之後，基底 `Page` 類別會放在您的 `tests/Browser/Pages` 目錄中。此類別包含 `siteElements` 方法，可用於定義應在整個應用程式的每個頁面上都可使用的全域簡寫選擇器：

```php
/**
 * Get the global element shortcuts for the site.
 *
 * @return array<string, string>
 */
public static function siteElements(): array
{
    return [
        '@element' => '#selector',
    ];
}
```

<a name="page-methods"></a>
### 頁面方法

除了頁面上定義的預設方法之外，您還可以定義額外的方法，供整個測試使用。例如，假設我們正在建立一個音樂管理應用程式。應用程式其中一個頁面的常見動作可能是建立播放清單。您不必在每個測試中重新撰寫建立播放清單的邏輯，而是可以在頁面類別上定義 `createPlaylist` 方法：

```php
<?php

namespace Tests\Browser\Pages;

use Laravel\Dusk\Browser;
use Laravel\Dusk\Page;

class Dashboard extends Page
{
    // Other page methods...

    /**
     * Create a new playlist.
     */
    public function createPlaylist(Browser $browser, string $name): void
    {
        $browser->type('name', $name)
            ->check('share')
            ->press('Create Playlist');
    }
}
```

定義方法之後，您可以在任何使用該頁面的測試中使用它。瀏覽器執行個體會自動作為第一個引數傳遞給自訂頁面方法：

```php
use Tests\Browser\Pages\Dashboard;

$browser->visit(new Dashboard)
    ->createPlaylist('My Playlist')
    ->assertSee('My Playlist');
```

<a name="components"></a>
## 元件

元件與 Dusk 的「頁面物件」類似，但適用於在整個應用程式中重複使用的 UI 與功能片段，例如導覽列或通知視窗。因此，元件不會繫結至特定的 URL。

<a name="generating-components"></a>
### 產生元件

若要產生元件，請執行 `dusk:component` Artisan 指令。新元件會放在 `tests/Browser/Components` 目錄中：

```shell
php artisan dusk:component DatePicker
```

如上所示，「日期選擇器」是一個可能在整個應用程式的各種頁面上存在的元件範例。在整個測試套件的數十個測試中手動撰寫選取日期的瀏覽器自動化邏輯，可能會變得相當繁瑣。取而代之的是，我們可以定義一個代表日期選擇器的 Dusk 元件，讓我們能將該邏輯封裝在元件內：

```php
<?php

namespace Tests\Browser\Components;

use Laravel\Dusk\Browser;
use Laravel\Dusk\Component as BaseComponent;

class DatePicker extends BaseComponent
{
    /**
     * Get the root selector for the component.
     */
    public function selector(): string
    {
        return '.date-picker';
    }

    /**
     * Assert that the browser page contains the component.
     */
    public function assert(Browser $browser): void
    {
        $browser->assertVisible($this->selector());
    }

    /**
     * Get the element shortcuts for the component.
     *
     * @return array<string, string>
     */
    public function elements(): array
    {
        return [
            '@date-field' => 'input.datepicker-input',
            '@year-list' => 'div > div.datepicker-years',
            '@month-list' => 'div > div.datepicker-months',
            '@day-list' => 'div > div.datepicker-days',
        ];
    }

    /**
     * Select the given date.
     */
    public function selectDate(Browser $browser, int $year, int $month, int $day): void
    {
        $browser->click('@date-field')
            ->within('@year-list', function (Browser $browser) use ($year) {
                $browser->click($year);
            })
            ->within('@month-list', function (Browser $browser) use ($month) {
                $browser->click($month);
            })
            ->within('@day-list', function (Browser $browser) use ($day) {
                $browser->click($day);
            });
    }
}
```

<a name="using-components"></a>
### 使用元件

定義元件之後，我們可以在任何測試中輕鬆地在日期選擇器中選取日期。而且，如果選取日期所需的邏輯有所變更，我們只需要更新該元件：

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\DatabaseMigrations;
use Tests\Browser\Components\DatePicker;

pest()->use(DatabaseMigrations::class);

test('basic example', function () {
    $this->browse(function (Browser $browser) {
        $browser->visit('/')
            ->within(new DatePicker, function (Browser $browser) {
                $browser->selectDate(2019, 1, 30);
            })
            ->assertSee('January');
    });
});
```

```php tab=PHPUnit
<?php

namespace Tests\Browser;

use Illuminate\Foundation\Testing\DatabaseMigrations;
use Laravel\Dusk\Browser;
use Tests\Browser\Components\DatePicker;
use Tests\DuskTestCase;

class ExampleTest extends DuskTestCase
{
    /**
     * A basic component test example.
     */
    public function test_basic_example(): void
    {
        $this->browse(function (Browser $browser) {
            $browser->visit('/')
                ->within(new DatePicker, function (Browser $browser) {
                    $browser->selectDate(2019, 1, 30);
                })
                ->assertSee('January');
        });
    }
}
```

`component` 方法可用於擷取限定於指定元件的瀏覽器執行個體：

```php
$datePicker = $browser->component(new DatePickerComponent);

$datePicker->selectDate(2019, 1, 30);

$datePicker->assertSee('January');
```

<a name="continuous-integration"></a>
## 持續整合

> [!WARNING]
> 大多數 Dusk 持續整合設定預期您的 Laravel 應用程式是使用連接埠 8000 上的內建 PHP 開發伺服器來提供服務。因此，在繼續之前，您應該確保您的持續整合環境具有值為 `http://127.0.0.1:8000` 的 `APP_URL` 環境變數。

<a name="running-tests-on-heroku-ci"></a>
### Heroku CI

若要在 [Heroku CI](https://www.heroku.com/continuous-integration) 上執行 Dusk 測試，請將下列 Google Chrome buildpack 與指令碼加入您的 Heroku `app.json` 檔案：

```json
{
  "environments": {
    "test": {
      "buildpacks": [
        { "url": "heroku/php" },
        { "url": "https://github.com/heroku/heroku-buildpack-chrome-for-testing" }
      ],
      "scripts": {
        "test-setup": "cp .env.testing .env",
        "test": "nohup bash -c './vendor/laravel/dusk/bin/chromedriver-linux --port=9515 > /dev/null 2>&1 &' && nohup bash -c 'php artisan serve --no-reload > /dev/null 2>&1 &' && php artisan dusk"
      }
    }
  }
}
```

<a name="running-tests-on-travis-ci"></a>
### Travis CI

若要在 [Travis CI](https://travis-ci.org) 上執行您的 Dusk 測試，請使用下列 `.travis.yml` 設定。由於 Travis CI 不是圖形化環境，我們需要採取一些額外步驟才能啟動 Chrome 瀏覽器。此外，我們將使用 `php artisan serve` 來啟動 PHP 的內建網頁伺服器：

```yaml
language: php

php:
  - 8.2

addons:
  chrome: stable

install:
  - cp .env.testing .env
  - travis_retry composer install --no-interaction --prefer-dist
  - php artisan key:generate
  - php artisan dusk:chrome-driver

before_script:
  - google-chrome-stable --headless --disable-gpu --remote-debugging-port=9222 http://localhost &
  - php artisan serve --no-reload &

script:
  - php artisan dusk
```

<a name="running-tests-on-github-actions"></a>
### GitHub Actions

如果您使用 [GitHub Actions](https://github.com/features/actions) 來執行您的 Dusk 測試，您可以使用下列設定檔作為起點。與 TravisCI 一樣，我們將使用 `php artisan serve` 指令來啟動 PHP 的內建網頁伺服器：

```yaml
name: CI
on: [push]
jobs:

  dusk-php:
    runs-on: ubuntu-latest
    env:
      APP_URL: "http://127.0.0.1:8000"
      DB_USERNAME: root
      DB_PASSWORD: root
      MAIL_MAILER: log
    steps:
      - uses: actions/checkout@v5
      - name: Prepare The Environment
        run: cp .env.example .env
      - name: Create Database
        run: |
          sudo systemctl start mysql
          mysql --user="root" --password="root" -e "CREATE DATABASE \`my-database\` character set UTF8mb4 collate utf8mb4_bin;"
      - name: Install Composer Dependencies
        run: composer install --no-progress --prefer-dist --optimize-autoloader
      - name: Generate Application Key
        run: php artisan key:generate
      - name: Upgrade Chrome Driver
        run: php artisan dusk:chrome-driver --detect
      - name: Start Chrome Driver
        run: ./vendor/laravel/dusk/bin/chromedriver-linux --port=9515 &
      - name: Run Laravel Server
        run: php artisan serve --no-reload &
      - name: Run Dusk Tests
        run: php artisan dusk
      - name: Upload Screenshots
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: screenshots
          path: tests/Browser/screenshots
      - name: Upload Console Logs
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: console
          path: tests/Browser/console
```

<a name="running-tests-on-chipper-ci"></a>
### Chipper CI

如果您使用 [Chipper CI](https://chipperci.com) 來執行您的 Dusk 測試，您可以使用下列設定檔作為起點。我們將使用 PHP 的內建伺服器來執行 Laravel，以便我們可以監聽請求：

```yaml
# file .chipperci.yml
version: 1

environment:
  php: 8.2
  node: 16

# Include Chrome in the build environment
services:
  - dusk

# Build all commits
on:
   push:
      branches: .*

pipeline:
  - name: Setup
    cmd: |
      cp -v .env.example .env
      composer install --no-interaction --prefer-dist --optimize-autoloader
      php artisan key:generate

      # Create a dusk env file, ensuring APP_URL uses BUILD_HOST
      cp -v .env .env.dusk.ci
      sed -i "s@APP_URL=.*@APP_URL=http://$BUILD_HOST:8000@g" .env.dusk.ci

  - name: Compile Assets
    cmd: |
      npm ci --no-audit
      npm run build

  - name: Browser Tests
    cmd: |
      php -S [::0]:8000 -t public 2>server.log &
      sleep 2
      php artisan dusk:chrome-driver $CHROME_DRIVER
      php artisan dusk --env=ci
```

若要深入了解在 Chipper CI 上執行 Dusk 測試（包括如何使用資料庫），請參閱 [Chipper CI 官方說明文件](https://chipperci.com/docs/testing/laravel-dusk-new/)。
