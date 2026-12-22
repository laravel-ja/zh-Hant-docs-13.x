# Laravel Folio

- [簡介](#introduction)
- [安裝](#installation)
    - [頁面路徑／URI](#page-paths-uris)
    - [子網域路由](#subdomain-routing)
- [建立路由](#creating-routes)
    - [巢狀路由](#nested-routes)
    - [索引路由](#index-routes)
- [路由參數](#route-parameters)
- [路由模型繫結](#route-model-binding)
    - [軟刪除的模型](#soft-deleted-models)
- [渲染 Hook](#render-hooks)
- [具名路由](#named-routes)
- [中介層](#middleware)
- [路由快取](#route-caching)

<a name="introduction"></a>
## 簡介

[Laravel Folio](https://github.com/laravel/folio) 是一個功能強大、以頁面為基礎的路由器，旨在簡化 Laravel 應用程式中的路由。透過 Laravel Folio，產生路由就像在應用程式的 `resources/views/pages` 目錄中建立 Blade 範本一樣輕鬆。

例如，若要建立可在 `/greeting` URL 存取的頁面，只需在應用程式的 `resources/views/pages` 目錄中建立 `greeting.blade.php` 檔案：

```blade
<div>
    Hello World
</div>
```

<a name="installation"></a>
## 安裝

若要開始使用，請使用 Composer 套件管理員將 Folio 安裝到您的專案中：

```shell
composer require laravel/folio
```

安裝 Folio 之後，您可以執行 `folio:install` Artisan 指令，這會將 Folio 的服務提供者安裝到您的應用程式中。此服務提供者會註冊 Folio 用來搜尋路由／頁面的目錄：

```shell
php artisan folio:install
```

<a name="page-paths-uris"></a>
### 頁面路徑／URI

根據預設，Folio 會從應用程式的 `resources/views/pages` 目錄提供頁面，但您可以在 Folio 服務提供者的 `boot` 方法中自訂這些目錄。

例如，有時您可能會希望在同一個 Laravel 應用程式中指定多個 Folio 路徑。您可能希望為應用程式的「admin」區域設定一個獨立的 Folio 頁面目錄，而應用程式的其他頁面則使用另一個目錄。

您可以透過 `Folio::path` 與 `Folio::uri` 方法來完成。`path` 方法會註冊一個目錄，Folio 為傳入的 HTTP 請求進行路由時會掃描該目錄中的頁面；而 `uri` 方法則指定該頁面目錄的「基礎 URI」：

```php
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages/guest'))->uri('/');

Folio::path(resource_path('views/pages/admin'))
    ->uri('/admin')
    ->middleware([
        '*' => [
            'auth',
            'verified',

            // ...
        ],
    ]);
```

<a name="subdomain-routing"></a>
### 子網域路由

您也可以根據傳入請求的子網域來路由至頁面。例如，您可能希望將來自 `admin.example.com` 的請求路由至與其他 Folio 頁面不同的頁面目錄。您可以在叫用 `Folio::path` 方法之後叫用 `domain` 方法來完成：

```php
use Laravel\Folio\Folio;

Folio::domain('admin.example.com')
    ->path(resource_path('views/pages/admin'));
```

`domain` 方法也允許您將網域或子網域的部分擷取為參數。這些參數會注入到您的頁面範本中：

```php
use Laravel\Folio\Folio;

Folio::domain('{account}.example.com')
    ->path(resource_path('views/pages/admin'));
```

<a name="creating-routes"></a>
## 建立路由

您可以將 Blade 範本放置在任一 Folio 掛載的目錄中，以建立 Folio 路由。根據預設，Folio 會掛載 `resources/views/pages` 目錄，但您可以在 Folio 服務提供者的 `boot` 方法中自訂這些目錄。

將 Blade 範本放置到 Folio 掛載的目錄後，您就可以立即透過瀏覽器存取它。例如，放置在 `pages/schedule.blade.php` 的頁面可以在瀏覽器中透過 `http://example.com/schedule` 存取。

若要快速檢視所有 Folio 頁面／路由的清單，您可以叫用 `folio:list` Artisan 指令：

```shell
php artisan folio:list
```

<a name="nested-routes"></a>
### 巢狀路由

您可以在 Folio 的其中一個目錄中建立一或多個目錄來建立巢狀路由。例如，若要建立可透過 `/user/profile` 存取的頁面，請在 `pages/user` 目錄中建立 `profile.blade.php` 範本：

```shell
php artisan folio:page user/profile

# pages/user/profile.blade.php → /user/profile
```

<a name="index-routes"></a>
### 索引路由

有時候，您可能希望將指定頁面設為目錄的「索引」。只要將 `index.blade.php` 範本放置在 Folio 目錄中，對該目錄根路徑的任何請求都會路由到該頁面：

```shell
php artisan folio:page index
# pages/index.blade.php → /

php artisan folio:page users/index
# pages/users/index.blade.php → /users
```

<a name="route-parameters"></a>
## 路由參數

您經常會需要將傳入請求 URL 的區段注入到頁面中，以便與它們互動。例如，您可能需要存取正在顯示其個人檔案的使用者的「ID」。為達成此目的，您可以將頁面檔案名的某個區段括在方括號中：

```shell
php artisan folio:page "users/[id]"

# pages/users/[id].blade.php → /users/1
```

擷取的區段可以在 Blade 範本中作為變數存取：

```html
<div>
    User {{ $id }}
</div>
```

若要擷取多個區段，您可以在被括住的區段前加上三個點 `...`：

```shell
php artisan folio:page "users/[...ids]"

# pages/users/[...ids].blade.php → /users/1/2/3
```

擷取多個區段時，擷取的區段會以陣列的形式注入到頁面中：

```html
<ul>
    @foreach ($ids as $id)
        <li>User {{ $id }}</li>
    @endforeach
</ul>
```

<a name="route-model-binding"></a>
## 路由模型繫結

如果頁面範本檔案名中的萬用字元區段對應應用程式的其中一個 Eloquent 模型，Folio 會自動利用 Laravel 的路由模型繫結功能，並嘗試將解析後的模型執行個體注入到您的頁面中：

```shell
php artisan folio:page "users/[User]"

# pages/users/[User].blade.php → /users/1
```

擷取的模型可以在 Blade 範本中作為變數存取。模型的變數名稱會被轉換為「camel case」：

```html
<div>
    User {{ $user->id }}
</div>
```

#### 自訂鍵

有時候，您可能希望使用 `id` 以外的欄位來解析繫結的 Eloquent 模型。若要這麼做，您可以在頁面的檔案名中指定該欄位。例如，檔案名為 `[Post:slug].blade.php` 的頁面會嘗試透過 `slug` 欄位而非 `id` 欄位來解析繫結的模型。

在 Windows 上，您應使用 `-` 來分隔模型名稱與鍵：`[Post-slug].blade.php`。

#### 模型位置

根據預設，Folio 會在應用程式的 `app/Models` 目錄中搜尋您的模型。不過，如有需要，您可以在範本的檔案名中指定完整限定的模型類別名稱：

```shell
php artisan folio:page "users/[.App.Models.User]"

# pages/users/[.App.Models.User].blade.php → /users/1
```

<a name="soft-deleted-models"></a>
### 軟刪除的模型

根據預設，解析隱式模型繫結時不會擷取已被軟刪除的模型。不過，如果您願意，可以在頁面的範本中叫用 `withTrashed` 函式，指示 Folio 擷取軟刪除的模型：

```php
<?php

use function Laravel\Folio\{withTrashed};

withTrashed();

?>

<div>
    User {{ $user->id }}
</div>
```

<a name="render-hooks"></a>
## 渲染 Hook

根據預設，Folio 會傳回頁面 Blade 範本的內容，作為對傳入請求的回應。不過，您可以透過在頁面的範本中叫用 `render` 函式來自訂回應。

`render` 函式接受一個閉包，該閉包會接收 Folio 正在渲染的 `View` 執行個體，讓您可以將額外資料新增到視圖，或自訂整個回應。除了接收 `View` 執行個體之外，任何額外的路由參數或模型繫結也會提供給 `render` 閉包：

```php
<?php

use App\Models\Post;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\View;

use function Laravel\Folio\render;

render(function (View $view, Post $post) {
    if (! Auth::user()->can('view', $post)) {
        return response('Unauthorized', 403);
    }

    return $view->with('photos', $post->author->photos);
}); ?>

<div>
    {{ $post->content }}
</div>

<div>
    This author has also taken {{ count($photos) }} photos.
</div>
```

<a name="named-routes"></a>
## 具名路由

您可以使用 `name` 函式為指定頁面的路由指定名稱：

```php
<?php

use function Laravel\Folio\name;

name('users.index');
```

就像 Laravel 的具名路由一樣，您可以使用 `route` 函式為已指派名稱的 Folio 頁面產生 URL：

```blade
<a href="{{ route('users.index') }}">
    All Users
</a>
```

如果頁面有參數，您只需將其值傳遞給 `route` 函式：

```php
route('users.show', ['user' => $user]);
```

<a name="middleware"></a>
## 中介層

您可以在頁面的範本中叫用 `middleware` 函式，將中介層套用到特定頁面：

```php
<?php

use function Laravel\Folio\{middleware};

middleware(['auth', 'verified']);

?>

<div>
    Dashboard
</div>
```

或者，若要將中介層指派給一組頁面，您可以在叫用 `Folio::path` 方法之後串接 `middleware` 方法。

若要指定中介層應套用到哪些頁面，中介層陣列可以使用其應套用頁面的對應 URL 模式作為鍵。`*` 字元可作為萬用字元使用：

```php
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages'))->middleware([
    'admin/*' => [
        'auth',
        'verified',

        // ...
    ],
]);
```

您可以在中介層陣列中包含閉包，以定義內嵌的匿名中介層：

```php
use Closure;
use Illuminate\Http\Request;
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages'))->middleware([
    'admin/*' => [
        'auth',
        'verified',

        function (Request $request, Closure $next) {
            // ...

            return $next($request);
        },
    ],
]);
```

<a name="route-caching"></a>
## 路由快取

使用 Folio 時，您應該始終善用 [Laravel 的路由快取功能](/docs/{{version}}/routing#route-caching)。Folio 會監聽 `route:cache` Artisan 指令，以確保 Folio 頁面定義與路由名稱正確快取，達到最佳效能。
