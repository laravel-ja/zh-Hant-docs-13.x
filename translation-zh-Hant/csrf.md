# CSRF 保護

- [簡介](#csrf-introduction)
- [防止 CSRF 請求](#preventing-csrf-requests)
    - [來源驗證](#origin-verification)
    - [排除 URI](#csrf-excluding-uris)
- [X-CSRF-Token](#csrf-x-csrf-token)
- [X-XSRF-Token](#csrf-x-xsrf-token)

<a name="csrf-introduction"></a>
## 簡介

跨站請求偽造是一種惡意攻擊，攻擊者藉此以已驗證使用者的名義執行未經授權的指令。所幸，Laravel 讓您輕鬆保護應用程式免受[跨站請求偽造](https://en.wikipedia.org/wiki/Cross-site_request_forgery)（CSRF）攻擊。

<a name="csrf-explanation"></a>
#### 漏洞說明

如果您不熟悉跨站請求偽造，讓我們透過一個範例來討論這個漏洞會如何被利用。想像您的應用程式有一個 `/user/email` 路由，接受 `POST` 請求來變更已驗證使用者的電子郵件地址。此路由很可能預期 `email` 輸入欄位包含使用者想要開始使用的電子郵件地址。

若沒有 CSRF 保護，惡意網站可以建立一個指向您應用程式 `/user/email` 路由的 HTML 表單，並提交惡意使用者自己的電子郵件地址：

```blade
<form action="https://your-application.com/user/email" method="POST">
    <input type="email" value="malicious-email@example.com">
</form>

<script>
    document.forms[0].submit();
</script>
```

如果惡意網站在頁面載入時自動提交該表單，惡意使用者只需要引誘您應用程式中不知情的使用者造訪其網站，該使用者的電子郵件地址就會在您的應用程式中被變更。

為了防止此漏洞，我們需要檢查每個傳入的 `POST`、`PUT`、`PATCH`、`DELETE` 或 `QUERY` 請求中是否含有惡意應用程式無法存取的機密工作階段值。

<a name="preventing-csrf-requests"></a>
## 防止 CSRF 請求

`Illuminate\Foundation\Http\Middleware\PreventRequestForgery` [中介層](/docs/{{version}}/middleware)預設包含在 `web` 中介層群組中，並採用兩層方式保護您的應用程式免於跨站請求偽造。

首先，此中介層會檢查瀏覽器的 `Sec-Fetch-Site` 標頭。現代瀏覽器會自動在每個請求上設定此標頭，指出請求是來自同源、同網站或跨站來源。如果標頭指出請求來自同源，就會立即允許該請求，無需進行任何權杖驗證。

如果來源驗證未通過——例如，因為請求來自不會傳送 `Sec-Fetch-Site` 標頭的較舊瀏覽器，或因為連線不安全——中介層會改用傳統的 CSRF 權杖驗證作為備援。

Laravel 會為應用程式所管理的每個作用中[使用者工作階段](/docs/{{version}}/session)自動產生 CSRF「權杖」。此權杖用來驗證已通過身分驗證的使用者，確實就是向應用程式提出請求的人。由於此權杖儲存在使用者的工作階段中，且每次重新產生工作階段時都會變更，惡意應用程式無法存取它。

目前工作階段的 CSRF 權杖可以透過請求的工作階段或 `csrf_token` 輔助函式來存取：

```php
use Illuminate\Http\Request;

Route::get('/token', function (Request $request) {
    $token = $request->session()->token();

    $token = csrf_token();

    // ...
});
```

每當您在應用程式中定義「POST」、「PUT」、「PATCH」或「DELETE」的 HTML 表單時，都應該在表單中包含一個隱藏的 CSRF `_token` 欄位，以便 CSRF 保護中介層可以驗證請求。為方便起見，您可以使用 `@csrf` Blade 指令來產生隱藏的權杖輸入欄位：

```blade
<form method="POST" action="/profile">
    @csrf

    <!-- Equivalent to... -->
    <input type="hidden" name="_token" value="{{ csrf_token() }}" />
</form>
```

<a name="csrf-tokens-and-spas"></a>
#### CSRF 權杖與 SPA

如果您正在建構使用 Laravel 作為 API 後端的 SPA，您應該查閱 [Laravel Sanctum 說明文件](/docs/{{version}}/sanctum)，了解如何向您的 API 進行身分驗證，以及防範 CSRF 漏洞。

<a name="origin-verification"></a>
### 來源驗證

如前所述，Laravel 的請求偽造中介層會先檢查 `Sec-Fetch-Site` 標頭，判斷請求是否來自同源。依預設，如果此檢查未通過，中介層會改用 CSRF 權杖驗證作為備援。

然而，如果您想完全只依賴來源驗證，並徹底停用 CSRF 權杖備援，您可以在應用程式的 `bootstrap/app.php` 檔案中使用 `preventRequestForgery` 方法：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(originOnly: true);
})
```

使用僅來源驗證模式時，未通過來源驗證的請求會收到 `403` HTTP 回應，而不是通常代表 CSRF 權杖不符的 `419` 回應。

> [!WARNING]
> `Sec-Fetch-Site` 標頭僅由瀏覽器在安全（HTTPS）連線上傳送。如果您的應用程式未透過 HTTPS 提供服務，來源驗證將無法使用，中介層會改用 CSRF 權杖驗證作為備援。

如果您的應用程式需要接受來自子網域的請求（例如，`dashboard.example.com` 接受來自 `example.com` 的請求），您可以在同源請求之外，額外允許同網站請求：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(allowSameSite: true);
})
```

<a name="csrf-excluding-uris"></a>
### 從 CSRF 保護中排除 URI

有時您可能希望將一組 URI 排除在 CSRF 保護之外。例如，如果您使用 [Stripe](https://stripe.com) 處理付款，並使用其 webhook 系統，您將需要從 CSRF 保護中排除 Stripe webhook 處理常式路由，因為 Stripe 不知道要傳送什麼 CSRF 權杖到您的路由。

通常，您應該將這類路由放在 `web` 中介層群組之外，Laravel 會將該群組套用於 `routes/web.php` 檔案中的所有路由。然而，您也可以將特定路由的 URI 提供給應用程式 `bootstrap/app.php` 檔案中的 `preventRequestForgery` 方法，藉此排除這些路由：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'stripe/*',
        'http://example.com/foo/bar',
        'http://example.com/foo/*',
    ]);
})
```

> [!NOTE]
> 為方便起見，在[執行測試](/docs/{{version}}/testing)時，CSRF 中介層會自動對所有路由停用。

<a name="csrf-x-csrf-token"></a>
## X-CSRF-TOKEN

除了檢查作為 POST 參數的 CSRF 權杖之外，`PreventRequestForgery` 中介層也會檢查 `X-CSRF-TOKEN` 請求標頭。例如，您可以將權杖儲存在 HTML `meta` 標籤中：

```blade
<meta name="csrf-token" content="{{ csrf_token() }}">
```

接著，您可以指示 jQuery 之類的程式庫自動將權杖加入所有請求標頭。這為使用傳統 JavaScript 技術的 AJAX 應用程式提供簡單且便利的 CSRF 保護：

```js
$.ajaxSetup({
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    }
});
```

<a name="csrf-x-xsrf-token"></a>
## X-XSRF-TOKEN

Laravel 會將目前的 CSRF 權杖儲存在加密的 `XSRF-TOKEN` Cookie 中，此 Cookie 會隨框架產生的每個回應一併送出。您可以使用此 Cookie 的值來設定 `X-XSRF-TOKEN` 請求標頭。

傳送此 Cookie 主要是為了方便開發者，因為某些 JavaScript 框架與程式庫（例如 Angular 與 Axios）會在同源請求上自動將其值放入 `X-XSRF-TOKEN` 標頭。
