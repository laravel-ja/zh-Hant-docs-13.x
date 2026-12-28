# 門面

- [簡介](#introduction)
- [何時使用門面](#when-to-use-facades)
    - [門面 vs. 依賴注入](#facades-vs-dependency-injection)
    - [門面 vs. 輔助函式](#facades-vs-helper-functions)
- [門面的運作方式](#how-facades-work)
- [即時門面](#real-time-facades)
- [門面類別參考](#facade-class-reference)

<a name="introduction"></a>
## 簡介

在整份 Laravel 說明文件中，您會看到透過「門面」與 Laravel 功能互動的程式碼範例。門面為應用程式[服務容器](/docs/{{version}}/container)中可用的類別提供「靜態」介面。Laravel 隨附許多門面，可存取幾乎所有 Laravel 的功能。

Laravel 門面扮演服務容器中底層類別的「靜態代理」，提供簡潔且富有表達力的語法，同時保有比傳統靜態方法更高的可測試性與彈性。即使您還沒完全搞懂門面的運作方式，也完全無妨，只要順其自然，繼續學習 Laravel 就好。

所有 Laravel 門面都定義在 `Illuminate\Support\Facades` 命名空間中。因此，我們可以像這樣輕鬆存取門面：

```php
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Route;

Route::get('/cache', function () {
    return Cache::get('key');
});
```

在整份 Laravel 說明文件中，許多範例都會使用門面來示範框架的各種功能。

<a name="helper-functions"></a>
#### 輔助函式

為了與門面相輔相成，Laravel 提供各種全域「輔助函式」，讓您與常見的 Laravel 功能互動時更加輕鬆。您可能會用到的常見輔助函式包括 `view`、`response`、`url`、`config` 等。Laravel 提供的每個輔助函式都與其對應功能一併記載於說明文件中；不過，完整清單請參閱專屬的[輔助函式說明文件](/docs/{{version}}/helpers)。

例如，我們不必使用 `Illuminate\Support\Facades\Response` 門面來產生 JSON 回應，只要直接使用 `response` 函式即可。由於輔助函式在全域皆可使用，因此使用時不需要匯入任何類別：

```php
use Illuminate\Support\Facades\Response;

Route::get('/users', function () {
    return Response::json([
        // ...
    ]);
});

Route::get('/users', function () {
    return response()->json([
        // ...
    ]);
});
```

<a name="when-to-use-facades"></a>
## 何時使用門面

門面有許多優點。它們提供簡潔、好記的語法，讓您使用 Laravel 的功能時，不必記住那些必須手動注入或設定的冗長類別名稱。此外，由於門面獨特地運用了 PHP 的動態方法，因此很容易測試。

然而，使用門面時必須多加留意。門面的主要危險在於類別的「範圍蔓延」。由於門面使用起來非常簡單，而且不需要注入，因此很容易讓您的類別持續膨脹，並在單一類別中使用許多門面。若使用依賴注入，大型建構函式所提供的視覺回饋會讓您察覺類別變得過於龐大，進而降低這種風險。因此，使用門面時，請特別注意類別的規模，讓其職責範圍保持單純。如果您的類別變得太大，可以考慮將其拆分成多個較小的類別。

<a name="facades-vs-dependency-injection"></a>
### 門面 vs. 依賴注入

依賴注入的主要優點之一，是可以替換所注入類別的實作。這在測試時很有用，因為您可以注入模擬或存根，並斷言存根上的各種方法已被呼叫。

一般而言，真正靜態的類別方法無法被模擬或存根。不過，由於門面使用動態方法，將方法呼叫代理到從服務容器解析出的物件，因此我們其實可以像測試注入的類別執行個體那樣測試門面。例如，假設有下列路由：

```php
use Illuminate\Support\Facades\Cache;

Route::get('/cache', function () {
    return Cache::get('key');
});
```

使用 Laravel 的門面測試方法，我們可以撰寫下列測試，以驗證 `Cache::get` 方法是以我們預期的引數呼叫：

```php tab=Pest
use Illuminate\Support\Facades\Cache;

test('basic example', function () {
    Cache::shouldReceive('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/cache');

    $response->assertSee('value');
});
```

```php tab=PHPUnit
use Illuminate\Support\Facades\Cache;

/**
 * A basic functional test example.
 */
public function test_basic_example(): void
{
    Cache::shouldReceive('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/cache');

    $response->assertSee('value');
}
```

<a name="facades-vs-helper-functions"></a>
### 門面 vs. 輔助函式

除了門面之外，Laravel 還包含各種「輔助」函式，可執行產生視圖、觸發事件、派送任務或傳送 HTTP 回應等常見工作。這些輔助函式中有許多與對應的門面功能相同。例如，下列門面呼叫與輔助函式呼叫是等價的：

```php
return Illuminate\Support\Facades\View::make('profile');

return view('profile');
```

門面與輔助函式之間完全沒有實務上的差異。使用輔助函式時，您仍然可以像測試對應門面那樣測試它們。例如，假設有下列路由：

```php
Route::get('/cache', function () {
    return cache('key');
});
```

`cache` 輔助函式會呼叫 `Cache` 門面底層類別上的 `get` 方法。因此，即使我們使用的是輔助函式，仍然可以撰寫下列測試，以驗證該方法是以我們預期的引數呼叫：

```php
use Illuminate\Support\Facades\Cache;

/**
 * A basic functional test example.
 */
public function test_basic_example(): void
{
    Cache::shouldReceive('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/cache');

    $response->assertSee('value');
}
```

<a name="how-facades-work"></a>
## 門面的運作方式

在 Laravel 應用程式中，門面是一個提供從容器存取某個物件的類別。讓這套機制得以運作的核心位於 `Facade` 類別中。Laravel 的門面，以及您建立的任何自訂門面，都會繼承基底 `Illuminate\Support\Facades\Facade` 類別。

`Facade` 基底類別會運用 `__callStatic()` 魔術方法，將來自門面的呼叫延後轉交給從容器解析出的物件。在下列範例中，呼叫的對象是 Laravel 快取系統。光看這段程式碼，可能會以為是在 `Cache` 類別上呼叫靜態的 `get` 方法：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Cache;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     */
    public function showProfile(string $id): View
    {
        $user = Cache::get('user:'.$id);

        return view('profile', ['user' => $user]);
    }
}
```

請注意，在檔案開頭附近我們「匯入」了 `Cache` 門面。此門面作為代理，用來存取 `Illuminate\Contracts\Cache\Factory` 介面的底層實作。我們透過該門面所做的任何呼叫，都會傳遞給 Laravel 快取服務的底層執行個體。

如果我們查看 `Illuminate\Support\Facades\Cache` 類別，會發現其中並沒有靜態的 `get` 方法：

```php
class Cache extends Facade
{
    /**
     * Get the registered name of the component.
     */
    protected static function getFacadeAccessor(): string
    {
        return 'cache';
    }
}
```

相反地，`Cache` 門面繼承基底 `Facade` 類別，並定義 `getFacadeAccessor()` 方法。這個方法的職責是傳回服務容器繫結的名稱。當使用者參照 `Cache` 門面上的任何靜態方法時，Laravel 會從[服務容器](/docs/{{version}}/container)解析 `cache` 繫結，並在該物件上執行所要求的方法（在此例中為 `get`）。

<a name="real-time-facades"></a>
## 即時門面

透過即時門面，您可以將應用程式中的任何類別當作門面來使用。為了說明這項功能的用途，我們先來看看一段未使用即時門面的程式碼。例如，假設我們的 `Podcast` 模型有一個 `publish` 方法。然而，為了發佈 podcast，我們需要注入一個 `Publisher` 執行個體：

```php
<?php

namespace App\Models;

use App\Contracts\Publisher;
use Illuminate\Database\Eloquent\Model;

class Podcast extends Model
{
    /**
     * Publish the podcast.
     */
    public function publish(Publisher $publisher): void
    {
        $this->update(['publishing' => now()]);

        $publisher->publish($this);
    }
}
```

將 publisher 實作注入方法中，讓我們能透過模擬所注入的 publisher，輕鬆地單獨測試此方法。然而，每次呼叫 `publish` 方法時，都必須傳入 publisher 執行個體。使用即時門面，我們可以維持相同的可測試性，而不需要明確傳入 `Publisher` 執行個體。若要產生即時門面，請在匯入類別的命名空間前加上 `Facades` 前置詞：

```php
<?php

namespace App\Models;

use App\Contracts\Publisher; // [tl! remove]
use Facades\App\Contracts\Publisher; // [tl! add]
use Illuminate\Database\Eloquent\Model;

class Podcast extends Model
{
    /**
     * Publish the podcast.
     */
    public function publish(Publisher $publisher): void // [tl! remove]
    public function publish(): void // [tl! add]
    {
        $this->update(['publishing' => now()]);

        $publisher->publish($this); // [tl! remove]
        Publisher::publish($this); // [tl! add]
    }
}
```

使用即時門面時，publisher 實作會依據介面或類別名稱中位於 `Facades` 前置詞之後的部分，從服務容器解析出來。測試時，我們可以使用 Laravel 內建的門面測試輔助函式來模擬這個方法呼叫：

```php tab=Pest
<?php

use App\Models\Podcast;
use Facades\App\Contracts\Publisher;
use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('podcast can be published', function () {
    $podcast = Podcast::factory()->create();

    Publisher::shouldReceive('publish')->once()->with($podcast);

    $podcast->publish();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Models\Podcast;
use Facades\App\Contracts\Publisher;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PodcastTest extends TestCase
{
    use RefreshDatabase;

    /**
     * A test example.
     */
    public function test_podcast_can_be_published(): void
    {
        $podcast = Podcast::factory()->create();

        Publisher::shouldReceive('publish')->once()->with($podcast);

        $podcast->publish();
    }
}
```

<a name="facade-class-reference"></a>
## 門面類別參考

以下列出每個門面及其底層類別。這是快速深入查閱指定門面根物件 API 說明文件的實用工具。在適用的情況下，也會一併列出[服務容器繫結](/docs/{{version}}/container)索引鍵。

<div class="overflow-auto">

| 門面 | 類別 | 服務容器繫結 |
| --- | --- | --- |
| App | [Illuminate\Foundation\Application](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Application.html) | `app` |
| Artisan | [Illuminate\Contracts\Console\Kernel](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Console/Kernel.html) | &nbsp; |
| Auth（執行個體） | [Illuminate\Contracts\Auth\Guard](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Auth/Guard.html) | `auth.driver` |
| Auth | [Illuminate\Auth\AuthManager](https://api.laravel.com/docs/{{version}}/Illuminate/Auth/AuthManager.html) | `auth` |
| Blade | [Illuminate\View\Compilers\BladeCompiler](https://api.laravel.com/docs/{{version}}/Illuminate/View/Compilers/BladeCompiler.html) | `blade.compiler` |
| Broadcast（執行個體） | [Illuminate\Contracts\Broadcasting\Broadcaster](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Broadcasting/Broadcaster.html) | &nbsp; |
| Broadcast | [Illuminate\Contracts\Broadcasting\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Broadcasting/Factory.html) | &nbsp; |
| Bus | [Illuminate\Contracts\Bus\Dispatcher](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Bus/Dispatcher.html) | &nbsp; |
| Cache（執行個體） | [Illuminate\Cache\Repository](https://api.laravel.com/docs/{{version}}/Illuminate/Cache/Repository.html) | `cache.store` |
| Cache | [Illuminate\Cache\CacheManager](https://api.laravel.com/docs/{{version}}/Illuminate/Cache/CacheManager.html) | `cache` |
| Cloud | [Illuminate\Foundation\Cloud\CloudManager](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Cloud/CloudManager.html) | &nbsp; |
| Config | [Illuminate\Config\Repository](https://api.laravel.com/docs/{{version}}/Illuminate/Config/Repository.html) | `config` |
| Context | [Illuminate\Log\Context\Repository](https://api.laravel.com/docs/{{version}}/Illuminate/Log/Context/Repository.html) | &nbsp; |
| Cookie | [Illuminate\Cookie\CookieJar](https://api.laravel.com/docs/{{version}}/Illuminate/Cookie/CookieJar.html) | `cookie` |
| Crypt | [Illuminate\Encryption\Encrypter](https://api.laravel.com/docs/{{version}}/Illuminate/Encryption/Encrypter.html) | `encrypter` |
| Date | [Illuminate\Support\DateFactory](https://api.laravel.com/docs/{{version}}/Illuminate/Support/DateFactory.html) | `date` |
| DB（執行個體） | [Illuminate\Database\Connection](https://api.laravel.com/docs/{{version}}/Illuminate/Database/Connection.html) | `db.connection` |
| DB | [Illuminate\Database\DatabaseManager](https://api.laravel.com/docs/{{version}}/Illuminate/Database/DatabaseManager.html) | `db` |
| Event | [Illuminate\Events\Dispatcher](https://api.laravel.com/docs/{{version}}/Illuminate/Events/Dispatcher.html) | `events` |
| Exceptions（執行個體） | [Illuminate\Contracts\Debug\ExceptionHandler](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Debug/ExceptionHandler.html) | &nbsp; |
| Exceptions | [Illuminate\Foundation\Exceptions\Handler](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Exceptions/Handler.html) | &nbsp; |
| File | [Illuminate\Filesystem\Filesystem](https://api.laravel.com/docs/{{version}}/Illuminate/Filesystem/Filesystem.html) | `files` |
| Gate | [Illuminate\Contracts\Auth\Access\Gate](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Auth/Access/Gate.html) | &nbsp; |
| Hash | [Illuminate\Contracts\Hashing\Hasher](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Hashing/Hasher.html) | `hash` |
| Http | [Illuminate\Http\Client\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Http/Client/Factory.html) | &nbsp; |
| Lang | [Illuminate\Translation\Translator](https://api.laravel.com/docs/{{version}}/Illuminate/Translation/Translator.html) | `translator` |
| Log | [Illuminate\Log\LogManager](https://api.laravel.com/docs/{{version}}/Illuminate/Log/LogManager.html) | `log` |
| Mail（執行個體） | [Illuminate\Mail\Mailer](https://api.laravel.com/docs/{{version}}/Illuminate/Mail/Mailer.html) | `mailer` |
| Mail | [Illuminate\Mail\MailManager](https://api.laravel.com/docs/{{version}}/Illuminate/Mail/MailManager.html) | `mail.manager` |
| Notification | [Illuminate\Notifications\ChannelManager](https://api.laravel.com/docs/{{version}}/Illuminate/Notifications/ChannelManager.html) | &nbsp; |
| Password（執行個體） | [Illuminate\Auth\Passwords\PasswordBroker](https://api.laravel.com/docs/{{version}}/Illuminate/Auth/Passwords/PasswordBroker.html) | `auth.password.broker` |
| Password | [Illuminate\Auth\Passwords\PasswordBrokerManager](https://api.laravel.com/docs/{{version}}/Illuminate/Auth/Passwords/PasswordBrokerManager.html) | `auth.password` |
| Pipeline（執行個體） | [Illuminate\Pipeline\Pipeline](https://api.laravel.com/docs/{{version}}/Illuminate/Pipeline/Pipeline.html) | &nbsp; |
| Process | [Illuminate\Process\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Process/Factory.html) | &nbsp; |
| Queue（基底類別） | [Illuminate\Queue\Queue](https://api.laravel.com/docs/{{version}}/Illuminate/Queue/Queue.html) | &nbsp; |
| Queue（執行個體） | [Illuminate\Contracts\Queue\Queue](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Queue/Queue.html) | `queue.connection` |
| Queue | [Illuminate\Queue\QueueManager](https://api.laravel.com/docs/{{version}}/Illuminate/Queue/QueueManager.html) | `queue` |
| RateLimiter | [Illuminate\Cache\RateLimiter](https://api.laravel.com/docs/{{version}}/Illuminate/Cache/RateLimiter.html) | &nbsp; |
| Redirect | [Illuminate\Routing\Redirector](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Redirector.html) | `redirect` |
| Redis（執行個體） | [Illuminate\Redis\Connections\Connection](https://api.laravel.com/docs/{{version}}/Illuminate/Redis/Connections/Connection.html) | `redis.connection` |
| Redis | [Illuminate\Redis\RedisManager](https://api.laravel.com/docs/{{version}}/Illuminate/Redis/RedisManager.html) | `redis` |
| Request | [Illuminate\Http\Request](https://api.laravel.com/docs/{{version}}/Illuminate/Http/Request.html) | `request` |
| Response（執行個體） | [Illuminate\Http\Response](https://api.laravel.com/docs/{{version}}/Illuminate/Http/Response.html) | &nbsp; |
| Response | [Illuminate\Contracts\Routing\ResponseFactory](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Routing/ResponseFactory.html) | &nbsp; |
| Route | [Illuminate\Routing\Router](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Router.html) | `router` |
| Schedule | [Illuminate\Console\Scheduling\Schedule](https://api.laravel.com/docs/{{version}}/Illuminate/Console/Scheduling/Schedule.html) | &nbsp; |
| Schema | [Illuminate\Database\Schema\Builder](https://api.laravel.com/docs/{{version}}/Illuminate/Database/Schema/Builder.html) | &nbsp; |
| Session（執行個體） | [Illuminate\Session\Store](https://api.laravel.com/docs/{{version}}/Illuminate/Session/Store.html) | `session.store` |
| Session | [Illuminate\Session\SessionManager](https://api.laravel.com/docs/{{version}}/Illuminate/Session/SessionManager.html) | `session` |
| Storage（執行個體） | [Illuminate\Contracts\Filesystem\Filesystem](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Filesystem/Filesystem.html) | `filesystem.disk` |
| Storage | [Illuminate\Filesystem\FilesystemManager](https://api.laravel.com/docs/{{version}}/Illuminate/Filesystem/FilesystemManager.html) | `filesystem` |
| URL | [Illuminate\Routing\UrlGenerator](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/UrlGenerator.html) | `url` |
| Validator（執行個體） | [Illuminate\Validation\Validator](https://api.laravel.com/docs/{{version}}/Illuminate/Validation/Validator.html) | &nbsp; |
| Validator | [Illuminate\Validation\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Validation/Factory.html) | `validator` |
| View（執行個體） | [Illuminate\View\View](https://api.laravel.com/docs/{{version}}/Illuminate/View/View.html) | &nbsp; |
| View | [Illuminate\View\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/View/Factory.html) | `view` |
| Vite | [Illuminate\Foundation\Vite](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Vite.html) | &nbsp; |

</div>
