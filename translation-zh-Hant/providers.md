# 服務提供者

- [簡介](#introduction)
- [撰寫服務提供者](#writing-service-providers)
    - [register 方法](#the-register-method)
    - [boot 方法](#the-boot-method)
- [註冊服務提供者](#registering-providers)
- [延後服務提供者](#deferred-providers)

<a name="introduction"></a>
## 簡介

服務提供者是所有 Laravel 應用程式啟動程序的核心場所。您自己的應用程式，以及 Laravel 的所有核心服務，都是透過服務提供者進行啟動的。

但是，我們所說的「啟動」是什麼意思？一般而言，我們指的是**註冊**各種項目，包括註冊服務容器繫結、事件監聽器、中介層，甚至路由。服務提供者是設定應用程式的核心場所。

Laravel 在內部使用了數十個服務提供者來啟動其核心服務，例如郵件傳送器、佇列、快取等。這些提供者中有許多是「延後」提供者，意思是它們不會在每個請求時都載入，而只會在實際需要它們所提供的服務時才載入。

所有使用者定義的服務提供者都會註冊在 `bootstrap/providers.php` 檔案中。在接下來的說明文件中，您將學會如何撰寫自己的服務提供者，並將其註冊到您的 Laravel 應用程式。

> [!NOTE]
> 如果您想進一步瞭解 Laravel 如何處理請求以及它在內部如何運作，請參閱我們關於 Laravel [請求生命週期](/docs/{{version}}/lifecycle)的說明文件。

<a name="writing-service-providers"></a>
## 撰寫服務提供者

所有服務提供者都繼承 `Illuminate\Support\ServiceProvider` 類別。大多數服務提供者都包含 `register` 與 `boot` 方法。在 `register` 方法中，您應該**只將各類項目繫結到[服務容器](/docs/{{version}}/container)**。您絕不應該嘗試在 `register` 方法中註冊任何事件監聽器、路由或任何其他功能。

Artisan CLI 可以透過 `make:provider` 指令產生新的服務提供者。Laravel 會自動將您的新服務提供者註冊到應用程式的 `bootstrap/providers.php` 檔案中：

```shell
php artisan make:provider RiakServiceProvider
```

<a name="the-register-method"></a>
### register 方法

如前所述，在 `register` 方法中，您應該只將各類項目繫結到[服務容器](/docs/{{version}}/container)。您絕不應該嘗試在 `register` 方法中註冊任何事件監聽器、路由或任何其他功能。否則，您可能會不小心使用到由尚未載入的服務提供者所提供的服務。

讓我們看一個基本的服務提供者。在服務提供者的任何方法中，您一律可以使用 `$app` 屬性來存取服務容器：

```php
<?php

namespace App\Providers;

use App\Services\Riak\Connection;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\ServiceProvider;

class RiakServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        $this->app->singleton(Connection::class, function (Application $app) {
            return new Connection(config('riak'));
        });
    }
}
```

這個服務提供者只定義了 `register` 方法，並使用該方法在服務容器中定義 `App\Services\Riak\Connection` 的實作。如果您還不熟悉 Laravel 的服務容器，請參閱[其說明文件](/docs/{{version}}/container)。

<a name="the-bindings-and-singletons-properties"></a>
#### `bindings` 與 `singletons` 屬性

如果您的服務提供者註冊了許多簡單的繫結，您可能會想使用 `bindings` 與 `singletons` 屬性，而不是手動註冊每個容器繫結。當框架載入服務提供者時，會自動檢查這些屬性並註冊它們的繫結：

```php
<?php

namespace App\Providers;

use App\Contracts\DowntimeNotifier;
use App\Contracts\ServerProvider;
use App\Services\DigitalOceanServerProvider;
use App\Services\PingdomDowntimeNotifier;
use App\Services\ServerToolsProvider;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * All of the container bindings that should be registered.
     *
     * @var array
     */
    public $bindings = [
        ServerProvider::class => DigitalOceanServerProvider::class,
    ];

    /**
     * All of the container singletons that should be registered.
     *
     * @var array
     */
    public $singletons = [
        DowntimeNotifier::class => PingdomDowntimeNotifier::class,
        ServerProvider::class => ServerToolsProvider::class,
    ];
}
```

<a name="the-boot-method"></a>
### boot 方法

那麼，如果我們需要在服務提供者中註冊一個[視圖合成器](/docs/{{version}}/views#view-composers)呢？這應該在 `boot` 方法中完成。**此方法會在所有其他服務提供者都註冊完成後才被呼叫**，這表示您可以存取框架已註冊的所有其他服務：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\View;
use Illuminate\Support\ServiceProvider;

class ComposerServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        View::composer('view', function () {
            // ...
        });
    }
}
```

<a name="boot-method-dependency-injection"></a>
#### boot 方法的相依性注入

您可以為服務提供者的 `boot` 方法進行相依性的型別提示。[服務容器](/docs/{{version}}/container)會自動注入您所需的任何相依性：

```php
use Illuminate\Contracts\Routing\ResponseFactory;

/**
 * Bootstrap any application services.
 */
public function boot(ResponseFactory $response): void
{
    $response->macro('serialized', function (mixed $value) {
        // ...
    });
}
```

<a name="registering-providers"></a>
## 註冊服務提供者

所有服務提供者都會註冊在 `bootstrap/providers.php` 設定檔中。此檔案會傳回一個陣列，其中包含您應用程式之服務提供者的類別名稱：

```php
<?php

return [
    App\Providers\AppServiceProvider::class,
];
```

當您叫用 `make:provider` Artisan 指令時，Laravel 會自動將產生的服務提供者加入 `bootstrap/providers.php` 檔案中。然而，如果您手動建立了服務提供者類別，則應手動將該服務提供者類別加入陣列：

```php
<?php

return [
    App\Providers\AppServiceProvider::class,
    App\Providers\ComposerServiceProvider::class, // [tl! add]
];
```

<a name="deferred-providers"></a>
## 延後服務提供者

如果您的服務提供者**只**在[服務容器](/docs/{{version}}/container)中註冊繫結，您可以選擇延後其註冊，直到實際需要其中某個已註冊的繫結時再進行。延後載入這類服務提供者可提升應用程式的效能，因為它不會在每個請求時都從檔案系統載入。

Laravel 會編譯並儲存一份清單，列出所有由延後服務提供者所提供的服務，以及其服務提供者類別的名稱。然後，只有在您嘗試解析其中一項服務時，Laravel 才會載入該服務提供者。

若要延後載入服務提供者，請實作 `\Illuminate\Contracts\Support\DeferrableProvider` 介面並定義一個 `provides` 方法。`provides` 方法應傳回該服務提供者所註冊的服務容器繫結：

```php
<?php

namespace App\Providers;

use App\Services\Riak\Connection;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Contracts\Support\DeferrableProvider;
use Illuminate\Support\ServiceProvider;

class RiakServiceProvider extends ServiceProvider implements DeferrableProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        $this->app->singleton(Connection::class, function (Application $app) {
            return new Connection($app['config']['riak']);
        });
    }

    /**
     * Get the services provided by the provider.
     *
     * @return array<int, string>
     */
    public function provides(): array
    {
        return [Connection::class];
    }
}
```
