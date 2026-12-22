# URL 產生

- [簡介](#introduction)
- [基礎](#the-basics)
    - [產生 URL](#generating-urls)
    - [存取目前的 URL](#accessing-the-current-url)
- [具名路由的 URL](#urls-for-named-routes)
    - [簽章 URL](#signed-urls)
- [控制器動作的 URL](#urls-for-controller-actions)
- [流暢 URI 物件](#fluent-uri-objects)
- [預設值](#default-values)

<a name="introduction"></a>
## 簡介

Laravel 提供幾個輔助函式，協助您為應用程式產生 URL。這些輔助函式主要用於在您的範本與 API 回應中建立連結，或用於產生指向應用程式其他部分的重新導向回應。

<a name="the-basics"></a>
## 基礎

<a name="generating-urls"></a>
### 產生 URL

`url` 輔助函式可用來為您的應用程式產生任意 URL。產生的 URL 會自動使用目前由應用程式處理之請求的配置（HTTP 或 HTTPS）與主機：

```php
$post = App\Models\Post::find(1);

echo url("/posts/{$post->id}");

// http://example.com/posts/1
```

若要產生含有查詢字串參數的 URL，您可以使用 `query` 方法：

```php
echo url()->query('/posts', ['search' => 'Laravel']);

// https://example.com/posts?search=Laravel

echo url()->query('/posts?sort=latest', ['search' => 'Laravel']);

// http://example.com/posts?sort=latest&search=Laravel
```

如果您提供的查詢字串參數已存在於路徑中，將會覆寫其現有的值：

```php
echo url()->query('/posts?sort=latest', ['sort' => 'oldest']);

// http://example.com/posts?sort=oldest
```

您也可以將值的陣列傳遞為查詢參數。這些值會在產生的 URL 中正確設定索引鍵並編碼：

```php
echo $url = url()->query('/posts', ['columns' => ['title', 'body']]);

// http://example.com/posts?columns%5B0%5D=title&columns%5B1%5D=body

echo urldecode($url);

// http://example.com/posts?columns[0]=title&columns[1]=body
```

<a name="accessing-the-current-url"></a>
### 存取目前的 URL

如果未提供路徑給 `url` 輔助函式，則會傳回 `Illuminate\Routing\UrlGenerator` 執行個體，讓您能夠存取目前 URL 的相關資訊：

```php
// Get the current URL without the query string...
echo url()->current();

// Get the current URL including the query string...
echo url()->full();
```

這些方法也可以透過 `URL` [門面](/docs/{{version}}/facades)來存取：

```php
use Illuminate\Support\Facades\URL;

echo URL::current();
```

<a name="accessing-the-previous-url"></a>
#### 存取上一個 URL

有時，了解使用者是從哪個上一個 URL 前來會很有幫助。您可以透過 `url` 輔助函式的 `previous` 與 `previousPath` 方法來存取上一個 URL：

```php
// Get the full URL for the previous request...
echo url()->previous();

// Get the path for the previous request...
echo url()->previousPath();
```

或者，透過 [工作階段](/docs/{{version}}/session)，您可以將上一個 URL 以[流暢 URI](#fluent-uri-objects)執行個體的形式來存取：

```php
use Illuminate\Http\Request;

Route::post('/users', function (Request $request) {
    $previousUri = $request->session()->previousUri();

    // ...
});
```

您也可以透過工作階段擷取先前造訪 URL 的路由名稱：

```php
$previousRoute = $request->session()->previousRoute();
```

<a name="urls-for-named-routes"></a>
## 具名路由的 URL

`route` 輔助函式可用來產生指向[具名路由](/docs/{{version}}/routing#named-routes)的 URL。具名路由讓您產生 URL 時不必與路由上定義的實際 URL 耦合。因此，若路由的 URL 變更，您對 `route` 函式的呼叫就不需要任何變更。例如，假設您的應用程式包含如下定義的路由：

```php
Route::get('/post/{post}', function (Post $post) {
    // ...
})->name('post.show');
```

若要產生指向此路由的 URL，您可以像這樣使用 `route` 輔助函式：

```php
echo route('post.show', ['post' => 1]);

// http://example.com/post/1
```

當然，`route` 輔助函式也可以用來為具有多個參數的路由產生 URL：

```php
Route::get('/post/{post}/comment/{comment}', function (Post $post, Comment $comment) {
    // ...
})->name('comment.show');

echo route('comment.show', ['post' => 1, 'comment' => 3]);

// http://example.com/post/1/comment/3
```

任何未對應到路由定義參數的額外陣列元素，都會被新增至 URL 的查詢字串：

```php
echo route('post.show', ['post' => 1, 'search' => 'rocket']);

// http://example.com/post/1?search=rocket
```

<a name="eloquent-models"></a>
#### Eloquent 模型

您經常會使用 [Eloquent 模型](/docs/{{version}}/eloquent)的路由索引鍵（通常是主鍵）來產生 URL。因此，您可以將 Eloquent 模型傳遞為參數值。`route` 輔助函式會自動擷取模型的路由索引鍵：

```php
echo route('post.show', ['post' => $post]);
```

<a name="signed-urls"></a>
### 簽章 URL

Laravel 讓您能夠輕鬆地為具名路由建立「簽章」URL。這些 URL 的查詢字串會附加一個「簽章」雜湊，讓 Laravel 能夠驗證該 URL 自建立以來未曾遭到修改。簽章 URL 特別適用於可公開存取、但仍需要一層防護以避免 URL 被操弄的路由。

例如，您可能會使用簽章 URL 來實作一個透過電子郵件寄送給客戶的公開「取消訂閱」連結。若要為具名路由建立簽章 URL，請使用 `URL` 門面的 `signedRoute` 方法：

```php
use Illuminate\Support\Facades\URL;

return URL::signedRoute('unsubscribe', ['user' => 1]);
```

您可以藉由提供 `absolute` 引數給 `signedRoute` 方法，將網域排除在簽章 URL 的雜湊之外：

```php
return URL::signedRoute('unsubscribe', ['user' => 1], absolute: false);
```

如果您想要產生在指定時間後到期的暫時性簽章路由 URL，您可以使用 `temporarySignedRoute` 方法。當 Laravel 驗證暫時性簽章路由 URL 時，會確保編碼於簽章 URL 中的到期時間戳記尚未經過：

```php
use Illuminate\Support\Facades\URL;

return URL::temporarySignedRoute(
    'unsubscribe', now()->plus(minutes: 30), ['user' => 1]
);
```

<a name="validating-signed-route-requests"></a>
#### 驗證簽章路由請求

若要驗證傳入的請求具有有效的簽章，您應該在傳入的 `Illuminate\Http\Request` 執行個體上呼叫 `hasValidSignature` 方法：

```php
use Illuminate\Http\Request;

Route::get('/unsubscribe/{user}', function (Request $request) {
    if (! $request->hasValidSignature()) {
        abort(401);
    }

    // ...
})->name('unsubscribe');
```

有時，您可能需要允許應用程式的前端將資料附加至簽章 URL，例如在執行用戶端分頁時。因此，您可以使用 `hasValidSignatureWhileIgnoring` 方法，指定在驗證簽章 URL 時應忽略的請求查詢參數。請記住，忽略參數會讓任何人都能修改請求上的這些參數：

```php
if (! $request->hasValidSignatureWhileIgnoring(['page', 'order'])) {
    abort(401);
}
```

除了使用傳入的請求執行個體來驗證簽章 URL 之外，您也可以將 `signed`（`Illuminate\Routing\Middleware\ValidateSignature`）[中介層](/docs/{{version}}/middleware)指派給路由。如果傳入的請求沒有有效的簽章，中介層會自動傳回 `403` HTTP 回應：

```php
Route::post('/unsubscribe/{user}', function (Request $request) {
    // ...
})->name('unsubscribe')->middleware('signed');
```

如果您的簽章 URL 未將網域包含在 URL 雜湊中，則應提供 `relative` 引數給中介層：

```php
Route::post('/unsubscribe/{user}', function (Request $request) {
    // ...
})->name('unsubscribe')->middleware('signed:relative');
```

> [!WARNING]
> 簽章僅涵蓋 URL 的路徑與查詢字串。任何其他請求輸入（例如表單或 JSON 請求主體）都不在簽章範圍內，使用者可以自由修改。由於 Laravel 會將這些輸入來源合併，並讓請求主體優先於查詢字串，因此使用 `query` 以外的任何方法擷取輸入（例如 `input`、`all` 或動態請求屬性）可能會傳回未簽章的值，而覆寫您已簽章的查詢字串值。因此，您應一律使用 `query` 方法擷取已簽章的值，例如 `$request->query('email')`。這也包括 `GET` 請求，因為特製的 `GET` 請求仍可能包含 JSON 請求主體。

<a name="responding-to-invalid-signed-routes"></a>
#### 回應無效的簽章路由

當有人造訪已到期的簽章 URL 時，會收到 `403` HTTP 狀態碼的通用錯誤頁面。然而，您可以藉由在應用程式的 `bootstrap/app.php` 檔案中為 `InvalidSignatureException` 例外定義自訂的「render」閉包，來自訂此行為：

```php
use Illuminate\Routing\Exceptions\InvalidSignatureException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (InvalidSignatureException $e) {
        return response()->view('errors.link-expired', status: 403);
    });
})
```

<a name="urls-for-controller-actions"></a>
## 控制器動作的 URL

`action` 函式會為指定的控制器動作產生 URL：

```php
use App\Http\Controllers\HomeController;

$url = action([HomeController::class, 'index']);
```

如果控制器方法接受路由參數，您可以將路由參數的關聯式陣列傳遞為該函式的第二個引數：

```php
$url = action([UserController::class, 'profile'], ['id' => 1]);
```

<a name="fluent-uri-objects"></a>
## 流暢 URI 物件

Laravel 的 `Uri` 類別提供了便利且流暢的介面，可透過物件建立與操作 URI。此類別包裝了底層 League URI 套件所提供的功能，並與 Laravel 的路由系統無縫整合。

您可以輕鬆地使用靜態方法建立 `Uri` 執行個體：

```php
use App\Http\Controllers\UserController;
use App\Http\Controllers\InvokableController;
use Illuminate\Support\Uri;

// Generate a URI instance from the given string...
$uri = Uri::of('https://example.com/path');

// Generate URI instances to paths, named routes, or controller actions...
$uri = Uri::to('/dashboard');
$uri = Uri::route('users.show', ['user' => 1]);
$uri = Uri::signedRoute('users.show', ['user' => 1]);
$uri = Uri::temporarySignedRoute('user.index', now()->plus(minutes: 5));
$uri = Uri::action([UserController::class, 'index']);
$uri = Uri::action(InvokableController::class);

// Generate a URI instance from the current request URL...
$uri = $request->uri();

// Generate a URI instance from the previous request URL...
$uri = $request->session()->previousUri();
```

一旦您擁有 URI 執行個體，便可以流暢地修改它：

```php
$uri = Uri::of('https://example.com')
    ->withScheme('http')
    ->withHost('test.com')
    ->withPort(8000)
    ->withPath('/users')
    ->withQuery(['page' => 2])
    ->withFragment('section-1');
```

如需有關使用流暢 URI 物件的更多資訊，請參閱 [URI 說明文件](/docs/{{version}}/helpers#uri)。

<a name="default-values"></a>
## 預設值

對某些應用程式而言，您可能會想為特定 URL 參數指定適用於整個請求的預設值。例如，假設您的許多路由都定義了 `{locale}` 參數：

```php
Route::get('/{locale}/posts', function () {
    // ...
})->name('post.index');
```

每次呼叫 `route` 輔助函式時都必須傳遞 `locale` 相當麻煩。因此，您可以使用 `URL::defaults` 方法來為此參數定義一個在目前請求期間一律套用的預設值。您可能會想在[路由中介層](/docs/{{version}}/middleware#assigning-middleware-to-routes)中呼叫此方法，以便存取目前的請求：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\URL;
use Symfony\Component\HttpFoundation\Response;

class SetDefaultLocaleForUrls
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        URL::defaults(['locale' => $request->user()->locale]);

        return $next($request);
    }
}
```

一旦設定了 `locale` 參數的預設值，您透過 `route` 輔助函式產生 URL 時就不再需要傳遞其值。

<a name="url-defaults-middleware-priority"></a>
#### URL 預設值與中介層優先順序

設定 URL 預設值可能會干擾 Laravel 處理隱式模型繫結。因此，您應該[排定會設定 URL 預設值的中介層之優先順序](/docs/{{version}}/middleware#sorting-middleware)，使其在 Laravel 本身的 `SubstituteBindings` 中介層之前執行。您可以在應用程式的 `bootstrap/app.php` 檔案中使用 `priority` 中介層方法來完成：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->prependToPriorityList(
        before: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        prepend: \App\Http\Middleware\SetDefaultLocaleForUrls::class,
    );
})
```
