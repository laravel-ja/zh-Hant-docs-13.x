# 套件開發

- [簡介](#introduction)
    - [建立套件](#creating-a-package)
    - [關於門面的說明](#a-note-on-facades)
- [套件探索](#package-discovery)
- [服務提供者](#service-providers)
- [資源](#resources)
    - [設定](#configuration)
    - [路由](#routes)
    - [遷移](#migrations)
    - [語言檔案](#language-files)
    - [視圖](#views)
    - [視圖元件](#view-components)
    - [「About」Artisan 指令](#about-artisan-command)
- [指令](#commands)
    - [最佳化指令](#optimize-commands)
    - [重新載入指令](#reload-commands)
- [公用資源](#public-assets)
- [發佈檔案群組](#publishing-file-groups)

<a name="introduction"></a>
## 簡介

套件是為 Laravel 新增功能的主要方式。套件可以是任何形式的東西，從像是 [Carbon](https://github.com/briannesbitt/Carbon) 這種處理日期的絕佳方式，到讓您能將檔案與 Eloquent 模型關聯的套件，例如 Spatie 的 [Laravel Media Library](https://github.com/spatie/laravel-medialibrary)。

套件有不同類型。有些套件是獨立套件，這表示它們可搭配任何 PHP 框架運作。Carbon 和 Pest 就是獨立套件的例子。只要在您的 `composer.json` 檔案中 require 它們，任何這些套件都能與 Laravel 搭配使用。

另一方面，其他套件則是專門設計來與 Laravel 搭配使用。這些套件可能包含專門用來強化 Laravel 應用程式的路由、控制器、視圖與設定。本指南主要涵蓋這類 Laravel 專屬套件的開發。

<a name="creating-a-package"></a>
### 建立套件

開始建置新的 Laravel 套件最簡單的方式，是官方的 [Laravel 套件骨架](https://github.com/laravel/package-skeleton)。這個骨架提供建置 Laravel 套件所需的一切，包含服務提供者、透過 Pest 進行測試、透過 Larastan 進行靜態分析、透過 Pint 進行程式碼格式化，以及一個用於端對端套件開發的工作台應用程式。您可以使用 [Laravel 安裝程式 CLI](/docs/{{version}}/installation#creating-a-laravel-project) 的 `package` 指令來建立新的套件：

```shell
laravel package my-package
```

互動式設定指令碼會為您的套件將骨架個人化，設定您的命名空間、服務提供者，以及僅包含您需要的功能，例如設定檔、路由、視圖、翻譯、遷移、資源、指令和門面。

<a name="a-note-on-facades"></a>
### 關於門面的說明

撰寫 Laravel 應用程式時，您使用契約或門面通常沒有太大關係，因為兩者提供基本同等的可測試性。不過，撰寫套件時，您的套件通常無法使用 Laravel 所有的測試輔助函式。如果您希望能像套件安裝在一般 Laravel 應用程式內一樣撰寫套件測試，您可以使用 [Orchestral Testbench](https://github.com/orchestral/testbench) 套件。

<a name="package-discovery"></a>
## 套件探索

Laravel 應用程式的 `bootstrap/providers.php` 檔案包含應由 Laravel 載入的服務提供者清單。不過，與其要求使用者手動將您的服務提供者加入清單，您可以在套件 `composer.json` 檔案的 `extra` 區段中定義提供者，讓 Laravel 自動載入它。除了服務提供者之外，您也可以列出任何希望註冊的[門面](/docs/{{version}}/facades)：

```json
"extra": {
    "laravel": {
        "providers": [
            "Barryvdh\\Debugbar\\ServiceProvider"
        ],
        "aliases": {
            "Debugbar": "Barryvdh\\Debugbar\\Facade"
        }
    }
},
```

一旦您的套件設定好探索，Laravel 會在安裝它時自動註冊其服務提供者與門面，為套件的使用者打造便利的安裝體驗。

<a name="opting-out-of-package-discovery"></a>
#### 選擇不參與套件探索

如果您是套件的取用者，並想停用某個套件的套件探索，您可以在應用程式 `composer.json` 檔案的 `extra` 區段中列出該套件名稱：

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "barryvdh/laravel-debugbar"
        ]
    }
},
```

您可以在應用程式的 `dont-discover` 指令中使用 `*` 字元，停用所有套件的套件探索：

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "*"
        ]
    }
},
```

<a name="service-providers"></a>
## 服務提供者

[服務提供者](/docs/{{version}}/providers)是套件與 Laravel 之間的連接點。服務提供者負責將項目繫結到 Laravel 的[服務容器](/docs/{{version}}/container)，並告知 Laravel 要從何處載入套件資源，例如視圖、設定和語言檔案。

服務提供者會繼承 `Illuminate\Support\ServiceProvider` 類別，並包含兩個方法：`register` 和 `boot`。基底的 `ServiceProvider` 類別位於 `illuminate/support` Composer 套件中，您應將它加入自己套件的相依性。若要進一步瞭解服務提供者的結構與用途，請參閱[其說明文件](/docs/{{version}}/providers)。

<a name="resources"></a>
## 資源

<a name="configuration"></a>
### 設定

通常，您會需要將套件的設定檔發佈到應用程式的 `config` 目錄。這能讓套件的使用者輕鬆覆寫您的預設設定選項。若要讓設定檔可供發佈，請在服務提供者的 `boot` 方法中呼叫 `publishes` 方法：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../config/courier.php' => config_path('courier.php'),
    ]);
}
```

現在，當套件的使用者執行 Laravel 的 `vendor:publish` 指令時，您的檔案會被複製到指定的發佈位置。設定發佈後，就能像任何其他設定檔一樣存取它的值：

```php
$value = config('courier.option');
```

> [!WARNING]
> 您不應在設定檔中定義閉包。當使用者執行 `config:cache` Artisan 指令時，這些閉包無法正確序列化。

<a name="default-package-configuration"></a>
#### 套件的預設設定

您也可以將自己的套件設定檔與應用程式已發佈的副本合併。這能讓您的使用者只在設定檔的已發佈副本中定義他們實際想覆寫的選項。若要合併設定檔的值，請在服務提供者的 `register` 方法中使用 `mergeConfigFrom` 方法。

`mergeConfigFrom` 方法的第一個引數接受套件設定檔的路徑，第二個引數接受應用程式設定檔副本的名稱：

```php
/**
 * Register any package services.
 */
public function register(): void
{
    $this->mergeConfigFrom(
        __DIR__.'/../config/courier.php', 'courier'
    );
}
```

> [!WARNING]
> 這個方法只會合併設定陣列的第一層。如果您的使用者只部分定義了多維設定陣列，缺少的選項將不會被合併。

<a name="routes"></a>
### 路由

如果您的套件包含路由，您可以使用 `loadRoutesFrom` 方法載入它們。這個方法會自動判斷應用程式的路由是否已快取，並在路由已經快取時不載入您的路由檔案：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadRoutesFrom(__DIR__.'/../routes/web.php');
}
```

<a name="migrations"></a>
### 遷移

如果您的套件包含[資料庫遷移](/docs/{{version}}/migrations)，您可以使用 `publishesMigrations` 方法告知 Laravel 指定的目錄或檔案包含遷移。當 Laravel 發佈這些遷移時，它會自動更新其檔案名稱中的時間戳，以反映目前的日期和時間：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishesMigrations([
        __DIR__.'/../database/migrations' => database_path('migrations'),
    ]);
}
```

<a name="language-files"></a>
### 語言檔案

如果您的套件包含[語言檔案](/docs/{{version}}/localization)，您可以使用 `loadTranslationsFrom` 方法告知 Laravel 如何載入它們。例如，如果您的套件命名為 `courier`，您應該在服務提供者的 `boot` 方法中加入以下內容：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadTranslationsFrom(__DIR__.'/../lang', 'courier');
}
```

套件的翻譯字串使用 `package::file.line` 語法慣例來參照。因此，您可以像下面這樣從 `messages` 檔案載入 `courier` 套件的 `welcome` 字串：

```php
echo trans('courier::messages.welcome');
```

您可以使用 `loadJsonTranslationsFrom` 方法為套件註冊 JSON 翻譯檔案。這個方法接受包含套件 JSON 翻譯檔案之目錄的路徑：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadJsonTranslationsFrom(__DIR__.'/../lang');
}
```

<a name="publishing-language-files"></a>
#### 發佈語言檔案

如果您想將套件的語言檔案發佈到應用程式的 `lang/vendor` 目錄，您可以使用服務提供者的 `publishes` 方法。`publishes` 方法接受套件路徑及其期望發佈位置的陣列。例如，若要發佈 `courier` 套件的語言檔案，您可以如下操作：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadTranslationsFrom(__DIR__.'/../lang', 'courier');

    $this->publishes([
        __DIR__.'/../lang' => $this->app->langPath('vendor/courier'),
    ]);
}
```

現在，當套件的使用者執行 Laravel 的 `vendor:publish` Artisan 指令時，套件的語言檔案會被發佈到指定的發佈位置。

<a name="views"></a>
### 視圖

若要向 Laravel 註冊套件的[視圖](/docs/{{version}}/views)，您需要告訴 Laravel 視圖所在的位置。您可以使用服務提供者的 `loadViewsFrom` 方法來做到這件事。`loadViewsFrom` 方法接受兩個引數：視圖範本的路徑和套件名稱。例如，如果您的套件名稱是 `courier`，您會將以下內容加入服務提供者的 `boot` 方法：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadViewsFrom(__DIR__.'/../resources/views', 'courier');
}
```

套件的視圖使用 `package::view` 語法慣例來參照。因此，一旦您的視圖路徑在服務提供者中註冊完成，您就可以像下面這樣從 `courier` 套件載入 `dashboard` 視圖：

```php
Route::get('/dashboard', function () {
    return view('courier::dashboard');
});
```

<a name="overriding-package-views"></a>
#### 覆寫套件視圖

當您使用 `loadViewsFrom` 方法時，Laravel 實際上會為您的視圖註冊兩個位置：應用程式的 `resources/views/vendor` 目錄，以及您指定的目錄。因此，以 `courier` 套件為例，Laravel 會先檢查開發人員是否已將自訂版本的視圖放在 `resources/views/vendor/courier` 目錄中。接著，如果視圖未被自訂，Laravel 會搜尋您在呼叫 `loadViewsFrom` 時指定的套件視圖目錄。這讓套件的使用者能輕鬆自訂或覆寫您套件的視圖。

<a name="publishing-views"></a>
#### 發佈視圖

如果您想讓您的視圖可供發佈到應用程式的 `resources/views/vendor` 目錄，您可以使用服務提供者的 `publishes` 方法。`publishes` 方法接受套件視圖路徑及其期望發佈位置的陣列：

```php
/**
 * Bootstrap the package services.
 */
public function boot(): void
{
    $this->loadViewsFrom(__DIR__.'/../resources/views', 'courier');

    $this->publishes([
        __DIR__.'/../resources/views' => resource_path('views/vendor/courier'),
    ]);
}
```

現在，當套件的使用者執行 Laravel 的 `vendor:publish` Artisan 指令時，套件的視圖會被複製到指定的發佈位置。

<a name="view-components"></a>
### 視圖元件

如果您正在建置使用 Blade 元件的套件，或將元件放在非慣例的目錄中，您將需要手動註冊您的元件類別及其 HTML 標籤別名，讓 Laravel 知道要到何處尋找該元件。您通常應該在套件服務提供者的 `boot` 方法中註冊元件：

```php
use Illuminate\Support\Facades\Blade;
use VendorPackage\View\Components\AlertComponent;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::component('package-alert', AlertComponent::class);
}
```

元件註冊完成後，就可以使用其標籤別名來渲染：

```blade
<x-package-alert/>
```

<a name="autoloading-package-components"></a>
#### 自動載入套件元件

或者，您可以使用 `componentNamespace` 方法，依慣例自動載入元件類別。例如，`Nightshade` 套件可能有 `Calendar` 和 `ColorPicker` 元件，位於 `Nightshade\Views\Components` 命名空間中：

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');
}
```

這將允許使用 `package-name::` 語法，透過廠商命名空間來使用套件元件：

```blade
<x-nightshade::calendar />
<x-nightshade::color-picker />
```

Blade 會將元件名稱轉為帕斯卡命名法（pascal-casing），以自動偵測與此元件連結的類別。子目錄也支援使用「點」記法。

<a name="anonymous-components"></a>
#### 匿名元件

如果您的套件包含匿名元件，它們必須放在套件「views」目錄的 `components` 目錄中（如 [loadViewsFrom 方法](#views)所指定）。接著，您可以在元件名稱前加上套件的視圖命名空間來渲染它們：

```blade
<x-courier::alert />
```

<a name="about-artisan-command"></a>
### 「About」Artisan 指令

Laravel 內建的 `about` Artisan 指令提供應用程式環境與設定的概要。套件可以透過 `AboutCommand` 類別將額外的資訊推送到此指令的輸出。通常，這些資訊可以從套件服務提供者的 `boot` 方法中加入：

```php
use Illuminate\Foundation\Console\AboutCommand;

/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    AboutCommand::add('My Package', fn () => ['Version' => '1.0.0']);
}
```

<a name="commands"></a>
## 指令

若要向 Laravel 註冊套件的 Artisan 指令，您可以使用 `commands` 方法。這個方法預期接受指令類別名稱的陣列。指令註冊完成後，您就可以使用 [Artisan CLI](/docs/{{version}}/artisan) 執行它們：

```php
use Courier\Console\Commands\InstallCommand;
use Courier\Console\Commands\NetworkCommand;

/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->commands([
            InstallCommand::class,
            NetworkCommand::class,
        ]);
    }
}
```

<a name="optimize-commands"></a>
### 最佳化指令

Laravel 的[最佳化指令](/docs/{{version}}/deployment#optimization)會快取應用程式的設定、事件、路由和視圖。使用 `optimizes` 方法，您可以註冊套件自己的 Artisan 指令，讓它們在執行 `optimize` 和 `optimize:clear` 指令時被叫用：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->optimizes(
            optimize: 'package:optimize',
            clear: 'package:clear-optimizations',
        );
    }
}
```

<a name="reload-commands"></a>
### 重新載入指令

Laravel 的[重新載入指令](/docs/{{version}}/deployment#reloading-services)會終止任何執行中的服務，讓它們能由系統處理程序監視器自動重新啟動。使用 `reloads` 方法，您可以註冊套件自己的 Artisan 指令，讓它們在執行 `reload` 指令時被叫用：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->reloads('package:reload');
    }
}
```

<a name="public-assets"></a>
## 公用資源

您的套件可能含有 JavaScript、CSS 與圖片等資源。若要將這些資源發佈到應用程式的 `public` 目錄，請使用服務提供者的 `publishes` 方法。在這個範例中，我們也會加入 `public` 資源群組標籤，可用來輕鬆發佈相關資源的群組：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../public' => public_path('vendor/courier'),
    ], 'public');
}
```

現在，當套件的使用者執行 `vendor:publish` 指令時，您的資源會被複製到指定的發佈位置。由於使用者在每次更新套件時通常都需要覆寫這些資源，他們可以使用 `--force` 旗標：

```shell
php artisan vendor:publish --tag=public --force
```

<a name="publishing-file-groups"></a>
## 發佈檔案群組

您可能會想分別發佈套件資源與檔案的各個群組。例如，您可能想讓使用者發佈套件的設定檔，而不必被迫發佈套件的資源。您可以在套件的服務提供者呼叫 `publishes` 方法時，為它們「加上標籤」來做到這件事。例如，讓我們在套件服務提供者的 `boot` 方法中使用標籤，為 `courier` 套件定義兩個發佈群組（`courier-config` 和 `courier-migrations`）：

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../config/package.php' => config_path('package.php')
    ], 'courier-config');

    $this->publishesMigrations([
        __DIR__.'/../database/migrations/' => database_path('migrations')
    ], 'courier-migrations');
}
```

現在，您的使用者可以在執行 `vendor:publish` 指令時參照其標籤，分別發佈這些群組：

```shell
php artisan vendor:publish --tag=courier-config
```

您的使用者也可以使用 `--provider` 旗標，發佈套件服務提供者所定義的所有可發佈檔案：

```shell
php artisan vendor:publish --provider="Your\Package\ServiceProvider"
```
