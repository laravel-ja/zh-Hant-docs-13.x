# 路由

- [基本路由](#basic-routing)
    - [預設路由檔案](#the-default-route-files)
    - [重新導向路由](#redirect-routes)
    - [視圖路由](#view-routes)
    - [列出您的路由](#listing-your-routes)
    - [路由自訂](#routing-customization)
- [路由參數](#route-parameters)
    - [必要參數](#required-parameters)
    - [選用參數](#parameters-optional-parameters)
    - [正規表示式條件約束](#parameters-regular-expression-constraints)
- [具名路由](#named-routes)
- [路由群組](#route-groups)
    - [中介層](#route-group-middleware)
    - [控制器](#route-group-controllers)
    - [子網域路由](#route-group-subdomain-routing)
    - [路由前綴](#route-group-prefixes)
    - [路由名稱前綴](#route-group-name-prefixes)
- [路由模型繫結](#route-model-binding)
    - [隱式繫結](#implicit-binding)
    - [隱式列舉繫結](#implicit-enum-binding)
    - [明確繫結](#explicit-binding)
- [備援路由](#fallback-routes)
- [速率限制](#rate-limiting)
    - [定義速率限制器](#defining-rate-limiters)
    - [將速率限制器附加至路由](#attaching-rate-limiters-to-routes)
- [表單方法偽造](#form-method-spoofing)
- [存取目前的路由](#accessing-the-current-route)
- [跨來源資源共用（CORS）](#cors)
- [路由快取](#route-caching)

<a name="basic-routing"></a>
## 基本路由

最基本的 Laravel 路由接受 URI 與閉包，提供非常簡單且具表達力的方式來定義路由與行為，而不需要複雜的路由設定檔案：

```php
use Illuminate\Support\Facades\Route;

Route::get('/greeting', function () {
    return 'Hello World';
});
```

<a name="the-default-route-files"></a>
### 預設路由檔案

所有 Laravel 路由都定義在您的路由檔案中，這些檔案位於 `routes` 目錄。Laravel 會根據您應用程式 `bootstrap/app.php` 檔案中指定的設定，自動載入這些檔案。`routes/web.php` 檔案定義了用於網頁介面的路由。這些路由會被指派 `web` [中介層群組](/docs/{{version}}/middleware#laravels-default-middleware-groups)，其提供工作階段狀態與 CSRF 保護等功能。

對大多數應用程式而言，您會從在 `routes/web.php` 檔案中定義路由開始。定義在 `routes/web.php` 中的路由，可以透過在瀏覽器中輸入所定義路由的 URL 來存取。例如，您可以瀏覽至 `http://example.com/user` 來存取下列路由：

```php
use App\Http\Controllers\UserController;

Route::get('/user', [UserController::class, 'index']);
```

<a name="api-routes"></a>
#### API 路由

如果您的應用程式也會提供無狀態的 API，您可以使用 `install:api` Artisan 指令來啟用 API 路由：

```shell
php artisan install:api
```

`install:api` 指令會安裝 [Laravel Sanctum](/docs/{{version}}/sanctum)，其提供強固但簡單的 API 權杖身分驗證守衛，可用來驗證第三方 API 用戶端、單頁應用程式（SPA）或行動應用程式。此外，`install:api` 指令會建立 `routes/api.php` 檔案：

```php
Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

當然，您可以自由地在應該公開存取的路由上省略 `auth:sanctum` 中介層。

`routes/api.php` 中的路由是無狀態的，並被指派到 `api` [中介層群組](/docs/{{version}}/middleware#laravels-default-middleware-groups)。此外，這些路由會自動套用 `/api` URI 前綴，因此您不需要手動為檔案中的每個路由套用此前綴。您可以透過修改應用程式的 `bootstrap/app.php` 檔案來變更前綴：

```php
->withRouting(
    api: __DIR__.'/../routes/api.php',
    apiPrefix: 'api/admin',
    // ...
)
```

<a name="available-router-methods"></a>
#### 可用的路由方法

路由器可讓您註冊回應任何 HTTP 動詞的路由：

```php
Route::get($uri, $callback);
Route::post($uri, $callback);
Route::put($uri, $callback);
Route::patch($uri, $callback);
Route::delete($uri, $callback);
Route::options($uri, $callback);
Route::query($uri, $callback);
```

`query` 方法會註冊回應 `QUERY` HTTP 動詞的路由，讓用戶端可以為查詢傳送請求主體。位於 `web` 中介層群組中的 `QUERY` 路由受 [CSRF 保護](/docs/{{version}}/csrf)規範。

有時您可能需要註冊回應多個 HTTP 動詞的路由。您可以使用 `match` 方法來達成。或者，您甚至可以使用 `any` 方法註冊回應所有 HTTP 動詞（包括 `QUERY`）的路由：

```php
Route::match(['get', 'post'], '/', function () {
    // ...
});

Route::any('/', function () {
    // ...
});
```

> [!NOTE]
> 當定義多個共用相同 URI 的路由時，使用 `get`、`post`、`put`、`patch`、`delete`、`options` 與 `query` 方法的路由，應該定義在 `any`、`match` 與 `redirect` 方法的路由之前。這可確保傳入的請求會比對到正確的路由。

<a name="dependency-injection"></a>
#### 依賴注入

您可以在路由回呼的簽章中，為路由所需的任何依賴進行型別提示。宣告的依賴會由 Laravel [服務容器](/docs/{{version}}/container)自動解析並注入回呼中。例如，您可以對 `Illuminate\Http\Request` 類別進行型別提示，讓目前的 HTTP 請求自動注入您的路由回呼：

```php
use Illuminate\Http\Request;

Route::get('/users', function (Request $request) {
    // ...
});
```

<a name="csrf-protection"></a>
#### CSRF 保護

請記得，任何指向定義於 `web` 路由檔案中之 `POST`、`PUT`、`PATCH` 或 `DELETE` 路由的 HTML 表單，都應包含 CSRF 權杖欄位。否則，該請求將會被拒絕。您可以在 [CSRF 說明文件](/docs/{{version}}/csrf)中進一步了解 CSRF 保護：

```blade
<form method="POST" action="/profile">
    @csrf
    ...
</form>
```

<a name="redirect-routes"></a>
### 重新導向路由

如果您要定義重新導向至另一個 URI 的路由，您可以使用 `Route::redirect` 方法。此方法提供便利的捷徑，讓您不必為了執行簡單的重新導向而定義完整的路由或控制器：

```php
Route::redirect('/here', '/there');
```

預設情況下，`Route::redirect` 會傳回 `302` 狀態碼。您可以使用選用的第三個參數來自訂狀態碼：

```php
Route::redirect('/here', '/there', 301);
```

或者，您可以使用 `Route::permanentRedirect` 方法來傳回 `301` 狀態碼：

```php
Route::permanentRedirect('/here', '/there');
```

> [!WARNING]
> 在重新導向路由中使用路由參數時，下列參數為 Laravel 保留且無法使用：`destination` 與 `status`。

<a name="view-routes"></a>
### 視圖路由

如果您的路由只需要傳回[視圖](/docs/{{version}}/views)，您可以使用 `Route::view` 方法。與 `redirect` 方法類似，此方法提供簡單的捷徑，讓您不必定義完整的路由或控制器。`view` 方法接受 URI 作為第一個引數，並接受視圖名稱作為第二個引數。此外，您可以提供要傳遞給視圖的資料陣列，作為選用的第三個引數：

```php
Route::view('/welcome', 'welcome');

Route::view('/welcome', 'welcome', ['name' => 'Taylor']);
```

> [!WARNING]
> 在視圖路由中使用路由參數時，下列參數為 Laravel 保留且無法使用：`view`、`data`、`status` 與 `headers`。

<a name="listing-your-routes"></a>
### 列出您的路由

`route:list` Artisan 指令可以輕鬆提供應用程式所定義之所有路由的概覽：

```shell
php artisan route:list
```

預設情況下，指派給每個路由的路由中介層不會顯示在 `route:list` 的輸出中；不過，您可以透過在指令中加上 `-v` 選項，指示 Laravel 顯示路由中介層與中介層群組名稱：

```shell
php artisan route:list -v

# Expand middleware groups...
php artisan route:list -vv
```

您也可以指示 Laravel 只顯示 URI 包含指定字串的路由：

```shell
php artisan route:list --path=api
```

此外，您可以在執行 `route:list` 指令時提供 `--except-vendor` 選項，指示 Laravel 隱藏任何由第三方套件定義的路由：

```shell
php artisan route:list --except-vendor
```

同樣地，您也可以在執行 `route:list` 指令時提供 `--only-vendor` 選項，指示 Laravel 只顯示由第三方套件定義的路由：

```shell
php artisan route:list --only-vendor
```

<a name="routing-customization"></a>
### 路由自訂

預設情況下，您應用程式的路由是由 `bootstrap/app.php` 檔案所設定與載入：

```php
<?php

use Illuminate\Foundation\Application;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )->create();
```

不過，有時您可能會想要定義一個全新的檔案來包含應用程式的部分路由。若要達成此目的，您可以為 `withRouting` 方法提供 `then` 閉包。在此閉包中，您可以註冊應用程式所需的任何額外路由：

```php
use Illuminate\Support\Facades\Route;

->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
    then: function () {
        Route::middleware('api')
            ->prefix('webhooks')
            ->name('webhooks.')
            ->group(base_path('routes/webhooks.php'));
    },
)
```

或者，您甚至可以透過為 `withRouting` 方法提供 `using` 閉包，完全掌控路由註冊。當傳入此引數時，框架不會註冊任何 HTTP 路由，您需負責手動註冊所有路由：

```php
use Illuminate\Support\Facades\Route;

->withRouting(
    commands: __DIR__.'/../routes/console.php',
    using: function () {
        Route::middleware('api')
            ->prefix('api')
            ->group(base_path('routes/api.php'));

        Route::middleware('web')
            ->group(base_path('routes/web.php'));
    },
)
```

<a name="route-parameters"></a>
## 路由參數

<a name="required-parameters"></a>
### 必要參數

有時您需要在路由中擷取 URI 的區段。例如，您可能需要從 URL 擷取使用者的 ID。您可以透過定義路由參數來做到這點：

```php
Route::get('/user/{id}', function (string $id) {
    return 'User '.$id;
});
```

您可以依路由所需定義任意數量的路由參數：

```php
Route::get('/posts/{post}/comments/{comment}', function (string $postId, string $commentId) {
    // ...
});
```

路由參數一律包覆在 `{}` 大括號中，且應由英文字母組成。底線（`_`）也可以用於路由參數名稱中。路由參數是依據其順序注入路由回呼／控制器中 —— 路由回呼／控制器引數的名稱並不重要。

<a name="parameters-and-dependency-injection"></a>
#### 參數與依賴注入

如果您的路由有依賴，且希望 Laravel 服務容器自動將其注入路由的回呼中，您應該將路由參數列在依賴之後：

```php
use Illuminate\Http\Request;

Route::get('/user/{id}', function (Request $request, string $id) {
    return 'User '.$id;
});
```

<a name="parameters-optional-parameters"></a>
### 選用參數

有時您可能需要指定不一定會出現在 URI 中的路由參數。您可以在參數名稱後面加上 `?` 符號來做到這點。請務必為路由中對應的變數提供預設值：

```php
Route::get('/user/{name?}', function (?string $name = null) {
    return $name;
});

Route::get('/user/{name?}', function (?string $name = 'John') {
    return $name;
});
```

<a name="parameters-regular-expression-constraints"></a>
### 正規表示式條件約束

您可以使用路由執行個體上的 `where` 方法來限制路由參數的格式。`where` 方法接受參數名稱，以及定義該參數應如何受限制的正規表示式：

```php
Route::get('/user/{name}', function (string $name) {
    // ...
})->where('name', '[A-Za-z]+');

Route::get('/user/{id}', function (string $id) {
    // ...
})->where('id', '[0-9]+');

Route::get('/user/{id}/{name}', function (string $id, string $name) {
    // ...
})->where(['id' => '[0-9]+', 'name' => '[a-z]+']);
```

為了方便，`whereNumber`、`whereAlpha`、`whereAlphaNumeric`、`whereUuid`、`whereUlid` 與 `whereIn` 方法會為您的路由加入常見的模式條件約束：

```php
Route::get('/user/{id}/{name}', function (string $id, string $name) {
    // ...
})->whereNumber('id')->whereAlpha('name');

Route::get('/user/{name}', function (string $name) {
    // ...
})->whereAlphaNumeric('name');

Route::get('/user/{id}', function (string $id) {
    // ...
})->whereUuid('id');

Route::get('/user/{id}', function (string $id) {
    // ...
})->whereUlid('id');

Route::get('/category/{category}', function (string $category) {
    // ...
})->whereIn('category', ['movie', 'song', 'painting']);

Route::get('/category/{category}', function (string $category) {
    // ...
})->whereIn('category', CategoryEnum::cases());
```

如果傳入的請求不符合路由模式條件約束，將會傳回 404 HTTP 回應。

<a name="parameters-global-constraints"></a>
#### 全域條件約束

如果您希望某個路由參數一律受指定的正規表示式限制，您可以使用 `pattern` 方法。您應該在應用程式 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中定義這些模式：

```php
use Illuminate\Support\Facades\Route;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Route::pattern('id', '[0-9]+');
}
```

模式定義完成後，會自動套用至所有使用該參數名稱的路由：

```php
Route::get('/user/{id}', function (string $id) {
    // Only executed if {id} is numeric...
});
```

<a name="parameters-encoded-forward-slashes"></a>
#### 編碼的正斜線

Laravel 路由元件允許除 `/` 以外的所有字元出現在路由參數值中。您必須使用 `where` 條件正規表示式，明確允許 `/` 成為預留位置的一部分：

```php
Route::get('/search/{search}', function (string $search) {
    return $search;
})->where('search', '.*');
```

> [!WARNING]
> 編碼的正斜線僅支援於最後一個路由區段內。

<a name="named-routes"></a>
## 具名路由

具名路由可讓您方便地為特定路由產生 URL 或重新導向。您可以將 `name` 方法串接至路由定義來指定路由的名稱：

```php
Route::get('/user/profile', function () {
    // ...
})->name('profile');
```

您也可以為控制器動作指定路由名稱：

```php
Route::get(
    '/user/profile',
    [UserProfileController::class, 'show']
)->name('profile');
```

> [!WARNING]
> 路由名稱應一律保持唯一。

<a name="generating-urls-to-named-routes"></a>
#### 產生具名路由的 URL

一旦您為指定路由指派名稱，您就可以透過 Laravel 的 `route` 與 `redirect` 輔助函式，在產生 URL 或重新導向時使用該路由的名稱：

```php
// Generating URLs...
$url = route('profile');

// Generating Redirects...
return redirect()->route('profile');

return to_route('profile');
```

如果具名路由定義了參數，您可以將參數作為第二個引數傳遞給 `route` 函式。指定的參數會自動插入產生之 URL 中的正確位置：

```php
Route::get('/user/{id}/profile', function (string $id) {
    // ...
})->name('profile');

$url = route('profile', ['id' => 1]);
```

如果您在陣列中傳遞額外的參數，這些鍵／值對會自動加入所產生 URL 的查詢字串：

```php
Route::get('/user/{id}/profile', function (string $id) {
    // ...
})->name('profile');

$url = route('profile', ['id' => 1, 'photos' => 'yes']);

// http://example.com/user/1/profile?photos=yes
```

> [!NOTE]
> 有時您可能想為 URL 參數指定適用於整個請求的預設值，例如目前的地區設定。若要達成此目的，您可以使用 [URL::defaults 方法](/docs/{{version}}/urls#default-values)。

<a name="inspecting-the-current-route"></a>
#### 檢查目前的路由

如果您想判斷目前的請求是否被路由至指定的具名路由，您可以使用 Route 執行個體上的 `named` 方法。例如，您可以從路由中介層檢查目前的路由名稱：

```php
use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

/**
 * Handle an incoming request.
 *
 * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
 */
public function handle(Request $request, Closure $next): Response
{
    if ($request->route()->named('profile')) {
        // ...
    }

    return $next($request);
}
```

<a name="route-groups"></a>
## 路由群組

路由群組可讓您在一大批路由之間共用路由屬性（例如中介層），而不需要在每個個別路由上定義這些屬性。

巢狀群組會嘗試以智慧型方式與其父群組「合併」屬性。中介層與 `where` 條件會合併，而名稱與前綴則會附加。命名空間分隔符號與 URI 前綴中的斜線，會視情況自動加入。

<a name="route-group-middleware"></a>
### 中介層

若要將[中介層](/docs/{{version}}/middleware)指派給群組內的所有路由，您可以在定義群組之前使用 `middleware` 方法。中介層會依照其在陣列中列出的順序執行：

```php
Route::middleware(['first', 'second'])->group(function () {
    Route::get('/', function () {
        // Uses first & second middleware...
    });

    Route::get('/user/profile', function () {
        // Uses first & second middleware...
    });
});
```

<a name="route-group-controllers"></a>
### 控制器

如果一組路由全都使用相同的[控制器](/docs/{{version}}/controllers)，您可以使用 `controller` 方法為群組內的所有路由定義共同的控制器。如此一來，定義路由時，您只需要提供它們所叫用的控制器方法：

```php
use App\Http\Controllers\OrderController;

Route::controller(OrderController::class)->group(function () {
    Route::get('/orders/{id}', 'show');
    Route::post('/orders', 'store');
});
```

<a name="route-group-subdomain-routing"></a>
### 子網域路由

路由群組也可用於處理子網域路由。子網域可以像路由 URI 一樣被指派路由參數，讓您可以擷取子網域的一部分，以便在路由或控制器中使用。您可以在定義群組之前呼叫 `domain` 方法來指定子網域：

```php
Route::domain('{account}.example.com')->group(function () {
    Route::get('/user/{id}', function (string $account, string $id) {
        // ...
    });
});
```

<a name="route-group-prefixes"></a>
### 路由前綴

`prefix` 方法可用來為群組中的每個路由加上指定的 URI 前綴。例如，您可能會想為群組內的所有路由 URI 加上 `admin` 前綴：

```php
Route::prefix('admin')->group(function () {
    Route::get('/users', function () {
        // Matches The "/admin/users" URL
    });
});
```

<a name="route-group-name-prefixes"></a>
### 路由名稱前綴

`name` 方法可用來為群組中的每個路由名稱加上指定的字串前綴。例如，您可能會想為群組內所有路由的名稱加上 `admin` 前綴。指定的字串會完全依照其指定內容加在路由名稱前面，因此我們務必在名稱前綴中包含結尾的 `.` 字元：

```php
Route::name('admin.')->group(function () {
    Route::get('/users', function () {
        // Route assigned name "admin.users"...
    })->name('users');
});
```

<a name="route-model-binding"></a>
## 路由模型繫結

將模型 ID 注入路由或控制器動作時，您經常會查詢資料庫以擷取與該 ID 對應的模型。Laravel 路由模型繫結提供便利的方式，可自動將模型執行個體直接注入您的路由。例如，您可以注入與指定 ID 相符的整個 `User` 模型執行個體，而不是注入使用者的 ID。

<a name="implicit-binding"></a>
### 隱式繫結

Laravel 會自動解析定義在路由或控制器動作中的 Eloquent 模型，只要其型別提示的變數名稱與路由區段名稱相符。例如：

```php
use App\Models\User;

Route::get('/users/{user}', function (User $user) {
    return $user->email;
});
```

由於 `$user` 變數被型別提示為 `App\Models\User` Eloquent 模型，且變數名稱與 `{user}` URI 區段相符，Laravel 會自動注入其 ID 與請求 URI 中對應值相符的模型執行個體。如果在資料庫中找不到相符的模型執行個體，將會自動產生 404 HTTP 回應。

當然，使用控制器方法時也可以進行隱式繫結。請再次注意，`{user}` URI 區段與控制器中的 `$user` 變數相符，該變數包含 `App\Models\User` 型別提示：

```php
use App\Http\Controllers\UserController;
use App\Models\User;

// Route definition...
Route::get('/users/{user}', [UserController::class, 'show']);

// Controller method definition...
public function show(User $user)
{
    return view('user.profile', ['user' => $user]);
}
```

<a name="implicit-soft-deleted-models"></a>
#### 軟刪除的模型

一般而言，隱式模型繫結不會擷取已被[軟刪除](/docs/{{version}}/eloquent#soft-deleting)的模型。不過，您可以將 `withTrashed` 方法串接至路由定義，指示隱式繫結擷取這些模型：

```php
use App\Models\User;

Route::get('/users/{user}', function (User $user) {
    return $user->email;
})->withTrashed();
```

<a name="customizing-the-default-key-name"></a>
#### 自訂鍵

有時您可能會想使用 `id` 以外的欄位來解析 Eloquent 模型。若要這麼做，您可以在路由參數定義中指定該欄位：

```php
use App\Models\Post;

Route::get('/posts/{post:slug}', function (Post $post) {
    return $post;
});
```

如果您希望模型繫結在擷取指定模型類別時一律使用 `id` 以外的資料庫欄位，您可以將 `RouteKey` 屬性套用至 Eloquent 模型：

```php
use Illuminate\Database\Eloquent\Attributes\RouteKey;
use Illuminate\Database\Eloquent\Model;

#[RouteKey('slug')]
class Post extends Model
{
    // ...
}
```

<a name="implicit-model-binding-scoping"></a>
#### 自訂鍵與範圍限制

在單一路由定義中隱式繫結多個 Eloquent 模型時，您可能會希望對第二個 Eloquent 模型進行範圍限制，使其必須是前一個 Eloquent 模型的子項。例如，請考慮以下為特定使用者依 slug 擷取部落格文章的路由定義：

```php
use App\Models\Post;
use App\Models\User;

Route::get('/users/{user}/posts/{post:slug}', function (User $user, Post $post) {
    return $post;
});
```

當使用自訂鍵的隱式繫結作為巢狀路由參數時，Laravel 會自動限定查詢範圍，使用慣例猜測父模型上的關聯名稱，以依父模型擷取巢狀模型。在此情況下，會假設 `User` 模型具有名為 `posts` 的關聯（路由參數名稱的複數形式），可用於擷取 `Post` 模型。

如果您願意，即使未提供自訂鍵，您也可以指示 Laravel 對「子項」繫結進行範圍限制。若要這麼做，您可以在定義路由時叫用 `scopeBindings` 方法：

```php
use App\Models\Post;
use App\Models\User;

Route::get('/users/{user}/posts/{post}', function (User $user, Post $post) {
    return $post;
})->scopeBindings();
```

或者，您可以指示整組路由定義使用限定範圍的繫結：

```php
Route::scopeBindings()->group(function () {
    Route::get('/users/{user}/posts/{post}', function (User $user, Post $post) {
        return $post;
    });
});
```

同樣地，您可以透過叫用 `withoutScopedBindings` 方法，明確指示 Laravel 不要限定繫結範圍：

```php
Route::get('/users/{user}/posts/{post:slug}', function (User $user, Post $post) {
    return $post;
})->withoutScopedBindings();
```

<a name="customizing-missing-model-behavior"></a>
#### 自訂找不到模型時的行為

一般而言，如果找不到隱式繫結的模型，將會產生 404 HTTP 回應。不過，您可以在定義路由時呼叫 `missing` 方法來自訂此行為。`missing` 方法接受一個閉包，當找不到隱式繫結的模型時會叫用該閉包：

```php
use App\Http\Controllers\LocationsController;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Redirect;

Route::get('/locations/{location:slug}', [LocationsController::class, 'show'])
    ->name('locations.view')
    ->missing(function (Request $request) {
        return Redirect::route('locations.index');
    });
```

<a name="implicit-enum-binding"></a>
### 隱式列舉繫結

PHP 8.1 導入了對[列舉](https://www.php.net/manual/en/language.enumerations.backed.php)的支援。為了搭配此功能，Laravel 允許您在路由定義中對[字串支援的列舉](https://www.php.net/manual/en/language.enumerations.backed.php)進行型別提示，且 Laravel 只會在該路由區段對應至有效列舉值時叫用該路由。否則，會自動傳回 404 HTTP 回應。例如，給定下列列舉：

```php
<?php

namespace App\Enums;

enum Category: string
{
    case Fruits = 'fruits';
    case People = 'people';
}
```

您可以定義只有在 `{category}` 路由區段為 `fruits` 或 `people` 時才會叫用的路由。否則，Laravel 會傳回 404 HTTP 回應：

```php
use App\Enums\Category;
use Illuminate\Support\Facades\Route;

Route::get('/categories/{category}', function (Category $category) {
    return $category->value;
});
```

<a name="explicit-binding"></a>
### 明確繫結

您不需要使用 Laravel 以慣例為基礎的隱式模型解析，才能使用模型繫結。您也可以明確定義路由參數如何對應到模型。若要註冊明確繫結，請使用路由器的 `model` 方法為指定參數指定類別。您應該在 `AppServiceProvider` 類別的 `boot` 方法開頭定義明確的模型繫結：

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Route::model('user', User::class);
}
```

接著，定義包含 `{user}` 參數的路由：

```php
use App\Models\User;

Route::get('/users/{user}', function (User $user) {
    // ...
});
```

由於我們已將所有 `{user}` 參數繫結至 `App\Models\User` 模型，該類別的執行個體將會注入路由中。因此，舉例來說，對 `users/1` 的請求會注入資料庫中 ID 為 `1` 的 `User` 執行個體。

如果在資料庫中找不到相符的模型執行個體，將會自動產生 404 HTTP 回應。

<a name="customizing-the-resolution-logic"></a>
#### 自訂解析邏輯

如果您想定義自己的模型繫結解析邏輯，您可以使用 `Route::bind` 方法。您傳遞給 `bind` 方法的閉包會接收 URI 區段的值，並應傳回應注入路由之類別的執行個體。同樣地，此自訂應在應用程式 `AppServiceProvider` 的 `boot` 方法中進行：

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Route::bind('user', function (string $value) {
        return User::where('name', $value)->firstOrFail();
    });
}
```

或者，您可以覆寫 Eloquent 模型上的 `resolveRouteBinding` 方法。此方法會接收 URI 區段的值，並應傳回應注入路由之類別的執行個體：

```php
/**
 * Retrieve the model for a bound value.
 *
 * @param  mixed  $value
 * @param  string|null  $field
 * @return \Illuminate\Database\Eloquent\Model|null
 */
public function resolveRouteBinding($value, $field = null)
{
    return $this->where('name', $value)->firstOrFail();
}
```

如果路由使用[隱式繫結範圍限制](#implicit-model-binding-scoping)，將會使用 `resolveChildRouteBinding` 方法來解析父模型的子繫結：

```php
/**
 * Retrieve the child model for a bound value.
 *
 * @param  string  $childType
 * @param  mixed  $value
 * @param  string|null  $field
 * @return \Illuminate\Database\Eloquent\Model|null
 */
public function resolveChildRouteBinding($childType, $value, $field)
{
    return parent::resolveChildRouteBinding($childType, $value, $field);
}
```

<a name="fallback-routes"></a>
## 備援路由

使用 `Route::fallback` 方法，您可以定義當沒有任何其他路由符合傳入請求時所執行的路由。一般而言，未處理的請求會透過應用程式的例外處理常式自動渲染「404」頁面。不過，由於您通常會在 `routes/web.php` 檔案中定義 `fallback` 路由，`web` 中介層群組中的所有中介層都會套用至該路由。您可以視需要自由地為此路由加入其他中介層：

```php
Route::fallback(function () {
    // ...
});
```

<a name="rate-limiting"></a>
## 速率限制

<a name="defining-rate-limiters"></a>
### 定義速率限制器

Laravel 內含強大且可自訂的速率限制服務，您可以用來限制指定路由或路由群組的流量。若要開始使用，您應該定義符合應用程式需求的速率限制器設定。

速率限制器可以在應用程式 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中定義：

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    RateLimiter::for('api', function (Request $request) {
        return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
    });
}
```

速率限制器是使用 `RateLimiter` 門面的 `for` 方法來定義。`for` 方法接受速率限制器名稱，以及一個傳回限制設定的閉包，該設定會套用至指派給該速率限制器的路由。限制設定是 `Illuminate\Cache\RateLimiting\Limit` 類別的執行個體。此類別包含實用的「建構器」方法，讓您可以快速定義限制。速率限制器名稱可以是您想要的任何字串：

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    RateLimiter::for('global', function (Request $request) {
        return Limit::perMinute(1000);
    });
}
```

如果傳入的請求超過指定的速率限制，Laravel 會自動傳回 HTTP 狀態碼為 429 的回應。如果您想定義速率限制所應傳回的專屬回應，您可以使用 `response` 方法：

```php
RateLimiter::for('global', function (Request $request) {
    return Limit::perMinute(1000)->response(function (Request $request, array $headers) {
        return response('Custom response...', 429, $headers);
    });
});
```

由於速率限制器回呼會接收傳入的 HTTP 請求執行個體，您可以根據傳入的請求或已驗證的使用者，動態建構適當的速率限制：

```php
RateLimiter::for('uploads', function (Request $request) {
    return $request->user()?->vipCustomer()
        ? Limit::none()
        : Limit::perHour(10);
});
```

<a name="segmenting-rate-limits"></a>
#### 區分速率限制

有時您可能會想依某個任意值來區分速率限制。例如，您可能希望每位使用者每個 IP 位址每分鐘可以存取指定路由 100 次。若要達成此目的，您可以在建構速率限制時使用 `by` 方法：

```php
RateLimiter::for('uploads', function (Request $request) {
    return $request->user()->vipCustomer()
        ? Limit::none()
        : Limit::perMinute(100)->by($request->ip());
});
```

為了用另一個範例說明此功能，我們可以將路由的存取限制為每個已驗證的使用者 ID 每分鐘 100 次，或訪客每個 IP 位址每分鐘 10 次：

```php
RateLimiter::for('uploads', function (Request $request) {
    return $request->user()
        ? Limit::perMinute(100)->by($request->user()->id)
        : Limit::perMinute(10)->by($request->ip());
});
```

<a name="multiple-rate-limits"></a>
#### 多個速率限制

如有需要，您可以為指定的速率限制器設定傳回速率限制的陣列。每個速率限制都會依其在陣列中的放置順序，針對路由進行評估：

```php
RateLimiter::for('login', function (Request $request) {
    return [
        Limit::perMinute(500),
        Limit::perMinute(3)->by($request->input('email')),
    ];
});
```

如果您指派多個以相同 `by` 值區分的速率限制，您應該確保每個 `by` 值都是唯一的。最簡單的做法是為傳遞給 `by` 方法的值加上前綴：

```php
RateLimiter::for('uploads', function (Request $request) {
    return [
        Limit::perMinute(10)->by('minute:'.$request->user()->id),
        Limit::perDay(1000)->by('day:'.$request->user()->id),
    ];
});
```

<a name="response-base-rate-limiting"></a>
#### 以回應為基礎的速率限制

除了限制傳入請求的速率之外，Laravel 還允許您使用 `after` 方法根據回應來限制速率。當您只希望將特定回應計入速率限制時，這非常有用，例如驗證錯誤、404 回應或其他特定的 HTTP 狀態碼。

`after` 方法接受一個接收回應的閉包；如果該回應應計入速率限制，閉包應傳回 `true`，如果應忽略則傳回 `false`。這特別適用於透過限制連續的 404 回應來防止列舉攻擊，或允許使用者重試驗證失敗的請求，而不會在一個本應只節流成功操作的端點上耗盡其速率限制：

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;
use Symfony\Component\HttpFoundation\Response;

RateLimiter::for('resource-not-found', function (Request $request) {
    return Limit::perMinute(10)
        ->by($request->user()?->id ?: $request->ip())
        ->after(function (Response $response) {
            // Only count 404 responses toward the rate limit to prevent enumeration...
            return $response->status() === 404;
        });
});
```

<a name="attaching-rate-limiters-to-routes"></a>
### 將速率限制器附加至路由

速率限制器可以使用 `throttle` [中介層](/docs/{{version}}/middleware)附加至路由或路由群組。throttle 中介層接受您希望指派給路由的速率限制器名稱：

```php
Route::middleware(['throttle:uploads'])->group(function () {
    Route::post('/audio', function () {
        // ...
    });

    Route::post('/video', function () {
        // ...
    });
});
```

<a name="throttling-with-redis"></a>
#### 使用 Redis 進行節流

預設情況下，`throttle` 中介層會對應到 `Illuminate\Routing\Middleware\ThrottleRequests` 類別。不過，如果您使用 Redis 作為應用程式的快取驅動程式，您可能會想指示 Laravel 使用 Redis 來管理速率限制。若要這麼做，您應該在應用程式的 `bootstrap/app.php` 檔案中使用 `throttleWithRedis` 方法。此方法會將 `throttle` 中介層對應到 `Illuminate\Routing\Middleware\ThrottleRequestsWithRedis` 中介層類別：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->throttleWithRedis();
    // ...
})
```

<a name="form-method-spoofing"></a>
## 表單方法偽造

HTML 表單不支援 `PUT`、`PATCH` 或 `DELETE` 動作。因此，當定義從 HTML 表單呼叫的 `PUT`、`PATCH` 或 `DELETE` 路由時，您需要在表單中加入隱藏的 `_method` 欄位。在 `_method` 欄位中傳送的值將會作為 HTTP 請求方法使用：

```blade
<form action="/example" method="POST">
    <input type="hidden" name="_method" value="PUT">
    <input type="hidden" name="_token" value="{{ csrf_token() }}">
</form>
```

為了方便，您可以使用 `@method` [Blade 指令](/docs/{{version}}/blade)來產生 `_method` 輸入欄位：

```blade
<form action="/example" method="POST">
    @method('PUT')
    @csrf
</form>
```

<a name="accessing-the-current-route"></a>
## 存取目前的路由

您可以使用 `Route` 門面上的 `current`、`currentRouteName` 與 `currentRouteAction` 方法，存取處理傳入請求之路由的相關資訊：

```php
use Illuminate\Support\Facades\Route;

$route = Route::current(); // Illuminate\Routing\Route
$name = Route::currentRouteName(); // string
$action = Route::currentRouteAction(); // string
```

您可以參閱 [Route 門面的底層類別](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Router.html) 與 [Route 執行個體](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Route.html) 的 API 說明文件，以檢閱路由器與路由類別上可用的所有方法。

<a name="cors"></a>
## 跨來源資源共用（CORS）

Laravel 可以使用您所設定的值，自動回應 CORS 的 `OPTIONS` HTTP 請求。`OPTIONS` 請求會由 `HandleCors` [中介層](/docs/{{version}}/middleware)自動處理，該中介層會自動包含在應用程式的全域中介層堆疊中。

有時，您可能需要自訂應用程式的 CORS 設定值。您可以使用 `config:publish` Artisan 指令來發佈 `cors` 設定檔：

```shell
php artisan config:publish cors
```

此指令會將 `cors.php` 設定檔放置於應用程式的 `config` 目錄中。

> [!NOTE]
> 如需 CORS 與 CORS 標頭的更多資訊，請參閱 [MDN 的 CORS 網頁文件](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS#The_HTTP_response_headers)。

<a name="route-caching"></a>
## 路由快取

將應用程式部署至正式環境時，您應該善用 Laravel 的路由快取。使用路由快取將大幅減少註冊應用程式所有路由所需的時間。若要產生路由快取，請執行 `route:cache` Artisan 指令：

```shell
php artisan route:cache
```

執行此指令後，您的快取路由檔案會在每次請求時載入。請記得，如果您新增任何路由，您將需要產生全新的路由快取。因此，您應該只在專案部署期間執行 `route:cache` 指令。

您可以使用 `route:clear` 指令來清除路由快取：

```shell
php artisan route:clear
```
