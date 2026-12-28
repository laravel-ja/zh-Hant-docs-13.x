# 中介層

- [簡介](#introduction)
- [定義中介層](#defining-middleware)
- [註冊中介層](#registering-middleware)
    - [全域中介層](#global-middleware)
    - [將中介層指派給路由](#assigning-middleware-to-routes)
    - [中介層群組](#middleware-groups)
    - [中介層別名](#middleware-aliases)
    - [排序中介層](#sorting-middleware)
- [中介層參數](#middleware-parameters)
- [可終止的中介層](#terminable-middleware)

<a name="introduction"></a>
## 簡介

中介層提供了一個便利的機制，用來檢查與過濾進入您應用程式的 HTTP 請求。例如，Laravel 內含一個中介層，用來驗證您應用程式的使用者是否已通過身分驗證。若使用者尚未通過身分驗證，中介層會將使用者重新導向至您應用程式的登入畫面。然而，若使用者已通過身分驗證，中介層會允許請求繼續深入應用程式。

您可以撰寫額外的中介層，來執行身分驗證以外的各種任務。例如，日誌中介層可能會記錄所有傳入您應用程式的請求。Laravel 內含多種中介層，包括用於身分驗證與 CSRF 保護的中介層；不過，所有使用者自訂的中介層通常位於您應用程式的 `app/Http/Middleware` 目錄中。

<a name="defining-middleware"></a>
## 定義中介層

若要建立新的中介層，請使用 `make:middleware` Artisan 指令：

```shell
php artisan make:middleware EnsureTokenIsValid
```

此指令會將新的 `EnsureTokenIsValid` 類別放置於您應用程式的 `app/Http/Middleware` 目錄中。在此中介層中，我們只會在提供的 `token` 輸入符合指定值時，才允許存取該路由。否則，我們會將使用者重新導向回 `/home` URI：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureTokenIsValid
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->input('token') !== 'my-secret-token') {
            return redirect('/home');
        }

        return $next($request);
    }
}
```

如您所見，若給定的 `token` 與我們的密鑰權杖不符，中介層會傳回 HTTP 重新導向給用戶端；否則，請求會繼續傳遞至應用程式內部。若要將請求傳遞到應用程式更深處（也就是允許中介層「通過」），您應該以 `$request` 呼叫 `$next` 回呼。

最好將中介層想像成一系列 HTTP 請求在觸及您的應用程式之前必須通過的「層」。每一層都能檢查請求，甚至將其完全拒絕。

> [!NOTE]
> 所有中介層都會透過[服務容器](/docs/{{version}}/container)解析，因此您可以在中介層的建構函式中型別提示您需要的任何相依性。

<a name="middleware-and-responses"></a>
#### 中介層與回應

當然，中介層可以在將請求進一步傳遞至應用程式之前或之後執行任務。例如，下列中介層會在請求由應用程式處理**之前**執行某些任務：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class BeforeMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        // Perform action

        return $next($request);
    }
}
```

然而，下列中介層會在請求由應用程式處理**之後**執行其任務：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class AfterMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $response = $next($request);

        // Perform action

        return $response;
    }
}
```

<a name="registering-middleware"></a>
## 註冊中介層

<a name="global-middleware"></a>
### 全域中介層

如果您希望某個中介層在每次傳入您應用程式的 HTTP 請求時都執行，可以將它附加到您應用程式 `bootstrap/app.php` 檔案中的全域中介層堆疊：

```php
use App\Http\Middleware\EnsureTokenIsValid;

->withMiddleware(function (Middleware $middleware): void {
     $middleware->append(EnsureTokenIsValid::class);
})
```

提供給 `withMiddleware` 閉包的 `$middleware` 物件是 `Illuminate\Foundation\Configuration\Middleware` 的執行個體，負責管理指派給您應用程式路由的中介層。`append` 方法會將中介層加到全域中介層清單的末端。如果您想將中介層加到清單的開頭，應該使用 `prepend` 方法。

如果某個中介層需要在 Laravel 預設全域中介層堆疊中的特定位置執行，您可以使用 `insertBefore` 與 `insertAfter` 方法。這兩個方法的第一個引數是堆疊中已有、作為定位基準的中介層，第二個引數則是您想要插入的中介層：

```php
use App\Http\Middleware\SanitizeInput;
use App\Http\Middleware\StripCrossOriginReferer;
use Illuminate\Foundation\Http\Middleware\TrimStrings;
use Illuminate\Http\Middleware\TrustProxies;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->insertAfter(TrustProxies::class, StripCrossOriginReferer::class);

    $middleware->insertBefore(TrimStrings::class, SanitizeInput::class);
})
```

您也可以傳遞中介層陣列作為任一方法的第二個引數。

> [!WARNING]
> 如果您作為定位基準的中介層不屬於全域中介層堆疊的一部分，則不會插入任何內容。

<a name="manually-managing-laravels-default-global-middleware"></a>
#### 手動管理 Laravel 的預設全域中介層

如果您想手動管理 Laravel 的全域中介層堆疊，您可以將 Laravel 預設的全域中介層堆疊提供給 `use` 方法。然後，您可以視需要調整預設的中介層堆疊：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->use([
        \Illuminate\Http\Middleware\ValidatePathEncoding::class,
        \Illuminate\Foundation\Http\Middleware\InvokeDeferredCallbacks::class,
        // \Illuminate\Http\Middleware\TrustHosts::class,
        \Illuminate\Http\Middleware\TrustProxies::class,
        \Illuminate\Http\Middleware\HandleCors::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestsDuringMaintenance::class,
        \Illuminate\Http\Middleware\ValidatePostSize::class,
        \Illuminate\Foundation\Http\Middleware\TrimStrings::class,
        \Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull::class,
    ]);
})
```

<a name="assigning-middleware-to-routes"></a>
### 將中介層指派給路由

如果您想將中介層指派給特定路由，可以在定義路由時呼叫 `middleware` 方法：

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::get('/profile', function () {
    // ...
})->middleware(EnsureTokenIsValid::class);
```

您可以傳遞中介層名稱的陣列給 `middleware` 方法，將多個中介層指派給該路由：

```php
Route::get('/', function () {
    // ...
})->middleware([First::class, Second::class]);
```

<a name="excluding-middleware"></a>
#### 排除中介層

當將中介層指派給一組路由時，您偶爾可能需要避免該中介層套用到群組內的個別路由。您可以使用 `withoutMiddleware` 方法達成此目的：

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::middleware([EnsureTokenIsValid::class])->group(function () {
    Route::get('/', function () {
        // ...
    });

    Route::get('/profile', function () {
        // ...
    })->withoutMiddleware([EnsureTokenIsValid::class]);
});
```

您也可以從整個[群組](/docs/{{version}}/routing#route-groups)的路由定義中排除一組指定的中介層：

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::withoutMiddleware([EnsureTokenIsValid::class])->group(function () {
    Route::get('/profile', function () {
        // ...
    });
});
```

`withoutMiddleware` 方法只能移除路由中介層，並不適用於[全域中介層](#global-middleware)。

<a name="middleware-groups"></a>
### 中介層群組

有時您可能想將數個中介層分組在單一索引鍵下，使它們更容易指派給路由。您可以在您應用程式的 `bootstrap/app.php` 檔案中使用 `appendToGroup` 方法達成：

```php
use App\Http\Middleware\First;
use App\Http\Middleware\Second;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->appendToGroup('group-name', [
        First::class,
        Second::class,
    ]);

    $middleware->prependToGroup('group-name', [
        First::class,
        Second::class,
    ]);
})
```

中介層群組可以使用與個別中介層相同的語法，指派給路由與控制器動作：

```php
Route::get('/', function () {
    // ...
})->middleware('group-name');

Route::middleware(['group-name'])->group(function () {
    // ...
});
```

<a name="laravels-default-middleware-groups"></a>
#### Laravel 的預設中介層群組

Laravel 內含預先定義的 `web` 與 `api` 中介層群組，其中包含您可能想套用到網頁與 API 路由的常用中介層。請記住，Laravel 會自動將這些中介層群組套用到對應的 `routes/web.php` 與 `routes/api.php` 檔案：

<div class="overflow-auto">

| `web` 中介層群組 |
| --------------------------------------------------------- |
| `Illuminate\Cookie\Middleware\EncryptCookies`             |
| `Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse` |
| `Illuminate\Session\Middleware\StartSession`              |
| `Illuminate\View\Middleware\ShareErrorsFromSession`       |
| `Illuminate\Foundation\Http\Middleware\PreventRequestForgery` |
| `Illuminate\Routing\Middleware\SubstituteBindings`        |

</div>

<div class="overflow-auto">

| `api` 中介層群組 |
| -------------------------------------------------- |
| `Illuminate\Routing\Middleware\SubstituteBindings` |

</div>

如果您想在這些群組的結尾或開頭加入中介層，您可以在您應用程式的 `bootstrap/app.php` 檔案中使用 `web` 與 `api` 方法。`web` 與 `api` 方法是 `appendToGroup` 方法的便利替代方案：

```php
use App\Http\Middleware\EnsureTokenIsValid;
use App\Http\Middleware\EnsureUserIsSubscribed;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        EnsureUserIsSubscribed::class,
    ]);

    $middleware->api(prepend: [
        EnsureTokenIsValid::class,
    ]);
})
```

您甚至可以將 Laravel 預設中介層群組中的某個項目替換為您自訂的中介層：

```php
use App\Http\Middleware\StartCustomSession;
use Illuminate\Session\Middleware\StartSession;

