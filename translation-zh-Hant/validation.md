# 驗證

- [簡介](#introduction)
- [驗證快速入門](#validation-quickstart)
    - [定義路由](#quick-defining-the-routes)
    - [建立控制器](#quick-creating-the-controller)
    - [撰寫驗證邏輯](#quick-writing-the-validation-logic)
    - [顯示驗證錯誤](#quick-displaying-the-validation-errors)
    - [重新填入表單](#repopulating-forms)
    - [關於選填欄位的說明](#a-note-on-optional-fields)
    - [驗證錯誤回應格式](#validation-error-response-format)
- [表單請求驗證](#form-request-validation)
    - [建立表單請求](#creating-form-requests)
    - [授權表單請求](#authorizing-form-requests)
    - [自訂錯誤訊息](#customizing-the-error-messages)
    - [準備驗證用的輸入](#preparing-input-for-validation)
- [手動建立驗證器](#manually-creating-validators)
    - [自動重新導向](#automatic-redirection)
    - [具名錯誤袋](#named-error-bags)
    - [自訂錯誤訊息](#manual-customizing-the-error-messages)
    - [執行額外驗證](#performing-additional-validation)
- [處理已驗證的輸入](#working-with-validated-input)
- [處理錯誤訊息](#working-with-error-messages)
    - [在語言檔案中指定自訂訊息](#specifying-custom-messages-in-language-files)
    - [在語言檔案中指定屬性](#specifying-attribute-in-language-files)
    - [在語言檔案中指定值](#specifying-values-in-language-files)
- [可用的驗證規則](#available-validation-rules)
    - [規則建構器](#rule-builders)
- [條件式新增規則](#conditionally-adding-rules)
- [驗證陣列](#validating-arrays)
    - [驗證巢狀陣列輸入](#validating-nested-array-input)
    - [錯誤訊息索引與位置](#error-message-indexes-and-positions)
- [驗證檔案](#validating-files)
- [驗證密碼](#validating-passwords)
- [從 JSON Schema 推導規則](#deriving-rules-from-json-schemas)
- [自訂驗證規則](#custom-validation-rules)
    - [使用規則物件](#using-rule-objects)
    - [使用閉包](#using-closures)
    - [隱式規則](#implicit-rules)

<a name="introduction"></a>
## 簡介

Laravel 提供了幾種不同的方法來驗證應用程式傳入的資料。最常見的做法是使用所有傳入 HTTP 請求都可用的 `validate` 方法。不過，我們也會討論其他驗證方法。

Laravel 內建了各種便利的驗證規則，您可以套用在資料上，甚至還提供驗證某個值在指定資料表內是否唯一的功能。我們會詳細介紹每條驗證規則，讓您熟悉 Laravel 的所有驗證功能。

<a name="validation-quickstart"></a>
## 驗證快速入門

為了了解 Laravel 強大的驗證功能，讓我們看一個完整的範例：驗證表單並將錯誤訊息顯示給使用者。透過閱讀這個高階概覽，您將能對如何使用 Laravel 驗證傳入的請求資料有良好的整體認識：

<a name="quick-defining-the-routes"></a>
### 定義路由

首先，假設我們在 `routes/web.php` 檔案中定義了以下路由：

```php
use App\Http\Controllers\PostController;

Route::get('/post/create', [PostController::class, 'create']);
Route::post('/post', [PostController::class, 'store']);
```

`GET` 路由會顯示表單供使用者建立新的部落格文章，而 `POST` 路由會將新的部落格文章儲存到資料庫。

<a name="quick-creating-the-controller"></a>
### 建立控制器

接下來，讓我們看看處理這些路由傳入請求的簡單控制器。我們暫時先將 `store` 方法留空：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\View\View;

class PostController extends Controller
{
    /**
     * Show the form to create a new blog post.
     */
    public function create(): View
    {
        return view('post.create');
    }

    /**
     * Store a new blog post.
     */
    public function store(Request $request): RedirectResponse
    {
        // Validate and store the blog post...

        $post = /** ... */

        return to_route('post.show', ['post' => $post->id]);
    }
}
```

<a name="quick-writing-the-validation-logic"></a>
### 撰寫驗證邏輯

現在我們準備好在 `store` 方法中填寫驗證新部落格文章的邏輯。為此，我們將使用 `Illuminate\Http\Request` 物件提供的 `validate` 方法。如果驗證規則通過，您的程式碼會繼續正常執行；但是，如果驗證失敗，就會擲出 `Illuminate\Validation\ValidationException` 例外，並且自動將適當的錯誤回應傳送回給使用者。

如果在傳統 HTTP 請求期間驗證失敗，將會產生重新導向至先前 URL 的回應。如果傳入的請求是 XHR 請求，則會傳回[包含驗證錯誤訊息的 JSON 回應](#validation-error-response-format)。

為了更了解 `validate` 方法，讓我們回到 `store` 方法：

```php
/**
 * Store a new blog post.
 */
public function store(Request $request): RedirectResponse
{
    $validated = $request->validate([
        'title' => ['required', 'unique:posts', 'max:255'],
        'body' => ['required'],
    ]);

    // The blog post is valid...

    return redirect('/posts');
}
```

如您所見，驗證規則會傳入 `validate` 方法。別擔心——所有可用的驗證規則都有[說明文件](#available-validation-rules)。再次提醒，如果驗證失敗，會自動產生適當的回應。如果驗證通過，我們的控制器會繼續正常執行。

此外，您可以使用 `validateWithBag` 方法來驗證請求，並將任何錯誤訊息存放在[具名錯誤袋](#named-error-bags)中：

```php
$validated = $request->validateWithBag('post', [
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
]);
```

<a name="stopping-on-first-validation-failure"></a>
#### 在首次驗證失敗時停止

有時您可能希望在屬性發生第一次驗證失敗後，就停止對該屬性執行驗證規則。要做到這一點，請為該屬性指派 `bail` 規則：

```php
$request->validate([
    'title' => ['bail', 'required', 'unique:posts', 'max:255'],
    'body' => ['required'],
]);
```

在此範例中，如果 `title` 屬性的 `unique` 規則失敗，就不會檢查 `max` 規則。規則會依指派的順序進行驗證。

<a name="a-note-on-nested-attributes"></a>
#### 關於巢狀屬性的說明

如果傳入的 HTTP 請求包含「巢狀」欄位資料，您可以使用「點」語法在驗證規則中指定這些欄位：

```php
$request->validate([
    'title' => ['required', 'unique:posts', 'max:255'],
    'author.name' => ['required'],
    'author.description' => ['required'],
]);
```

另一方面，如果您的欄位名稱包含字面上的句點，您可以透過在句點前加上反斜線來跳脫，明確避免它被解讀為「點」語法：

```php
$request->validate([
    'title' => ['required', 'unique:posts', 'max:255'],
    'v1\.0' => ['required'],
]);
```

<a name="quick-displaying-the-validation-errors"></a>
### 顯示驗證錯誤

那麼，如果傳入的請求欄位沒有通過指定的驗證規則會怎樣？如先前所述，Laravel 會自動將使用者重新導向回他們先前的位置。此外，所有驗證錯誤與[請求輸入](/docs/{{version}}/requests#retrieving-old-input)都會自動[閃存到工作階段](/docs/{{version}}/session#flash-data)。

`$errors` 變數會由 `web` 中介層群組提供的 `Illuminate\View\Middleware\ShareErrorsFromSession` 中介層分享給應用程式的所有視圖。套用此中介層後，您的視圖中一律可以使用 `$errors` 變數，讓您可以方便地假設 `$errors` 變數始終存在並能安全使用。`$errors` 變數會是 `Illuminate\Support\MessageBag` 的執行個體。如需更多關於操作此物件的資訊，[請查看其說明文件](#working-with-error-messages)。

因此，在我們的範例中，驗證失敗時使用者會被重新導向到控制器的 `create` 方法，讓我們能在視圖中顯示錯誤訊息：

```blade
<!-- /resources/views/post/create.blade.php -->

<h1>Create Post</h1>

@if ($errors->any())
    <div class="alert alert-danger">
        <ul>
            @foreach ($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    </div>
@endif

<!-- Create Post Form -->
```

<a name="quick-customizing-the-error-messages"></a>
#### 自訂錯誤訊息

Laravel 內建的每條驗證規則都有其錯誤訊息，位於應用程式的 `lang/en/validation.php` 檔案中。如果您的應用程式沒有 `lang` 目錄，您可以指示 Laravel 使用 `lang:publish` Artisan 指令來建立它。

在 `lang/en/validation.php` 檔案中，您會找到每條驗證規則的翻譯項目。您可以根據應用程式的需求自由變更或修改這些訊息。

此外，您可以將此檔案複製到其他語言目錄，將訊息翻譯成應用程式的語言。如需深入了解 Laravel 的本地化，請查看完整的[本地化說明文件](/docs/{{version}}/localization)。

> [!NOTE]
> 根據預設，Laravel 應用程式骨架不包含 `lang` 目錄。如果您想自訂 Laravel 的語言檔案，可以透過 `lang:publish` Artisan 指令發佈它們。

<a name="quick-xhr-requests-and-validation"></a>
#### XHR 請求與驗證

在此範例中，我們使用傳統表單將資料傳送到應用程式。然而，許多應用程式會從由 JavaScript 驅動的前端接收 XHR 請求。在 XHR 請求期間使用 `validate` 方法時，Laravel 不會產生重新導向回應。取而代之的是，Laravel 會產生[包含所有驗證錯誤的 JSON 回應](#validation-error-response-format)。此 JSON 回應會以 422 HTTP 狀態碼傳送。

<a name="the-at-error-directive"></a>
#### `@error` 指令

您可以使用 `@error` [Blade](/docs/{{version}}/blade) 指令，快速判斷指定的屬性是否存在驗證錯誤訊息。在 `@error` 指令內，您可以輸出 `$message` 變數來顯示錯誤訊息：

```blade
<!-- /resources/views/post/create.blade.php -->

<label for="title">Post Title</label>

<input
    id="title"
    type="text"
    name="title"
    class="@error('title') is-invalid @enderror"
/>

@error('title')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

如果您使用[具名錯誤袋](#named-error-bags)，可以將錯誤袋的名稱作為第二個引數傳入 `@error` 指令：

```blade
<input ... class="@error('title', 'post') is-invalid @enderror">
```

<a name="repopulating-forms"></a>
### 重新填入表單

當 Laravel 因驗證錯誤而產生重新導向回應時，框架會自動[將請求的所有輸入閃存到工作階段](/docs/{{version}}/session#flash-data)。這麼做是為了讓您能在下一個請求中方便地存取輸入，並重新填入使用者嘗試提交的表單。

若要擷取先前請求閃存的輸入，請在 `Illuminate\Http\Request` 執行個體上呼叫 `old` 方法。`old` 方法會從[工作階段](/docs/{{version}}/session)取出先前閃存的輸入資料：

```php
$title = $request->old('title');
```

Laravel 也提供了全域的 `old` 輔助函式。如果您在 [Blade 範本](/docs/{{version}}/blade)中顯示舊輸入，使用 `old` 輔助函式來重新填入表單會更方便。如果指定欄位沒有舊輸入，則會傳回 `null`：

```blade
<input type="text" name="title" value="{{ old('title') }}">
```

<a name="a-note-on-optional-fields"></a>
### 關於選填欄位的說明

根據預設，Laravel 會將 `TrimStrings` 與 `ConvertEmptyStringsToNull` 中介層包含在應用程式的全域中介層堆疊中。因此，如果您不希望驗證器將 `null` 值視為無效，通常需要將「選填」請求欄位標記為 `nullable`。例如：

```php
$request->validate([
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
    'publish_at' => ['nullable', 'date'],
]);
```

在此範例中，我們指定 `publish_at` 欄位可以是 `null` 或有效的日期表示法。如果規則定義中未加入 `nullable` 修飾詞，驗證器會將 `null` 視為無效的日期。

<a name="validation-error-response-format"></a>
### 驗證錯誤回應格式

當您的應用程式擲出 `Illuminate\Validation\ValidationException` 例外，且傳入的 HTTP 請求預期要有 JSON 回應時，Laravel 會自動為您格式化錯誤訊息，並傳回 `422 Unprocessable Entity` HTTP 回應。

以下您可以查看驗證錯誤的 JSON 回應格式範例。請注意，巢狀的錯誤鍵會扁平化為「點」記法格式：

```json
{
    "message": "The team name field must be a string. (and 4 more errors)",
    "errors": {
        "team_name": [
            "The team name field must be a string.",
            "The team name field must be at least 1 characters."
        ],
        "authorization.role": [
            "The selected authorization.role is invalid."
        ],
        "users.0.email": [
            "The users.0.email field is required."
        ],
        "users.2.email": [
            "The users.2.email field must be a valid email address."
        ]
    }
}
```

<a name="form-request-validation"></a>
## 表單請求驗證

<a name="creating-form-requests"></a>
### 建立表單請求

對於更複雜的驗證情境，您可能希望建立「表單請求」。表單請求是自訂的請求類別，封裝了自己的驗證與授權邏輯。若要建立表單請求類別，您可以使用 `make:request` Artisan CLI 指令：

```shell
php artisan make:request StorePostRequest
```

產生的表單請求類別會放在 `app/Http/Requests` 目錄中。如果此目錄不存在，執行 `make:request` 指令時會自動建立它。Laravel 產生的每個表單請求都有兩個方法：`authorize` 與 `rules`。

想必您已經猜到，`authorize` 方法負責判斷目前經驗證的使用者是否可以執行該請求所代表的動作，而 `rules` 方法則傳回應該套用至請求資料的驗證規則：

```php
/**
 * Get the validation rules that apply to the request.
 *
 * @return array<string, \Illuminate\Contracts\Validation\ValidationRule|array<mixed>|string>
 */
public function rules(): array
{
    return [
        'title' => ['required', 'unique:posts', 'max:255'],
        'body' => ['required'],
    ];
}
```

> [!NOTE]
> 您可以在 `rules` 方法的簽章中透過型別提示指定所需的任何相依性。它們會透過 Laravel [服務容器](/docs/{{version}}/container)自動解析。

那麼，驗證規則是如何被評估的？您只需要在控制器方法上為請求加入型別提示即可。傳入的表單請求會先經過驗證，之後才會呼叫控制器方法，這表示您不需要在控制器中塞滿任何驗證邏輯：

```php
/**
 * Store a new blog post.
 */
public function store(StorePostRequest $request): RedirectResponse
{
    // The incoming request is valid...

    // Retrieve the validated input data...
    $validated = $request->validated();

    // Retrieve a portion of the validated input data...
    $validated = $request->safe()->only(['name', 'email']);
    $validated = $request->safe()->except(['name', 'email']);

    // Store the blog post...

    return redirect('/posts');
}
```

如果驗證失敗，會產生重新導向回應，將使用者送回先前的位置。錯誤也會閃存到工作階段，以便顯示。如果請求是 XHR 請求，則會傳回 HTTP 狀態碼 422 的回應給使用者，其中包含[驗證錯誤的 JSON 表示](#validation-error-response-format)。

> [!NOTE]
> 需要在您的 Inertia 驅動的 Laravel 前端中加入即時表單請求驗證嗎？請查看 [Laravel Precognition](/docs/{{version}}/precognition)。

<a name="performing-additional-validation-on-form-requests"></a>
#### 執行額外驗證

有時您需要在初始驗證完成後執行額外驗證。您可以使用表單請求的 `after` 方法來達成。

`after` 方法應該傳回一組可呼叫物件或閉包，並會在驗證完成後被叫用。提供的可呼叫物件會接收 `Illuminate\Validation\Validator` 執行個體，讓您能在必要時新增額外的錯誤訊息：

```php
use Illuminate\Validation\Validator;

/**
 * Get the "after" validation callables for the request.
 */
public function after(): array
{
    return [
        function (Validator $validator) {
            if ($this->somethingElseIsInvalid()) {
                $validator->errors()->add(
                    'field',
                    'Something is wrong with this field!'
                );
            }
        }
    ];
}
```

如前所述，`after` 方法傳回的陣列也可以包含可叫用的類別。這些類別的 `__invoke` 方法會接收 `Illuminate\Validation\Validator` 執行個體：

```php
use App\Validation\ValidateShippingTime;
use App\Validation\ValidateUserStatus;
use Illuminate\Validation\Validator;

/**
 * Get the "after" validation callables for the request.
 */
public function after(): array
{
    return [
        new ValidateUserStatus,
        new ValidateShippingTime,
        function (Validator $validator) {
            //
        }
    ];
}
```

<a name="request-stopping-on-first-validation-rule-failure"></a>
#### 在首次驗證失敗時停止

透過在請求類別中加入 `StopOnFirstFailure` 屬性，您可以告知驗證器在發生單一驗證失敗後，停止驗證所有屬性：

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\Attributes\StopOnFirstFailure;
use Illuminate\Foundation\Http\FormRequest;

#[StopOnFirstFailure]
class StorePostRequest extends FormRequest
{
    // ...
}
```

<a name="request-failing-on-unknown-fields"></a>
#### 在未知欄位上失敗

透過在請求類別中加入 `FailOnUnknownFields` 屬性，您可以指示 Laravel 拒絕任何未由請求驗證規則定義的傳入欄位：

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\Attributes\FailOnUnknownFields;
use Illuminate\Foundation\Http\FormRequest;

#[FailOnUnknownFields]
class StorePostRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'title' => ['required', 'string'],
            'body' => ['required', 'string'],
        ];
    }
}
```

您也可以從 `AppServiceProvider` 為所有表單請求全域啟用此行為：

```php
use Illuminate\Foundation\Http\FormRequest;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    FormRequest::failOnUnknownFields();
}
```

如有需要，您可以將 `false` 傳入屬性，為特定請求停用此行為：

```php
#[FailOnUnknownFields(false)]
class PublicWebhookRequest extends FormRequest
{
    // ...
}
```

拒絕未知欄位可以提供額外的保護，防範類似大量指派的問題，避免非預期的輸入鍵流向應用程式更深處。不過，您仍應設定模型的 `$fillable` / `$guarded` 屬性，並只保存受信任且經過驗證的輸入。

<a name="customizing-the-redirect-location"></a>
#### 自訂重新導向位置

當表單請求驗證失敗時，會產生重新導向回應，將使用者送回先前的位置。不過，您可以自由自訂此行為。為此，您可以在表單請求上使用 `RedirectTo` 屬性：

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\Attributes\RedirectTo;
use Illuminate\Foundation\Http\FormRequest;

#[RedirectTo('/dashboard')]
class StorePostRequest extends FormRequest
{
    // ...
}
```

或者，如果您想將使用者重新導向至具名路由，則可以使用 `RedirectToRoute` 屬性：

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\Attributes\RedirectToRoute;
use Illuminate\Foundation\Http\FormRequest;

#[RedirectToRoute('dashboard')]
class StorePostRequest extends FormRequest
{
    // ...
}
```

<a name="customizing-the-error-bag"></a>
#### 自訂錯誤袋

當表單請求驗證失敗時，錯誤會閃存到 `default` 錯誤袋。如果您需要將錯誤存放在不同的[具名錯誤袋](#named-error-bags)中，可以在表單請求上使用 `ErrorBag` 屬性：

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\Attributes\ErrorBag;
use Illuminate\Foundation\Http\FormRequest;

#[ErrorBag('login')]
class LoginRequest extends FormRequest
{
    // ...
}
```

<a name="authorizing-form-requests"></a>
### 授權表單請求

表單請求類別也包含 `authorize` 方法。在此方法中，您可以判斷經驗證的使用者是否確實有權更新指定的資源。例如，您可以判斷使用者是否確實擁有他們嘗試更新的部落格留言。大多數情況下，您會在此方法中與您的[授權閘道與原則](/docs/{{version}}/authorization)互動：

```php
use App\Models\Comment;

/**
 * Determine if the user is authorized to make this request.
 */
public function authorize(): bool
{
    $comment = Comment::find($this->route('comment'));

    return $comment && $this->user()->can('update', $comment);
}
```

由於所有表單請求都繼承 Laravel 的基底請求類別，我們可以使用 `user` 方法來存取目前經驗證的使用者。另外，請注意上方範例中對 `route` 方法的呼叫。此方法讓您可以存取正在呼叫的路由上定義的 URI 參數，例如下方範例中的 `{comment}` 參數：

```php
Route::post('/comment/{comment}');
```

因此，如果您的應用程式利用了[路由模型繫結](/docs/{{version}}/routing#route-model-binding)，則可以透過將解析後的模型作為請求的屬性來存取，使程式碼更加精簡：

```php
return $this->user()->can('update', $this->comment);
```

如果 `authorize` 方法傳回 `false`，會自動傳回 HTTP 狀態碼 403 的回應，且您的控制器方法不會執行。

如果您打算在應用程式的其他部分處理此請求的授權邏輯，可以完全移除 `authorize` 方法，或直接傳回 `true`：

```php
/**
 * Determine if the user is authorized to make this request.
 */
public function authorize(): bool
{
    return true;
}
```

> [!NOTE]
> 您可以在 `authorize` 方法的簽章中透過型別提示指定所需的任何相依性。它們會透過 Laravel [服務容器](/docs/{{version}}/container)自動解析。

<a name="customizing-the-error-messages"></a>
### 自訂錯誤訊息

您可以透過覆寫 `messages` 方法來自訂表單請求所使用的錯誤訊息。此方法應該傳回一個陣列，包含屬性 / 規則配對及其對應的錯誤訊息：

```php
/**
 * Get the error messages for the defined validation rules.
 *
 * @return array<string, string>
 */
public function messages(): array
{
    return [
        'title.required' => 'A title is required',
        'body.required' => 'A message is required',
    ];
}
```

<a name="customizing-the-validation-attributes"></a>
#### 自訂驗證屬性名稱

許多 Laravel 內建的驗證規則錯誤訊息都包含 `:attribute` 預留位置。如果您想將驗證訊息中的 `:attribute` 預留位置替換為自訂的屬性名稱，可以透過覆寫 `attributes` 方法來指定自訂名稱。此方法應該傳回一組屬性 / 名稱配對的陣列：

```php
/**
 * Get custom attributes for validator errors.
 *
 * @return array<string, string>
 */
public function attributes(): array
{
    return [
        'email' => 'email address',
    ];
}
```

<a name="preparing-input-for-validation"></a>
### 準備驗證用的輸入

如果您需要在套用驗證規則之前準備或清理請求中的任何資料，可以使用 `prepareForValidation` 方法：

```php
use Illuminate\Support\Str;

/**
 * Prepare the data for validation.
 */
protected function prepareForValidation(): void
{
    $this->merge([
        'slug' => Str::slug($this->slug),
    ]);
}
```

同樣地，如果您需要在驗證完成後正規化任何請求資料，可以使用 `passedValidation` 方法：

```php
/**
 * Handle a passed validation attempt.
 */
protected function passedValidation(): void
{
    $this->replace(['name' => 'Taylor']);
}
```

<a name="manually-creating-validators"></a>
## 手動建立驗證器

如果您不想使用請求上的 `validate` 方法，可以使用 `Validator` [門面](/docs/{{version}}/facades)手動建立驗證器執行個體。門面上的 `make` 方法會產生新的驗證器執行個體：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Validator;

class PostController extends Controller
{
    /**
     * Store a new blog post.
     */
    public function store(Request $request): RedirectResponse
    {
        $validator = Validator::make($request->all(), [
            'title' => ['required', 'unique:posts', 'max:255'],
            'body' => ['required'],
        ]);

        if ($validator->fails()) {
            return redirect('/post/create')
                ->withErrors($validator)
                ->withInput();
        }

        // Retrieve the validated input...
        $validated = $validator->validated();

        // Retrieve a portion of the validated input...
        $validated = $validator->safe()->only(['name', 'email']);
        $validated = $validator->safe()->except(['name', 'email']);

        // Store the blog post...

        return redirect('/posts');
    }
}
```

傳遞給 `make` 方法的第一個引數是要驗證的資料。第二個引數是應該套用至資料的驗證規則陣列。

在判斷請求驗證是否失敗後，您可以使用 `withErrors` 方法將錯誤訊息閃存到工作階段。使用此方法時，重新導向後 `$errors` 變數會自動與您的視圖分享，讓您可以輕鬆地將錯誤顯示給使用者。`withErrors` 方法接受驗證器、`MessageBag` 或 PHP `array`。

#### 在首次驗證失敗時停止

`stopOnFirstFailure` 方法會告知驗證器在發生單一驗證失敗後，停止驗證所有屬性：

```php
if ($validator->stopOnFirstFailure()->fails()) {
    // ...
}
```

<a name="automatic-redirection"></a>
### 自動重新導向

如果您想手動建立驗證器執行個體，但仍想利用 HTTP 請求的 `validate` 方法所提供的自動重新導向，可以在現有的驗證器執行個體上呼叫 `validate` 方法。如果驗證失敗，使用者會自動被重新導向，或者在 XHR 請求的情況下，會[傳回 JSON 回應](#validation-error-response-format)：

```php
Validator::make($request->all(), [
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
])->validate();
```

如果驗證失敗，您可以使用 `validateWithBag` 方法將錯誤訊息存放在[具名錯誤袋](#named-error-bags)中：

```php
Validator::make($request->all(), [
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
])->validateWithBag('post');
```

<a name="named-error-bags"></a>
### 具名錯誤袋

如果單一頁面中有多個表單，您可能希望為包含驗證錯誤的 `MessageBag` 命名，讓您可以擷取特定表單的錯誤訊息。為此，請將名稱作為第二個引數傳入 `withErrors`：

```php
return redirect('/register')->withErrors($validator, 'login');
```

然後您就可以從 `$errors` 變數存取具名的 `MessageBag` 執行個體：

```blade
{{ $errors->login->first('email') }}
```

<a name="manual-customizing-the-error-messages"></a>
### 自訂錯誤訊息

如有需要，您可以提供驗證器執行個體應該使用的自訂錯誤訊息，取代 Laravel 提供的預設錯誤訊息。指定自訂訊息有幾種方式。首先，您可以將自訂訊息作為第三個引數傳入 `Validator::make` 方法：

```php
$validator = Validator::make($input, $rules, $messages = [
    'required' => 'The :attribute field is required.',
]);
```

在此範例中，`:attribute` 預留位置會被替換為要驗證欄位的實際名稱。您也可以在驗證訊息中使用其他預留位置。例如：

```php
$messages = [
    'same' => 'The :attribute and :other must match.',
    'size' => 'The :attribute must be exactly :size.',
    'between' => 'The :attribute value :input is not between :min - :max.',
    'in' => 'The :attribute must be one of the following types: :values',
];
```

<a name="specifying-a-custom-message-for-a-given-attribute"></a>
#### 為指定屬性指定自訂訊息

有時您可能只想為特定屬性指定自訂錯誤訊息。您可以使用「點」記法來做到。先指定屬性的名稱，接著指定規則：

```php
$messages = [
    'email.required' => 'We need to know your email address!',
];
```

<a name="specifying-custom-attribute-values"></a>
#### 指定自訂屬性值

許多 Laravel 內建的錯誤訊息都包含 `:attribute` 預留位置，會替換為要驗證的欄位或屬性名稱。若要為特定欄位自訂用來取代這些預留位置的值，您可以將自訂屬性的陣列作為第四個引數傳入 `Validator::make` 方法：

```php
$validator = Validator::make($input, $rules, $messages, [
    'email' => 'email address',
]);
```

<a name="performing-additional-validation"></a>
### 執行額外驗證

有時您需要在初始驗證完成後執行額外驗證。您可以使用驗證器的 `after` 方法來達成。`after` 方法接受閉包或一組可呼叫物件，並會在驗證完成後被叫用。提供的可呼叫物件會接收 `Illuminate\Validation\Validator` 執行個體，讓您能在必要時新增額外的錯誤訊息：

```php
use Illuminate\Support\Facades\Validator;

$validator = Validator::make(/* ... */);

$validator->after(function ($validator) {
    if ($this->somethingElseIsInvalid()) {
        $validator->errors()->add(
            'field', 'Something is wrong with this field!'
        );
    }
});

if ($validator->fails()) {
    // ...
}
```

如前所述，`after` 方法也接受一組可呼叫物件，如果您的「驗證後」邏輯被封裝在可叫用的類別中，這會特別方便；這些類別會透過其 `__invoke` 方法接收 `Illuminate\Validation\Validator` 執行個體：

```php
use App\Validation\ValidateShippingTime;
use App\Validation\ValidateUserStatus;

$validator->after([
    new ValidateUserStatus,
    new ValidateShippingTime,
    function ($validator) {
        // ...
    },
]);
```

<a name="working-with-validated-input"></a>
## 處理已驗證的輸入

使用表單請求或手動建立的驗證器實例驗證傳入的請求資料後，您可能希望擷取實際經過驗證的傳入請求資料。這可以透過幾種方式達成。首先，您可以在表單請求或驗證器實例上呼叫 `validated` 方法。此方法會傳回經過驗證的資料陣列：

```php
$validated = $request->validated();

$validated = $validator->validated();
```

或者，您可以在表單請求或驗證器實例上呼叫 `safe` 方法。此方法會傳回 `Illuminate\Support\ValidatedInput` 的實例。此物件提供 `only`、`except` 與 `all` 方法，用來擷取已驗證資料的子集或整個已驗證資料陣列：

```php
$validated = $request->safe()->only(['name', 'email']);

$validated = $request->safe()->except(['name', 'email']);

$validated = $request->safe()->all();
```

此外，`Illuminate\Support\ValidatedInput` 實例可以迭代，也可以像陣列一樣存取：

```php
// Validated data may be iterated...
foreach ($request->safe() as $key => $value) {
    // ...
}

// Validated data may be accessed as an array...
$validated = $request->safe();

$email = $validated['email'];
```

如果您想將額外欄位加入已驗證的資料，可以呼叫 `merge` 方法：

```php
$validated = $request->safe()->merge(['name' => 'Taylor Otwell']);
```

如果您想將已驗證的資料擷取為[集合](/docs/{{version}}/collections)實例，可以呼叫 `collect` 方法：

```php
$collection = $request->safe()->collect();
```

<a name="working-with-error-messages"></a>
## 處理錯誤訊息

在 `Validator` 實例上呼叫 `errors` 方法後，您會收到 `Illuminate\Support\MessageBag` 實例，它提供了各種便利的方法來處理錯誤訊息。自動提供給所有視圖的 `$errors` 變數也是 `MessageBag` 類別的實例。

<a name="retrieving-the-first-error-message-for-a-field"></a>
#### 擷取欄位的第一則錯誤訊息

若要擷取指定欄位的第一則錯誤訊息，請使用 `first` 方法：

```php
$errors = $validator->errors();

echo $errors->first('email');
```

<a name="retrieving-all-error-messages-for-a-field"></a>
#### 擷取欄位的所有錯誤訊息

如果您需要擷取指定欄位所有訊息所組成的陣列，請使用 `get` 方法：

```php
foreach ($errors->get('email') as $message) {
    // ...
}
```

如果您正在驗證陣列表單欄位，您可以使用 `*` 字元來擷取陣列每個元素的所有訊息：

```php
foreach ($errors->get('attachments.*') as $message) {
    // ...
}
```

<a name="retrieving-all-error-messages-for-all-fields"></a>
#### 擷取所有欄位的所有錯誤訊息

若要擷取所有欄位所有訊息所組成的陣列，請使用 `all` 方法：

```php
foreach ($errors->all() as $message) {
    // ...
}
```

<a name="determining-if-messages-exist-for-a-field"></a>
#### 判斷欄位是否有訊息

`has` 方法可用來判斷指定欄位是否存在任何錯誤訊息：

```php
if ($errors->has('email')) {
    // ...
}
```

<a name="specifying-custom-messages-in-language-files"></a>
### 在語言檔案中指定自訂訊息

Laravel 內建的每條驗證規則都有其錯誤訊息，位於應用程式的 `lang/en/validation.php` 檔案中。如果您的應用程式沒有 `lang` 目錄，您可以指示 Laravel 使用 `lang:publish` Artisan 指令來建立它。

在 `lang/en/validation.php` 檔案中，您會找到每條驗證規則的翻譯項目。您可以根據應用程式的需求自由變更或修改這些訊息。

此外，您可以將此檔案複製到其他語言目錄，以翻譯應用程式語言的訊息。如需深入了解 Laravel 的本地化，請查看完整的[本地化說明文件](/docs/{{version}}/localization)。

> [!NOTE]
> 根據預設，Laravel 應用程式骨架不包含 `lang` 目錄。如果您想自訂 Laravel 的語言檔案，可以透過 `lang:publish` Artisan 指令發佈它們。

<a name="custom-messages-for-specific-attributes"></a>
#### 特定屬性的自訂訊息

您可以在應用程式的驗證語言檔案中，為指定的屬性與規則組合自訂錯誤訊息。為此，請將訊息自訂內容加入到應用程式的 `lang/xx/validation.php` 語言檔案的 `custom` 陣列中：

```php
'custom' => [
    'email' => [
        'required' => 'We need to know your email address!',
        'max' => 'Your email address is too long!'
    ],
],
```

<a name="specifying-attribute-in-language-files"></a>
### 在語言檔案中指定屬性

許多 Laravel 內建的錯誤訊息都包含 `:attribute` 預留位置，會替換為要驗證的欄位或屬性名稱。如果您想將驗證訊息中的 `:attribute` 部分替換為自訂值，您可以在 `lang/xx/validation.php` 語言檔案的 `attributes` 陣列中指定自訂屬性名稱：

```php
'attributes' => [
    'email' => 'email address',
],
```

> [!NOTE]
> 根據預設，Laravel 應用程式骨架不包含 `lang` 目錄。如果您想自訂 Laravel 的語言檔案，可以透過 `lang:publish` Artisan 指令發佈它們。

<a name="specifying-values-in-language-files"></a>
### 在語言檔案中指定值

Laravel 內建的某些驗證規則錯誤訊息包含 `:value` 預留位置，會替換為請求屬性的目前值。不過，您偶爾可能需要將驗證訊息中的 `:value` 部分替換為自訂的值表示法。例如，請看以下規則：當 `payment_type` 的值為 `cc` 時，要求信用卡號為必填：

```php
Validator::make($request->all(), [
    'credit_card_number' => ['required_if:payment_type,cc']
]);
```

如果此驗證規則失敗，會產生以下錯誤訊息：

```text
The credit card number field is required when payment type is cc.
```

您可以在 `lang/xx/validation.php` 語言檔案中定義 `values` 陣列，指定更友善的值表示法，而不是直接將 `cc` 顯示為付款類型的值：

```php
'values' => [
    'payment_type' => [
        'cc' => 'credit card'
    ],
],
```

> [!NOTE]
> 根據預設，Laravel 應用程式骨架不包含 `lang` 目錄。如果您想自訂 Laravel 的語言檔案，可以透過 `lang:publish` Artisan 指令發佈它們。

定義此值後，驗證規則會產生以下錯誤訊息：

```text
The credit card number field is required when payment type is credit card.
```

<a name="available-validation-rules"></a>
## 可用的驗證規則

以下列出所有可用的驗證規則及其功能：

<style>
    .collection-method-list > p {
        columns: 10.8em 3; -moz-columns: 10.8em 3; -webkit-columns: 10.8em 3;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
</style>

#### 布林值

<div class="collection-method-list" markdown="1">

[Accepted](#rule-accepted)
[Accepted If](#rule-accepted-if)
[Boolean](#rule-boolean)
[Declined](#rule-declined)
[Declined If](#rule-declined-if)

</div>

#### 字串

<div class="collection-method-list" markdown="1">

[Active URL](#rule-active-url)
[Alpha](#rule-alpha)
[Alpha Dash](#rule-alpha-dash)
[Alpha Numeric](#rule-alpha-num)
[Ascii](#rule-ascii)
[Confirmed](#rule-confirmed)
[Current Password](#rule-current-password)
[Different](#rule-different)
[Doesnt Start With](#rule-doesnt-start-with)
[Doesnt End With](#rule-doesnt-end-with)
[Email](#rule-email)
[Ends With](#rule-ends-with)
[Enum](#rule-enum)
[Hex Color](#rule-hex-color)
[In](#rule-in)
[IP Address](#rule-ip)
[JSON](#rule-json)
[Lowercase](#rule-lowercase)
[MAC Address](#rule-mac)
[Max](#rule-max)
[Min](#rule-min)
[Not In](#rule-not-in)
[Regular Expression](#rule-regex)
[Not Regular Expression](#rule-not-regex)
[Same](#rule-same)
[Size](#rule-size)
[Starts With](#rule-starts-with)
[String](#rule-string)
[Uppercase](#rule-uppercase)
[URL](#rule-url)
[ULID](#rule-ulid)
[UUID](#rule-uuid)

</div>

#### 數字

<div class="collection-method-list" markdown="1">

[Between](#rule-between)
[Decimal](#rule-decimal)
[Different](#rule-different)
[Digits](#rule-digits)
[Digits Between](#rule-digits-between)
[Greater Than](#rule-gt)
[Greater Than Or Equal](#rule-gte)
[Integer](#rule-integer)
[Less Than](#rule-lt)
[Less Than Or Equal](#rule-lte)
[Max](#rule-max)
[Max Digits](#rule-max-digits)
[Min](#rule-min)
[Min Digits](#rule-min-digits)
[Multiple Of](#rule-multiple-of)
[Numeric](#rule-numeric)
[Same](#rule-same)
[Size](#rule-size)

</div>

#### 陣列

<div class="collection-method-list" markdown="1">

[Array](#rule-array)
[Array Keys](#rule-array-keys)
[Between](#rule-between)
[Contains](#rule-contains)
[Doesnt Contain](#rule-doesnt-contain)
[Distinct](#rule-distinct)
[In Array](#rule-in-array)
[In Array Keys](#rule-in-array-keys)
[List](#rule-list)
[Max](#rule-max)
[Min](#rule-min)
[Size](#rule-size)

</div>

#### 日期

<div class="collection-method-list" markdown="1">

[After](#rule-after)
[After Or Equal](#rule-after-or-equal)
[Before](#rule-before)
[Before Or Equal](#rule-before-or-equal)
[Date](#rule-date)
[Date Equals](#rule-date-equals)
[Date Format](#rule-date-format)
[Different](#rule-different)
[Timezone](#rule-timezone)

</div>

#### 檔案

<div class="collection-method-list" markdown="1">

[Between](#rule-between)
[Dimensions](#rule-dimensions)
[Encoding](#rule-encoding)
[Extensions](#rule-extensions)
[File](#rule-file)
[Image](#rule-image)
[Max](#rule-max)
[Min](#rule-min)
[MIME Types](#rule-mimetypes)
[MIME Type By File Extension](#rule-mimes)
[Size](#rule-size)

</div>

#### 資料庫

<div class="collection-method-list" markdown="1">

[Exists](#rule-exists)
[Unique](#rule-unique)

</div>

#### 公用程式

<div class="collection-method-list" markdown="1">

[Any Of](#rule-anyof)
[Bail](#rule-bail)
[Exclude](#rule-exclude)
[Exclude If](#rule-exclude-if)
[Exclude Unless](#rule-exclude-unless)
[Exclude With](#rule-exclude-with)
[Exclude Without](#rule-exclude-without)
[Filled](#rule-filled)
[Missing](#rule-missing)
[Missing If](#rule-missing-if)
[Missing Unless](#rule-missing-unless)
[Missing With](#rule-missing-with)
[Missing With All](#rule-missing-with-all)
[Nullable](#rule-nullable)
[Present](#rule-present)
[Present If](#rule-present-if)
[Present Unless](#rule-present-unless)
[Present With](#rule-present-with)
[Present With All](#rule-present-with-all)
[Prohibited](#rule-prohibited)
[Prohibited If](#rule-prohibited-if)
[Prohibited If Accepted](#rule-prohibited-if-accepted)
[Prohibited If Declined](#rule-prohibited-if-declined)
[Prohibited Unless](#rule-prohibited-unless)
[Prohibits](#rule-prohibits)
[Required](#rule-required)
[Required If](#rule-required-if)
[Required If Accepted](#rule-required-if-accepted)
[Required If Declined](#rule-required-if-declined)
[Required Unless](#rule-required-unless)
[Required With](#rule-required-with)
[Required With All](#rule-required-with-all)
[Required Without](#rule-required-without)
[Required Without All](#rule-required-without-all)
[Required Array Keys](#rule-required-array-keys)
[Sometimes](#validating-when-present)

</div>

<a name="rule-builders"></a>
### 規則建構器

除了字串之外，許多驗證規則可以使用 `Illuminate\Validation\Rule` 類別上的方法來定義。這些方法提供 IDE 自動補全，並且可以與字串規則合併使用：

```php
use Illuminate\Validation\Rule;

'name' => [Rule::required(), Rule::string()->max(255)],
'terms' => [Rule::accepted()],
'enabled' => [Rule::boolean()],
'website' => [Rule::nullable(), Rule::activeUrl()],
```

方法名稱使用 camel case，例如 `Rule::hexColor()`、`Rule::macAddress()` 與 `Rule::requiredArrayKeys(['name', 'email'])`。依賴其他欄位的規則會接受欄位名稱或比較值作為引數：

```php
'terms' => [Rule::acceptedIf('account_type', ['personal', 'business'])],
'nickname' => [Rule::excludeWith('name')],
'email' => [Rule::requiredWithout(['phone', 'mobile'])],
'settings' => [Rule::presentIf('account_type', 'business')],
```

`acceptedIf`、`declinedIf`、`missingIf`、`missingUnless`、`presentIf` 與 `presentUnless` 方法接受比較值或比較值陣列。`requiredWith`、`requiredWithAll`、`requiredWithout`、`requiredWithoutAll`、`missingWith`、`missingWithAll`、`presentWith`、`presentWithAll` 與 `prohibits` 等方法接受欄位名稱陣列或多個欄位名稱引數。

正規表示式也可以使用 `regex` 與 `notRegex` 方法來定義：

```php
'username' => [Rule::required(), Rule::regex('/^[a-z]+$/i')],
'code' => [Rule::notRegex('/^test-/i')],
```

<a name="rule-accepted"></a>
#### accepted

要驗證的欄位必須是 `"yes"`、`"on"`、`1`、`"1"`、`true` 或 `"true"`。這對於驗證「服務條款」同意欄位或類似欄位很有用。

<a name="rule-accepted-if"></a>
#### accepted_if:anotherfield,value,...

如果另一個要驗證的欄位等於指定的值，則要驗證的欄位必須是 `"yes"`、`"on"`、`1`、`"1"`、`true` 或 `"true"`。這對於驗證「服務條款」同意欄位或類似欄位很有用。

<a name="rule-active-url"></a>
#### active_url

根據 PHP 的 `dns_get_record` 函式，要驗證的欄位必須具有有效的 A 或 AAAA 記錄。提供的 URL 的主機名稱會先使用 `parse_url` PHP 函式擷取，再傳遞給 `dns_get_record`。

在測試會執行 DNS 查詢的驗證規則（例如 `active_url` 與 `email:dns`）時，您可以使用 `Validator::fakeDnsLookups` 方法。這會模擬 DNS 查詢，同時保留規則的其他驗證行為：

```php
use Illuminate\Support\Facades\Validator;

Validator::fakeDnsLookups();
```

<a name="rule-after"></a>
#### after:_date_

要驗證的欄位必須是給定日期之後的值。日期會傳入 PHP 的 `strtotime` 函式，以轉換為有效的 `DateTime` 實例：

```php
'start_date' => ['required', 'date', 'after:tomorrow']
```

除了傳遞由 `strtotime` 評估的日期字串之外，您也可以指定另一個欄位來與日期進行比較：

```php
'finish_date' => ['required', 'date', 'after:start_date']
```

為了方便，以日期為基礎的規則可以使用流暢的 `date` 規則建構器來建構：

```php
use Illuminate\Validation\Rule;

'start_date' => [
    'required',
    Rule::date()->after(today()->addDays(7)),
],
```

`afterToday` 與 `todayOrAfter` 方法可用來以流暢方式分別表達日期必須在今日之後，或必須為今日或今日之後：

```php
'start_date' => [
    'required',
    Rule::date()->afterToday(),
],
```

<a name="rule-after-or-equal"></a>
#### after\_or\_equal:_date_

要驗證的欄位必須是等於或晚於給定日期的值。如需更多資訊，請參閱 [after](#rule-after) 規則。

為了方便，以日期為基礎的規則可以使用流暢的 `date` 規則建構器來建構：

```php
use Illuminate\Validation\Rule;

'start_date' => [
    'required',
    Rule::date()->afterOrEqual(today()->addDays(7)),
],
```

<a name="rule-anyof"></a>
#### anyOf

`Rule::anyOf` 驗證規則可讓您指定要驗證的欄位必須滿足任一組給定的驗證規則集。例如，以下規則會驗證 `username` 欄位必須是電子郵件地址，或是至少 6 個字元的英數字字串（包含連字號）：

```php
use Illuminate\Validation\Rule;

'username' => [
    'required',
    Rule::anyOf([
        ['string', 'email'],
        ['string', 'alpha_dash', 'min:6'],
    ]),
],
```

<a name="rule-alpha"></a>
#### alpha

要驗證的欄位必須完全由 [\p{L}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AL%3A%5D&g=&i=) 與 [\p{M}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AM%3A%5D&g=&i=) 中包含的 Unicode 字母字元組成。

若要將此驗證規則限制為 ASCII 範圍（`a-z` 與 `A-Z`）內的字元，您可以為驗證規則提供 `ascii` 選項：

```php
'username' => ['alpha:ascii'],
```

<a name="rule-alpha-dash"></a>
#### alpha_dash

要驗證的欄位必須完全由 [\p{L}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AL%3A%5D&g=&i=)、[\p{M}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AM%3A%5D&g=&i=)、[\p{N}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AN%3A%5D&g=&i=) 中包含的 Unicode 英數字字元組成，並包含 ASCII 連字號（`-`）與 ASCII 底線（`_`）。

若要將此驗證規則限制為 ASCII 範圍（`a-z`、`A-Z` 與 `0-9`）內的字元，您可以為驗證規則提供 `ascii` 選項：

```php
'username' => ['alpha_dash:ascii'],
```

<a name="rule-alpha-num"></a>
#### alpha_num

要驗證的欄位必須完全由 [\p{L}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AL%3A%5D&g=&i=)、[\p{M}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AM%3A%5D&g=&i=) 與 [\p{N}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AN%3A%5D&g=&i=) 中包含的 Unicode 英數字字元組成。

若要將此驗證規則限制為 ASCII 範圍（`a-z`、`A-Z` 與 `0-9`）內的字元，您可以為驗證規則提供 `ascii` 選項：

```php
'username' => ['alpha_num:ascii'],
```

<a name="rule-array"></a>
#### array

要驗證的欄位必須是 PHP `array`。

當為 `array` 規則提供額外的值時，輸入陣列中的每個鍵都必須存在於提供給規則的值清單中。在以下範例中，輸入陣列中的 `admin` 鍵無效，因為它不在提供給 `array` 規則的值清單中：

```php
use Illuminate\Support\Facades\Validator;

$input = [
    'user' => [
        'name' => 'Taylor Otwell',
        'username' => 'taylorotwell',
        'admin' => true,
    ],
];

Validator::make($input, [
    'user' => ['array:name,username'],
]);
```

一般而言，您應該一律指定允許出現在陣列中的陣列鍵。

<a name="rule-array-keys"></a>
#### array_keys:_foo_,_bar_,...

要驗證的欄位必須是 PHP `array`，且其所有鍵都包含在給定的清單中。至少必須提供一個鍵：

```php
'user' => ['array_keys:name,username'],
```

為了方便，您可以使用 `Rule::arrayKeys` 方法：

```php
'user' => [Rule::arrayKeys('name', 'username')],
```

<a name="rule-ascii"></a>
#### ascii

要驗證的欄位必須完全由 7 位元 ASCII 字元組成。

<a name="rule-bail"></a>
#### bail

在首次驗證失敗後，停止對該欄位執行驗證規則。

雖然 `bail` 規則只會在特定欄位遇到驗證失敗時停止驗證該欄位，但 `stopOnFirstFailure` 方法會告知驗證器在發生單一驗證失敗後，停止驗證所有屬性：

```php
if ($validator->stopOnFirstFailure()->fails()) {
    // ...
}
```

<a name="rule-before"></a>
#### before:_date_

要驗證的欄位必須是給定日期之前的值。日期會傳入 PHP 的 `strtotime` 函式，以轉換為有效的 `DateTime` 實例。此外，與 [after](#rule-after) 規則相同，也可以提供另一個要驗證的欄位名稱作為 `date` 的值。

為了方便，以日期為基礎的規則也可以使用流暢的 `date` 規則建構器來建構：

```php
use Illuminate\Validation\Rule;

'start_date' => [
    'required',
    Rule::date()->before(today()->subDays(7)),
],
```

`beforeToday` 與 `todayOrBefore` 方法可用來以流暢方式分別表達日期必須在今日之前，或必須為今日或今日之前：

```php
'start_date' => [
    'required',
    Rule::date()->beforeToday(),
],
```

<a name="rule-before-or-equal"></a>
#### before\_or\_equal:_date_

要驗證的欄位必須是給定日期之前或相等的值。日期會傳入 PHP 的 `strtotime` 函式，以轉換為有效的 `DateTime` 實例。此外，與 [after](#rule-after) 規則相同，也可以提供另一個要驗證的欄位名稱作為 `date` 的值。

為了方便，以日期為基礎的規則也可以使用流暢的 `date` 規則建構器來建構：

```php
use Illuminate\Validation\Rule;

'start_date' => [
    'required',
    Rule::date()->beforeOrEqual(today()->subDays(7)),
],
```

<a name="rule-between"></a>
#### between:_min_,_max_

要驗證的欄位大小必須介於給定的 _min_ 與 _max_ 之間（包含邊界）。字串、數值、陣列與檔案會以與 [size](#rule-size) 規則相同的方式進行評估。

<a name="rule-boolean"></a>
#### boolean

要驗證的欄位必須能夠轉型為布林值。可接受的輸入為 `true`、`false`、`1`、`0`、`"1"` 與 `"0"`。

您可以使用 `strict` 參數，只在欄位的值為 `true` 或 `false` 時才視為有效：

```php
'foo' => ['boolean:strict']
```

或者，您可以使用 `Rule::boolean` 方法，並傳入 `true` 以啟用嚴格驗證：

```php
'foo' => [Rule::boolean(true)],
```

<a name="rule-confirmed"></a>
#### confirmed

要驗證的欄位必須有相符的 `{field}_confirmation` 欄位。例如，如果要驗證的欄位是 `password`，輸入中必須存在相符的 `password_confirmation` 欄位。

您也可以傳入自訂的確認欄位名稱。例如，`confirmed:repeat_username` 會要求 `repeat_username` 欄位與要驗證的欄位相符。

您也可以使用 `Rule::confirmed` 方法，透過 `customField` 方法指定自訂的確認欄位：

```php
'username' => [Rule::confirmed()->customField('repeat_username')],
```

<a name="rule-contains"></a>
#### contains:_foo_,_bar_,...

要驗證的欄位必須是包含所有給定參數值的陣列。由於此規則通常需要您對陣列執行 `implode`，可以使用 `Rule::contains` 方法以流暢方式建構規則：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'roles' => [
        'required',
        'array',
        Rule::contains(['admin', 'editor']),
    ],
]);
```

<a name="rule-doesnt-contain"></a>
#### doesnt_contain:_foo_,_bar_,...

要驗證的欄位必須是不包含任何給定參數值的陣列。由於此規則通常需要您對陣列執行 `implode`，可以使用 `Rule::doesntContain` 方法以流暢方式建構規則：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'roles' => [
        'required',
        'array',
        Rule::doesntContain(['admin', 'editor']),
    ],
]);
```

<a name="rule-current-password"></a>
#### current_password

要驗證的欄位必須與通過身分驗證的使用者密碼相符。您可以使用規則的第一個參數來指定[身分驗證守衛](/docs/{{version}}/authentication)：

```php
'password' => ['current_password:api']
```

或者，您可以使用 `Rule::currentPassword` 方法，並透過 `guard` 方法指定身分驗證守衛：

```php
'password' => [Rule::currentPassword()->guard('api')],
```

<a name="rule-date"></a>
#### date

根據 `strtotime` PHP 函式，要驗證的欄位必須是有效且非相對的日期。

<a name="rule-date-equals"></a>
#### date_equals:_date_

要驗證的欄位必須等於給定的日期。日期會傳入 PHP 的 `strtotime` 函式，以轉換為有效的 `DateTime` 實例。

為了方便，以日期為基礎的規則可以使用流暢的 `date` 規則建構器來建構：

```php
use Illuminate\Validation\Rule;

'start_date' => [Rule::date()->equals('2026-01-01')],
```

`equals` 方法接受日期字串、`DateTimeInterface` 實例，或另一個要比較的欄位名稱。

<a name="rule-date-format"></a>
#### date_format:_format_,...

要驗證的欄位必須符合其中一個給定的 _format_。驗證欄位時，您應該**擇一**使用 `date` 或 `date_format`，而不是兩者同時使用。此驗證規則支援 PHP 的 [DateTime](https://www.php.net/manual/en/class.datetime.php) 類別所支援的所有格式。

為了方便，以日期為基礎的規則可以使用流暢的 `date` 規則建構器來建構：

```php
use Illuminate\Validation\Rule;

'start_date' => [
    'required',
    Rule::date()->format('Y-m-d'),
],
```

<a name="rule-decimal"></a>
#### decimal:_min_,_max_

要驗證的欄位必須是數值，且必須具有指定的小數位數：

```php
// Must have exactly two decimal places (9.99)...
'price' => ['decimal:2']

// Must have between 2 and 4 decimal places...
'price' => ['decimal:2,4']
```

<a name="rule-declined"></a>
#### declined

要驗證的欄位必須是 `"no"`、`"off"`、`0`、`"0"`、`false` 或 `"false"`。

<a name="rule-declined-if"></a>
#### declined_if:anotherfield,value,...

如果另一個要驗證的欄位等於指定的值，則要驗證的欄位必須是 `"no"`、`"off"`、`0`、`"0"`、`false` 或 `"false"`。

<a name="rule-different"></a>
#### different:_field_

要驗證的欄位必須與 _field_ 的值不同。

<a name="rule-digits"></a>
#### digits:_value_

要驗證的整數必須具有恰好 _value_ 的長度。

<a name="rule-digits-between"></a>
#### digits_between:_min_,_max_

要驗證的整數長度必須介於給定的 _min_ 與 _max_ 之間。

<a name="rule-dimensions"></a>
#### dimensions

要驗證的檔案必須是符合規則參數所指定尺寸限制的圖片：

```php
'avatar' => ['dimensions:min_width=100,min_height=200']
```

可用的限制為：_min\_width_、_max\_width_、_min\_height_、_max\_height_、_width_、_height_、_ratio_、_min\_ratio_、_max\_ratio_。

_ratio_ 限制應表示為寬度除以高度。這可以指定為像 `3/2` 這樣的分數，或像 `1.5` 這樣的浮點數：

```php
'avatar' => ['dimensions:ratio=3/2']
```

_min\_ratio_ 與 _max\_ratio_ 限制可用來定義可接受長寬比的範圍：

```php
'avatar' => ['dimensions:min_ratio=1/2,max_ratio=3/2']
```

由於此規則需要多個引數，使用 `Rule::dimensions` 方法以流暢方式建構規則通常更方便：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'avatar' => [
        'required',
        Rule::dimensions()
            ->maxWidth(1000)
            ->maxHeight(500)
            ->ratio(3 / 2),
    ],
]);
```

您也可以使用 `minRatio`、`maxRatio` 與 `ratioBetween` 方法以流暢方式定義比例限制：

```php
Rule::dimensions()->ratioBetween(min: 1 / 2, max: 3 / 2);
```

<a name="rule-distinct"></a>
#### distinct

驗證陣列時，要驗證的欄位不得有任何重複值：

```php
'foo.*.id' => ['distinct']
```

distinct 規則預設使用寬鬆的變數比較。若要使用嚴格比較，您可以將 `strict` 參數加入驗證規則定義中：

```php
'foo.*.id' => ['distinct:strict']
```

您可以將 `ignore_case` 加入驗證規則的引數中，讓規則忽略大小寫差異：

```php
'foo.*.id' => ['distinct:ignore_case']
```

或者，您可以使用 `Rule::distinct` 方法，並視需要串連 `strict` 與 `ignoreCase` 方法：

```php
'foo.*.id' => [Rule::distinct()->strict()->ignoreCase()],
```

<a name="rule-doesnt-start-with"></a>
#### doesnt_start_with:_foo_,_bar_,...

要驗證的欄位不得以其中一個給定的值開頭。

<a name="rule-doesnt-end-with"></a>
#### doesnt_end_with:_foo_,_bar_,...

要驗證的欄位不得以其中一個給定的值結尾。

<a name="rule-email"></a>
#### email

要驗證的欄位必須格式化為電子郵件地址。此驗證規則使用 [egulias/email-validator](https://github.com/egulias/EmailValidator) 套件來驗證電子郵件地址。根據預設，會套用 `RFCValidation` 驗證器，但您也可以套用其他驗證樣式：

```php
'email' => ['email:rfc,dns']
```

上述範例會套用 `RFCValidation` 與 `DNSCheckValidation` 驗證。以下是您可以套用的完整驗證樣式清單：

<div class="content-list" markdown="1">

- `rfc`: `RFCValidation` - 根據[支援的 RFC](https://github.com/egulias/EmailValidator?tab=readme-ov-file#supported-rfcs)驗證電子郵件地址。
- `strict`: `NoRFCWarningsValidation` - 根據[支援的 RFC](https://github.com/egulias/EmailValidator?tab=readme-ov-file#supported-rfcs)驗證電子郵件，並在發現警告時視為失敗（例如結尾句點與多個連續句點）。
- `dns`: `DNSCheckValidation` - 確保電子郵件地址的網域具有有效的 MX 記錄。
- `spoof`: `SpoofCheckValidation` - 確保電子郵件地址不包含同形異義字或欺騙性的 Unicode 字元。
- `filter`: `FilterEmailValidation` - 確保電子郵件地址根據 PHP 的 `filter_var` 函式有效。
- `filter_unicode`: `FilterEmailValidation::unicode()` - 確保電子郵件地址根據 PHP 的 `filter_var` 函式有效，並允許部分 Unicode 字元。

</div>

為了方便，可以使用流暢的規則建構器來建構電子郵件驗證規則：

```php
use Illuminate\Validation\Rule;

$request->validate([
    'email' => [
        'required',
        Rule::email()
            ->rfcCompliant(strict: false)
            ->validateMxRecord()
            ->preventSpoofing()
    ],
]);
```

`dns` 驗證器會執行實際的 DNS 查詢，以確認地址的網域具有有效的 MX 記錄。它不會判斷個別信箱是否存在。

由於您的測試不應依賴實際的 DNS 查詢，您可以使用 `Validator::fakeDnsLookups` 方法來[模擬 DNS 查詢](#rule-active-url)，同時讓其他要求的驗證（例如 `rfc`）繼續執行：

```php
use Illuminate\Support\Facades\Validator;

Validator::fakeDnsLookups();
```

這可讓您的應用程式在測試時繼續使用現有的驗證規則：

```php
'email' => ['required', 'email:rfc,dns'],
```

> [!WARNING]
> `dns` 與 `spoof` 驗證器需要 PHP 的 `intl` 擴充功能。

<a name="rule-encoding"></a>
#### encoding:*encoding_type*

要驗證的欄位必須符合指定的字元編碼。此規則使用 PHP 的 `mb_check_encoding` 函式來驗證指定檔案或字串值的編碼。為了方便，可以使用 Laravel 的流暢檔案規則建構器來建構 `encoding` 規則：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rules\File;

Validator::validate($input, [
    'attachment' => [
        'required',
        File::types(['csv'])
            ->encoding('utf-8'),
    ],
]);
```

<a name="rule-ends-with"></a>
#### ends_with:_foo_,_bar_,...

要驗證的欄位必須以其中一個給定的值結尾。

<a name="rule-enum"></a>
#### enum

`Enum` 規則是以類別為基礎的規則，用來驗證要驗證的欄位是否包含有效的列舉值。`Enum` 規則接受列舉的名稱作為其唯一的建構函式引數。驗證基本型別值時，應為 `Enum` 規則提供 backed Enum：

```php
use App\Enums\ServerStatus;
use Illuminate\Validation\Rule;

$request->validate([
    'status' => [Rule::enum(ServerStatus::class)],
]);
```

`Enum` 規則的 `only` 與 `except` 方法可用來限制哪些列舉成員應被視為有效：

```php
Rule::enum(ServerStatus::class)
    ->only([ServerStatus::Pending, ServerStatus::Active]);

Rule::enum(ServerStatus::class)
    ->except([ServerStatus::Pending, ServerStatus::Active]);
```

`when` 方法可用來有條件地修改 `Enum` 規則：

```php
use Illuminate\Support\Facades\Auth;
use Illuminate\Validation\Rule;

Rule::enum(ServerStatus::class)
    ->when(
        Auth::user()->isAdmin(),
        fn ($rule) => $rule->only(...),
        fn ($rule) => $rule->only(...),
    );
```

<a name="rule-exclude"></a>
#### exclude

要驗證的欄位會從 `validate` 與 `validated` 方法傳回的請求資料中排除。

<a name="rule-exclude-if"></a>
#### exclude_if:_anotherfield_,_value_

如果 _anotherfield_ 欄位等於 _value_，則要驗證的欄位會從 `validate` 與 `validated` 方法傳回的請求資料中排除。

如果需要複雜的條件排除邏輯，您可以使用 `Rule::excludeIf` 方法。此方法接受布林值或閉包。當傳入閉包時，閉包應傳回 `true` 或 `false`，以指出是否應排除要驗證的欄位：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::excludeIf($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::excludeIf(fn () => $request->user()->is_admin)],
]);
```

<a name="rule-exclude-unless"></a>
#### exclude_unless:_anotherfield_,_value_

除非 _anotherfield_ 欄位等於 _value_，否則要驗證的欄位會從 `validate` 與 `validated` 方法傳回的請求資料中排除。如果 _value_ 為 `null`（`exclude_unless:name,null`），則除非比較欄位為 `null` 或請求資料中缺少比較欄位，否則要驗證的欄位會被排除。

如果需要複雜的條件排除邏輯，您可以使用 `Rule::excludeUnless` 方法。此方法接受布林值或閉包。當傳入閉包時，閉包應傳回 `true` 或 `false`，以指出是否不應排除要驗證的欄位：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::excludeUnless($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::excludeUnless(fn () => $request->user()->is_admin)],
]);
```

<a name="rule-exclude-with"></a>
#### exclude_with:_anotherfield_

如果 _anotherfield_ 欄位存在，則要驗證的欄位會從 `validate` 與 `validated` 方法傳回的請求資料中排除。

<a name="rule-exclude-without"></a>
#### exclude_without:_anotherfield_

如果 _anotherfield_ 欄位不存在，則要驗證的欄位會從 `validate` 與 `validated` 方法傳回的請求資料中排除。

<a name="rule-exists"></a>
#### exists:_table_,_column_

要驗證的欄位必須存在於指定的資料表。

<a name="basic-usage-of-exists-rule"></a>
#### exists 規則的基本用法

```php
'state' => ['exists:states']
```

如果未指定 `column` 選項，則會使用欄位名稱。因此，在此情況下，規則會驗證 `states` 資料表是否包含一筆記錄，其 `state` 欄位值符合請求的 `state` 屬性值。

<a name="specifying-a-custom-column-name"></a>
#### 指定自訂欄位名稱

您可以將資料庫欄位名稱放在資料表名稱之後，明確指定驗證規則應使用的資料庫欄位名稱：

```php
'state' => ['exists:states,abbreviation']
```

有時您可能需要為 `exists` 查詢指定特定的資料庫連線。您可以將連線名稱加在資料表名稱前面來達成：

```php
'email' => ['exists:connection.staff,email']
```

除了直接指定資料表名稱之外，您也可以指定應該用來判斷資料表名稱的 Eloquent 模型：

```php
'user_id' => ['exists:App\Models\User,id']
```

如果您想自訂驗證規則所執行的查詢，可以使用 `Rule` 類別以流暢方式定義規則。

```php
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'email' => [
        'required',
        Rule::exists('staff')->where(function (Builder $query) {
            $query->where('account_id', 1);
        }),
    ],
]);
```

您可以將欄位名稱作為第二個引數提供給 `exists` 方法，明確指定 `Rule::exists` 方法所產生的 `exists` 規則應使用的資料庫欄位名稱：

```php
'state' => [Rule::exists('states', 'abbreviation')],
```

有時您可能想驗證一組值是否存在於資料庫中。您可以將 `exists` 與 [array](#rule-array) 規則都加入要驗證的欄位來達成：

```php
'states' => ['array', Rule::exists('states', 'abbreviation')],
```

當這兩個規則都指派給欄位時，Laravel 會自動建置單一查詢，以判斷所有給定的值是否存在於指定的資料表中。

<a name="rule-extensions"></a>
#### extensions:_foo_,_bar_,...

要驗證的檔案必須具有與所列副檔名之一相符的使用者指派副檔名：

```php
'photo' => ['required', 'extensions:jpg,png'],
```

> [!WARNING]
> 您絕不應只依賴檔案的使用者指派副檔名來驗證檔案。此規則通常應一律與 [mimes](#rule-mimes) 或 [mimetypes](#rule-mimetypes) 規則搭配使用。

<a name="rule-file"></a>
#### file

要驗證的欄位必須是成功上傳的檔案。

<a name="rule-filled"></a>
#### filled

要驗證的欄位存在時不得為空。

<a name="rule-gt"></a>
#### gt:_field_

要驗證的欄位必須大於給定的 _field_ 或 _value_。這兩個欄位必須是相同型別。字串、數值、陣列與檔案會使用與 [size](#rule-size) 規則相同的慣例進行評估。

<a name="rule-gte"></a>
#### gte:_field_

要驗證的欄位必須大於或等於給定的 _field_ 或 _value_。這兩個欄位必須是相同型別。字串、數值、陣列與檔案會使用與 [size](#rule-size) 規則相同的慣例進行評估。

<a name="rule-hex-color"></a>
#### hex_color

要驗證的欄位必須包含 [十六進位](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color) 格式的有效色彩值。

<a name="rule-image"></a>
#### image

要驗證的檔案必須是圖片（jpg、jpeg、png、bmp、gif、webp、avif、heic 或 heif）。

> [!WARNING]
> 根據預設，image 規則不允許 SVG 檔案，因為可能存在 XSS 弱點。如果您需要允許 SVG 檔案，可以為 `image` 規則提供 `allow_svg` 指令（`image:allow_svg`）。

<a name="rule-in"></a>
#### in:_foo_,_bar_,...

要驗證的欄位必須包含在給定的值清單中。由於此規則通常需要您對陣列執行 `implode`，可以使用 `Rule::in` 方法以流暢方式建構規則：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'zones' => [
        'required',
        Rule::in(['first-zone', 'second-zone']),
    ],
]);
```

當 `in` 規則與 `array` 規則合併使用時，輸入陣列中的每個值都必須存在於提供給 `in` 規則的值清單中。在以下範例中，輸入陣列中的 `LAS` 機場代碼無效，因為它不在提供給 `in` 規則的機場清單中：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

$input = [
    'airports' => ['NYC', 'LAS'],
];

Validator::make($input, [
    'airports' => [
        'required',
        'array',
    ],
    'airports.*' => Rule::in(['NYC', 'LIT']),
]);
```

<a name="rule-in-array"></a>
#### in_array:_anotherfield_.*

要驗證的欄位必須存在於 _anotherfield_ 的值中。

<a name="rule-in-array-keys"></a>
#### in_array_keys:_value_.*

要驗證的欄位必須是陣列，且其陣列中至少有一個給定的 _value_ 作為鍵：

```php
'config' => ['array', 'in_array_keys:timezone']
```

<a name="rule-integer"></a>
#### integer

要驗證的欄位必須是整數。

您可以使用 `strict` 參數，只在欄位的型別為 `integer` 時才視為有效。具有整數值的字串會被視為無效：

```php
'age' => ['integer:strict']
```

> [!WARNING]
> 此驗證規則不會驗證輸入是否為「integer」變數型別，只會驗證輸入是否為 PHP 的 `FILTER_VALIDATE_INT` 規則所接受的型別。如果您需要驗證輸入為數字，請將此規則與 [`numeric` 驗證規則](#rule-numeric) 合併使用。

<a name="rule-ip"></a>
#### ip

要驗證的欄位必須是 IP 位址。

您也可以使用 `Rule::ip` 方法，並可選擇將 IP 版本限制為 `4` 或 `6`：

```php
'ip_address' => [Rule::ip()],
'ipv4_address' => [Rule::ip()->version(4)],
'ipv6_address' => [Rule::ip()->version(6)],
```

<a name="ipv4"></a>
#### ipv4

要驗證的欄位必須是 IPv4 位址。

<a name="ipv6"></a>
#### ipv6

要驗證的欄位必須是 IPv6 位址。

<a name="rule-json"></a>
#### json

要驗證的欄位必須是有效的 JSON 字串。

<a name="rule-lt"></a>
#### lt:_field_

要驗證的欄位必須小於給定的 _field_。這兩個欄位必須是相同型別。字串、數值、陣列與檔案會使用與 [size](#rule-size) 規則相同的慣例進行評估。

<a name="rule-lte"></a>
#### lte:_field_

要驗證的欄位必須小於或等於給定的 _field_。這兩個欄位必須是相同型別。字串、數值、陣列與檔案會使用與 [size](#rule-size) 規則相同的慣例進行評估。

<a name="rule-lowercase"></a>
#### lowercase

要驗證的欄位必須是小寫。

<a name="rule-list"></a>
#### list

要驗證的欄位必須是清單形式的陣列。如果陣列的鍵由從 0 到 `count($array) - 1` 的連續數字組成，該陣列會被視為清單。

<a name="rule-mac"></a>
#### mac_address

要驗證的欄位必須是 MAC 位址。

<a name="rule-max"></a>
#### max:_value_

要驗證的欄位必須小於或等於最大 _value_。字串、數值、陣列與檔案會以與 [size](#rule-size) 規則相同的方式進行評估。

<a name="rule-max-digits"></a>
#### max_digits:_value_

要驗證的整數最大長度必須為 _value_。

<a name="rule-mimetypes"></a>
#### mimetypes:_text/plain_,...

要驗證的檔案必須符合其中一個給定的 MIME 類型：

```php
'video' => ['mimetypes:video/avi,video/mpeg,video/quicktime'],

'media' => ['mimetypes:image/*,video/*'],
```

為了判斷上傳檔案的 MIME 類型，會讀取檔案的內容，框架會嘗試猜測 MIME 類型，這可能與用戶端提供的 MIME 類型不同。

<a name="rule-mimes"></a>
#### mimes:_foo_,_bar_,...

要驗證的檔案必須具有與所列副檔名之一相符的 MIME 類型：

```php
'photo' => ['mimes:jpg,bmp,png']
```

即使您只需要指定副檔名，此規則實際上會透過讀取檔案內容並猜測其 MIME 類型來驗證檔案的 MIME 類型。完整的 MIME 類型及其對應副檔名清單可於以下位置找到：

[https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types](https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types)

<a name="mime-types-and-extensions"></a>
#### MIME 類型與副檔名

此驗證規則不會驗證 MIME 類型與使用者指派給檔案的副檔名是否一致。例如，`mimes:png` 驗證規則會將包含有效 PNG 內容的檔案視為有效的 PNG 圖片，即使檔案名稱為 `photo.txt`。如果您想驗證檔案的使用者指派副檔名，可以使用 [extensions](#rule-extensions) 規則。

> [!WARNING]
> 通過圖片驗證並不能防止檔案在儲存為 `.php` 副檔名時被當作 PHP 執行。以 GIF 或 JPEG 魔術位元組開頭的檔案可以通過 `mimes:gif` 或 `mimes:jpg` 驗證，同時包含 PHP 酬載。儲存上傳檔案時，請一律使用系統產生的檔案名稱（例如 `hashName()`），並設定您的網頁伺服器拒絕在儲存目錄內執行 PHP。

<a name="rule-min"></a>
#### min:_value_

要驗證的欄位必須具有最小值 _value_。字串、數值、陣列與檔案會以與 [size](#rule-size) 規則相同的方式進行評估。

<a name="rule-min-digits"></a>
#### min_digits:_value_

要驗證的整數最小長度必須為 _value_。

<a name="rule-multiple-of"></a>
#### multiple_of:_value_

要驗證的欄位必須是 _value_ 的倍數。

<a name="rule-missing"></a>
#### missing

要驗證的欄位不得存在於輸入資料中。

<a name="rule-missing-if"></a>
#### missing_if:_anotherfield_,_value_,...

如果 _anotherfield_ 欄位等於任何一個 _value_，則要驗證的欄位不得存在。

<a name="rule-missing-unless"></a>
#### missing_unless:_anotherfield_,_value_

除非 _anotherfield_ 欄位等於任何一個 _value_，否則要驗證的欄位不得存在。

<a name="rule-missing-with"></a>
#### missing_with:_foo_,_bar_,...

要驗證的欄位_只有在_其他指定欄位中任一存在時才不得存在。

<a name="rule-missing-with-all"></a>
#### missing_with_all:_foo_,_bar_,...

要驗證的欄位_只有在_所有其他指定欄位都存在時才不得存在。

<a name="rule-not-in"></a>
#### not_in:_foo_,_bar_,...

要驗證的欄位不得包含在給定的值清單中。可以使用 `Rule::notIn` 方法以流暢方式建構規則：

```php
use Illuminate\Validation\Rule;

Validator::make($data, [
    'toppings' => [
        'required',
        Rule::notIn(['sprinkles', 'cherries']),
    ],
]);
```

<a name="rule-not-regex"></a>
#### not_regex:_pattern_

要驗證的欄位不得符合給定的正規表示式。

在內部，此規則使用 PHP 的 `preg_match` 函式。指定的模式應遵守 `preg_match` 所需的相同格式，因此也必須包含有效的分隔符號。例如：`'email' => ['not_regex:/^.+$/i']`。

<a name="rule-nullable"></a>
#### nullable

要驗證的欄位可以是 `null`。

<a name="rule-numeric"></a>
#### numeric

要驗證的欄位必須是[數值](https://www.php.net/manual/en/function.is-numeric.php)。

您可以使用 `strict` 參數，只在欄位的值是整數或浮點數型別時才視為有效。數值字串會被視為無效：

```php
'amount' => ['numeric:strict']
```

<a name="rule-present"></a>
#### present

要驗證的欄位必須存在於輸入資料中。

<a name="rule-present-if"></a>
#### present_if:_anotherfield_,_value_,...

如果 _anotherfield_ 欄位等於任何一個 _value_，則要驗證的欄位必須存在。

<a name="rule-present-unless"></a>
#### present_unless:_anotherfield_,_value_

除非 _anotherfield_ 欄位等於任何一個 _value_，否則要驗證的欄位必須存在。

<a name="rule-present-with"></a>
#### present_with:_foo_,_bar_,...

要驗證的欄位_只有在_其他指定欄位中任一存在時才必須存在。

<a name="rule-present-with-all"></a>
#### present_with_all:_foo_,_bar_,...

要驗證的欄位_只有在_所有其他指定欄位都存在時才必須存在。

<a name="rule-prohibited"></a>
#### prohibited

要驗證的欄位必須未提供或為空。如果欄位符合以下條件之一，即為「空」：

<div class="content-list" markdown="1">

- 值是 `null`。
- 值是空字串。
- 值是空陣列或空的 `Countable` 物件。
- 值是上傳的檔案，且路徑為空。

</div>

<a name="rule-prohibited-if"></a>
#### prohibited_if:_anotherfield_,_value_,...

如果 _anotherfield_ 欄位等於任何一個 _value_，則要驗證的欄位必須未提供或為空。如果欄位符合以下條件之一，即為「空」：

<div class="content-list" markdown="1">

- 值是 `null`。
- 值是空字串。
- 值是空陣列或空的 `Countable` 物件。
- 值是上傳的檔案，且路徑為空。

</div>

如果需要複雜的條件禁止邏輯，您可以使用 `Rule::prohibitedIf` 方法。此方法接受布林值或閉包。當傳入閉包時，閉包應傳回 `true` 或 `false`，以指出是否應禁止要驗證的欄位：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::prohibitedIf($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::prohibitedIf(fn () => $request->user()->is_admin)],
]);
```
<a name="rule-prohibited-if-accepted"></a>
#### prohibited_if_accepted:_anotherfield_,...

如果 _anotherfield_ 欄位等於 `"yes"`、`"on"`、`1`、`"1"`、`true` 或 `"true"`，則要驗證的欄位必須未提供或為空。

<a name="rule-prohibited-if-declined"></a>
#### prohibited_if_declined:_anotherfield_,...

如果 _anotherfield_ 欄位等於 `"no"`、`"off"`、`0`、`"0"`、`false` 或 `"false"`，則要驗證的欄位必須未提供或為空。

<a name="rule-prohibited-unless"></a>
#### prohibited_unless:_anotherfield_,_value_,...

除非 _anotherfield_ 欄位等於任何一個 _value_，否則要驗證的欄位必須未提供或為空。如果欄位符合以下條件之一，即為「空」：

<div class="content-list" markdown="1">

- 值是 `null`。
- 值是空字串。
- 值是空陣列或空的 `Countable` 物件。
- 值是上傳的檔案，且路徑為空。

</div>

如果需要複雜的條件禁止邏輯，您可以使用 `Rule::prohibitedUnless` 方法。此方法接受布林值或閉包。當傳入閉包時，閉包應傳回 `true` 或 `false`，以指出是否不應禁止要驗證的欄位：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::prohibitedUnless($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::prohibitedUnless(fn () => $request->user()->is_admin)],
]);
```

<a name="rule-prohibits"></a>
#### prohibits:_anotherfield_,...

如果要驗證的欄位並非未提供或為空，則 _anotherfield_ 中的所有欄位都必須未提供或為空。如果欄位符合以下條件之一，即為「空」：

<div class="content-list" markdown="1">

- 值是 `null`。
- 值是空字串。
- 值是空陣列或空的 `Countable` 物件。
- 值是上傳的檔案，且路徑為空。

</div>

<a name="rule-regex"></a>
#### regex:_pattern_

要驗證的欄位必須符合給定的正規表示式。

在內部，此規則使用 PHP 的 `preg_match` 函式。指定的模式應遵守 `preg_match` 所需的相同格式，因此也必須包含有效的分隔符號。例如：`'email' => ['regex:/^.+@.+$/i']`。

<a name="rule-required"></a>
#### required

要驗證的欄位必須存在於輸入資料中且不得為空。如果欄位符合以下條件之一，即為「空」：

<div class="content-list" markdown="1">

- 值是 `null`。
- 值是空字串。
- 值是空陣列或空的 `Countable` 物件。
- 值是上傳的檔案，且沒有路徑。

</div>

<a name="rule-required-if"></a>
#### required_if:_anotherfield_,_value_,...

如果 _anotherfield_ 欄位等於任何一個 _value_，則要驗證的欄位必須存在且不得為空。

如果您想為 `required_if` 規則建構更複雜的條件，可以使用 `Rule::requiredIf` 方法。此方法接受布林值或閉包。當傳入閉包時，閉包應傳回 `true` 或 `false`，以指出要驗證的欄位是否為必填：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::requiredIf($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::requiredIf(fn () => $request->user()->is_admin)],
]);
```

<a name="rule-required-if-accepted"></a>
#### required_if_accepted:_anotherfield_,...

如果 _anotherfield_ 欄位等於 `"yes"`、`"on"`、`1`、`"1"`、`true` 或 `"true"`，則要驗證的欄位必須存在且不得為空。

<a name="rule-required-if-declined"></a>
#### required_if_declined:_anotherfield_,...

如果 _anotherfield_ 欄位等於 `"no"`、`"off"`、`0`、`"0"`、`false` 或 `"false"`，則要驗證的欄位必須存在且不得為空。

<a name="rule-required-unless"></a>
#### required_unless:_anotherfield_,_value_,...

除非 _anotherfield_ 欄位等於任何一個 _value_，否則要驗證的欄位必須存在且不得為空。這也表示除非 _value_ 為 `null`，否則 _anotherfield_ 必須存在於請求資料中。如果 _value_ 為 `null`（`required_unless:name,null`），則除非比較欄位為 `null` 或比較欄位在請求資料中缺少，否則要驗證的欄位為必填。

如果您想為 `required_unless` 規則建構更複雜的條件，可以使用 `Rule::requiredUnless` 方法。此方法接受布林值或閉包。當傳入閉包時，閉包應傳回 `true` 或 `false`，以指出要驗證的欄位是否不必填：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::requiredUnless($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::requiredUnless(fn () => $request->user()->is_admin)],
]);
```

<a name="rule-required-with"></a>
#### required_with:_foo_,_bar_,...

要驗證的欄位_只有在_其他指定欄位中任一存在且不為空時，才必須存在且不得為空。

<a name="rule-required-with-all"></a>
#### required_with_all:_foo_,_bar_,...

要驗證的欄位_只有在_所有其他指定欄位都存在且不為空時，才必須存在且不得為空。

<a name="rule-required-without"></a>
#### required_without:_foo_,_bar_,...

要驗證的欄位_只有在_其他指定欄位中任一為空或不存在時，才必須存在且不得為空。

<a name="rule-required-without-all"></a>
#### required_without_all:_foo_,_bar_,...

要驗證的欄位_只有在_所有其他指定欄位都為空或不存在時，才必須存在且不得為空。

<a name="rule-required-array-keys"></a>
#### required_array_keys:_foo_,_bar_,...

要驗證的欄位必須是陣列，且至少必須包含指定的鍵。

<a name="rule-same"></a>
#### same:_field_

給定的 _field_ 必須與要驗證的欄位相符。

<a name="rule-size"></a>
#### size:_value_

要驗證的欄位大小必須符合給定的 _value_。對於字串資料，_value_ 對應字元數。對於數值資料，_value_ 對應給定的整數值（屬性也必須具有 `numeric` 或 `integer` 規則）。對於陣列，_size_ 對應陣列的 `count`。對於檔案，_size_ 對應以千位元組計的檔案大小。讓我們看一些範例：

```php
// Validate that a string is exactly 12 characters long...
'title' => ['size:12'];

// Validate that a provided integer equals 10...
'seats' => ['integer', 'size:10'];

// Validate that an array has exactly 5 elements...
'tags' => ['array', 'size:5'];

// Validate that an uploaded file is exactly 512 kilobytes...
'image' => ['file', 'size:512'];
```

<a name="rule-starts-with"></a>
#### starts_with:_foo_,_bar_,...

要驗證的欄位必須以其中一個給定的值開頭。

<a name="rule-string"></a>
#### string

要驗證的欄位必須是字串。如果您想讓欄位也可以是 `null`，應該為欄位指派 `nullable` 規則。

為了方便，也可以使用流暢的 `Rule::string()` 規則建構器來建構字串驗證規則：

```php
use Illuminate\Validation\Rule;

'title' => [
    'required',
    Rule::string()
        ->min(3)
        ->max(255)
        ->alphaDash(ascii: true),
],
```

字串規則建構器提供常用字串限制的方法，包括 `alpha`、`alphaDash`、`alphaNumeric`、`ascii`、`between`、`doesntEndWith`、`doesntStartWith`、`endsWith`、`exactly`、`lowercase`、`max`、`min`、`startsWith` 與 `uppercase`。由於規則建構器是可條件化的，您也可以使用 `when` 與 `unless` 方法來有條件地套用限制。

<a name="rule-timezone"></a>
#### timezone

根據 `DateTimeZone::listIdentifiers` 方法，要驗證的欄位必須是有效的時區識別碼。

[`DateTimeZone::listIdentifiers` 方法接受的引數](https://www.php.net/manual/en/datetimezone.listidentifiers.php)也可以提供給此驗證規則：

```php
'timezone' => ['required', 'timezone:all'];

'timezone' => ['required', 'timezone:Africa'];

'timezone' => ['required', 'timezone:per_country,US'];
```

或者，您可以使用 `Rule::timezone` 方法，並以陣列傳入任何 `listIdentifiers` 引數：

```php
'timezone' => [Rule::timezone(['per_country', 'US'])],
```

<a name="rule-unique"></a>
#### unique:_table_,_column_

要驗證的欄位不得存在於給定的資料表中。

**指定自訂資料表 / 欄位名稱：**

除了直接指定資料表名稱之外，您也可以指定應該用來判斷資料表名稱的 Eloquent 模型：

```php
'email' => ['unique:App\Models\User,email_address']
```

`column` 選項可用來指定欄位對應的資料庫欄位。如果未指定 `column` 選項，則會使用要驗證的欄位名稱。

```php
'email' => ['unique:users,email_address']
```

**指定自訂資料庫連線**

有時您可能需要為驗證器執行的資料庫查詢設定自訂連線。您可以將連線名稱加在資料表名稱前面來達成：

```php
'email' => ['unique:connection.users,email_address']
```

**強制 unique 規則忽略指定的 ID：**

有時您可能希望在 unique 驗證期間忽略指定的 ID。例如，考慮一個包含使用者名稱、電子郵件地址與所在位置的「更新個人資料」畫面。您可能希望確認電子郵件地址是唯一的。不過，如果使用者只變更名稱欄位而沒有變更電子郵件欄位，您不希望擲出驗證錯誤，因為該使用者已經是該電子郵件地址的擁有者。

為了指示驗證器忽略使用者的 ID，我們將使用 `Rule` 類別以流暢方式定義規則。

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'email' => [
        'required',
        Rule::unique('users')->ignore($user->id),
    ],
]);
```

> [!WARNING]
> 您絕不應將任何由使用者控制的請求輸入傳入 `ignore` 方法。相反地，您應該只傳入系統產生的唯一 ID，例如 Eloquent 模型實例中的自動遞增 ID 或 UUID。否則，您的應用程式將容易受到 SQL 插入攻擊。

除了將模型鍵的值傳入 `ignore` 方法之外，您也可以傳入整個模型實例。Laravel 會自動從模型擷取鍵：

```php
Rule::unique('users')->ignore($user);
```

如果您的資料表使用的主鍵欄位名稱不是 `id`，您可以在呼叫 `ignore` 方法時指定欄位名稱：

```php
Rule::unique('users')->ignore($user->id, 'user_id');
```

根據預設，`unique` 規則會檢查與要驗證屬性名稱相符的欄位的唯一性。不過，您可以將不同的欄位名稱作為第二個引數傳入 `unique` 方法：

```php
Rule::unique('users', 'email_address')->ignore($user->id);
```

**新增額外的 Where 子句：**

您可以透過使用 `where` 方法自訂查詢來指定額外的查詢條件。例如，讓我們新增一個查詢條件，將查詢範圍限制為只搜尋 `account_id` 欄位值為 `1` 的記錄：

```php
'email' => Rule::unique('users')->where(fn (Builder $query) => $query->where('account_id', 1))
```

**在唯一性檢查中忽略軟刪除的記錄：**

根據預設，unique 規則在判斷唯一性時會包含軟刪除的記錄。若要從唯一性檢查中排除軟刪除的記錄，您可以叫用 `withoutTrashed` 方法：

```php
Rule::unique('users')->withoutTrashed();
```

如果您的模型使用 `deleted_at` 以外的欄位名稱來表示軟刪除的記錄，您可以在叫用 `withoutTrashed` 方法時提供欄位名稱：

```php
Rule::unique('users')->withoutTrashed('was_deleted_at');
```

<a name="rule-uppercase"></a>
#### uppercase

要驗證的欄位必須是大寫。

<a name="rule-url"></a>
#### url

要驗證的欄位必須是有效的 URL。

如果您想指定應被視為有效的 URL 協定，可以將協定作為驗證規則參數傳入：

```php
'url' => ['url:http,https'],

'game' => ['url:minecraft,steam'],
```

或者，您可以使用 `Rule::url` 方法，透過 `protocols` 方法指定允許的協定：

```php
'url' => [Rule::url()->protocols(['http', 'https'])],
```

<a name="rule-ulid"></a>
#### ulid

要驗證的欄位必須是有效的[通用唯一字典序可排序識別碼](https://github.com/ulid/spec)（ULID）。

<a name="rule-uuid"></a>
#### uuid

要驗證的欄位必須是有效的 RFC 9562（版本 1、3、4、5、6、7 或 8）通用唯一識別碼（UUID）。

您也可以驗證給定的 UUID 是否符合指定版本的 UUID 規格：

```php
'uuid' => ['uuid:4']
```

或者，您可以使用 `Rule::uuid` 方法，並透過 `version` 方法指定 UUID 版本：

```php
'uuid' => [Rule::uuid()->version(4)],
```

<a name="conditionally-adding-rules"></a>
## 有條件地新增規則

<a name="skipping-validation-when-fields-have-certain-values"></a>
#### 當欄位具有特定值時略過驗證

您偶爾可能希望在某個欄位具有特定值時，不要驗證給定的欄位。您可以使用 `exclude_if` 驗證規則來達成。在此範例中，如果 `has_appointment` 欄位的值為 `false`，則不會驗證 `appointment_date` 與 `doctor_name` 欄位：

```php
use Illuminate\Support\Facades\Validator;

$validator = Validator::make($data, [
    'has_appointment' => ['required', 'boolean'],
    'appointment_date' => ['exclude_if:has_appointment,false', 'required', 'date'],
    'doctor_name' => ['exclude_if:has_appointment,false', 'required', 'string'],
]);
```

或者，您可以使用 `exclude_unless` 規則來只在另一個欄位具有特定值時才驗證給定的欄位：

```php
$validator = Validator::make($data, [
    'has_appointment' => ['required', 'boolean'],
    'appointment_date' => ['exclude_unless:has_appointment,true', 'required', 'date'],
    'doctor_name' => ['exclude_unless:has_appointment,true', 'required', 'string'],
]);
```

<a name="validating-when-present"></a>
#### 欄位存在時進行驗證

在某些情況下，您可能希望**僅**在欄位存在於要驗證的資料中時，才對該欄位執行驗證檢查。若要快速達成此目的，請將 `sometimes` 規則加入您的規則清單：

```php
$validator = Validator::make($data, [
    'email' => ['sometimes', 'required', 'email'],
]);
```

在上述範例中，只有在 `email` 欄位存在於 `$data` 陣列中時，才會驗證該欄位。

> [!NOTE]
> 如果您嘗試驗證一個應該始終存在但可以為空的欄位，請查看[關於選填欄位的說明](#a-note-on-optional-fields)。

<a name="complex-conditional-validation"></a>
#### 複雜的條件式驗證

有時您可能希望根據更複雜的條件邏輯來新增驗證規則。例如，您可能希望只在另一個欄位的值大於 100 時，才要求某個欄位為必填。或者，您可能需要兩個欄位只在另一個欄位存在時才具有特定值。新增這些驗證規則不必是件麻煩事。首先，使用您永不變更的_靜態規則_建立 `Validator` 實例：

```php
use Illuminate\Support\Facades\Validator;

$validator = Validator::make($request->all(), [
    'email' => ['required', 'email'],
    'games' => ['required', 'integer', 'min:0'],
]);
```

假設我們的網路應用程式是為了遊戲收藏家而設計。如果遊戲收藏家在我們的應用程式註冊並且擁有超過 100 款遊戲，我們希望他們解釋為什麼擁有這麼多遊戲。例如，也許他們經營遊戲轉售店，或者只是喜歡收藏遊戲。為了有條件地新增這項要求，我們可以在 `Validator` 實例上使用 `sometimes` 方法。

```php
use Illuminate\Support\Fluent;

$validator->sometimes('reason', ['required', 'max:500'], function (Fluent $input) {
    return $input->games >= 100;
});
```

傳遞給 `sometimes` 方法的第一個引數是我們要條件式驗證的欄位名稱。第二個引數是我們想要新增的規則清單。如果作為第三個引數傳入的閉包傳回 `true`，就會新增規則。此方法讓建立複雜的條件式驗證變得輕而易舉。您甚至可以一次為多個欄位新增條件式驗證：

```php
$validator->sometimes(['reason', 'cost'], 'required', function (Fluent $input) {
    return $input->games >= 100;
});
```

> [!NOTE]
> 傳遞給閉包的 `$input` 參數會是 `Illuminate\Support\Fluent` 的實例，可用來存取要驗證的輸入與檔案。

<a name="complex-conditional-array-validation"></a>
#### 複雜的條件式陣列驗證

有時您可能想根據同一個巢狀陣列中的另一個欄位來驗證某個欄位，而您不知道該欄位的索引。在這些情況下，您可以讓閉包接收第二個引數，該引數會是正在驗證的陣列中目前的個別項目：

```php
$input = [
    'channels' => [
        [
            'type' => 'email',
            'address' => 'abigail@example.com',
        ],
        [
            'type' => 'url',
            'address' => 'https://example.com',
        ],
    ],
];

$validator->sometimes('channels.*.address', 'email', function (Fluent $input, Fluent $item) {
    return $item->type === 'email';
});

$validator->sometimes('channels.*.address', 'url', function (Fluent $input, Fluent $item) {
    return $item->type !== 'email';
});
```

與傳遞給閉包的 `$input` 參數相同，當屬性資料是陣列時，`$item` 參數會是 `Illuminate\Support\Fluent` 的實例；否則，它會是字串。

<a name="validating-arrays"></a>
## 驗證陣列

如 [array 驗證規則說明文件](#rule-array)中所討論的，`array` 規則接受允許的陣列鍵清單。如果陣列中存在任何額外的鍵，驗證就會失敗：

```php
use Illuminate\Support\Facades\Validator;

$input = [
    'user' => [
        'name' => 'Taylor Otwell',
        'username' => 'taylorotwell',
        'admin' => true,
    ],
];

Validator::make($input, [
    'user' => ['array:name,username'],
]);
```

一般而言，您應該一律指定允許出現在陣列中的陣列鍵。否則，驗證器的 `validate` 與 `validated` 方法會傳回所有已驗證的資料，包括陣列及其所有鍵，即使這些鍵未由其他巢狀陣列驗證規則驗證也一樣。

<a name="validating-nested-array-input"></a>
### 驗證巢狀陣列輸入

驗證以陣列為基礎的巢狀表單輸入欄位不必是件麻煩事。您可以使用「點記法」來驗證陣列內的屬性。例如，如果傳入的 HTTP 請求包含 `photos[profile]` 欄位，您可以這樣驗證：

```php
use Illuminate\Support\Facades\Validator;

$validator = Validator::make($request->all(), [
    'photos.profile' => ['required', 'image'],
]);
```

您也可以驗證陣列的每個元素。例如，若要驗證給定陣列輸入欄位中的每個電子郵件地址都是唯一的，您可以這樣做：

```php
$validator = Validator::make($request->all(), [
    'users.*.email' => ['email', 'unique:users'],
    'users.*.first_name' => ['required_with:users.*.last_name'],
]);
```

同樣地，您可以在[語言檔案中指定自訂驗證訊息](#custom-messages-for-specific-attributes)時使用 `*` 字元，讓為以陣列為基礎的欄位使用單一驗證訊息變得輕而易舉：

```php
'custom' => [
    'users.*.email' => [
        'unique' => 'Each user must have a unique email address',
    ]
],
```

<a name="accessing-nested-array-data"></a>
#### 存取巢狀陣列資料

有時您可能需要在為屬性指派驗證規則時，存取給定巢狀陣列元素的值。您可以使用 `Rule::forEach` 方法來達成。`forEach` 方法接受一個閉包，該閉包會針對要驗證的陣列屬性的每次迭代被叫用，並接收屬性的值與明確、完整展開的屬性名稱。閉包應傳回要指派給陣列元素的規則陣列：

```php
use App\Rules\HasPermission;
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

$validator = Validator::make($request->all(), [
    'companies.*.id' => Rule::forEach(function (string|null $value, string $attribute) {
        return [
            Rule::exists(Company::class, 'id'),
            new HasPermission('manage-company', $value),
        ];
    }),
]);
```

<a name="error-message-indexes-and-positions"></a>
### 錯誤訊息索引與位置

驗證陣列時，您可能想在應用程式顯示的錯誤訊息中參照驗證失敗之特定項目的索引或位置。為此，您可以將 `:index`（從 `0` 開始）、`:position`（從 `1` 開始）或 `:ordinal-position`（從 `1st` 開始）預留位置加入您的[自訂驗證訊息](#manual-customizing-the-error-messages)中：

```php
use Illuminate\Support\Facades\Validator;

$input = [
    'photos' => [
        [
            'name' => 'BeachVacation.jpg',
            'description' => 'A photo of my beach vacation!',
        ],
        [
            'name' => 'GrandCanyon.jpg',
            'description' => '',
        ],
    ],
];

Validator::validate($input, [
    'photos.*.description' => ['required'],
], [
    'photos.*.description.required' => 'Please describe photo #:position.',
]);
```

在上述範例中，驗證會失敗，使用者會看到下列錯誤：_"Please describe photo #2."_

如有需要，您可以透過 `second-index`、`second-position`、`third-index`、`third-position` 等來參照更深層巢狀的索引與位置。

```php
'photos.*.attributes.*.string' => 'Invalid attribute for photo #:second-position.',
```

<a name="validating-files"></a>
## 驗證檔案

Laravel 提供了各種驗證規則，可用來驗證上傳的檔案，例如 `mimes`、`image`、`min` 與 `max`。雖然您可以在驗證檔案時自由個別指定這些規則，Laravel 也提供了流暢的檔案驗證規則建構器，您可能會覺得很方便：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rules\File;

Validator::validate($input, [
    'attachment' => [
        'required',
        File::types(['mp3', 'wav'])
            ->min(1024)
            ->max(12 * 1024),
    ],
]);
```

<a name="validating-files-file-types"></a>
#### 驗證檔案類型

即使您只需要在叫用 `types` 方法時指定副檔名，此方法實際上會透過讀取檔案內容並猜測其 MIME 類型來驗證檔案的 MIME 類型。完整的 MIME 類型及其對應副檔名清單可於以下位置找到：

[https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types](https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types)

<a name="validating-files-file-sizes"></a>
#### 驗證檔案大小

為了方便，檔案大小下限與上限可以指定為帶有檔案大小單位後綴的字串。支援 `kb`、`mb`、`gb` 與 `tb` 後綴：

```php
File::types(['mp3', 'wav'])
    ->min('1kb')
    ->max('10mb');
```

<a name="validating-files-image-files"></a>
#### 驗證圖片檔案

如果您的應用程式接受使用者上傳的圖片，您可以使用 `File` 規則的 `image` 建構函式方法，確保要驗證的檔案是圖片（jpg、jpeg、png、bmp、gif、webp、avif、heic 或 heif）。

此外，可以使用 `dimensions` 規則來限制圖片的尺寸：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;
use Illuminate\Validation\Rules\File;

Validator::validate($input, [
    'photo' => [
        'required',
        File::image()
            ->min(1024)
            ->max(12 * 1024)
            ->dimensions(Rule::dimensions()->maxWidth(1000)->maxHeight(500)),
    ],
]);
```

> [!NOTE]
> 更多關於驗證圖片尺寸的資訊，請參閱 [dimensions 規則說明文件](#rule-dimensions)。

> [!WARNING]
> 根據預設，`image` 規則不允許 SVG 檔案，因為可能存在 XSS 漏洞。如果您需要允許 SVG 檔案，可以將 `allowSvg: true` 傳入 `image` 規則：`File::image(allowSvg: true)`。

<a name="validating-files-image-dimensions"></a>
#### 驗證圖片尺寸

您也可以驗證圖片的尺寸。例如，若要驗證上傳的圖片寬度至少 1000 像素且高度至少 500 像素，您可以使用 `dimensions` 規則：

```php
use Illuminate\Validation\Rule;
use Illuminate\Validation\Rules\File;

File::image()->dimensions(
    Rule::dimensions()
        ->maxWidth(1000)
        ->maxHeight(500)
);
```

> [!NOTE]
> 更多關於驗證圖片尺寸的資訊，請參閱 [dimensions 規則說明文件](#rule-dimensions)。

<a name="validating-passwords"></a>
## 驗證密碼

為確保密碼具有足夠的複雜度，您可以使用 Laravel 的 `Password` 規則物件：

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rules\Password;

$validator = Validator::make($request->all(), [
    'password' => ['required', 'confirmed', Password::min(8)],
]);
```

`Password` 規則物件可讓您輕鬆自訂應用程式的密碼複雜度要求，例如指定密碼需要至少一個字母、數字、符號或混合大小寫的字元：

```php
// Require at least 8 characters...
Password::min(8);

// Require at most 256 characters...
Password::min(16)->max(256);

// Require at least one letter...
Password::min(8)->letters();

// Require at least one uppercase and one lowercase letter...
Password::min(8)->mixedCase();

// Require at least one number...
Password::min(8)->numbers();

// Require at least one symbol...
Password::min(8)->symbols();
```

此外，您可以使用 `uncompromised` 方法，確保密碼未在公開的密碼資料外洩事件中遭到洩露：

```php
Password::min(8)->uncompromised();
```

在內部，`Password` 規則物件使用 [k 匿名性](https://en.wikipedia.org/wiki/K-anonymity) 模型，透過 [haveibeenpwned.com](https://haveibeenpwned.com) 服務來判斷密碼是否已外洩，而不會犧牲使用者的隱私或安全。

根據預設，如果密碼在資料外洩中至少出現一次，就會被視為已遭洩露。您可以使用 `uncompromised` 方法的第一個引數來自訂此臨界值：

```php
// Ensure the password appears no more than 3 times in the same data leak...
Password::min(8)->uncompromised(3);
```

當然，您可以串接上述範例中的所有方法：

```php
Password::min(8)
    ->max(256)
    ->letters()
    ->mixedCase()
    ->numbers()
    ->symbols()
    ->uncompromised();
```

您可以使用 `toPasswordRulesString` 方法，將 `Password` 規則物件轉換為適合 HTML `passwordrules` 屬性的字串：

```blade
<input
    type="password"
    name="password"
    autocomplete="new-password"
    passwordrules="{{ Password::defaults()->toPasswordRulesString() }}"
/>
```

<a name="defining-default-password-rules"></a>
#### 定義預設密碼規則

您可能會發現將密碼的預設驗證規則指定在應用程式的單一位置很方便。您可以使用 `Password::defaults` 方法輕鬆達成，該方法接受閉包。傳遞給 `defaults` 方法的閉包應傳回 Password 規則的預設設定。通常，`defaults` 規則應該在應用程式的某個服務提供者的 `boot` 方法中呼叫：

```php
use Illuminate\Validation\Rules\Password;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Password::defaults(function () {
        $rule = Password::min(8);

        return $this->app->isProduction()
            ? $rule->mixedCase()->uncompromised()
            : $rule;
    });
}
```

然後，當您想將預設規則套用至要驗證的特定密碼時，可以叫用不帶引數的 `defaults` 方法：

```php
'password' => ['required', Password::defaults()],
```

您偶爾可能想將額外的驗證規則附加到預設密碼驗證規則中。您可以使用 `rules` 方法來達成：

```php
use App\Rules\ZxcvbnRule;

Password::defaults(function () {
    $rule = Password::min(8)->rules([new ZxcvbnRule]);

    // ...
});
```

<a name="deriving-rules-from-json-schemas"></a>
## 從 JSON Schema 推導規則

如果您的應用程式使用 Laravel 的 [JSON Schema](/docs/{{version}}/ai-sdk#tools) 建構器或原始 JSON Schema 定義（例如 [Laravel MCP](/docs/{{version}}/mcp#tool-input-schemas) 中的工具輸入）來說明資料結構描述，您可以使用 `JsonSchema::rules` 方法自動從物件結構描述推導 Laravel 驗證規則：

```php
use Illuminate\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\Validator;

$schema = JsonSchema::object(fn ($s) => [
    'name' => $s->string()->max(50)->required(),
    'age' => $s->integer()->min(18),
    'role' => $s->string()->enum(['admin', 'user'])->required(),
]);

$validator = Validator::make($request->all(), JsonSchema::rules($schema));
```

`JsonSchema::rules` 方法也接受原始 JSON Schema 陣列：

```php
use Illuminate\JsonSchema\JsonSchema;

$rules = JsonSchema::rules([
    'type' => 'object',
    'properties' => [
        'email' => ['type' => 'string', 'format' => 'email'],
    ],
    'required' => ['email'],
]);

// ['email' => ['required', 'string', 'email']]
```

您可以在 Laravel 接受驗證規則的任何地方使用推導出的規則，包括在您的[表單請求](#creating-form-requests)的 `rules` 方法內：

```php
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\JsonSchema\JsonSchema;

class StoreUserRequest extends FormRequest
{
    /**
     * Get the validation rules that apply to the request.
     *
     * @return array<string, \Illuminate\Contracts\Validation\ValidationRule|array<mixed>|string>
     */
    public function rules(): array
    {
        return JsonSchema::rules(JsonSchema::object(fn ($s) => [
            'name' => $s->string()->max(50)->required(),
            'email' => $s->string()->email()->required(),
        ]));
    }
}
```

<a name="custom-validation-rules"></a>
## 自訂驗證規則

<a name="using-rule-objects"></a>
### 使用規則物件

Laravel 提供了各種有用的驗證規則；不過，您可能想指定一些自己的規則。註冊自訂驗證規則的一種方法是使用規則物件。若要產生新的規則物件，您可以使用 `make:rule` Artisan 指令。讓我們使用此指令產生一個驗證字串是否為大寫的規則。Laravel 會將新規則放在 `app/Rules` 目錄中。如果此目錄不存在，Laravel 會在您執行建立規則的 Artisan 指令時建立它：

```shell
php artisan make:rule Uppercase
```

規則建立完成後，我們準備好定義其行為。規則物件包含單一方法：`validate`。此方法會接收屬性名稱、其值，以及一個應在失敗時以驗證錯誤訊息叫用的回呼：

```php
<?php

namespace App\Rules;

use Closure;
use Illuminate\Contracts\Validation\ValidationRule;

class Uppercase implements ValidationRule
{
    /**
     * Run the validation rule.
     */
    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        if (strtoupper($value) !== $value) {
            $fail('The :attribute must be uppercase.');
        }
    }
}
```

規則定義完成後，您可以將規則物件的實例與其他驗證規則一起傳入來將其附加到驗證器：

```php
use App\Rules\Uppercase;

$request->validate([
    'name' => ['required', 'string', new Uppercase],
]);
```

#### 翻譯驗證訊息

除了向 `$fail` 閉包提供字面上的錯誤訊息之外，您也可以提供[翻譯字串鍵](/docs/{{version}}/localization)，並指示 Laravel 翻譯錯誤訊息：

```php
if (strtoupper($value) !== $value) {
    $fail('validation.uppercase')->translate();
}
```

如有需要，您可以將預留位置替換與偏好的語言分別作為第一個與第二個引數提供給 `translate` 方法：

```php
$fail('validation.location')->translate([
    'value' => $this->value,
], 'fr');
```

#### 存取額外資料

如果您的自訂驗證規則類別需要存取所有其他正在驗證的資料，您的規則類別可以實作 `Illuminate\Contracts\Validation\DataAwareRule` 介面。此介面要求您的類別定義 `setData` 方法。此方法會由 Laravel 自動叫用（在驗證繼續之前），並傳入所有要驗證的資料：

```php
<?php

namespace App\Rules;

use Illuminate\Contracts\Validation\DataAwareRule;
use Illuminate\Contracts\Validation\ValidationRule;

class Uppercase implements DataAwareRule, ValidationRule
{
    /**
     * All of the data under validation.
     *
     * @var array<string, mixed>
     */
    protected $data = [];

    // ...

    /**
     * Set the data under validation.
     *
     * @param  array<string, mixed>  $data
     */
    public function setData(array $data): static
    {
        $this->data = $data;

        return $this;
    }
}
```

或者，如果您的驗證規則需要存取執行驗證的驗證器實例，您可以實作 `ValidatorAwareRule` 介面：

```php
<?php

namespace App\Rules;

use Illuminate\Contracts\Validation\ValidationRule;
use Illuminate\Contracts\Validation\ValidatorAwareRule;
use Illuminate\Validation\Validator;

class Uppercase implements ValidationRule, ValidatorAwareRule
{
    /**
     * The validator instance.
     *
     * @var \Illuminate\Validation\Validator
     */
    protected $validator;

    // ...

    /**
     * Set the current validator.
     */
    public function setValidator(Validator $validator): static
    {
        $this->validator = $validator;

        return $this;
    }
}
```

<a name="using-closures"></a>
### 使用閉包

如果您只需要在應用程式中使用一次自訂規則的功能，您可以使用閉包代替規則物件。閉包會接收屬性的名稱、屬性的值，以及一個應在驗證失敗時呼叫的 `$fail` 回呼：

```php
use Illuminate\Support\Facades\Validator;
use Closure;

$validator = Validator::make($request->all(), [
    'title' => [
        'required',
        'max:255',
        function (string $attribute, mixed $value, Closure $fail) {
            if ($value === 'foo') {
                $fail("The {$attribute} is invalid.");
            }
        },
    ],
]);
```

<a name="implicit-rules"></a>
### 隱式規則

根據預設，當要驗證的屬性不存在或包含空字串時，一般驗證規則（包括自訂規則）不會執行。例如，[unique](#rule-unique) 規則不會針對空字串執行：

```php
use Illuminate\Support\Facades\Validator;

$rules = ['name' => ['unique:users,name']];

$input = ['name' => ''];

Validator::make($input, $rules)->passes(); // true
```

若要讓自訂規則在屬性為空時仍能執行，規則必須隱含該屬性為必填。若要快速產生新的隱式規則物件，您可以使用帶有 `--implicit` 選項的 `make:rule` Artisan 指令：

```shell
php artisan make:rule Uppercase --implicit
```

> [!WARNING]
> 「隱式」規則只會_隱含_屬性為必填。它是否真的會使缺少或為空的屬性無效，取決於您。
