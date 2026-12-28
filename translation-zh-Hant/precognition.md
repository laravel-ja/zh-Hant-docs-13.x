# Precognition

- [簡介](#introduction)
- [即時驗證](#live-validation)
    - [使用 Vue](#using-vue)
    - [使用 React](#using-react)
    - [使用 Alpine 與 Blade](#using-alpine)
    - [設定 Axios](#configuring-axios)
- [驗證陣列](#validating-arrays)
- [自訂驗證規則](#customizing-validation-rules)
- [處理檔案上傳](#handling-file-uploads)
- [管理副作用](#managing-side-effects)
- [測試](#testing)

<a name="introduction"></a>
## 簡介

Laravel Precognition 讓您預先得知未來 HTTP 請求的結果。Precognition 的主要使用情境之一，是為前端 JavaScript 應用程式提供「即時」驗證，而不需要重複撰寫應用程式後端的驗證規則。

當 Laravel 收到「預知請求」時，會執行路由的所有中介層並解析路由的控制器相依性，包括驗證[表單請求](/docs/{{version}}/validation#form-request-validation)，但不會實際執行路由的控制器方法。

> [!NOTE]
> 從 Inertia 2.3 起，已內建對 Precognition 的支援。請參閱 [Inertia Forms 說明文件](https://inertiajs.com/forms)以了解更多資訊。較舊版本的 Inertia 需要 Precognition 0.x。

<a name="live-validation"></a>
## 即時驗證

<a name="using-vue"></a>
### 使用 Vue

使用 Laravel Precognition，您可以為使用者提供即時驗證體驗，而不需要在您的前端 Vue 應用程式中重複撰寫驗證規則。為了說明其運作方式，讓我們建立一個在應用程式中建立新使用者的表單。

首先，若要為路由啟用 Precognition，應將 `HandlePrecognitiveRequests` 中介層加入路由定義。您也應建立一個[表單請求](/docs/{{version}}/validation#form-request-validation)來存放路由的驗證規則：

```php
use App\Http\Requests\StoreUserRequest;
use Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests;

Route::post('/users', function (StoreUserRequest $request) {
    // ...
})->middleware([HandlePrecognitiveRequests::class]);
```

接著，您應透過 NPM 安裝適用於 Vue 的 Laravel Precognition 前端輔助函式：

```shell
npm install laravel-precognition-vue
```

安裝 Laravel Precognition 套件後，您現在可以使用 Precognition 的 `useForm` 函式建立表單物件，並提供 HTTP 方法（`post`）、目標 URL（`/users`）以及初始表單資料。

然後，若要啟用即時驗證，請在每個輸入項的 `change` 事件上呼叫表單的 `validate` 方法，並提供輸入項的名稱：

```vue
<script setup>
import { useForm } from 'laravel-precognition-vue';

const form = useForm('post', '/users', {
    name: '',
    email: '',
});

const submit = () => form.submit();
</script>

<template>
    <form @submit.prevent="submit">
        <label for="name">Name</label>
        <input
            id="name"
            v-model="form.name"
            @change="form.validate('name')"
        />
        <div v-if="form.invalid('name')">
            {{ form.errors.name }}
        </div>

        <label for="email">Email</label>
        <input
            id="email"
            type="email"
            v-model="form.email"
            @change="form.validate('email')"
        />
        <div v-if="form.invalid('email')">
            {{ form.errors.email }}
        </div>

        <button :disabled="form.processing">
            Create User
        </button>
    </form>
</template>
```

現在，當使用者填寫表單時，Precognition 會依據路由的表單請求中的驗證規則，提供即時驗證輸出。當表單輸入項變更時，會以去抖方式將「預知」驗證請求傳送至您的 Laravel 應用程式。您可以透過呼叫表單的 `setValidationTimeout` 函式來設定去抖逾時時間：

```js
form.setValidationTimeout(3000);
```

當驗證請求正在進行中時，表單的 `validating` 屬性會是 `true`：

```html
<div v-if="form.validating">
    Validating...
</div>
```

在驗證請求或表單提交期間傳回的任何驗證錯誤，都會自動填入表單的 `errors` 物件：

```html
<div v-if="form.invalid('email')">
    {{ form.errors.email }}
</div>
```

您可以使用表單的 `hasErrors` 屬性來判斷表單是否有任何錯誤：

```html
<div v-if="form.hasErrors">
    <!-- ... -->
</div>
```

您也可以分別將輸入項的名稱傳給表單的 `valid` 和 `invalid` 函式，來判斷輸入項是否通過或未通過驗證：

```html
<span v-if="form.valid('email')">
    ✅
</span>

<span v-else-if="form.invalid('email')">
    ❌
</span>
```

> [!WARNING]
> 表單輸入項只有在內容變更且收到驗證回應後，才會顯示為有效或無效。

如果您使用 Precognition 驗證表單輸入項的子集，手動清除錯誤可能會有幫助。您可以使用表單的 `forgetError` 函式來達到此目的：

```html
<input
    id="avatar"
    type="file"
    @change="(e) => {
        form.avatar = e.target.files[0]

        form.forgetError('avatar')
    }"
>
```

如我們所見，您可以掛接輸入項的 `change` 事件，並在使用者與個別輸入項互動時進行驗證；然而，您可能需要驗證使用者尚未互動的輸入項。這在建立「精靈」時很常見，您會希望在進入下一步之前驗證所有可見的輸入項，無論使用者是否已與它們互動。

若要使用 Precognition 做到這點，您應呼叫 `validate` 方法，並將您希望驗證的欄位名稱傳給 `only` 設定索引鍵。您可以使用 `onSuccess` 或 `onValidationError` 回呼來處理驗證結果：

```html
<button
    type="button"
    @click="form.validate({
        only: ['name', 'email', 'phone'],
        onSuccess: (response) => nextStep(),
        onValidationError: (response) => /* ... */,
    })"
>Next Step</button>
```

當然，您也可以針對表單提交的回應執行相應的程式碼。表單的 `submit` 函式會傳回 Axios 請求的 Promise。這提供了一個便利的方式來存取回應酬載、成功提交時重設表單輸入項，或處理失敗的請求：

```js
const submit = () => form.submit()
    .then(response => {
        form.reset();

        alert('User created.');
    })
    .catch(error => {
        alert('An error occurred.');
    });
```

您可以檢查表單的 `processing` 屬性來判斷表單提交請求是否正在進行中：

```html
<button :disabled="form.processing">
    Submit
</button>
```

<a name="using-react"></a>
### 使用 React

使用 Laravel Precognition，您可以為使用者提供即時驗證體驗，而不需要在您的前端 React 應用程式中重複撰寫驗證規則。為了說明其運作方式，讓我們建立一個在應用程式中建立新使用者的表單。

首先，若要為路由啟用 Precognition，應將 `HandlePrecognitiveRequests` 中介層加入路由定義。您也應建立一個[表單請求](/docs/{{version}}/validation#form-request-validation)來存放路由的驗證規則：

```php
use App\Http\Requests\StoreUserRequest;
use Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests;

Route::post('/users', function (StoreUserRequest $request) {
    // ...
})->middleware([HandlePrecognitiveRequests::class]);
```

接著，您應透過 NPM 安裝適用於 React 的 Laravel Precognition 前端輔助函式：

```shell
npm install laravel-precognition-react
```

安裝 Laravel Precognition 套件後，您現在可以使用 Precognition 的 `useForm` 函式建立表單物件，並提供 HTTP 方法（`post`）、目標 URL（`/users`）以及初始表單資料。

若要啟用即時驗證，您應監聽每個輸入項的 `change` 和 `blur` 事件。在 `change` 事件處理常式中，您應使用 `setData` 函式設定表單資料，並傳入輸入項的名稱與新值。然後，在 `blur` 事件處理常式中呼叫表單的 `validate` 方法，並提供輸入項的名稱：

```jsx
import { useForm } from 'laravel-precognition-react';

export default function Form() {
    const form = useForm('post', '/users', {
        name: '',
        email: '',
    });

    const submit = (e) => {
        e.preventDefault();

        form.submit();
    };

    return (
        <form onSubmit={submit}>
            <label htmlFor="name">Name</label>
            <input
                id="name"
                value={form.data.name}
                onChange={(e) => form.setData('name', e.target.value)}
                onBlur={() => form.validate('name')}
            />
            {form.invalid('name') && <div>{form.errors.name}</div>}

            <label htmlFor="email">Email</label>
            <input
                id="email"
                value={form.data.email}
                onChange={(e) => form.setData('email', e.target.value)}
                onBlur={() => form.validate('email')}
            />
            {form.invalid('email') && <div>{form.errors.email}</div>}

            <button disabled={form.processing}>
                Create User
            </button>
        </form>
    );
};
```

現在，當使用者填寫表單時，Precognition 會依據路由的表單請求中的驗證規則，提供即時驗證輸出。當表單輸入項變更時，會以去抖方式將「預知」驗證請求傳送至您的 Laravel 應用程式。您可以透過呼叫表單的 `setValidationTimeout` 函式來設定去抖逾時時間：

```js
form.setValidationTimeout(3000);
```

當驗證請求正在進行中時，表單的 `validating` 屬性會是 `true`：

```jsx
{form.validating && <div>Validating...</div>}
```

在驗證請求或表單提交期間傳回的任何驗證錯誤，都會自動填入表單的 `errors` 物件：

```jsx
{form.invalid('email') && <div>{form.errors.email}</div>}
```

您可以使用表單的 `hasErrors` 屬性來判斷表單是否有任何錯誤：

```jsx
{form.hasErrors && <div><!-- ... --></div>}
```

您也可以分別將輸入項的名稱傳給表單的 `valid` 和 `invalid` 函式，來判斷輸入項是否通過或未通過驗證：

```jsx
{form.valid('email') && <span>✅</span>}

{form.invalid('email') && <span>❌</span>}
```

> [!WARNING]
> 表單輸入項只有在內容變更且收到驗證回應後，才會顯示為有效或無效。

如果您使用 Precognition 驗證表單輸入項的子集，手動清除錯誤可能會有幫助。您可以使用表單的 `forgetError` 函式來達到此目的：

```jsx
<input
    id="avatar"
    type="file"
    onChange={(e) => {
        form.setData('avatar', e.target.files[0]);

        form.forgetError('avatar');
    }}
>
```

如我們所見，您可以掛接輸入項的 `blur` 事件，並在使用者與個別輸入項互動時進行驗證；然而，您可能需要驗證使用者尚未互動的輸入項。這在建立「精靈」時很常見，您會希望在進入下一步之前驗證所有可見的輸入項，無論使用者是否已與它們互動。

若要使用 Precognition 做到這點，您應呼叫 `validate` 方法，並將您希望驗證的欄位名稱傳給 `only` 設定索引鍵。您可以使用 `onSuccess` 或 `onValidationError` 回呼來處理驗證結果：

```jsx
<button
    type="button"
    onClick={() => form.validate({
        only: ['name', 'email', 'phone'],
        onSuccess: (response) => nextStep(),
        onValidationError: (response) => /* ... */,
    })}
>Next Step</button>
```

當然，您也可以針對表單提交的回應執行相應的程式碼。表單的 `submit` 函式會傳回 Axios 請求的 Promise。這提供了一個便利的方式來存取回應酬載、在表單成功提交時重設表單輸入項，或處理失敗的請求：

```js
const submit = (e) => {
    e.preventDefault();

    form.submit()
        .then(response => {
            form.reset();

            alert('User created.');
        })
        .catch(error => {
            alert('An error occurred.');
        });
};
```

您可以檢查表單的 `processing` 屬性來判斷表單提交請求是否正在進行中：

```html
<button disabled={form.processing}>
    Submit
</button>
```

<a name="using-alpine"></a>
### 使用 Alpine 與 Blade

使用 Laravel Precognition，您可以為使用者提供即時驗證體驗，而不需要在您的前端 Alpine 應用程式中重複撰寫驗證規則。為了說明其運作方式，讓我們建立一個在應用程式中建立新使用者的表單。

首先，若要為路由啟用 Precognition，應將 `HandlePrecognitiveRequests` 中介層加入路由定義。您也應建立一個[表單請求](/docs/{{version}}/validation#form-request-validation)來存放路由的驗證規則：

```php
use App\Http\Requests\CreateUserRequest;
use Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests;

Route::post('/users', function (CreateUserRequest $request) {
    // ...
})->middleware([HandlePrecognitiveRequests::class]);
```

接著，您應透過 NPM 安裝適用於 Alpine 的 Laravel Precognition 前端輔助函式：

```shell
npm install laravel-precognition-alpine
```

然後，在您的 `resources/js/app.js` 檔案中向 Alpine 註冊 Precognition 外掛：

```js
import Alpine from 'alpinejs';
import Precognition from 'laravel-precognition-alpine';

window.Alpine = Alpine;

Alpine.plugin(Precognition);
Alpine.start();
```

安裝並註冊 Laravel Precognition 套件後，您現在可以使用 Precognition 的 `$form`「魔術」來建立表單物件，並提供 HTTP 方法（`post`）、目標 URL（`/users`）以及初始表單資料。

若要啟用即時驗證，您應將表單資料繫結至相關的輸入項，然後監聽每個輸入項的 `change` 事件。在 `change` 事件處理常式中，您應呼叫表單的 `validate` 方法，並提供輸入項的名稱：

```html
<form x-data="{
    form: $form('post', '/register', {
        name: '',
        email: '',
    }),
}">
    @csrf
    <label for="name">Name</label>
    <input
        id="name"
        name="name"
        x-model="form.name"
        @change="form.validate('name')"
    />
    <template x-if="form.invalid('name')">
        <div x-text="form.errors.name"></div>
    </template>

    <label for="email">Email</label>
    <input
        id="email"
        name="email"
        x-model="form.email"
        @change="form.validate('email')"
    />
    <template x-if="form.invalid('email')">
        <div x-text="form.errors.email"></div>
    </template>

    <button :disabled="form.processing">
        Create User
    </button>
</form>
```

現在，當使用者填寫表單時，Precognition 會依據路由的表單請求中的驗證規則，提供即時驗證輸出。當表單輸入項變更時，會以去抖方式將「預知」驗證請求傳送至您的 Laravel 應用程式。您可以透過呼叫表單的 `setValidationTimeout` 函式來設定去抖逾時時間：

```js
form.setValidationTimeout(3000);
```

當驗證請求正在進行中時，表單的 `validating` 屬性會是 `true`：

```html
<template x-if="form.validating">
    <div>Validating...</div>
</template>
```

在驗證請求或表單提交期間傳回的任何驗證錯誤，都會自動填入表單的 `errors` 物件：

```html
<template x-if="form.invalid('email')">
    <div x-text="form.errors.email"></div>
</template>
```

您可以使用表單的 `hasErrors` 屬性來判斷表單是否有任何錯誤：

```html
<template x-if="form.hasErrors">
    <div><!-- ... --></div>
</template>
```

您也可以分別將輸入項的名稱傳給表單的 `valid` 和 `invalid` 函式，來判斷輸入項是否通過或未通過驗證：

```html
<template x-if="form.valid('email')">
    <span>✅</span>
</template>

<template x-if="form.invalid('email')">
    <span>❌</span>
</template>
```

> [!WARNING]
> 表單輸入項只有在內容變更且收到驗證回應後，才會顯示為有效或無效。

如我們所見，您可以掛接輸入項的 `change` 事件，並在使用者與個別輸入項互動時進行驗證；然而，您可能需要驗證使用者尚未互動的輸入項。這在建立「精靈」時很常見，您會希望在進入下一步之前驗證所有可見的輸入項，無論使用者是否已與它們互動。

若要使用 Precognition 做到這點，您應呼叫 `validate` 方法，並將您希望驗證的欄位名稱傳給 `only` 設定索引鍵。您可以使用 `onSuccess` 或 `onValidationError` 回呼來處理驗證結果：

```html
<button
    type="button"
    @click="form.validate({
        only: ['name', 'email', 'phone'],
        onSuccess: (response) => nextStep(),
        onValidationError: (response) => /* ... */,
    })"
>Next Step</button>
```

您可以檢查表單的 `processing` 屬性來判斷表單提交請求是否正在進行中：

```html
<button :disabled="form.processing">
    Submit
</button>
```

<a name="repopulating-old-form-data"></a>
#### 重新填入舊表單資料

在上述使用者建立範例中，我們使用 Precognition 執行即時驗證；然而，我們仍採用傳統的伺服器端表單提交來提交表單。因此，表單應填入伺服器端表單提交所傳回的「舊」輸入資料與驗證錯誤：

```html
<form x-data="{
    form: $form('post', '/register', {
        name: '{{ old('name') }}',
        email: '{{ old('email') }}',
    }).setErrors({{ Js::from($errors->messages()) }}),
}">
```

或者，如果您希望透過 XHR 提交表單，您可以使用表單的 `submit` 函式，它會傳回 Axios 請求的 Promise：

```html
<form
    x-data="{
        form: $form('post', '/register', {
            name: '',
            email: '',
        }),
        submit() {
            this.form.submit()
                .then(response => {
                    this.form.reset();

                    alert('User created.')
                })
                .catch(error => {
                    alert('An error occurred.');
                });
        },
    }"
    @submit.prevent="submit"
>
```

<a name="configuring-axios"></a>
### 設定 Axios

Precognition 驗證程式庫使用 [Axios](https://github.com/axios/axios) HTTP 用戶端將請求傳送至您應用程式的後端。為了方便起見，您的應用程式可以視需要自訂 Axios 執行個體。例如，使用 `laravel-precognition-vue` 程式庫時，您可以在應用程式的 `resources/js/app.js` 檔案中，為每個傳出的請求新增額外的請求標頭：

```js
import { client } from 'laravel-precognition-vue';

client.axios().defaults.headers.common['Authorization'] = authToken;
```

或者，如果您的應用程式已有設定好的 Axios 執行個體，您可以告訴 Precognition 改用該執行個體：

```js
import Axios from 'axios';
import { client } from 'laravel-precognition-vue';

window.axios = Axios.create()
window.axios.defaults.headers.common['Authorization'] = authToken;

client.use(window.axios)
```

<a name="validating-arrays"></a>
## 驗證陣列

您可以使用萬用字元來驗證陣列或巢狀物件中的欄位。每個 `*` 會比對單一路徑區段：

```js
// Validate email for all users in an array...
form.validate('users.*.email');

// Validate all fields in a profile object...
form.validate('profile.*');

// Validate all fields for all users...
form.validate('users.*.*');
```

<a name="customizing-validation-rules"></a>
## 自訂驗證規則

您可以透過請求的 `isPrecognitive` 方法，自訂在預知請求期間執行的驗證規則。

例如，在使用者建立表單中，我們可能希望只有在最後提交表單時，才驗證密碼是否「未遭外洩」。對於預知驗證請求，我們只會驗證密碼為必填且至少有 8 個字元。使用 `isPrecognitive` 方法，我們可以自訂表單請求所定義的規則：

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rules\Password;

class StoreUserRequest extends FormRequest
{
    /**
     * Get the validation rules that apply to the request.
     *
     * @return array
     */
    public function rules()
    {
        return [
            'password' => [
                'required',
                $this->isPrecognitive()
                    ? Password::min(8)
                    : Password::min(8)->uncompromised(),
            ],
            // ...
        ];
    }
}
```

<a name="handling-file-uploads"></a>
## 處理檔案上傳

預設情況下，Laravel Precognition 在預知驗證請求期間不會上傳或驗證檔案。這可確保大型檔案不會被不必要地上傳多次。

由於這項行為，您應確保您的應用程式[自訂對應表單請求的驗證規則](#customizing-validation-rules)，以指定該欄位僅在完整表單提交時為必填：

```php
/**
 * Get the validation rules that apply to the request.
 *
 * @return array
 */
public function rules()
{
    return [
        'avatar' => [
            ...$this->isPrecognitive() ? [] : ['required'],
            'image',
            'mimes:jpg,png',
            'dimensions:ratio=3/2',
        ],
        // ...
    ];
}
```

如果您希望在每次驗證請求中都包含檔案，您可以在用戶端的表單執行個體上呼叫 `validateFiles` 函式：

```js
form.validateFiles();
```

<a name="managing-side-effects"></a>
## 管理副作用

將 `HandlePrecognitiveRequests` 中介層加入路由時，您應考慮_其他_中介層中是否有任何副作用應在預知請求期間略過。

例如，您可能有一個中介層會累加每位使用者與應用程式互動的總次數，但您可能不希望預知請求被計為一次互動。為了達成這點，我們可以在累加互動次數之前檢查請求的 `isPrecognitive` 方法：

```php
<?php

namespace App\Http\Middleware;

use App\Facades\Interaction;
use Closure;
use Illuminate\Http\Request;

class InteractionMiddleware
{
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): mixed
    {
        if (! $request->isPrecognitive()) {
            Interaction::incrementFor($request->user());
        }

        return $next($request);
    }
}
```

<a name="testing"></a>
## 測試

如果您想在測試中發出預知請求，Laravel 的 `TestCase` 包含 `withPrecognition` 輔助函式，它會加入 `Precognition` 請求標頭。

此外，如果您想斷言預知請求已成功，例如未傳回任何驗證錯誤，您可以使用回應上的 `assertSuccessfulPrecognition` 方法：

```php tab=Pest
it('validates registration form with precognition', function () {
    $response = $this->withPrecognition()
        ->post('/register', [
            'name' => 'Taylor Otwell',
        ]);

    $response->assertSuccessfulPrecognition();

    expect(User::count())->toBe(0);
});
```

```php tab=PHPUnit
public function test_it_validates_registration_form_with_precognition()
{
    $response = $this->withPrecognition()
        ->post('/register', [
            'name' => 'Taylor Otwell',
        ]);

    $response->assertSuccessfulPrecognition();
    $this->assertSame(0, User::count());
}
```
