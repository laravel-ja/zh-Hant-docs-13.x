# 控制器

- [簡介](#introduction)
- [撰寫控制器](#writing-controllers)
    - [基本控制器](#basic-controllers)
    - [單一動作控制器](#single-action-controllers)
- [控制器中介層](#controller-middleware)
    - [中介層屬性](#middleware-attributes)
    - [授權屬性](#authorization-attributes)
- [資源控制器](#resource-controllers)
    - [部分資源路由](#restful-partial-resource-routes)
    - [巢狀資源](#restful-nested-resources)
    - [命名資源路由](#restful-naming-resource-routes)
    - [命名資源路由參數](#restful-naming-resource-route-parameters)
    - [範圍限制資源路由](#restful-scoping-resource-routes)
    - [本地化資源 URI](#restful-localizing-resource-uris)
    - [補充資源控制器](#restful-supplementing-resource-controllers)
    - [單例資源控制器](#singleton-resource-controllers)
    - [中介層與資源控制器](#middleware-and-resource-controllers)
- [依賴注入與控制器](#dependency-injection-and-controllers)

<a name="introduction"></a>
## 簡介

您不必將所有請求處理邏輯定義為路由檔案中的閉包，而是可以使用「控制器」類別來組織這些行為。控制器可將相關的請求處理邏輯群組到單一類別中。例如，`UserController` 類別可以處理所有與使用者相關的傳入請求，包括顯示、建立、更新與刪除使用者。依照預設，控制器存放於 `app/Http/Controllers` 目錄。

<a name="writing-controllers"></a>
## 撰寫控制器

<a name="basic-controllers"></a>
### 基本控制器

若要快速產生新的控制器，您可以執行 `make:controller` Artisan 指令。依照預設，您應用程式的所有控制器都存放於 `app/Http/Controllers` 目錄：

```shell
php artisan make:controller UserController
```

讓我們來看一個基本控制器的範例。控制器可以有任意數量的公用方法，用來回應傳入的 HTTP 請求：

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for a given user.
     */
    public function show(string $id): View
    {
        return view('user.profile', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

撰寫好控制器類別與方法後，您可以像這樣定義指向該控制器方法的路由：

```php
use App\Http\Controllers\UserController;

Route::get('/user/{id}', [UserController::class, 'show']);
```

當傳入的請求符合指定的路由 URI 時，會叫用 `App\Http\Controllers\UserController` 類別上的 `show` 方法，並將路由參數傳遞給該方法。

> [!NOTE]
> 控制器並非**必須**繼承基底類別。不過，有時繼承一個包含應在所有控制器之間共用方法的基底控制器類別會比較方便。

<a name="single-action-controllers"></a>
### 單一動作控制器

如果某個控制器動作特別複雜，您可能會覺得將整個控制器類別專門用於該單一動作比較方便。若要達成此目的，您可以在控制器內定義單一 `__invoke` 方法：

```php
<?php

namespace App\Http\Controllers;

class ProvisionServer extends Controller
{
    /**
     * Provision a new web server.
     */
    public function __invoke()
    {
        // ...
    }
}
```

為單一動作控制器註冊路由時，您不需要指定控制器方法。相反地，您只需將控制器的名稱傳遞給路由器即可：

```php
use App\Http\Controllers\ProvisionServer;

Route::post('/server', ProvisionServer::class);
```

您可以使用 `make:controller` Artisan 指令的 `--invokable` 選項來產生可叫用的控制器：

```shell
php artisan make:controller ProvisionServer --invokable
```

> [!NOTE]
> 控制器存根可以使用[存根發佈](/docs/{{version}}/artisan#stub-customization)來自訂。

<a name="controller-middleware"></a>
## 控制器中介層

您可以在路由檔案中將[中介層](/docs/{{version}}/middleware)指派給控制器的路由：

```php
Route::get('/profile', [UserController::class, 'show'])->middleware('auth');
```

或者，您可能會覺得在控制器類別內指定中介層比較方便。若要這麼做，您的控制器應該實作 `HasMiddleware` 介面，該介面要求控制器必須具有靜態 `middleware` 方法。您可以從此方法傳回應套用至控制器動作的中介層陣列：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Routing\Controllers\HasMiddleware;
use Illuminate\Routing\Controllers\Middleware;

class UserController implements HasMiddleware
{
    /**
     * Get the middleware that should be assigned to the controller.
     */
    public static function middleware(): array
    {
        return [
            'auth',
            new Middleware('log', only: ['index']),
            new Middleware('subscribed', except: ['store']),
        ];
    }

    // ...
}
```

您也可以將控制器中介層定義為閉包，這樣提供了一種方便的方式來定義內嵌中介層，而不需要撰寫整個中介層類別：

```php
use Closure;
use Illuminate\Http\Request;

/**
 * Get the middleware that should be assigned to the controller.
 */
public static function middleware(): array
{
    return [
        function (Request $request, Closure $next) {
            return $next($request);
        },
    ];
}
```

<a name="middleware-attributes"></a>
### 中介層屬性

您也可以使用 PHP 屬性將中介層指派給控制器：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
#[Middleware('log', only: ['index'])]
#[Middleware('subscribed', except: ['store'])]
class UserController
{
    // ...
}
```

您也可以將中介層屬性放在個別的控制器方法上。指派給方法的中介層會與在類別層級指派的中介層合併：

```php
<?php

namespace App\Http\Controllers;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
class UserController
{
    #[Middleware('log')]
    #[Middleware('subscribed')]
    public function index()
    {
        // ...
    }

    #[Middleware(static function (Request $request, Closure $next) {
        // ...

        return $next($request);
    })]
    public function store()
    {
        // ...
    }
}
```

若要從控制器或個別控制器方法中排除中介層，請使用 `WithoutMiddleware` 屬性。您可以使用 `only` 與 `except` 引數，將類別層級的屬性限制在特定的控制器方法：

```php
<?php

namespace App\Http\Controllers;

use App\Http\Middleware\EnsureTokenIsValid;
use Illuminate\Routing\Attributes\Controllers\WithoutMiddleware;

#[WithoutMiddleware('subscribed', except: ['index'])]
class UserController
{
    #[WithoutMiddleware(EnsureTokenIsValid::class)]
    public function index()
    {
        // ...
    }

    public function show()
    {
        // ...
    }
}
```

類別層級的 `WithoutMiddleware` 屬性會由子控制器繼承。此屬性只能移除路由中介層，不適用於[全域中介層](/docs/{{version}}/middleware#global-middleware)。

<a name="authorization-attributes"></a>
### 授權屬性

如果您透過原則來授權控制器動作，您可以使用 `Authorize` 屬性作為 `can` 中介層的便利捷徑：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Comment;
use App\Models\Post;
use Illuminate\Routing\Attributes\Controllers\Authorize;

class CommentController
{
    #[Authorize('create', [Comment::class, 'post'])]
    public function store(Post $post)
    {
        // ...
    }

    #[Authorize('delete', 'comment')]
    public function destroy(Comment $comment)
    {
        // ...
    }
}
```

第一個引數是您希望授權的能力。第二個引數是應傳遞給原則的模型類別、路由參數，或多個參數。

<a name="resource-controllers"></a>
## 資源控制器

如果您將應用程式中的每個 Eloquent 模型視為一項「資源」，通常會對應用程式中的每項資源執行相同的動作集。例如，假設您的應用程式包含 `Photo` 模型與 `Movie` 模型，使用者很可能可以建立、讀取、更新或刪除這些資源。

由於這是常見的使用情境，Laravel 資源路由只需一行程式碼，就能將典型的建立、讀取、更新與刪除（「CRUD」）路由指派給控制器。若要開始使用，我們可以使用 `make:controller` Artisan 指令的 `--resource` 選項，快速建立處理這些動作的控制器：

```shell
php artisan make:controller PhotoController --resource
```

此指令會在 `app/Http/Controllers/PhotoController.php` 產生控制器。該控制器會包含每個可用資源操作對應的方法。接下來，您可以註冊指向該控制器的資源路由：

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class);
```

這單一路由宣告會建立多個路由，以處理資源上的各種動作。產生的控制器已為這些動作預先備妥對應的存根方法。請記住，您可以隨時執行 `route:list` Artisan 指令，快速概覽應用程式的路由。

您甚至可以將陣列傳遞給 `resources` 方法，一次註冊多個資源控制器：

```php
Route::resources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

`softDeletableResources` 方法會註冊多個資源控制器，且這些控制器全都使用 `withTrashed` 方法：

```php
Route::softDeletableResources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

<a name="actions-handled-by-resource-controllers"></a>
#### 資源控制器處理的動作

<div class="overflow-auto">

| 動詞      | URI                    | 動作    | 路由名稱        |
| --------- | ---------------------- | ------- | -------------- |
| GET       | `/photos`              | index   | photos.index   |
| GET       | `/photos/create`       | create  | photos.create  |
| POST      | `/photos`              | store   | photos.store   |
| GET       | `/photos/{photo}`      | show    | photos.show    |
| GET       | `/photos/{photo}/edit` | edit    | photos.edit    |
| PUT/PATCH | `/photos/{photo}`      | update  | photos.update  |
| DELETE    | `/photos/{photo}`      | destroy | photos.destroy |

</div>

<a name="customizing-missing-model-behavior"></a>
#### 自訂找不到模型時的行為

一般而言，如果找不到隱式繫結的資源模型，會產生 404 HTTP 回應。不過，您可以在定義資源路由時呼叫 `missing` 方法來自訂此行為。`missing` 方法接受一個閉包，當資源的任何路由找不到隱式繫結的模型時，便會叫用該閉包：

```php
use App\Http\Controllers\PhotoController;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Redirect;

Route::resource('photos', PhotoController::class)
    ->missing(function (Request $request) {
        return Redirect::route('photos.index');
    });
```

<a name="soft-deleted-models"></a>
#### 軟刪除的模型

一般而言，隱式模型繫結不會擷取已被[軟刪除](/docs/{{version}}/eloquent#soft-deleting)的模型，而是傳回 404 HTTP 回應。不過，您可以在定義資源路由時叫用 `withTrashed` 方法，指示框架允許軟刪除的模型：

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->withTrashed();
```

呼叫 `withTrashed` 時不傳入任何引數，會允許 `show`、`edit` 與 `update` 資源路由使用軟刪除的模型。您可以將陣列傳遞給 `withTrashed` 方法，指定這些路由的子集：

```php
Route::resource('photos', PhotoController::class)->withTrashed(['show']);
```

<a name="specifying-the-resource-model"></a>
#### 指定資源模型

如果您使用[路由模型繫結](/docs/{{version}}/routing#route-model-binding)，並希望資源控制器的方法以型別提示接受模型執行個體，您可以在產生控制器時使用 `--model` 選項：

```shell
php artisan make:controller PhotoController --model=Photo --resource
```

<a name="generating-form-requests"></a>
#### 產生表單請求

您可以在產生資源控制器時提供 `--requests` 選項，指示 Artisan 為控制器的儲存與更新方法產生[表單請求類別](/docs/{{version}}/validation#form-request-validation)：

```shell
php artisan make:controller PhotoController --model=Photo --resource --requests
```

<a name="restful-partial-resource-routes"></a>
### 部分資源路由

宣告資源路由時，您可以指定控制器應處理的動作子集，而不是完整的預設動作集：

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->only([
    'index', 'show'
]);

Route::resource('photos', PhotoController::class)->except([
    'create', 'store', 'update', 'destroy'
]);
```

<a name="api-resource-routes"></a>
#### API 資源路由

當宣告將由 API 使用的資源路由時，您通常會想要排除會呈現 HTML 樣板的 `create` 與 `edit` 路由。為了方便，您可以使用 `apiResource` 方法自動排除這兩個路由：

```php
use App\Http\Controllers\PhotoController;

Route::apiResource('photos', PhotoController::class);
```

您可以將陣列傳遞給 `apiResources` 方法，一次註冊多個 API 資源控制器：

```php
use App\Http\Controllers\PhotoController;
use App\Http\Controllers\PostController;

Route::apiResources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

若要快速產生不包含 `create` 或 `edit` 方法的 API 資源控制器，請在執行 `make:controller` 指令時使用 `--api` 選項：

```shell
php artisan make:controller PhotoController --api
```

<a name="restful-nested-resources"></a>
### 巢狀資源

有時您可能需要定義指向巢狀資源的路由。例如，相片資源可能有多則附加至該相片的留言。若要巢狀資源控制器，您可以在路由宣告中使用點記法：

```php
use App\Http\Controllers\PhotoCommentController;

Route::resource('photos.comments', PhotoCommentController::class);
```

此路由會註冊一個巢狀資源，可以使用像下列的 URI 來存取：

```text
/photos/{photo}/comments/{comment}
```

<a name="scoping-nested-resources"></a>
#### 巢狀資源的範圍限制

Laravel 的[隱式模型繫結](/docs/{{version}}/routing#implicit-model-binding-scoping)功能可以自動限制巢狀繫結的範圍，確保解析出的子模型確實屬於父模型。在定義巢狀資源時使用 `scoped` 方法，您可以啟用自動範圍限制，並指示 Laravel 應依哪個欄位擷取子資源。如需有關如何達成此目的的詳細資訊，請參閱[範圍限制資源路由](#restful-scoping-resource-routes)的說明文件。

<a name="shallow-nesting"></a>
#### 淺層巢狀

通常，並不一定需要在 URI 中同時包含父系與子系 ID，因為子系 ID 本身已經是唯一識別碼。當使用自動遞增主鍵等唯一識別碼在 URI 區段中識別模型時，您可以選擇使用「淺層巢狀」：

```php
use App\Http\Controllers\CommentController;

Route::resource('photos.comments', CommentController::class)->shallow();
```

此路由定義會定義下列路由：

<div class="overflow-auto">

| 動詞      | URI                               | 動作    | 路由名稱                |
| --------- | --------------------------------- | ------- | ---------------------- |
| GET       | `/photos/{photo}/comments`        | index   | photos.comments.index  |
| GET       | `/photos/{photo}/comments/create` | create  | photos.comments.create |
| POST      | `/photos/{photo}/comments`        | store   | photos.comments.store  |
| GET       | `/comments/{comment}`             | show    | comments.show          |
| GET       | `/comments/{comment}/edit`        | edit    | comments.edit          |
| PUT/PATCH | `/comments/{comment}`             | update  | comments.update        |
| DELETE    | `/comments/{comment}`             | destroy | comments.destroy       |

</div>

<a name="restful-naming-resource-routes"></a>
### 命名資源路由

依照預設，所有資源控制器動作都有路由名稱；不過，您可以傳遞包含所需路由名稱的 `names` 陣列來覆寫這些名稱：

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->names([
    'create' => 'photos.build'
]);
```

<a name="restful-naming-resource-route-parameters"></a>
### 命名資源路由參數

依照預設，`Route::resource` 會根據資源名稱的「單數化」版本，為您的資源路由建立路由參數。您可以使用 `parameters` 方法，以個別資源為基礎輕鬆覆寫此設定。傳入 `parameters` 方法的陣列應該是資源名稱與參數名稱的關聯式陣列：

```php
use App\Http\Controllers\AdminUserController;

Route::resource('users', AdminUserController::class)->parameters([
    'users' => 'admin_user'
]);
```

上述範例會為資源的 `show` 路由產生下列 URI：

```text
/users/{admin_user}
```

<a name="restful-scoping-resource-routes"></a>
### 範圍限制資源路由

Laravel 的[範圍限制隱式模型繫結](/docs/{{version}}/routing#implicit-model-binding-scoping)功能可以自動限制巢狀繫結的範圍，確保解析出的子模型確實屬於父模型。在定義巢狀資源時使用 `scoped` 方法，您可以啟用自動範圍限制，並指示 Laravel 應依哪個欄位擷取子資源：

```php
use App\Http\Controllers\PhotoCommentController;

Route::resource('photos.comments', PhotoCommentController::class)->scoped([
    'comment' => 'slug',
]);
```

此路由會註冊一個範圍受限制的巢狀資源，可以使用像下列的 URI 來存取：

```text
/photos/{photo}/comments/{comment:slug}
```

當使用自訂索引鍵的隱式繫結作為巢狀路由參數時，Laravel 會使用慣例猜測父模型上的關聯名稱，自動限制查詢範圍，以透過其父模型擷取巢狀模型。在此情況下，會假設 `Photo` 模型具有名為 `comments` 的關聯（即路由參數名稱的複數形），可用來擷取 `Comment` 模型。

<a name="restful-localizing-resource-uris"></a>
### 本地化資源 URI

依照預設，`Route::resource` 會使用英文動詞與複數規則來建立資源 URI。如果您需要本地化 `create` 與 `edit` 動作動詞，您可以使用 `Route::resourceVerbs` 方法。這可以在應用程式的 `App\Providers\AppServiceProvider` 中 `boot` 方法的開頭執行：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Route::resourceVerbs([
        'create' => 'crear',
        'edit' => 'editar',
    ]);
}
```

Laravel 的複數化工具支援[多種不同的語言，您可以根據需求進行設定](/docs/{{version}}/localization#pluralization-language)。自訂動詞與複數化語言後，像是 `Route::resource('publicacion', PublicacionController::class)` 這樣的資源路由註冊會產生下列 URI：

```text
/publicacion/crear

/publicacion/{publicacion}/editar
```

<a name="restful-supplementing-resource-controllers"></a>
### 補充資源控制器

如果您需要在預設的資源路由集之外，為資源控制器新增額外的路由，您應該在呼叫 `Route::resource` 方法之前定義這些路由；否則，`resource` 方法定義的路由可能會非預期地優先於您的補充路由：

```php
use App\Http\Controllers\PhotoController;

Route::get('/photos/popular', [PhotoController::class, 'popular']);
Route::resource('photos', PhotoController::class);
```

> [!NOTE]
> 請記住讓您的控制器保持專注。如果您發現自己經常需要典型資源動作集以外的方法，請考慮將控制器拆分成兩個較小的控制器。

<a name="singleton-resource-controllers"></a>
### 單例資源控制器

有時，您的應用程式會包含只能有單一執行個體的資源。例如，使用者的「個人檔案」可以編輯或更新，但一位使用者不能擁有多個「個人檔案」。同樣地，一張圖片可能只有一個「縮圖」。這些資源稱為「單例資源」，表示該資源只能存在唯一一個執行個體。在這些情境中，您可以註冊「單例」資源控制器：

```php
use App\Http\Controllers\ProfileController;
use Illuminate\Support\Facades\Route;

Route::singleton('profile', ProfileController::class);
```

上述單例資源定義會註冊下列路由。如您所見，單例資源不會註冊「建立」路由，且已註冊的路由不接受識別碼，因為該資源只能存在一個執行個體：

<div class="overflow-auto">

| 動詞      | URI             | 動作   | 路由名稱       |
| --------- | --------------- | ------ | -------------- |
| GET       | `/profile`      | show   | profile.show   |
| GET       | `/profile/edit` | edit   | profile.edit   |
| PUT/PATCH | `/profile`      | update | profile.update |

</div>

單例資源也可以巢狀在標準資源中：

```php
Route::singleton('photos.thumbnail', ThumbnailController::class);
```

在此範例中，`photos` 資源會接收所有[標準資源路由](#actions-handled-by-resource-controllers)；不過，`thumbnail` 資源會是單例資源，其路由如下：

<div class="overflow-auto">

| 動詞      | URI                              | 動作   | 路由名稱                |
| --------- | -------------------------------- | ------ | ----------------------- |
| GET       | `/photos/{photo}/thumbnail`      | show   | photos.thumbnail.show   |
| GET       | `/photos/{photo}/thumbnail/edit` | edit   | photos.thumbnail.edit   |
| PUT/PATCH | `/photos/{photo}/thumbnail`      | update | photos.thumbnail.update |

</div>

<a name="creatable-singleton-resources"></a>
#### 可建立的單例資源

有時，您可能會想為單例資源定義建立與儲存路由。若要達成此目的，您可以在註冊單例資源路由時叫用 `creatable` 方法：

```php
Route::singleton('photos.thumbnail', ThumbnailController::class)->creatable();
```

在此範例中，會註冊下列路由。如您所見，也會為可建立的單例資源註冊 `DELETE` 路由：

<div class="overflow-auto">

| 動詞      | URI                                | 動作    | 路由名稱                 |
| --------- | ---------------------------------- | ------- | ------------------------ |
| GET       | `/photos/{photo}/thumbnail/create` | create  | photos.thumbnail.create  |
| POST      | `/photos/{photo}/thumbnail`        | store   | photos.thumbnail.store   |
| GET       | `/photos/{photo}/thumbnail`        | show    | photos.thumbnail.show    |
| GET       | `/photos/{photo}/thumbnail/edit`   | edit    | photos.thumbnail.edit    |
| PUT/PATCH | `/photos/{photo}/thumbnail`        | update  | photos.thumbnail.update  |
| DELETE    | `/photos/{photo}/thumbnail`        | destroy | photos.thumbnail.destroy |

</div>

如果您希望 Laravel 為單例資源註冊 `DELETE` 路由，但不註冊建立或儲存路由，您可以使用 `destroyable` 方法：

```php
Route::singleton(...)->destroyable();
```

<a name="api-singleton-resources"></a>
#### API 單例資源

`apiSingleton` 方法可用來註冊將透過 API 操作的單例資源，因此不需要 `create` 與 `edit` 路由：

```php
Route::apiSingleton('profile', ProfileController::class);
```

當然，API 單例資源也可以是 `creatable`，這會為該資源註冊 `store` 與 `destroy` 路由：

```php
Route::apiSingleton('photos.thumbnail', ProfileController::class)->creatable();
```
<a name="middleware-and-resource-controllers"></a>
### 中介層與資源控制器

Laravel 可讓您使用 `middleware`、`middlewareFor` 與 `withoutMiddlewareFor` 方法，將中介層指派給資源路由的所有方法，或只指派給特定方法。這些方法可精細控制每個資源動作套用哪些中介層。

#### 將中介層套用至所有方法

您可以使用 `middleware` 方法，將中介層指派給資源或單例資源路由所產生的所有路由：

```php
Route::resource('users', UserController::class)
    ->middleware(['auth', 'verified']);

Route::singleton('profile', ProfileController::class)
    ->middleware('auth');
```

#### 將中介層套用至特定方法

您可以使用 `middlewareFor` 方法，將中介層指派給指定資源控制器的特定一個或多個方法：

```php
Route::resource('users', UserController::class)
    ->middlewareFor('show', 'auth');

Route::apiResource('users', UserController::class)
    ->middlewareFor(['show', 'update'], 'auth');

Route::resource('users', UserController::class)
    ->middlewareFor('show', 'auth')
    ->middlewareFor('update', 'auth');

Route::apiResource('users', UserController::class)
    ->middlewareFor(['show', 'update'], ['auth', 'verified']);
```

`middlewareFor` 方法也可以搭配單例與 API 單例資源控制器使用：

```php
Route::singleton('profile', ProfileController::class)
    ->middlewareFor('show', 'auth');

Route::apiSingleton('profile', ProfileController::class)
    ->middlewareFor(['show', 'update'], 'auth');
```

#### 從特定方法排除中介層

您可以使用 `withoutMiddlewareFor` 方法，從資源控制器的特定方法中排除中介層：

```php
Route::middleware(['auth', 'verified', 'subscribed'])->group(function () {
    Route::resource('users', UserController::class)
        ->withoutMiddlewareFor('index', ['auth', 'verified'])
        ->withoutMiddlewareFor(['create', 'store'], 'verified')
        ->withoutMiddlewareFor('destroy', 'subscribed');
});
```

<a name="dependency-injection-and-controllers"></a>
## 依賴注入與控制器

<a name="constructor-injection"></a>
#### 建構函式注入

Laravel 的[服務容器](/docs/{{version}}/container)會用來解析所有 Laravel 控制器。因此，您可以在控制器的建構函式中以型別提示宣告控制器可能需要的任何依賴。宣告的依賴會自動解析並注入至控制器執行個體：

```php
<?php

namespace App\Http\Controllers;

use App\Repositories\UserRepository;

class UserController extends Controller
{
    /**
     * Create a new controller instance.
     */
    public function __construct(
        protected UserRepository $users,
    ) {}
}
```

<a name="method-injection"></a>
#### 方法注入

除了建構函式注入外，您也可以在控制器的方法上以型別提示宣告依賴。方法注入的常見使用情境是將 `Illuminate\Http\Request` 執行個體注入至控制器方法：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Store a new user.
     */
    public function store(Request $request): RedirectResponse
    {
        $name = $request->name;

        // Store the user...

        return redirect('/users');
    }
}
```

如果您的控制器方法也預期接收路由參數的輸入，請將路由引數列在其他依賴之後。例如，如果您的路由定義如下：

```php
use App\Http\Controllers\UserController;

Route::put('/user/{id}', [UserController::class, 'update']);
```

您仍然可以將控制器方法定義如下，以型別提示宣告 `Illuminate\Http\Request` 並存取您的 `id` 參數：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Update the given user.
     */
    public function update(Request $request, string $id): RedirectResponse
    {
        // Update the user...

        return redirect('/users');
    }
}
```
