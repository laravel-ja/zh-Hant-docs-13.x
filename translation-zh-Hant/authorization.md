# 授權

- [簡介](#introduction)
- [閘道](#gates)
    - [撰寫閘道](#writing-gates)
    - [授權動作](#authorizing-actions-via-gates)
    - [閘道回應](#gate-responses)
    - [攔截閘道檢查](#intercepting-gate-checks)
    - [內嵌授權](#inline-authorization)
- [建立原則](#creating-policies)
    - [產生原則](#generating-policies)
    - [註冊原則](#registering-policies)
- [撰寫原則](#writing-policies)
    - [原則方法](#policy-methods)
    - [原則回應](#policy-responses)
    - [不需要模型的方法](#methods-without-models)
    - [訪客使用者](#guest-users)
    - [原則篩選器](#policy-filters)
- [使用原則授權動作](#authorizing-actions-using-policies)
    - [透過使用者模型](#via-the-user-model)
    - [透過 Gate 門面](#via-the-gate-facade)
    - [透過中介層](#via-middleware)
    - [透過 Blade 範本](#via-blade-templates)
    - [提供額外情境](#supplying-additional-context)
- [授權與 Inertia](#authorization-and-inertia)

<a name="introduction"></a>
## 簡介

除了提供內建的[身分驗證](/docs/{{version}}/authentication)服務之外，Laravel 也提供了簡單的方式來授權使用者針對指定資源執行的動作。例如，即使使用者已通過身分驗證，他們仍可能未獲授權更新或刪除應用程式所管理的某些 Eloquent 模型或資料庫記錄。Laravel 的授權功能提供了簡單且有組織的方式來管理這類授權檢查。

Laravel 提供兩種主要的動作授權方式：[閘道](#gates)與[原則](#creating-policies)。您可以將閘道與原則想成路由與控制器。閘道提供簡單、以閉包為基礎的授權方式，而原則就像控制器一樣，會將邏輯依特定模型或資源分組。在本說明文件中，我們會先探討閘道，再檢視原則。

在建立應用程式時，您不需要在只使用閘道或只使用原則之間做出選擇。大多數應用程式很可能會同時包含閘道與原則的混合使用，這完全沒有問題！閘道最適用於與任何模型或資源無關的動作，例如檢視管理員儀表板。相對地，當您想要授權針對特定模型或資源的動作時，就應該使用原則。

<a name="gates"></a>
## 閘道

<a name="writing-gates"></a>
### 撰寫閘道

> [!WARNING]
> 閘道是學習 Laravel 授權功能基礎知識的絕佳方式；不過，在建立穩固的 Laravel 應用程式時，您應該考慮使用[原則](#creating-policies)來組織您的授權規則。

閘道只是用來判斷使用者是否獲授權執行指定動作的閉包。通常，閘道會定義在 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中，並使用 `Gate` 門面。閘道一律會以使用者執行個體作為第一個引數，並可選擇性地接收其他引數，例如相關的 Eloquent 模型。

在此範例中，我們會定義一個閘道，用來判斷使用者是否可以更新指定的 `App\Models\Post` 模型。此閘道會比較使用者的 `id` 與建立該文章之使用者的 `user_id` 來完成這項判斷：

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Support\Facades\Gate;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Gate::define('update-post', function (User $user, Post $post) {
        return $user->id === $post->user_id;
    });
}
```

與控制器類似，閘道也可以使用類別回呼陣列來定義：

```php
use App\Policies\PostPolicy;
use Illuminate\Support\Facades\Gate;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Gate::define('update-post', [PostPolicy::class, 'update']);
}
```

<a name="authorizing-actions-via-gates"></a>
### 授權動作

若要使用閘道授權動作，您應該使用 `Gate` 門面提供的 `allows` 或 `denies` 方法。請注意，您不需要將目前通過身分驗證的使用者傳遞給這些方法。Laravel 會自動負責將使用者傳入閘道閉包。典型的做法是在應用程式的控制器中，於執行需要授權的動作之前呼叫閘道授權方法：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class PostController extends Controller
{
    /**
     * Update the given post.
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        if (! Gate::allows('update-post', $post)) {
            abort(403);
        }

        // Update the post...

        return redirect('/posts');
    }
}
```

如果您想要判斷目前通過身分驗證之使用者以外的其他使用者是否獲授權執行某個動作，您可以使用 `Gate` 門面上的 `forUser` 方法：

```php
if (Gate::forUser($user)->allows('update-post', $post)) {
    // The user can update the post...
}

if (Gate::forUser($user)->denies('update-post', $post)) {
    // The user can't update the post...
}
```

您可以使用 `any` 或 `none` 方法一次授權多個動作：

```php
if (Gate::any(['update-post', 'delete-post'], $post)) {
    // The user can update or delete the post...
}

if (Gate::none(['update-post', 'delete-post'], $post)) {
    // The user can't update or delete the post...
}
```

<a name="authorizing-or-throwing-exceptions"></a>
#### 授權或擲出例外

如果您想要嘗試授權某個動作，並在使用者不允許執行指定動作時自動擲出 `Illuminate\Auth\Access\AuthorizationException`，您可以使用 `Gate` 門面的 `authorize` 方法。`AuthorizationException` 的執行個體會由 Laravel 自動轉換為 403 HTTP 回應：

```php
Gate::authorize('update-post', $post);

// The action is authorized...
```

<a name="gates-supplying-additional-context"></a>
#### 提供額外情境

用於授權能力的閘道方法（`allows`、`denies`、`check`、`any`、`none`、`authorize`、`can`、`cannot`）以及授權 [Blade 指令](#via-blade-templates)（`@can`、`@cannot`、`@canany`）可以接收陣列作為第二個引數。這些陣列元素會作為參數傳遞給閘道閉包，並可在做出授權決定時用於提供額外情境：

```php
use App\Models\Category;
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::define('create-post', function (User $user, Category $category, bool $pinned) {
    if (! $user->canPublishToGroup($category->group)) {
        return false;
    } elseif ($pinned && ! $user->canPinPosts()) {
        return false;
    }

    return true;
});

if (Gate::check('create-post', [$category, $pinned])) {
    // The user can create the post...
}
```

<a name="gate-responses"></a>
### 閘道回應

到目前為止，我們只探討了傳回簡單布林值的閘道。然而，有時您可能希望傳回更詳細的回應，包括錯誤訊息。若要這麼做，您可以從閘道傳回 `Illuminate\Auth\Access\Response`：

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::deny('You must be an administrator.');
});
```

即使您從閘道傳回授權回應，`Gate::allows` 方法仍然會傳回簡單的布林值；不過，您可以使用 `Gate::inspect` 方法來取得閘道傳回的完整授權回應：

```php
$response = Gate::inspect('edit-settings');

if ($response->allowed()) {
    // The action is authorized...
} else {
    echo $response->message();
}
```

使用 `Gate::authorize` 方法時，若動作未獲授權，該方法會擲出 `AuthorizationException`，而授權回應所提供的錯誤訊息將會傳播至 HTTP 回應：

```php
Gate::authorize('edit-settings');

// The action is authorized...
```

<a name="customizing-gate-response-status"></a>
#### 自訂 HTTP 回應狀態

當動作透過閘道遭到拒絕時，會傳回 `403` HTTP 回應；不過，有時傳回其他 HTTP 狀態碼會很有用。您可以使用 `Illuminate\Auth\Access\Response` 類別上的 `denyWithStatus` 靜態建構子自訂授權檢查失敗時傳回的 HTTP 狀態碼：

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::denyWithStatus(404);
});
```

由於透過 `404` 回應隱藏資源是網頁應用程式非常常見的模式，因此提供了 `denyAsNotFound` 方法以方便使用：

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::denyAsNotFound();
});
```

<a name="intercepting-gate-checks"></a>
### 攔截閘道檢查

有時，您可能希望授予特定使用者所有能力。您可以使用 `before` 方法來定義一個會在所有其他授權檢查之前執行的閉包：

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::before(function (User $user, string $ability) {
    if ($user->isAdministrator()) {
        return true;
    }
});
```

若 `before` 閉包傳回非 null 的結果，該結果就會被視為授權檢查的結果。

您可以使用 `after` 方法來定義一個會在所有其他授權檢查之後執行的閉包：

```php
use App\Models\User;

Gate::after(function (User $user, string $ability, bool|null $result, mixed $arguments) {
    if ($user->isAdministrator()) {
        return true;
    }
});
```

除非閘道或原則傳回 `null`，否則 `after` 閉包傳回的值不會覆寫授權檢查的結果。

<a name="inline-authorization"></a>
### 內嵌授權

偶爾，您可能希望在不撰寫對應動作的專用閘道的情況下，判斷目前通過身分驗證的使用者是否獲授權執行指定動作。Laravel 允許您透過 `Gate::allowIf` 與 `Gate::denyIf` 方法來執行這類「內嵌」授權檢查。內嵌授權不會執行任何已定義的[「before」或「after」授權 hook](#intercepting-gate-checks)：

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::allowIf(fn (User $user) => $user->isAdministrator());

Gate::denyIf(fn (User $user) => $user->banned());
```

如果動作未獲授權，或目前沒有通過身分驗證的使用者，Laravel 會自動擲出 `Illuminate\Auth\Access\AuthorizationException` 例外。`AuthorizationException` 的執行個體會由 Laravel 的例外處理常式自動轉換為 403 HTTP 回應。

<a name="creating-policies"></a>
## 建立原則

<a name="generating-policies"></a>
### 產生原則

原則是將授權邏輯圍繞特定模型或資源組織起來的類別。例如，如果您的應用程式是一個部落格，您可能會有一個 `App\Models\Post` 模型，以及對應的 `App\Policies\PostPolicy` 來授權建立或更新文章等使用者動作。

您可以使用 `make:policy` Artisan 指令來產生原則。產生的原則會放在 `app/Policies` 目錄中。如果您的應用程式沒有此目錄，Laravel 會為您建立它：

```shell
php artisan make:policy PostPolicy
```

`make:policy` 指令會產生空白的原則類別。如果您想要產生的類別包含與檢視、建立、更新及刪除資源相關的範例原則方法，您可以在執行指令時提供 `--model` 選項：

```shell
php artisan make:policy PostPolicy --model=Post
```

<a name="registering-policies"></a>
### 註冊原則

<a name="policy-discovery"></a>
#### 原則探索

依照預設，只要模型與原則遵循 Laravel 的標準命名慣例，Laravel 就會自動探索原則。具體而言，原則必須位於包含您模型的目錄或其上層目錄中的 `Policies` 目錄。因此，舉例來說，模型可以放在 `app/Models` 目錄中，而原則可以放在 `app/Policies` 目錄中。在這種情況下，Laravel 會先檢查 `app/Models/Policies`，再檢查 `app/Policies` 中的原則。此外，原則名稱必須與模型名稱相符，並帶有 `Policy` 後綴。因此，`User` 模型會對應到 `UserPolicy` 原則類別。

如果您想要定義自己的原則探索邏輯，您可以使用 `Gate::guessPolicyNamesUsing` 方法來註冊自訂的原則探索回呼。通常，此方法應該從應用程式的 `AppServiceProvider` 的 `boot` 方法中呼叫：

```php
use Illuminate\Support\Facades\Gate;

Gate::guessPolicyNamesUsing(function (string $modelClass) {
    // Return the name of the policy class for the given model...
});
```

<a name="manually-registering-policies"></a>
#### 手動註冊原則

使用 `Gate` 門面，您可以在應用程式的 `AppServiceProvider` 的 `boot` 方法中手動註冊原則及其對應的模型：

```php
use App\Models\Order;
use App\Policies\OrderPolicy;
use Illuminate\Support\Facades\Gate;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Gate::policy(Order::class, OrderPolicy::class);
}
```

或者，您可以將 `UsePolicy` 屬性放在模型類別上，以告知 Laravel 該模型對應的原則：

```php
<?php

namespace App\Models;

use App\Policies\OrderPolicy;
use Illuminate\Database\Eloquent\Attributes\UsePolicy;
use Illuminate\Database\Eloquent\Model;

#[UsePolicy(OrderPolicy::class)]
class Order extends Model
{
    //
}
```

<a name="writing-policies"></a>
## 撰寫原則

<a name="policy-methods"></a>
### 原則方法

原則類別註冊完成後，您可以為它所授權的每個動作新增方法。例如，讓我們在 `PostPolicy` 上定義一個 `update` 方法，用來判斷指定的 `App\Models\User` 是否可以更新指定的 `App\Models\Post` 執行個體。

`update` 方法會接收 `User` 與 `Post` 執行個體作為其引數，並應傳回 `true` 或 `false`，表示使用者是否獲授權更新指定的 `Post`。因此，在此範例中，我們會驗證使用者的 `id` 是否與文章上的 `user_id` 相符：

```php
<?php

namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    /**
     * Determine if the given post can be updated by the user.
     */
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->user_id;
    }
}
```

您可以視原則所授權的各種動作需要，繼續在原則上定義其他方法。例如，您可能會定義 `view` 或 `delete` 方法來授權各種與 `Post` 相關的動作，但請記住，您可以自由地為原則方法取任何您喜歡的名稱。

如果您在透過 Artisan 主控台產生原則時使用了 `--model` 選項，該原則就會包含 `viewAny`、`view`、`create`、`update`、`delete`、`restore` 與 `forceDelete` 動作的方法。

> [!NOTE]
> 所有原則都會透過 Laravel [服務容器](/docs/{{version}}/container)解析，讓您可以在原則的建構子中對任何所需的相依性進行型別提示，以便自動注入它們。

<a name="policy-responses"></a>
### 原則回應

到目前為止，我們只探討了傳回簡單布林值的原則方法。然而，有時您可能希望傳回更詳細的回應，包括錯誤訊息。若要這麼做，您可以從原則方法傳回 `Illuminate\Auth\Access\Response` 執行個體：

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determine if the given post can be updated by the user.
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::deny('You do not own this post.');
}
```

當您從原則傳回授權回應時，`Gate::allows` 方法仍然會傳回簡單的布林值；不過，您可以使用 `Gate::inspect` 方法來取得閘道傳回的完整授權回應：

```php
use Illuminate\Support\Facades\Gate;

$response = Gate::inspect('update', $post);

if ($response->allowed()) {
    // The action is authorized...
} else {
    echo $response->message();
}
```

使用 `Gate::authorize` 方法時，若動作未獲授權，該方法會擲出 `AuthorizationException`，而授權回應所提供的錯誤訊息將會傳播至 HTTP 回應：

```php
Gate::authorize('update', $post);

// The action is authorized...
```

<a name="customizing-policy-response-status"></a>
#### 自訂 HTTP 回應狀態

當動作透過原則方法遭到拒絕時，會傳回 `403` HTTP 回應；不過，有時傳回其他 HTTP 狀態碼會很有用。您可以使用 `Illuminate\Auth\Access\Response` 類別上的 `denyWithStatus` 靜態建構子自訂授權檢查失敗時傳回的 HTTP 狀態碼：

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determine if the given post can be updated by the user.
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::denyWithStatus(404);
}
```

由於透過 `404` 回應隱藏資源是網頁應用程式非常常見的模式，因此提供了 `denyAsNotFound` 方法以方便使用：

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determine if the given post can be updated by the user.
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::denyAsNotFound();
}
```

<a name="methods-without-models"></a>
### 不需要模型的方法

有些原則方法只會接收目前通過身分驗證之使用者的執行個體。這種情況在授權 `create` 動作時最為常見。例如，如果您正在建立部落格，您可能希望判斷使用者是否獲授權建立任何文章。在這些情況下，您的原則方法應該只預期接收使用者執行個體：

```php
/**
 * Determine if the given user can create posts.
 */
public function create(User $user): bool
{
    return $user->role == 'writer';
}
```

<a name="guest-users"></a>
### 訪客使用者

依照預設，如果傳入的 HTTP 請求並非由通過身分驗證的使用者所發起，所有閘道與原則都會自動傳回 `false`。然而，您可以透過宣告「選用」的型別提示，或為使用者引數的定義提供 `null` 預設值，來讓這些授權檢查傳遞至您的閘道與原則：

```php
<?php

namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    /**
     * Determine if the given post can be updated by the user.
     */
    public function update(?User $user, Post $post): bool
    {
        return $user?->id === $post->user_id;
    }
}
```

<a name="policy-filters"></a>
### 原則篩選器

對於特定使用者，您可能希望授權指定原則內的所有動作。若要達成這一點，請在原則上定義 `before` 方法。`before` 方法會在原則上的任何其他方法之前執行，讓您有機會在實際呼叫預定的原則方法之前授權該動作。此功能最常用於授權應用程式管理員執行任何動作：

```php
use App\Models\User;

/**
 * Perform pre-authorization checks.
 */
public function before(User $user, string $ability): bool|null
{
    if ($user->isAdministrator()) {
        return true;
    }

    return null;
}
```

如果您想要拒絕特定類型使用者的所有授權檢查，則可以從 `before` 方法傳回 `false`。如果傳回 `null`，授權檢查就會繼續交由原則方法處理。

> [!WARNING]
> 如果原則類別不包含名稱與所檢查之能力名稱相符的方法，該原則類別的 `before` 方法就不會被呼叫。

<a name="authorizing-actions-using-policies"></a>
## 使用原則授權動作

<a name="via-the-user-model"></a>
### 透過使用者模型

您的 Laravel 應用程式所包含的 `App\Models\User` 模型包含兩個有助於授權動作的方法：`can` 與 `cannot`。`can` 與 `cannot` 方法會接收您希望授權的動作名稱以及相關的模型。例如，讓我們判斷使用者是否獲授權更新指定的 `App\Models\Post` 模型。通常，這會在控制器方法中完成：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PostController extends Controller
{
    /**
     * Update the given post.
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        if ($request->user()->cannot('update', $post)) {
            abort(403);
        }

        // Update the post...

        return redirect('/posts');
    }
}
```

如果指定的模型已[註冊原則](#registering-policies)，`can` 方法會自動呼叫適當的原則並傳回布林結果。如果模型沒有註冊原則，`can` 方法會嘗試呼叫與指定動作名稱相符、以閉包為基礎的閘道。

<a name="user-model-actions-that-dont-require-models"></a>
#### 不需要模型的動作

請記住，有些動作可能對應到像 `create` 這樣不需要模型執行個體的原則方法。在這些情況下，您可以將類別名稱傳遞給 `can` 方法。類別名稱將用來判斷授權該動作時要使用哪個原則：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PostController extends Controller
{
    /**
     * Create a post.
     */
    public function store(Request $request): RedirectResponse
    {
        if ($request->user()->cannot('create', Post::class)) {
            abort(403);
        }

        // Create the post...

        return redirect('/posts');
    }
}
```

<a name="via-the-gate-facade"></a>
### 透過 `Gate` 門面

除了提供給 `App\Models\User` 模型的有用方法之外，您一律可以透過 `Gate` 門面的 `authorize` 方法來授權動作。

與 `can` 方法類似，此方法接受您希望授權的動作名稱以及相關的模型。如果動作未獲授權，`authorize` 方法會擲出 `Illuminate\Auth\Access\AuthorizationException` 例外，Laravel 的例外處理常式會自動將其轉換為具有 403 狀態碼的 HTTP 回應：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class PostController extends Controller
{
    /**
     * Update the given blog post.
     *
     * @throws \Illuminate\Auth\Access\AuthorizationException
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        Gate::authorize('update', $post);

        // The current user can update the blog post...

        return redirect('/posts');
    }
}
```

<a name="controller-actions-that-dont-require-models"></a>
#### 不需要模型的動作

如前所述，有些像 `create` 的原則方法不需要模型執行個體。在這些情況下，您應該將類別名稱傳遞給 `authorize` 方法。類別名稱將用來判斷授權該動作時要使用哪個原則：

```php
use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

/**
 * Create a new blog post.
 *
 * @throws \Illuminate\Auth\Access\AuthorizationException
 */
public function create(Request $request): RedirectResponse
{
    Gate::authorize('create', Post::class);

    // The current user can create blog posts...

    return redirect('/posts');
}
```

<a name="via-middleware"></a>
### 透過中介層

Laravel 包含一個中介層，可以在傳入的請求到達您的路由或控制器之前先授權動作。依照預設，`Illuminate\Auth\Middleware\Authorize` 中介層可以透過 Laravel 自動註冊的 `can` [中介層別名](/docs/{{version}}/middleware#middleware-aliases)附加到路由上。讓我們探討一個使用 `can` 中介層來授權使用者可以更新文章的範例：

```php
use App\Models\Post;

Route::put('/post/{post}', function (Post $post) {
    // The current user may update the post...
})->middleware('can:update,post');
```

在此範例中，我們傳遞兩個引數給 `can` 中介層。第一個是我們希望授權的動作名稱，第二個是我們希望傳遞給原則方法的路由參數。在此情況下，由於我們使用[隱式模型繫結](/docs/{{version}}/routing#implicit-binding)，`App\Models\Post` 模型會傳遞給原則方法。如果使用者未獲授權執行指定動作，中介層會傳回具有 403 狀態碼的 HTTP 回應。

為了方便起見，您也可以使用 `can` 方法將 `can` 中介層附加到路由上：

```php
use App\Models\Post;

Route::put('/post/{post}', function (Post $post) {
    // The current user may update the post...
})->can('update', 'post');
```

如果您使用[控制器中介層屬性](/docs/{{version}}/controllers#middleware-attributes)，您可以透過 `Authorize` 屬性來套用 `can` 中介層：

```php
use Illuminate\Routing\Attributes\Controllers\Authorize;

#[Authorize('update', 'post')]
public function update(Post $post)
{
    // The current user may update the post...
}
```

<a name="middleware-actions-that-dont-require-models"></a>
#### 不需要模型的動作

同樣地，有些像 `create` 的原則方法不需要模型執行個體。在這些情況下，您可以將類別名稱傳遞給中介層。類別名稱將用來判斷授權該動作時要使用哪個原則：

```php
Route::post('/post', function () {
    // The current user may create posts...
})->middleware('can:create,App\Models\Post');
```

在字串中介層定義中指定完整的類別名稱可能會變得相當繁瑣。因此，您可以選擇使用 `can` 方法將 `can` 中介層附加到您的路由上：

```php
use App\Models\Post;

Route::post('/post', function () {
    // The current user may create posts...
})->can('create', Post::class);
```

<a name="via-blade-templates"></a>
### 透過 Blade 範本

撰寫 Blade 範本時，您可能希望僅在使用者獲授權執行指定動作時顯示頁面的一部分。例如，您可能希望僅在使用者確實可以更新該文章時顯示部落格文章的更新表單。在這種情況下，您可以使用 `@can` 與 `@cannot` 指令：

```blade
@can('update', $post)
    <!-- The current user can update the post... -->
@elsecan('create', App\Models\Post::class)
    <!-- The current user can create new posts... -->
@else
    <!-- ... -->
@endcan

@cannot('update', $post)
    <!-- The current user cannot update the post... -->
@elsecannot('create', App\Models\Post::class)
    <!-- The current user cannot create new posts... -->
@endcannot
```

這些指令是撰寫 `@if` 與 `@unless` 陳述式的便利捷徑。上述的 `@can` 與 `@cannot` 陳述式等同於下列陳述式：

```blade
@if (Auth::user()->can('update', $post))
    <!-- The current user can update the post... -->
@endif

@unless (Auth::user()->can('update', $post))
    <!-- The current user cannot update the post... -->
@endunless
```

您也可以判斷使用者是否獲授權執行指定動作陣列中的任何動作。若要達成這一點，請使用 `@canany` 指令：

```blade
@canany(['update', 'view', 'delete'], $post)
    <!-- The current user can update, view, or delete the post... -->
@elsecanany(['create'], \App\Models\Post::class)
    <!-- The current user can create a post... -->
@endcanany
```

<a name="blade-actions-that-dont-require-models"></a>
#### 不需要模型的動作

與大多數其他授權方法類似，如果動作不需要模型執行個體，您可以將類別名稱傳遞給 `@can` 與 `@cannot` 指令：

```blade
@can('create', App\Models\Post::class)
    <!-- The current user can create posts... -->
@endcan

@cannot('create', App\Models\Post::class)
    <!-- The current user can't create posts... -->
@endcannot
```

<a name="supplying-additional-context"></a>
### 提供額外情境

使用原則授權動作時，您可以將陣列作為第二個引數傳遞給各種授權函式與輔助函式。陣列中的第一個元素將用來判斷應該叫用哪個原則，而陣列中其餘的元素則會作為參數傳遞給原則方法，並可在做出授權決定時用於提供額外情境。例如，請考慮下列包含額外 `$category` 參數的 `PostPolicy` 方法定義：

```php
/**
 * Determine if the given post can be updated by the user.
 */
public function update(User $user, Post $post, int $category): bool
{
    return $user->id === $post->user_id &&
           $user->canUpdateCategory($category);
}
```

當嘗試判斷通過身分驗證的使用者是否可以更新指定文章時，我們可以像這樣叫用此原則方法：

```php
/**
 * Update the given blog post.
 *
 * @throws \Illuminate\Auth\Access\AuthorizationException
 */
public function update(Request $request, Post $post): RedirectResponse
{
    Gate::authorize('update', [$post, $request->category]);

    // The current user can update the blog post...

    return redirect('/posts');
}
```

<a name="authorization-and-inertia"></a>
## 授權與 Inertia

雖然授權一律必須在伺服器端處理，但為前端應用程式提供授權資料通常會很方便，以便正確渲染應用程式的 UI。Laravel 並未定義將授權資訊提供給由 Inertia 驅動的前端的必要慣例。

不過，如果您使用 Laravel 其中一個以 Inertia 為基礎的[入門套件](/docs/{{version}}/starter-kits)，您的應用程式已經包含 `HandleInertiaRequests` 中介層。在此中介層的 `share` 方法中，您可以傳回將提供給應用程式中所有 Inertia 頁面的共用資料。這些共用資料可以作為定義使用者授權資訊的便利位置：

```php
<?php

namespace App\Http\Middleware;

use App\Models\Post;
use Illuminate\Http\Request;
use Inertia\Middleware;

class HandleInertiaRequests extends Middleware
{
    // ...

    /**
     * Define the props that are shared by default.
     *
     * @return array<string, mixed>
     */
    public function share(Request $request)
    {
        return [
            ...parent::share($request),
            'auth' => [
                'user' => $request->user(),
                'permissions' => [
                    'post' => [
                        'create' => $request->user()->can('create', Post::class),
                    ],
                ],
            ],
        ];
    }
}
```