$middleware->web(replace: [
    StartSession::class => StartCustomSession::class,
]);
```

或者，您可以將某個中介層完全移除：

```php
$middleware->web(remove: [
    StartSession::class,
]);
```

如果您需要某個中介層在群組中的特定位置執行，您可以使用 `insertBeforeInGroup` 與 `insertAfterInGroup` 方法：

```php
use App\Http\Middleware\EnsureUserIsSubscribed;
use Illuminate\Session\Middleware\StartSession;

$middleware->insertAfterInGroup('web', StartSession::class, EnsureUserIsSubscribed::class);
```

<a name="manually-managing-laravels-default-middleware-groups"></a>
#### 手動管理 Laravel 的預設中介層群組

如果您想手動管理 Laravel 預設 `web` 與 `api` 中介層群組中的所有中介層，您可以完全重新定義這些群組。下列範例會以預設中介層定義 `web` 與 `api` 中介層群組，讓您可以視需要自訂它們：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->group('web', [
        \Illuminate\Cookie\Middleware\EncryptCookies::class,
        \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestForgery::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
        // \Illuminate\Session\Middleware\AuthenticateSession::class,
    ]);

    $middleware->group('api', [
        // \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
        // 'throttle:api',
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
    ]);
})
```

> [!NOTE]
> 依預設，`web` 與 `api` 中介層群組會由 `bootstrap/app.php` 檔案自動套用到您應用程式對應的 `routes/web.php` 與 `routes/api.php` 檔案。

