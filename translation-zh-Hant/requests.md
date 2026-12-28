# HTTP 請求

- [簡介](#introduction)
- [與請求互動](#interacting-with-the-request)
    - [存取請求](#accessing-the-request)
    - [請求路徑、主機與方法](#request-path-and-method)
    - [請求標頭](#request-headers)
    - [請求 IP 位址](#request-ip-address)
    - [內容協商](#content-negotiation)
    - [PSR-7 請求](#psr7-requests)
- [輸入](#input)
    - [擷取輸入](#retrieving-input)
    - [輸入是否存在](#input-presence)
    - [合併額外輸入](#merging-additional-input)
    - [舊輸入](#old-input)
    - [Cookie](#cookies)
    - [輸入修剪與正規化](#input-trimming-and-normalization)
- [檔案](#files)
    - [擷取上傳的檔案](#retrieving-uploaded-files)
    - [儲存上傳的檔案](#storing-uploaded-files)
- [設定受信任的代理](#configuring-trusted-proxies)
- [設定受信任的主機](#configuring-trusted-hosts)

<a name="introduction"></a>
## 簡介

Laravel 的 `Illuminate\Http\Request` 類別提供物件導向的方式，與您的應用程式目前正在處理的 HTTP 請求互動，並擷取隨請求提交的輸入、Cookie 與檔案。

<a name="interacting-with-the-request"></a>
## 與請求互動

<a name="accessing-the-request"></a>
### 存取請求

若要透過依賴注入取得目前 HTTP 請求的執行個體，您應該在路由閉包或控制器方法上型別提示 `Illuminate\Http\Request` 類別。傳入的請求執行個體將會由 Laravel [服務容器](/docs/{{version}}/container)自動注入：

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
        $name = $request->input('name');

        // Store the user...

        return redirect('/users');
    }
}
```

如前所述，您也可以在路由閉包上型別提示 `Illuminate\Http\Request` 類別。當閉包被執行時，服務容器會自動將傳入的請求注入其中：

```php
use Illuminate\Http\Request;

Route::get('/', function (Request $request) {
    // ...
});
```

<a name="dependency-injection-route-parameters"></a>
#### 依賴注入與路由參數

如果您的控制器方法同時預期從路由參數接收輸入，您應該將路由參數列在其他依賴之後。例如，如果您的路由定義如下：

```php
use App\Http\Controllers\UserController;

Route::put('/user/{id}', [UserController::class, 'update']);
```

您仍然可以型別提示 `Illuminate\Http\Request` 並存取 `id` 路由參數，只要如下定義您的控制器方法：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Update the specified user.
     */
    public function update(Request $request, string $id): RedirectResponse
    {
        // Update the user...

        return redirect('/users');
    }
}
```

<a name="request-path-and-method"></a>
### 請求路徑、主機與方法

`Illuminate\Http\Request` 執行個體提供多種方法來檢查傳入的 HTTP 請求，並繼承 `Symfony\Component\HttpFoundation\Request` 類別。我們將於下方討論幾個最重要的方法。

<a name="retrieving-the-request-path"></a>
#### 擷取請求路徑

`path` 方法會傳回請求的路徑資訊。因此，如果傳入的請求目標為 `http://example.com/foo/bar`，`path` 方法將傳回 `foo/bar`：

```php
$uri = $request->path();
```

<a name="inspecting-the-request-path"></a>
#### 檢查請求路徑 / 路由

`is` 方法可讓您確認傳入的請求路徑是否符合指定模式。使用此方法時，您可以使用 `*` 字元作為萬用字元：

```php
if ($request->is('admin/*')) {
    // ...
}
```

使用 `routeIs` 方法，您可以判斷傳入的請求是否比對到[具名路由](/docs/{{version}}/routing#named-routes)：

```php
if ($request->routeIs('admin.*')) {
    // ...
}
```

<a name="retrieving-the-request-url"></a>
#### 擷取請求 URL

若要擷取傳入請求的完整 URL，您可以使用 `url` 或 `fullUrl` 方法。`url` 方法會傳回不含查詢字串的 URL，而 `fullUrl` 方法則包含查詢字串：

```php
$url = $request->url();

$urlWithQueryString = $request->fullUrl();
```

如果您想在目前的 URL 附加查詢字串資料，可以呼叫 `fullUrlWithQuery` 方法。此方法會將指定的查詢字串變數陣列與目前的查詢字串合併：

```php
$request->fullUrlWithQuery(['type' => 'phone']);
```

如果您想取得排除指定查詢字串參數的目前 URL，可以使用 `fullUrlWithoutQuery` 方法：

```php
$request->fullUrlWithoutQuery(['type']);
```

<a name="retrieving-the-request-host"></a>
#### 擷取請求主機

您可以透過 `host`、`httpHost` 與 `schemeAndHttpHost` 方法擷取傳入請求的「主機」：

```php
// http://localhost:8000
$request->host(); // localhost
$request->httpHost(); // localhost:8000
$request->schemeAndHttpHost(); // http://localhost:8000
```

<a name="retrieving-the-request-method"></a>
#### 擷取請求方法

`method` 方法會傳回請求的 HTTP 動詞。您可以使用 `isMethod` 方法來確認 HTTP 動詞是否符合指定字串：

```php
$method = $request->method();

if ($request->isMethod('post')) {
    // ...
}
```

<a name="request-headers"></a>
### 請求標頭

您可以使用 `header` 方法從 `Illuminate\Http\Request` 執行個體擷取請求標頭。如果請求中不存在該標頭，將傳回 `null`。不過，`header` 方法接受一個選用的第二個引數，若請求中不存在該標頭，將傳回該值：

```php
$value = $request->header('X-Header-Name');

$value = $request->header('X-Header-Name', 'default');
```

`hasHeader` 方法可用來判斷請求是否包含指定標頭：

```php
if ($request->hasHeader('X-Header-Name')) {
    // ...
}
```

為了方便，`bearerToken` 方法可用來從 `Authorization` 標頭擷取 Bearer 權杖。如果沒有權杖，將傳回 `null`：

```php
$token = $request->bearerToken();
```

<a name="request-ip-address"></a>
### 請求 IP 位址

`ip` 方法可用來擷取向您的應用程式發出請求的用戶端 IP 位址：

```php
$ipAddress = $request->ip();
```

如果您想擷取 IP 位址陣列，包括所有由代理轉送的用戶端 IP 位址，您可以使用 `ips` 方法。「原始」用戶端 IP 位址會位於陣列最後：

```php
$ipAddresses = $request->ips();
```

一般而言，IP 位址應視為不受信任、由使用者控制的輸入，且僅用於提供資訊參考。

<a name="content-negotiation"></a>
### 內容協商

Laravel 提供多種方法，透過 `Accept` 標頭檢查傳入請求所要求的內容類型。首先，`getAcceptableContentTypes` 方法會傳回包含請求可接受之所有內容類型的陣列：

```php
$contentTypes = $request->getAcceptableContentTypes();
```

`accepts` 方法接受內容類型陣列，若請求接受其中任何一種內容類型，則傳回 `true`。否則將傳回 `false`：

```php
if ($request->accepts(['text/html', 'application/json'])) {
    // ...
}
```

您可以使用 `prefers` 方法，判斷指定內容類型陣列中，請求最偏好哪一種內容類型。如果請求不接受任何提供的內容類型，將傳回 `null`：

```php
$preferred = $request->prefers(['text/html', 'application/json']);
```

由於許多應用程式僅提供 HTML 或 JSON，您可以使用 `expectsJson` 方法快速判斷傳入請求是否預期收到 JSON 回應：

```php
if ($request->expectsJson()) {
    // ...
}
```

如果您需要判斷請求是否特別偏好 Markdown，或在其他內容類型中也接受 Markdown（例如在服務 AI 代理或其他取用 Markdown 回應的用戶端時），您可以使用 `wantsMarkdown` 與 `acceptsMarkdown` 方法：

```php
if ($request->wantsMarkdown()) {
    // The client's most preferred content type is text/markdown...
}

if ($request->acceptsMarkdown()) {
    // The client accepts Markdown responses...
}
```

<a name="psr7-requests"></a>
### PSR-7 請求

[PSR-7 標準](https://www.php-fig.org/psr/psr-7/) 規定了 HTTP 訊息的介面，包括請求與回應。如果您想取得 PSR-7 請求的執行個體而非 Laravel 請求，您首先需要安裝幾個程式庫。Laravel 使用 *Symfony HTTP Message Bridge* 元件，將一般的 Laravel 請求與回應轉換為相容 PSR-7 的實作：

```shell
composer require symfony/psr-http-message-bridge
composer require nyholm/psr7
```

安裝這些程式庫後，您可以透過在路由閉包或控制器方法上型別提示請求介面來取得 PSR-7 請求：

```php
use Psr\Http\Message\ServerRequestInterface;

Route::get('/', function (ServerRequestInterface $request) {
    // ...
});
```

> [!NOTE]
> 如果您從路由或控制器傳回 PSR-7 回應執行個體，它會自動被轉換回 Laravel 回應執行個體並由框架顯示。

<a name="input"></a>
## 輸入

<a name="retrieving-input"></a>
### 擷取輸入

<a name="retrieving-all-input-data"></a>
#### 擷取所有輸入資料

您可以使用 `all` 方法，將傳入請求的所有輸入資料擷取為 `array`。無論傳入請求是來自 HTML 表單或 XHR 請求，皆可使用此方法：

```php
$input = $request->all();
```

使用 `collect` 方法，您可以將傳入請求的所有輸入資料擷取為[集合](/docs/{{version}}/collections)：

```php
$input = $request->collect();
```

`collect` 方法也允許您將傳入請求的部分輸入擷取為集合：

```php
$request->collect('users')->each(function (string $user) {
    // ...
});
```

<a name="retrieving-an-input-value"></a>
#### 擷取輸入值

使用幾個簡單的方法，您可以從 `Illuminate\Http\Request` 執行個體存取所有使用者輸入，而不必擔心請求使用了哪個 HTTP 動詞。無論 HTTP 動詞為何，皆可使用 `input` 方法擷取使用者輸入：

```php
$name = $request->input('name');
```

您可以將預設值作為第二個引數傳遞給 `input` 方法。若請求中不存在所請求的輸入值，將傳回此值：

```php
$name = $request->input('name', 'Sally');
```

當處理包含陣列輸入的表單時，使用「點」記法來存取陣列：

```php
$name = $request->input('products.0.name');

$names = $request->input('products.*.name');
```

您可以呼叫 `input` 方法而不傳遞任何引數，以關聯式陣列形式擷取所有輸入值：

```php
$input = $request->input();
```

<a name="retrieving-input-from-the-query-string"></a>
#### 從查詢字串擷取輸入

`input` 方法會從整個請求酬載（包括查詢字串）擷取值，而 `query` 方法只會從查詢字串擷取值：

```php
$name = $request->query('name');
```

如果所請求的查詢字串值不存在，將傳回此方法的第二個引數：

```php
$name = $request->query('name', 'Helen');
```

您可以呼叫 `query` 方法而不傳遞任何引數，以關聯式陣列形式擷取所有查詢字串值：

```php
$query = $request->query();
```

<a name="retrieving-json-input-values"></a>
#### 擷取 JSON 輸入值

將 JSON 請求傳送至您的應用程式時，只要請求的 `Content-Type` 標頭正確設定為 `application/json`，您就可以透過 `input` 方法存取 JSON 資料。您甚至可以使用「點」記法擷取巢狀於 JSON 陣列 / 物件中的值：

```php
$name = $request->input('user.name');
```

<a name="retrieving-stringable-input-values"></a>
#### 擷取 Stringable 輸入值

您可以改用 `string` 方法，將請求資料擷取為 [Illuminate\Support\Stringable](/docs/{{version}}/strings) 的執行個體，而非將請求的輸入資料擷取為基本型別的 `string`：

```php
$name = $request->string('name')->trim();
```

<a name="retrieving-integer-input-values"></a>
#### 擷取整數輸入值

若要將輸入值擷取為整數，您可以使用 `integer` 方法。此方法會嘗試將輸入值轉型為整數。如果輸入不存在，將傳回您指定的預設值。這對於分頁或其他數值輸入特別有用：

```php
$perPage = $request->integer('per_page');
```

<a name="retrieving-boolean-input-values"></a>
#### 擷取布林輸入值

當處理核取方塊等 HTML 元素時，您的應用程式可能會收到實際上是字串的「truthy」值。例如 "true" 或 "on"。為了方便，您可以使用 `boolean` 方法將這些值擷取為布林值。`boolean` 方法對於 1、"1"、true、"true"、"on" 與 "yes" 會傳回 `true`。所有其他值將傳回 `false`：

```php
$archived = $request->boolean('archived');
```

<a name="retrieving-input-values-strictly"></a>
#### 嚴格擷取輸入值

`string`、`integer`、`float` 與 `boolean` 方法會轉型它們收到的任何輸入。例如，`?count=abc` 會被 `integer` 方法轉型為 `0`，而 `?name[]=taylor` 會導致 `string` 方法觸發「Array to string conversion」錯誤。如果您希望當輸入不具有預期型別時收到預設值，您可以傳遞 `strict: true` 給這些方法：

```php
$count = $request->integer('count', 5, strict: true);

$price = $request->float('price', strict: true);

$name = $request->string('name', 'Guest', strict: true);

$archived = $request->boolean('archived', strict: true);
```

在嚴格模式下，`integer` 與 `float` 方法會傳回預設值，除非輸入是有效的整數或數字；`string` 方法會傳回預設值，除非輸入是字串或數字；而 `boolean` 方法會傳回預設值，除非輸入是 `1`、`true`、`on`、`yes`、`0`、`false`、`off` 或 `no` 之一。

<a name="retrieving-array-input-values"></a>
#### 擷取陣列輸入值

包含陣列的輸入值可以使用 `array` 方法擷取。此方法一律會將輸入值轉型為陣列。如果請求不包含指定名稱的輸入值，將傳回空陣列：

```php
$versions = $request->array('versions');
```

<a name="retrieving-date-input-values"></a>
#### 擷取日期輸入值

為了方便，包含日期 / 時間的輸入值可以使用 `date` 方法擷取為 Carbon 執行個體。如果請求不包含指定名稱的輸入值，將傳回 `null`：

```php
$birthday = $request->date('birthday');
```

`date` 方法接受的第二與第三個引數，可分別用來指定日期的格式與時區：

```php
$elapsed = $request->date('elapsed', '!H:i', 'Europe/Madrid');
```

如果輸入值存在但格式無效，將擲出 `InvalidArgumentException`；因此，建議您在呼叫 `date` 方法之前先驗證輸入。

<a name="retrieving-interval-input-values"></a>
#### 擷取間隔輸入值

包含持續時間的輸入值可以使用 `interval` 方法擷取為 `CarbonInterval` 執行個體。如果請求不包含指定名稱的輸入值，將傳回 `null`：

```php
$duration = $request->interval('duration');
```

如果輸入值是數值，您可以提供單位作為第二個引數。單位可以是例如 `second`、`minute` 或 `day` 的字串，或 `Carbon\Unit` 列舉執行個體：

```php
use Carbon\Unit;

$timeout = $request->interval('timeout', 'second');

$delay = $request->interval('delay', Unit::Minute);
```

如果輸入值存在但格式無效，將擲出 `InvalidArgumentException`；因此，建議您在呼叫 `interval` 方法之前先驗證輸入。

<a name="retrieving-uuid-input-values"></a>
#### 擷取 UUID 與 ULID 輸入值

包含 UUID 或 ULID 的輸入值可以使用 `uuid` 與 `ulid` 方法擷取，其分別傳回 `Ramsey\Uuid\UuidInterface` 與 `Symfony\Component\Uid\Ulid` 執行個體。如果請求不包含指定名稱的輸入值，將傳回 `null`：

```php
$orderId = $request->uuid('order_id');

$eventId = $request->ulid('event_id');
```

如果輸入值存在但不是有效的 UUID 或 ULID，將擲出 `InvalidArgumentException`；因此，建議您在呼叫這些方法之前先驗證輸入。

<a name="retrieving-enum-input-values"></a>
#### 擷取列舉輸入值

對應 [PHP 列舉](https://www.php.net/manual/en/language.types.enumerations.php) 的輸入值也可以從請求中擷取。如果請求不包含指定名稱的輸入值，或列舉沒有與輸入值相符的支援值，將傳回 `null`。`enum` 方法接受輸入值的名稱與列舉類別作為其第一與第二個引數：

```php
use App\Enums\Status;

$status = $request->enum('status', Status::class);
```

您也可以提供預設值，當值缺失或無效時將傳回該值：

```php
$status = $request->enum('status', Status::class, Status::Pending);
```

如果輸入值是對應 PHP 列舉的值陣列，您可以使用 `enums` 方法將值陣列擷取為列舉執行個體：

```php
use App\Enums\Product;

$products = $request->enums('products', Product::class);
```

<a name="retrieving-model-input-values"></a>
#### 擷取模型輸入值

使用[表單請求](/docs/{{version}}/validation#form-request-validation)時，您可以使用請求輸入中存在的識別碼擷取 Eloquent 模型。`model` 方法若輸入為空或沒有相符的記錄則傳回 `null`，而 `modelOrFail` 方法會擲出 `Illuminate\Database\Eloquent\ModelNotFoundException`。如果輸入值是識別碼組成的陣列，您可以使用 `models` 方法擷取相符記錄的 Eloquent 集合：

```php
use App\Models\User;

$user = $request->model('user_id', User::class);

$user = $request->modelOrFail('user_id', User::class);

$users = $request->models('user_ids', User::class);
```

如果您省略模型類別，Laravel 會從輸入索引鍵猜測它，移除任何 `_id` 或 `_ids` 後綴，並將剩餘名稱轉換為其單數「Studly」大小寫形式。模型會從您應用程式的 `Models` 命名空間解析，若不存在此模型，則改為從應用程式的根命名空間解析：

```php
$user = $request->model('user_id'); // App\Models\User

$users = $request->models('user_ids'); // Collection<App\Models\User>
```

您也可以傳遞閉包來限制用於擷取模型的查詢。此閉包接收 Eloquent 查詢建構器執行個體，且其條件會在套用來自請求輸入的識別碼之前分組在一起。閉包可以作為第二個引數傳遞，或在明確指定模型類別之後作為第三個引數傳遞：

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Builder;

$user = $request->model('user_id', function (Builder $query) use ($request) {
    $query->where('team_id', $request->user()->team_id);
});

$author = $request->modelOrFail('author_id', User::class, function (Builder $query) use ($request) {
    $query->where('team_id', $request->user()->team_id);
});
```

<a name="retrieving-input-via-dynamic-properties"></a>
#### 透過動態屬性擷取輸入

您也可以使用 `Illuminate\Http\Request` 執行個體上的動態屬性來存取使用者輸入。例如，如果您的應用程式表單包含 `name` 欄位，您可以如下存取該欄位的值：

```php
$name = $request->name;
```

使用動態屬性時，Laravel 會先在請求酬載中尋找參數的值。如果不存在，Laravel 會在相符路由的參數中搜尋該欄位。

<a name="retrieving-a-portion-of-the-input-data"></a>
#### 擷取部分輸入資料

如果您需要擷取輸入資料的子集，您可以使用 `only` 與 `except` 方法。這兩個方法都接受單一 `array` 或動態的引數清單：

```php
$input = $request->only(['username', 'password']);

$input = $request->only('username', 'password');

$input = $request->except(['credit_card']);

$input = $request->except('credit_card');
```

> [!WARNING]
> `only` 方法會傳回您所請求的所有索引鍵 / 值配對；然而，它不會傳回請求中不存在的索引鍵 / 值配對。

<a name="input-presence"></a>
### 輸入是否存在

您可以使用 `has` 方法判斷值是否存在於請求中。若值存在於請求中，`has` 方法會傳回 `true`：

```php
if ($request->has('name')) {
    // ...
}
```

提供陣列時，`has` 方法會判斷是否所有指定值都存在：

```php
if ($request->has(['name', 'email'])) {
    // ...
}
```

如果任一指定值存在，`hasAny` 方法會傳回 `true`：

```php
if ($request->hasAny(['name', 'email'])) {
    // ...
}
```

如果值存在於請求中，`whenHas` 方法將執行指定的閉包：

```php
$request->whenHas('name', function (string $input) {
    // ...
});
```

可以傳遞第二個閉包給 `whenHas` 方法，若指定值不存在於請求中，將執行該閉包：

```php
$request->whenHas('name', function (string $input) {
    // The "name" value is present...
}, function () {
    // The "name" value is not present...
});
```

如果您想判斷某個值是否存在於請求中且不是空字串，您可以使用 `filled` 方法：

```php
if ($request->filled('name')) {
    // ...
}
```

如果您想判斷某個值是否不存在於請求中或為空字串，您可以使用 `isNotFilled` 方法：

```php
if ($request->isNotFilled('name')) {
    // ...
}
```

提供陣列時，`isNotFilled` 方法會判斷是否所有指定值都缺失或為空：

```php
if ($request->isNotFilled(['name', 'email'])) {
    // ...
}
```

如果任一指定值不是空字串，`anyFilled` 方法會傳回 `true`：

```php
if ($request->anyFilled(['name', 'email'])) {
    // ...
}
```

如果值存在於請求中且不是空字串，`whenFilled` 方法將執行指定的閉包：

```php
$request->whenFilled('name', function (string $input) {
    // ...
});
```

可以傳遞第二個閉包給 `whenFilled` 方法，若指定值未填入時將執行該閉包：

```php
$request->whenFilled('name', function (string $input) {
    // The "name" value is filled...
}, function () {
    // The "name" value is not filled...
});
```

若要判斷指定索引鍵是否不存在於請求中，您可以使用 `missing` 與 `whenMissing` 方法：

```php
if ($request->missing('name')) {
    // ...
}

$request->whenMissing('name', function () {
    // The "name" value is missing...
}, function () {
    // The "name" value is present...
});
```

<a name="merging-additional-input"></a>
### 合併額外輸入

有時您可能需要手動將額外輸入合併到請求現有的輸入資料中。若要達成此目的，您可以使用 `merge` 方法。如果指定的輸入索引鍵已存在於請求中，它將被提供給 `merge` 方法的資料覆寫：

```php
$request->merge(['votes' => 0]);
```

`mergeIfMissing` 方法可用來將輸入合併到請求中，前提是對應的索引鍵尚未存在於請求的輸入資料中：

```php
$request->mergeIfMissing(['votes' => 0]);
```

<a name="old-input"></a>
### 舊輸入

Laravel 允許您在下一個請求期間保留來自上一個請求的輸入。此功能對於在偵測到驗證錯誤後重新填入表單特別有用。然而，如果您使用 Laravel 內建的[驗證功能](/docs/{{version}}/validation)，您可能不需要直接手動使用這些工作階段輸入閃存方法，因為 Laravel 的某些內建驗證機制會自動呼叫它們。

<a name="flashing-input-to-the-session"></a>
#### 將輸入閃存至工作階段

`Illuminate\Http\Request` 類別上的 `flash` 方法會將目前的輸入閃存到[工作階段](/docs/{{version}}/session)，使其在使用者對應用程式的下一個請求期間可用：

```php
$request->flash();
```

您也可以使用 `flashOnly` 與 `flashExcept` 方法，將請求資料的子集閃存到工作階段。這些方法適用於讓密碼等敏感資訊不要留在工作階段中：

```php
$request->flashOnly(['username', 'email']);

$request->flashExcept('password');
```

<a name="flashing-input-then-redirecting"></a>
#### 閃存輸入然後重新導向

由於您經常會想將輸入閃存到工作階段然後重新導向回上一頁，您可以使用 `withInput` 方法，輕鬆地將輸入閃存串接到重新導向：

```php
return redirect('/form')->withInput();

return redirect()->route('user.create')->withInput();

return redirect('/form')->withInput(
    $request->except('password')
);
```

<a name="retrieving-old-input"></a>
#### 擷取舊輸入

若要擷取上一個請求閃存的輸入，請在 `Illuminate\Http\Request` 執行個體上呼叫 `old` 方法。`old` 方法會從[工作階段](/docs/{{version}}/session)取出先前閃存的輸入資料：

```php
$username = $request->old('username');
```

Laravel 也提供全域的 `old` 輔助函式。如果您在 [Blade 範本](/docs/{{version}}/blade)中顯示舊輸入，使用 `old` 輔助函式重新填入表單會更方便。如果指定欄位沒有舊輸入，將傳回 `null`：

```blade
<input type="text" name="username" value="{{ old('username') }}">
```

<a name="cookies"></a>
### Cookie

<a name="retrieving-cookies-from-requests"></a>
#### 從請求擷取 Cookie

Laravel 框架建立的所有 Cookie 都會加密並使用認證碼簽章，這表示如果 Cookie 已被用戶端變更，將被視為無效。若要從請求擷取 Cookie 值，請在 `Illuminate\Http\Request` 執行個體上使用 `cookie` 方法：

```php
$value = $request->cookie('name');
```

<a name="input-trimming-and-normalization"></a>
## 輸入修剪與正規化

預設情況下，Laravel 會在應用程式的全域中介層堆疊中包含 `Illuminate\Foundation\Http\Middleware\TrimStrings` 與 `Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull` 中介層。這些中介層會自動修剪請求中所有傳入的字串欄位，並將任何空字串欄位轉換為 `null`。這讓您不必在路由與控制器中擔心這些正規化問題。

#### 停用輸入正規化

如果您想對所有請求停用此行為，您可以透過在應用程式的 `bootstrap/app.php` 檔案中呼叫 `$middleware->remove` 方法，從應用程式的中介層堆疊移除這兩個中介層：

```php
use Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull;
use Illuminate\Foundation\Http\Middleware\TrimStrings;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->remove([
        ConvertEmptyStringsToNull::class,
        TrimStrings::class,
    ]);
})
```

如果您想對應用程式的部分請求停用字串修剪與空字串轉換，您可以在應用程式的 `bootstrap/app.php` 檔案中使用 `trimStrings` 與 `convertEmptyStringsToNull` 中介層方法。這兩個方法都接受閉包陣列，閉包應傳回 `true` 或 `false`，以指出是否應略過輸入正規化：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->convertEmptyStringsToNull(except: [
        fn (Request $request) => $request->is('admin/*'),
    ]);

    $middleware->trimStrings(except: [
        fn (Request $request) => $request->is('admin/*'),
    ]);
})
```

<a name="files"></a>
## 檔案

<a name="retrieving-uploaded-files"></a>
### 擷取上傳的檔案

您可以使用 `file` 方法或使用動態屬性，從 `Illuminate\Http\Request` 執行個體擷取上傳的檔案。`file` 方法會傳回 `Illuminate\Http\UploadedFile` 類別的執行個體，其繼承 PHP `SplFileInfo` 類別，並提供多種方法來與檔案互動：

```php
$file = $request->file('photo');

$file = $request->photo;
```

您可以使用 `hasFile` 方法判斷請求中是否存在檔案：

```php
if ($request->hasFile('photo')) {
    // ...
}
```

如果上傳的檔案是您在儲存之前需要操作的影像，您可以使用 `image` 方法擷取 `Illuminate\Image\Image` 執行個體，若檔案不存在則為 `null`：

```php
$image = $request->image('photo');
```

如需操作影像的更多資訊，請參閱完整的[影像操作說明文件](/docs/{{version}}/images)。

<a name="validating-successful-uploads"></a>
#### 驗證上傳成功

除了檢查檔案是否存在之外，您還可以使用 `isValid` 方法確認上傳檔案時沒有發生問題：

```php
if ($request->file('photo')->isValid()) {
    // ...
}
```

<a name="file-paths-extensions"></a>
#### 檔案路徑與副檔名

`UploadedFile` 類別也包含用於存取檔案完整路徑與其副檔名的方法。`extension` 方法會嘗試根據檔案內容猜測檔案副檔名。此副檔名可能與用戶端提供的副檔名不同：

```php
$path = $request->photo->path();

$extension = $request->photo->extension();
```

<a name="other-file-methods"></a>
#### 其他檔案方法

`UploadedFile` 執行個體上還有其他多種方法可用。如需這些方法的更多資訊，請參閱[該類別的 API 說明文件](https://github.com/symfony/symfony/blob/6.0/src/Symfony/Component/HttpFoundation/File/UploadedFile.php)。

<a name="storing-uploaded-files"></a>
### 儲存上傳的檔案

若要儲存上傳的檔案，您通常會使用已設定的[檔案系統](/docs/{{version}}/filesystem)之一。`UploadedFile` 類別有一個 `store` 方法，會將上傳的檔案移至您的磁碟之一，這可以是本機檔案系統上的位置或 Amazon S3 等雲端儲存位置。

`store` 方法接受檔案應儲存的路徑，相對於檔案系統設定的根目錄。此路徑不應包含檔案名稱，因為將自動產生唯一識別碼作為檔案名稱。

`store` 方法也接受一個選用的第二個引數，用於指定應儲存檔案的磁碟名稱。此方法將傳回檔案相對於磁碟根目錄的路徑：

```php
$path = $request->photo->store('images');

$path = $request->photo->store('images', 's3');
```

如果您不想自動產生檔案名稱，您可以使用 `storeAs` 方法，其接受路徑、檔案名稱與磁碟名稱作為引數：

```php
$path = $request->photo->storeAs('images', 'filename.jpg');

$path = $request->photo->storeAs('images', 'filename.jpg', 's3');
```

> [!NOTE]
> 如需 Laravel 中檔案儲存的更多資訊，請參閱完整的[檔案儲存說明文件](/docs/{{version}}/filesystem)。

<a name="configuring-trusted-proxies"></a>
## 設定受信任的代理

當您的應用程式在終止 TLS / SSL 憑證的負載平衡器之後執行時，您可能會注意到應用程式使用 `url` 輔助函式時有時不會產生 HTTPS 連結。這通常是因為您的應用程式是從負載平衡器的連接埠 80 轉送流量，而不知道應該產生安全連結。

為了解決此問題，您可以啟用包含在 Laravel 應用程式中的 `Illuminate\Http\Middleware\TrustProxies` 中介層，它允許您快速自訂應用程式應信任的負載平衡器或代理。您的受信任代理應在應用程式的 `bootstrap/app.php` 檔案中使用 `trustProxies` 中介層方法指定：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: [
        '192.168.1.1',
        '10.0.0.0/8',
    ]);
})
```

除了設定受信任的代理之外，您還可以設定應信任的代理標頭：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(headers: Request::HEADER_X_FORWARDED_FOR |
        Request::HEADER_X_FORWARDED_HOST |
        Request::HEADER_X_FORWARDED_PORT |
        Request::HEADER_X_FORWARDED_PROTO |
        Request::HEADER_X_FORWARDED_AWS_ELB
    );
})
```

> [!NOTE]
> 如果您使用 AWS Elastic Load Balancing，`headers` 值應為 `Request::HEADER_X_FORWARDED_AWS_ELB`。如果您的負載平衡器使用來自 [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239#section-4) 的標準 `Forwarded` 標頭，`headers` 值應為 `Request::HEADER_FORWARDED`。如需更多關於可用於 `headers` 值的常數的資訊，請參閱 Symfony 關於[信任代理](https://symfony.com/doc/current/deployment/proxies.html)的說明文件。

<a name="trusting-all-proxies"></a>
#### 信任所有代理

如果您使用 Amazon AWS 或其他「雲端」負載平衡器供應商，您可能不知道實際負載平衡器的 IP 位址。在這種情況下，您可以使用 `*` 來信任所有代理：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: '*');
})
```

<a name="configuring-trusted-hosts"></a>
## 設定受信任的主機

預設情況下，無論 HTTP 請求的 `Host` 標頭內容為何，Laravel 都會回應它收到的所有請求。此外，`Host` 標頭的值會在網頁請求期間產生應用程式的絕對 URL 時使用。

通常，您應該設定您的網頁伺服器（例如 Nginx 或 Apache），僅將符合指定主機名稱的請求傳送到您的應用程式。然而，如果您無法直接自訂網頁伺服器，並需要指示 Laravel 僅回應特定主機名稱，您可以為應用程式啟用 `Illuminate\Http\Middleware\TrustHosts` 中介層來達成。

若要啟用 `TrustHosts` 中介層，您應該在應用程式的 `bootstrap/app.php` 檔案中呼叫 `trustHosts` 中介層方法。使用此方法的 `at` 引數，您可以指定應用程式應回應的主機名稱。主機名稱字串會被視為正規表示式。具有其他 `Host` 標頭的傳入請求將被拒絕：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: ['^laravel\.test$']);
})
```

預設情況下，來自應用程式 URL 子網域的請求也會自動受到信任。如果您想停用此行為，您可以使用 `subdomains` 引數：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: ['^laravel\.test$'], subdomains: false);
})
```

如果您需要存取應用程式的設定檔或資料庫來判斷受信任的主機，您可以提供閉包給 `at` 引數：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: fn () => config('app.trusted_hosts'));
})
```

如果您只需要信任應用程式自己的主機，您可以省略 `at` 引數。Laravel 將信任由應用程式的 `app.url` 設定值定義的主機，以及其所有子網域：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(subdomains: true);
})
```

如果您只想信任由應用程式的 `app.url` 設定值定義的主機，而不包含任何子網域，您可以傳遞 `false` 給 `subdomains` 引數：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(subdomains: false);
})
```
