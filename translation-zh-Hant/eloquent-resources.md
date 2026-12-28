# Eloquent：API 資源

- [簡介](#introduction)
- [產生資源](#generating-resources)
- [概念概覽](#concept-overview)
    - [資源集合](#resource-collections)
- [撰寫資源](#writing-resources)
    - [資料包裝](#data-wrapping)
    - [分頁](#pagination)
    - [條件式屬性](#conditional-attributes)
    - [條件式關聯](#conditional-relationships)
    - [新增中繼資料](#adding-meta-data)
- [JSON:API 資源](#jsonapi-resources)
    - [產生 JSON:API 資源](#generating-jsonapi-resources)
    - [定義屬性](#defining-jsonapi-attributes)
    - [定義關聯](#defining-jsonapi-relationships)
    - [資源類型與 ID](#jsonapi-resource-type-and-id)
    - [稀疏欄位集與包含](#jsonapi-sparse-fieldsets-and-includes)
    - [連結與中繼資料](#jsonapi-links-and-meta)
- [資源回應](#resource-responses)

<a name="introduction"></a>
## 簡介

建立 API 時，您可能需要一個位於 Eloquent 模型與實際傳回給應用程式使用者的 JSON 回應之間的轉換層。例如，您可能希望只對部分使用者顯示特定屬性，而不對其他使用者顯示；或者您可能希望一律在模型的 JSON 表示中包含特定關聯。Eloquent 的資源類別可讓您以具表達力且輕鬆的方式，將模型與模型集合轉換為 JSON。

當然，您隨時可以使用模型的 `toJson` 方法將 Eloquent 模型或集合轉換為 JSON；然而，Eloquent 資源針對模型及其關聯的 JSON 序列化，提供了更精細且更穩健的控制。

<a name="generating-resources"></a>
## 產生資源

若要產生資源類別，您可以使用 `make:resource` Artisan 指令。根據預設，資源會放在應用程式的 `app/Http/Resources` 目錄中。資源會繼承 `Illuminate\Http\Resources\Json\JsonResource` 類別：

```shell
php artisan make:resource UserResource
```

<a name="generating-resource-collections"></a>
#### 資源集合

除了產生轉換個別模型的資源之外，您也可以產生負責轉換模型集合的資源。這可讓您的 JSON 回應包含與特定資源之整個集合相關的連結和其他中繼資訊。

若要建立資源集合，在建立資源時應使用 `--collection` 旗標。或者，在資源名稱中包含 `Collection` 一字，Laravel 就會建立集合資源。集合資源會繼承 `Illuminate\Http\Resources\Json\ResourceCollection` 類別：

```shell
php artisan make:resource User --collection

php artisan make:resource UserCollection
```

<a name="concept-overview"></a>
## 概念概覽

> [!NOTE]
> 本節為資源與資源集合的高層次概覽。強烈建議您閱讀本說明文件的其他章節，以更深入瞭解資源所提供的自訂能力與強大功能。

在深入探討撰寫資源時所有可用選項之前，讓我們先從高層次的角度看看資源在 Laravel 中是如何使用的。資源類別代表需要轉換為 JSON 結構的單一模型。例如，以下是一個簡單的 `UserResource` 資源類別：

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class UserResource extends JsonResource
{
    /**
     * Transform the resource into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'created_at' => $this->created_at,
            'updated_at' => $this->updated_at,
        ];
    }
}
```

每個資源類別都會定義 `toArray` 方法，該方法傳回的屬性陣列會在資源從路由或控制器方法作為回應傳回時轉換為 JSON。

請注意，我們可以直接從 `$this` 變數存取模型屬性。這是因為資源類別會自動將屬性與方法的存取代理至底層模型，以方便存取。定義資源之後，即可從路由或控制器傳回。資源會透過建構函式接收底層模型執行個體：

```php
use App\Http\Resources\UserResource;
use App\Models\User;

Route::get('/user/{id}', function (string $id) {
    return new UserResource(User::findOrFail($id));
});
```

為了方便起見，您可以使用模型的 `toResource` 方法，它會依框架慣例自動探索模型的底層資源：

```php
return User::findOrFail($id)->toResource();
```

呼叫 `toResource` 方法時，Laravel 會嘗試在距離模型命名空間最近的 `Http\Resources` 命名空間中，尋找符合模型名稱且可能以 `Resource` 為後綴的資源。

如果您的資源類別未遵循此命名慣例，或位於不同的命名空間，您可以使用 `UseResource` 屬性來指定模型的預設資源：

```php
<?php

namespace App\Models;

use App\Http\Resources\CustomUserResource;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Attributes\UseResource;

#[UseResource(CustomUserResource::class)]
class User extends Model
{
    // ...
}
```

或者，您可以將資源類別傳遞給 `toResource` 方法來指定：

```php
return User::findOrFail($id)->toResource(CustomUserResource::class);
```

<a name="resource-collections"></a>
### 資源集合

如果您要傳回資源集合或分頁回應，在路由或控制器中建立資源執行個體時，應使用資源類別提供的 `collection` 方法：

```php
use App\Http\Resources\UserResource;
use App\Models\User;

Route::get('/users', function () {
    return UserResource::collection(User::all());
});
```

或者，為了方便起見，您可以使用 Eloquent 集合的 `toResourceCollection` 方法，它會依框架慣例自動探索模型的底層資源集合：

```php
return User::all()->toResourceCollection();
```

呼叫 `toResourceCollection` 方法時，Laravel 會嘗試在距離模型命名空間最近的 `Http\Resources` 命名空間中，尋找符合模型名稱且以 `Collection` 為後綴的資源集合。

如果您的資源集合類別未遵循此命名慣例，或位於不同的命名空間，您可以使用 `UseResourceCollection` 屬性來指定模型的預設資源集合：

```php
<?php

namespace App\Models;

use App\Http\Resources\CustomUserCollection;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Attributes\UseResourceCollection;

#[UseResourceCollection(CustomUserCollection::class)]
class User extends Model
{
    // ...
}
```

或者，您可以將資源集合類別傳遞給 `toResourceCollection` 方法來指定：

```php
return User::all()->toResourceCollection(CustomUserCollection::class);
```

<a name="custom-resource-collections"></a>
#### 自訂資源集合

根據預設，資源集合不允許新增任何可能需要隨集合傳回的自訂中繼資料。如果您想要自訂資源集合回應，可以建立專屬資源來代表該集合：

```shell
php artisan make:resource UserCollection
```

產生資源集合類別後，您就可以輕鬆定義任何應隨回應包含的中繼資料：

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\ResourceCollection;

class UserCollection extends ResourceCollection
{
    /**
     * Transform the resource collection into an array.
     *
     * @return array<int|string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'data' => $this->collection,
            'links' => [
                'self' => 'link-value',
            ],
        ];
    }
}
```

定義資源集合之後，即可從路由或控制器傳回：

```php
use App\Http\Resources\UserCollection;
use App\Models\User;

Route::get('/users', function () {
    return new UserCollection(User::all());
});
```

或者，為了方便起見，您可以使用 Eloquent 集合的 `toResourceCollection` 方法，它會依框架慣例自動探索模型的底層資源集合：

```php
return User::all()->toResourceCollection();
```

呼叫 `toResourceCollection` 方法時，Laravel 會嘗試在距離模型命名空間最近的 `Http\Resources` 命名空間中，尋找符合模型名稱且以 `Collection` 為後綴的資源集合。

<a name="preserving-collection-keys"></a>
#### 保留集合鍵

從路由傳回資源集合時，Laravel 會重設集合的鍵，使其依數字順序排列。然而，您可以在資源類別上使用 `PreserveKeys` 屬性，指出是否應保留集合的原始鍵：

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Resources\Attributes\PreserveKeys;
use Illuminate\Http\Resources\Json\JsonResource;

#[PreserveKeys]
class UserResource extends JsonResource
{
    // ...
}
```

當 `preserveKeys` 屬性設為 `true` 時，從路由或控制器傳回集合時將保留集合鍵：

```php
use App\Http\Resources\UserResource;
use App\Models\User;

Route::get('/users', function () {
    return UserResource::collection(User::all()->keyBy->id);
});
```

<a name="customizing-the-underlying-resource-class"></a>
#### 自訂底層資源類別

一般而言，資源集合的 `$this->collection` 屬性會自動填入將集合中每個項目對應至其單一資源類別的結果。單一資源類別假設為集合類別名稱去除結尾 `Collection` 部分後的名稱。此外，依照您的個人偏好，單一資源類別可能帶有或不帶有 `Resource` 後綴。

例如，`UserCollection` 會嘗試將指定的使用者執行個體對應至 `UserResource` 資源。若要自訂此行為，您可以在資源集合上使用 `Collects` 屬性：

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Resources\Attributes\Collects;
use Illuminate\Http\Resources\Json\ResourceCollection;

#[Collects(Member::class)]
class UserCollection extends ResourceCollection
{
    // ...
}
```

<a name="writing-resources"></a>
## 撰寫資源

> [!NOTE]
> 如果您尚未閱讀[概念概覽](#concept-overview)，強烈建議您在繼續閱讀本說明文件之前先閱讀該節。

資源只需將指定的模型轉換為陣列。因此，每個資源都包含 `toArray` 方法，可將模型的屬性轉換為適合 API 使用的陣列，而此陣列便可從應用程式的路由或控制器傳回：

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class UserResource extends JsonResource
{
    /**
     * Transform the resource into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'created_at' => $this->created_at,
            'updated_at' => $this->updated_at,
        ];
    }
}
```

定義資源之後，即可直接從路由或控制器傳回：

```php
use App\Models\User;

Route::get('/user/{id}', function (string $id) {
    return User::findOrFail($id)->toResource();
});
```

<a name="relationships"></a>
#### 關聯

如果您想要在回應中包含相關資源，可以將它們加入資源的 `toArray` 方法所傳回的陣列中。在此範例中，我們將使用 `PostResource` 資源的 `collection` 方法，將使用者的部落格文章加入資源回應：

```php
use App\Http\Resources\PostResource;
use Illuminate\Http\Request;

/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'posts' => PostResource::collection($this->posts),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

> [!NOTE]
> 如果您只想在關聯已預先載入時才包含關聯，請參閱[條件式關聯](#conditional-relationships)的說明文件。

<a name="writing-resource-collections"></a>
#### 資源集合

資源會將單一模型轉換為陣列，而資源集合則會將模型集合轉換為陣列。然而，您不必為每個模型都定義資源集合類別，因為所有 Eloquent 模型集合都提供 `toResourceCollection` 方法，可即時產生「臨時」資源集合：

```php
use App\Models\User;

Route::get('/users', function () {
    return User::all()->toResourceCollection();
});
```

然而，如果您需要自訂隨集合傳回的中繼資料，就必須定義自己的資源集合：

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\ResourceCollection;

class UserCollection extends ResourceCollection
{
    /**
     * Transform the resource collection into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'data' => $this->collection,
            'links' => [
                'self' => 'link-value',
            ],
        ];
    }
}
```

與單一資源一樣，資源集合可以直接從路由或控制器傳回：

```php
use App\Http\Resources\UserCollection;
use App\Models\User;

Route::get('/users', function () {
    return new UserCollection(User::all());
});
```

或者，為了方便起見，您可以使用 Eloquent 集合的 `toResourceCollection` 方法，它會依框架慣例自動探索模型的底層資源集合：

```php
return User::all()->toResourceCollection();
```

呼叫 `toResourceCollection` 方法時，Laravel 會嘗試在距離模型命名空間最近的 `Http\Resources` 命名空間中，尋找符合模型名稱且以 `Collection` 為後綴的資源集合。

<a name="data-wrapping"></a>
### 資料包裝

根據預設，當資源回應轉換為 JSON 時，您最外層的資源會包裝在 `data` 鍵中。因此，例如典型的資源集合回應如下所示：

```json
{
    "data": [
        {
            "id": 1,
            "name": "Eladio Schroeder Sr.",
            "email": "therese28@example.com"
        },
        {
            "id": 2,
            "name": "Liliana Mayert",
            "email": "evandervort@example.com"
        }
    ]
}
```

如果您想要停用最外層資源的包裝，應在基底 `Illuminate\Http\Resources\Json\JsonResource` 類別上呼叫 `withoutWrapping` 方法。一般而言，您應在 `AppServiceProvider` 或其他會於應用程式每次收到請求時載入的[服務提供者](/docs/{{version}}/providers)中呼叫此方法：

```php
<?php

namespace App\Providers;

use Illuminate\Http\Resources\Json\JsonResource;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        JsonResource::withoutWrapping();
    }
}
```

> [!WARNING]
> `withoutWrapping` 方法只會影響最外層的回應，不會移除您手動加入自有資源集合中的 `data` 鍵。

<a name="wrapping-nested-resources"></a>
#### 包裝巢狀資源

您可以完全自由地決定如何包裝資源的關聯。如果您希望所有資源集合都包裝在 `data` 鍵中，不論其巢狀層級為何，您應為每個資源定義資源集合類別，並在 `data` 鍵中傳回該集合。

您可能會想，這是否會導致最外層資源被包裝在兩個 `data` 鍵中。別擔心，Laravel 絕不會讓您的資源意外地被重複包裝，因此您不必擔心所轉換之資源集合的巢狀層級：

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\ResourceCollection;

class CommentsCollection extends ResourceCollection
{
    /**
     * Transform the resource collection into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return ['data' => $this->collection];
    }
}
```

<a name="data-wrapping-and-pagination"></a>
#### 資料包裝與分頁

透過資源回應傳回分頁集合時，即使已呼叫 `withoutWrapping` 方法，Laravel 仍會將您的資源資料包裝在 `data` 鍵中。這是因為分頁回應一定會包含帶有分頁器狀態資訊的 `meta` 與 `links` 鍵：

```json
{
    "data": [
        {
            "id": 1,
            "name": "Eladio Schroeder Sr.",
            "email": "therese28@example.com"
        },
        {
            "id": 2,
            "name": "Liliana Mayert",
            "email": "evandervort@example.com"
        }
    ],
    "links":{
        "first": "http://example.com/users?page=1",
        "last": "http://example.com/users?page=1",
        "prev": null,
        "next": null
    },
    "meta":{
        "current_page": 1,
        "from": 1,
        "last_page": 1,
        "path": "http://example.com/users",
        "per_page": 15,
        "to": 10,
        "total": 10
    }
}
```

<a name="pagination"></a>
### 分頁

您可以將 Laravel 分頁器執行個體傳遞給資源的 `collection` 方法或自訂資源集合：

```php
use App\Http\Resources\UserCollection;
use App\Models\User;

Route::get('/users', function () {
    return new UserCollection(User::paginate());
});
```

或者，為了方便起見，您可以使用分頁器的 `toResourceCollection` 方法，它會依框架慣例自動探索分頁模型的底層資源集合：

```php
return User::paginate()->toResourceCollection();
```

分頁回應一定會包含帶有分頁器狀態資訊的 `meta` 與 `links` 鍵：

```json
{
    "data": [
        {
            "id": 1,
            "name": "Eladio Schroeder Sr.",
            "email": "therese28@example.com"
        },
        {
            "id": 2,
            "name": "Liliana Mayert",
            "email": "evandervort@example.com"
        }
    ],
    "links":{
        "first": "http://example.com/users?page=1",
        "last": "http://example.com/users?page=1",
        "prev": null,
        "next": null
    },
    "meta":{
        "current_page": 1,
        "from": 1,
        "last_page": 1,
        "path": "http://example.com/users",
        "per_page": 15,
        "to": 10,
        "total": 10
    }
}
```

<a name="customizing-the-pagination-information"></a>
#### 自訂分頁資訊

如果您想要自訂分頁回應之 `links` 或 `meta` 鍵中所包含的資訊，可以在資源上定義 `paginationInformation` 方法。此方法會接收 `$paginated` 資料與 `$default` 資訊陣列，後者是包含 `links` 與 `meta` 鍵的陣列：

```php
/**
 * Customize the pagination information for the resource.
 *
 * @param  \Illuminate\Http\Request  $request
 * @param  array  $paginated
 * @param  array  $default
 * @return array
 */
public function paginationInformation($request, $paginated, $default)
{
    $default['links']['custom'] = 'https://example.com';

    return $default;
}
```

<a name="conditional-attributes"></a>
### 條件式屬性

有時您可能希望只在符合指定條件時，才在資源回應中包含某個屬性。例如，您可能希望只在目前使用者為「管理員」時才包含某個值。Laravel 提供多種輔助方法來協助您處理這種情況。`when` 方法可用來有條件地將屬性加入資源回應：

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'secret' => $this->when($request->user()->isAdmin(), 'secret-value'),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

在此範例中，只有在已驗證使用者的 `isAdmin` 方法傳回 `true` 時，最終資源回應才會包含 `secret` 鍵。如果該方法傳回 `false`，`secret` 鍵會在資源回應傳送給用戶端之前被移除。`when` 方法可讓您以具表達力的方式定義資源，而不必在建置陣列時使用條件陳述式。

`when` 方法也接受閉包作為第二個引數，讓您只在指定條件為 `true` 時才計算產生的值：

```php
'secret' => $this->when($request->user()->isAdmin(), function () {
    return 'secret-value';
}),
```

`whenHas` 方法可用來在底層模型確實具有某個屬性時將其包含：

```php
'name' => $this->whenHas('name'),
```

此外，`whenNotNull` 方法可用來在屬性不為 null 時，將該屬性包含在資源回應中：

```php
'name' => $this->whenNotNull($this->name),
```

<a name="merging-conditional-attributes"></a>
#### 合併條件式屬性

有時您可能有多個屬性，只有在相同條件成立時才應包含在資源回應中。在這種情況下，您可以使用 `mergeWhen` 方法，只在指定條件為 `true` 時將這些屬性包含在回應中：

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        $this->mergeWhen($request->user()->isAdmin(), [
            'first-secret' => 'value',
            'second-secret' => 'value',
        ]),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

同樣地，如果指定條件為 `false`，這些屬性會在資源回應傳送給用戶端之前被移除。

> [!WARNING]
> `mergeWhen` 方法不應用於混合字串與數字鍵的陣列中。此外，也不應用於數字鍵未依順序排列的陣列中。

<a name="conditional-relationships"></a>
### 條件式關聯

除了有條件地載入屬性之外，您也可以根據模型上是否已載入關聯，有條件地將關聯包含在資源回應中。這可讓您的控制器決定應在模型上載入哪些關聯，而您的資源則可以輕鬆地只在關聯確實已載入時將其包含。最終，這可讓您更容易避免資源中的「N+1」查詢問題。

`whenLoaded` 方法可用來有條件地載入關聯。為了避免不必要地載入關聯，此方法接受關聯的名稱，而非關聯本身：

```php
use App\Http\Resources\PostResource;

/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'posts' => PostResource::collection($this->whenLoaded('posts')),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

在此範例中，如果尚未載入該關聯，`posts` 鍵會在資源回應傳送給用戶端之前被移除。

<a name="conditional-relationship-counts"></a>
#### 條件式關聯計數

除了有條件地包含關聯之外，您也可以根據模型上是否已載入關聯的「計數」，有條件地在資源回應中包含關聯計數：

```php
new UserResource($user->loadCount('posts'));
```

`whenCounted` 方法可用來有條件地在資源回應中包含關聯的計數。如果關聯的計數不存在，此方法可避免不必要地包含該屬性：

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'posts_count' => $this->whenCounted('posts'),
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

在此範例中，如果尚未載入 `posts` 關聯的計數，`posts_count` 鍵會在資源回應傳送給用戶端之前被移除。

其他類型的彙總，例如 `avg`、`sum`、`min` 與 `max`，也可以使用 `whenAggregated` 方法有條件地載入：

```php
'words_avg' => $this->whenAggregated('posts', 'words', 'avg'),
'words_sum' => $this->whenAggregated('posts', 'words', 'sum'),
'words_min' => $this->whenAggregated('posts', 'words', 'min'),
'words_max' => $this->whenAggregated('posts', 'words', 'max'),
```

<a name="conditional-pivot-information"></a>
#### 條件式 pivot 資訊

除了有條件地在資源回應中包含關聯資訊之外，您也可以使用 `whenPivotLoaded` 方法，有條件地包含多對多關聯之中介表的資料。`whenPivotLoaded` 方法接受中介表的名稱作為第一個引數。第二個引數應為閉包，當模型上可取得 pivot 資訊時，由該閉包傳回要傳回的值：

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'expires_at' => $this->whenPivotLoaded('role_user', function () {
            return $this->pivot->expires_at;
        }),
    ];
}
```

如果您的關聯使用[自訂中介表模型](/docs/{{version}}/eloquent-relationships#defining-custom-intermediate-table-models)，您可以將中介表模型的執行個體作為第一個引數傳遞給 `whenPivotLoaded` 方法：

```php
'expires_at' => $this->whenPivotLoaded(new Membership, function () {
    return $this->pivot->expires_at;
}),
```

如果您的中介表使用 `pivot` 以外的存取器，您可以使用 `whenPivotLoadedAs` 方法：

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'expires_at' => $this->whenPivotLoadedAs('subscription', 'role_user', function () {
            return $this->subscription->expires_at;
        }),
    ];
}
```

<a name="adding-meta-data"></a>
### 新增中繼資料

有些 JSON API 標準要求在資源與資源集合回應中新增中繼資料。這通常包含資源或相關資源的 `links` 連結，或關於資源本身的中繼資料。如果您需要傳回關於資源的額外中繼資料，請將其包含在 `toArray` 方法中。例如，您可能會在轉換資源集合時包含 `links` 資訊：

```php
/**
 * Transform the resource into an array.
 *
 * @return array<string, mixed>
 */
public function toArray(Request $request): array
{
    return [
        'data' => $this->collection,
        'links' => [
            'self' => 'link-value',
        ],
    ];
}
```

從資源傳回額外中繼資料時，您永遠不必擔心意外覆寫 Laravel 在傳回分頁回應時自動新增的 `links` 或 `meta` 鍵。您定義的任何額外 `links` 都會與分頁器提供的連結合併。

<a name="top-level-meta-data"></a>
#### 頂層中繼資料

有時您可能希望只在傳回的資源為最外層資源時，才在資源回應中包含特定中繼資料。這通常包含關於整體回應的中繼資訊。若要定義此中繼資料，請在資源類別中新增 `with` 方法。此方法應傳回僅在資源為正在轉換之最外層資源時，才隨資源回應包含的中繼資料陣列：

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Resources\Json\ResourceCollection;

class UserCollection extends ResourceCollection
{
    /**
     * Transform the resource collection into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return parent::toArray($request);
    }

    /**
     * Get additional data that should be returned with the resource array.
     *
     * @return array<string, mixed>
     */
    public function with(Request $request): array
    {
        return [
            'meta' => [
                'key' => 'value',
            ],
        ];
    }
}
```

<a name="adding-meta-data-when-constructing-resources"></a>
#### 建構資源時新增中繼資料

您也可以在路由或控制器中建構資源執行個體時新增頂層資料。所有資源都可使用的 `additional` 方法接受應加入資源回應的資料陣列：

```php
return User::all()
    ->load('roles')
    ->toResourceCollection()
    ->additional(['meta' => [
        'key' => 'value',
    ]]);
```

<a name="jsonapi-resources"></a>
## JSON:API 資源

Laravel 內建 `JsonApiResource`，這個資源類別會產生符合 [JSON:API 規格](https://jsonapi.org/) 的回應。它繼承標準的 `JsonResource` 類別，並自動處理資源物件結構、關聯、稀疏欄位集、包含、延遲屬性求值，並將 `Content-Type` 標頭設為 `application/vnd.api+json`。

> [!NOTE]
> Laravel 的 JSON:API 資源負責回應的序列化。如果您還需要解析傳入的 JSON:API 查詢參數，例如篩選與排序，[Spatie 的 Laravel Query Builder](https://spatie.be/docs/laravel-query-builder) 是絕佳的配套套件。

<a name="generating-jsonapi-resources"></a>
### 產生 JSON:API 資源

若要產生 JSON:API 資源，請使用搭配 `--json-api` 旗標的 `make:resource` Artisan 指令：

```shell
php artisan make:resource PostResource --json-api
```

產生的類別會繼承 `Illuminate\Http\Resources\JsonApi\JsonApiResource`，並包含 `$attributes` 與 `$relationships` 屬性供您定義：

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\JsonApi\JsonApiResource;

class PostResource extends JsonApiResource
{
    /**
     * The resource's attributes.
     */
    public $attributes = [
        // ...
    ];

    /**
     * The resource's relationships.
     */
    public $relationships = [
        // ...
    ];
}
```

JSON:API 資源可以像標準資源一樣從路由與控制器傳回：

```php
use App\Http\Resources\PostResource;
use App\Models\Post;

Route::get('/api/posts/{post}', function (Post $post) {
    return new PostResource($post);
});
```

或者，為了方便起見，您可以使用模型的 `toResource` 方法：

```php
Route::get('/api/posts/{post}', function (Post $post) {
    return $post->toResource();
});
```

這會產生符合 JSON:API 的回應：

```json
{
    "data": {
        "id": "1",
        "type": "posts",
        "attributes": {
            "title": "Hello World",
            "body": "This is my first post."
        }
    }
}
```

若要傳回 JSON:API 資源集合，請使用 `collection` 方法或方便的 `toResourceCollection` 方法：

```php
return PostResource::collection(Post::all());

return Post::all()->toResourceCollection();
```

<a name="defining-jsonapi-attributes"></a>
### 定義屬性

定義 JSON:API 資源要包含哪些屬性有兩種方式。

最簡單的方法是在資源上定義 `$attributes` 屬性。您可以將屬性名稱列為值，這些屬性會直接從底層模型讀取：

```php
public $attributes = [
    'title',
    'body',
    'created_at',
];
```

如果某個屬性的計算成本高昂，您可以從 `toAttributes` 以閉包形式傳回它，使其只在回應中確實需要該屬性時才求值。

或者，若要完全控制資源的屬性，您可以覆寫資源上的 `toAttributes` 方法：

```php
/**
 * Get the resource's attributes.
 *
 * @return array<string, mixed>
 */
public function toAttributes(Request $request): array
{
    return [
        'title' => $this->title,
        'body' => $this->body,
        'is_published' => fn () => $this->published_at !== null,
        'created_at' => $this->created_at,
        'updated_at' => $this->updated_at,
    ];
}
```

<a name="defining-jsonapi-relationships"></a>
### 定義關聯

JSON:API 資源支援定義遵循 JSON:API 規格的關聯。只有在用戶端透過 `include` 查詢參數要求時，關聯才會被序列化。

#### `$relationships` 屬性

您可以透過資源上的 `$relationships` 屬性定義資源可包含的關聯：

```php
public $relationships = [
    'author',
    'comments',
];
```

將關聯名稱列為值時，Laravel 會解析對應的 Eloquent 關聯，並自動探索適當的資源類別。如果您需要明確指定資源類別，可以將關聯定義為鍵／類別配對：

```php
use App\Http\Resources\UserResource;

public $relationships = [
    'author' => UserResource::class,
    'comments',
];
```

或者，您可以覆寫資源上的 `toRelationships` 方法：

```php
/**
 * Get the resource's relationships.
 */
public function toRelationships(Request $request): array
{
    return [
        'author' => UserResource::class,
        'comments' => fn () => CommentResource::collection(
            $request->user()->is($this->resource)
                ? $this->comments
                : $this->comments->where('is_public', true),
        ),
    ];
}
```

使用閉包可讓您更精細地控制關聯酬載，同時仍然只在用戶端要求時才解析關聯。

#### 包含關聯

用戶端可以使用 `include` 查詢參數要求相關資源：

```
GET /api/posts/1?include=author,comments
```

這會產生一個回應，其中 `relationships` 鍵包含資源識別碼物件，而頂層的 `included` 陣列則包含完整的資源物件：

```json
{
    "data": {
        "id": "1",
        "type": "posts",
        "attributes": {
            "title": "Hello World"
        },
        "relationships": {
            "author": {
                "data": {
                    "id": "1",
                    "type": "users"
                }
            },
            "comments": {
                "data": [
                    {
                        "id": "1",
                        "type": "comments"
                    }
                ]
            }
        }
    },
    "included": [
        {
            "id": "1",
            "type": "users",
            "attributes": {
                "name": "Taylor Otwell"
            }
        },
        {
            "id": "1",
            "type": "comments",
            "attributes": {
                "body": "Great post!"
            }
        }
    ]
}
```

巢狀關聯可以使用點記法包含：

```
GET /api/posts/1?include=comments.author
```

<a name="jsonapi-relationship-depth"></a>
#### 關聯深度

根據預設，巢狀關聯包含的最大深度有所限制。您可以使用 `maxRelationshipDepth` 方法自訂此限制，通常是在應用程式的某個服務提供者中：

```php
use Illuminate\Http\Resources\JsonApi\JsonApiResource;

JsonApiResource::maxRelationshipDepth(3);
```

<a name="jsonapi-resource-type-and-id"></a>
### 資源類型與 ID

根據預設，資源的 `type` 衍生自資源類別名稱。例如，`PostResource` 產生類型 `posts`，而 `BlogPostResource` 產生 `blog_posts`。資源的 `id` 則從模型的主鍵解析。

如果您需要自訂這些值，可以覆寫資源上的 `toType` 與 `toId` 方法：

```php
/**
 * Get the resource's type.
 */
public function toType(Request $request): string
{
    return 'articles';
}

/**
 * Get the resource's ID.
 */
public function toId(Request $request): string
{
    return (string) $this->uuid;
}
```

當資源的類型應與其類別名稱不同時，這特別有用，例如 `AuthorResource` 包裝 `User` 模型且應輸出類型 `authors` 時。

<a name="jsonapi-sparse-fieldsets-and-includes"></a>
### 稀疏欄位集與包含

JSON:API 資源支援[稀疏欄位集](https://jsonapi.org/format/#fetching-sparse-fieldsets)，讓用戶端可以使用 `fields` 查詢參數，為每種資源類型只要求特定屬性：

```
GET /api/posts?fields[posts]=title,created_at&fields[users]=name
```

這只會在 `posts` 資源中包含 `title` 與 `created_at` 屬性，並在 `users` 資源中包含 `name` 屬性。

<a name="jsonapi-ignoring-query-string"></a>
#### 忽略查詢字串

如果您想要停用特定資源回應的稀疏欄位集篩選，可以呼叫 `ignoreFieldsAndIncludesInQueryString` 方法：

```php
return $post->toResource()
    ->ignoreFieldsAndIncludesInQueryString();
```

<a name="jsonapi-including-previously-loaded-relationships"></a>
#### 包含先前載入的關聯

根據預設，只有透過 `include` 查詢參數要求時，關聯才會包含在回應中。如果您想要不論查詢字串為何都包含所有先前已預先載入的關聯，可以呼叫 `includePreviouslyLoadedRelationships` 方法：

```php
return $post->load('author', 'comments')
    ->toResource()
    ->includePreviouslyLoadedRelationships();
```

<a name="jsonapi-links-and-meta"></a>
### 連結與中繼資料

您可以覆寫資源上的 `toLinks` 與 `toMeta` 方法，將連結與中繼資訊加入 JSON:API 資源物件：

```php
/**
 * Get the resource's links.
 */
public function toLinks(Request $request): array
{
    return [
        'self' => route('api.posts.show', $this->resource),
    ];
}

/**
 * Get the resource's meta information.
 */
public function toMeta(Request $request): array
{
    return [
        'readable_created_at' => $this->created_at->diffForHumans(),
    ];
}
```

這會在回應中的資源物件新增 `links` 與 `meta` 鍵：

```json
{
    "data": {
        "id": "1",
        "type": "posts",
        "attributes": {
            "title": "Hello World"
        },
        "links": {
            "self": "https://example.com/api/posts/1"
        },
        "meta": {
            "readable_created_at": "2 hours ago"
        }
    }
}
```

<a name="resource-responses"></a>
## 資源回應

如前所述，資源可以直接從路由與控制器傳回：

```php
use App\Models\User;

Route::get('/user/{id}', function (string $id) {
    return User::findOrFail($id)->toResource();
});
```

然而，有時您可能需要在傳出的 HTTP 回應傳送給用戶端之前加以自訂。有兩種方式可以達成。首先，您可以將 `response` 方法串接到資源上。此方法會傳回 `Illuminate\Http\JsonResponse` 執行個體，讓您完全控制回應的標頭：

```php
use App\Http\Resources\UserResource;
use App\Models\User;

Route::get('/user', function () {
    return User::find(1)
        ->toResource()
        ->response()
        ->header('X-Value', 'True');
});
```

或者，您可以在資源本身定義 `withResponse` 方法。當資源作為回應中的最外層資源傳回時，將會呼叫此方法：

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class UserResource extends JsonResource
{
    /**
     * Transform the resource into an array.
     *
     * @return array<string, mixed>
     */
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
        ];
    }

    /**
     * Customize the outgoing response for the resource.
     */
    public function withResponse(Request $request, JsonResponse $response): void
    {
        $response->header('X-Value', 'True');
    }
}
```