<a name="middleware-aliases"></a>
### 中介層別名

您可以在您應用程式的 `bootstrap/app.php` 檔案中為中介層指派別名。中介層別名可讓您為指定的中介層類別定義簡短的別名，這對類別名稱很長的中介層特別有用：

```php
use App\Http\Middleware\EnsureUserIsSubscribed;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'subscribed' => EnsureUserIsSubscribed::class
    ]);
})
```

在您應用程式的 `bootstrap/app.php` 檔案中定義中介層別名之後，您就可以在將中介層指派給路由時使用該別名：

```php
Route::get('/profile', function () {
    // ...
})->middleware('subscribed');
```

為方便起見，Laravel 部分內建中介層預設已有別名。例如，`auth` 中介層是 `Illuminate\Auth\Middleware\Authenticate` 中介層的別名。以下是預設中介層別名的清單：

<div class="overflow-auto">

| 別名              | 中介層                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------- |
| `auth`             | `Illuminate\Auth\Middleware\Authenticate`                                                                     |
| `auth.basic`       | `Illuminate\Auth\Middleware\AuthenticateWithBasicAuth`                                                        |
| `auth.session`     | `Illuminate\Session\Middleware\AuthenticateSession`                                                           |
| `cache.headers`    | `Illuminate\Http\Middleware\SetCacheHeaders`                                                                  |
| `can`              | `Illuminate\Auth\Middleware\Authorize`                                                                        |
| `guest`            | `Illuminate\Auth\Middleware\RedirectIfAuthenticated`                                                          |
| `password.confirm` | `Illuminate\Auth\Middleware\RequirePassword`                                                                  |
| `precognitive`     | `Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests`                                            |
| `signed`           | `Illuminate\Routing\Middleware\ValidateSignature`                                                             |
| `subscribed`       | `\Spark\Http\Middleware\VerifyBillableIsSubscribed`                                                           |
| `throttle`         | `Illuminate\Routing\Middleware\ThrottleRequests` 或 `Illuminate\Routing\Middleware\ThrottleRequestsWithRedis` |
| `verified`         | `Illuminate\Auth\Middleware\EnsureEmailIsVerified`                                                            |

</div>

<a name="sorting-middleware"></a>
### 排序中介層

極少數情況下，您可能需要中介層以特定順序執行，但無法控制它們被指派到路由時的順序。在這些情況下，您可以在您應用程式的 `bootstrap/app.php` 檔案中使用 `priority` 方法指定中介層的優先順序：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->priority([
        \Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests::class,
        \Illuminate\Cookie\Middleware\EncryptCookies::class,
        \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestForgery::class,
        \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
        \Illuminate\Routing\Middleware\ThrottleRequests::class,
        \Illuminate\Routing\Middleware\ThrottleRequestsWithRedis::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
        \Illuminate\Contracts\Auth\Middleware\AuthenticatesRequests::class,
        \Illuminate\Auth\Middleware\Authorize::class,
    ]);
})
```

如果您想在不取代現有優先順序清單的情況下加入中介層，您可以使用 `prependToPriorityList` 或 `appendToPriorityList` 方法。`prependToPriorityList` 方法會將指定的中介層插入另一個中介層之前，而 `appendToPriorityList` 方法則會將其插入另一個中介層之後：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->prependToPriorityList(
        before: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        prepend: \App\Http\Middleware\EnsureTokenIsValid::class,
    );

    $middleware->appendToPriorityList(
        after: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        append: \App\Http\Middleware\EnsureUserIsSubscribed::class,
    );
})
```

`before` 與 `after` 引數也可以是中介層類別的陣列。

<a name="middleware-parameters"></a>
## 中介層參數

中介層也可以接收額外的參數。例如，如果您的應用程式需要在執行指定動作之前，驗證已通過身分驗證的使用者是否具有指定的「角色」，您可以建立一個 `EnsureUserHasRole` 中介層，接收角色名稱作為額外的引數。

額外的中介層參數會在 `$next` 引數之後傳遞給中介層：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserHasRole
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next, string $role): Response
    {
        if (! $request->user()->hasRole($role)) {
            // Redirect...
        }

        return $next($request);
    }
}
```

定義路由時，可以透過以 `:` 分隔中介層名稱與參數來指定中介層參數：

```php
use App\Http\Middleware\EnsureUserHasRole;

Route::put('/post/{id}', function (string $id) {
    // ...
})->middleware(EnsureUserHasRole::class.':editor');
```

多個參數可以用逗號分隔：

```php
Route::put('/post/{id}', function (string $id) {
    // ...
})->middleware(EnsureUserHasRole::class.':editor,publisher');
```

<a name="terminable-middleware"></a>
## 可終止的中介層

有時中介層可能需要在 HTTP 回應已傳送給瀏覽器之後執行一些工作。如果您在中介層上定義 `terminate` 方法，且您的網頁伺服器使用 [FastCGI](https://www.php.net/manual/en/install.fpm.php)，則在回應傳送給瀏覽器之後，`terminate` 方法會自動被呼叫：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class TerminatingMiddleware
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        return $next($request);
    }

    /**
     * Handle tasks after the response has been sent to the browser.
     */
    public function terminate(Request $request, Response $response): void
    {
        // ...
    }
}
```

`terminate` 方法應該同時接收請求與回應。定義好可終止的中介層之後，您應該將它加入您應用程式 `bootstrap/app.php` 檔案中的路由清單或全域中介層。

當呼叫中介層的 `terminate` 方法時，Laravel 會從[服務容器](/docs/{{version}}/container)解析一個全新的中介層執行個體。如果您想在呼叫 `handle` 與 `terminate` 方法時使用相同的中介層執行個體，請使用容器的 `singleton` 方法將中介層註冊到容器。通常這應該在您 `AppServiceProvider` 的 `register` 方法中完成：

```php
use App\Http\Middleware\TerminatingMiddleware;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(TerminatingMiddleware::class);
}
```
