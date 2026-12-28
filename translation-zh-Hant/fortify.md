# Laravel Fortify

- [簡介](#introduction)
    - [Fortify 是什麼？](#what-is-fortify)
    - [什麼時候該使用 Fortify？](#when-should-i-use-fortify)
- [安裝](#installation)
    - [Fortify 功能](#fortify-features)
    - [停用視圖](#disabling-views)
- [身分驗證](#authentication)
    - [自訂使用者身分驗證](#customizing-user-authentication)
    - [自訂身分驗證管線](#customizing-the-authentication-pipeline)
    - [自訂重新導向](#customizing-authentication-redirects)
- [雙因素驗證](#two-factor-authentication)
    - [啟用雙因素驗證](#enabling-two-factor-authentication)
    - [使用雙因素驗證進行身分驗證](#authenticating-with-two-factor-authentication)
    - [停用雙因素驗證](#disabling-two-factor-authentication)
- [通行密鑰](#passkeys)
    - [啟用通行密鑰](#enabling-passkeys)
    - [JavaScript 用戶端](#passkeys-javascript-client)
    - [使用通行密鑰進行身分驗證](#authenticating-with-passkeys)
    - [使用通行密鑰確認密碼](#confirming-password-with-passkeys)
    - [註冊通行密鑰](#registering-passkeys)
    - [刪除通行密鑰](#deleting-passkeys)
- [註冊](#registration)
    - [自訂註冊](#customizing-registration)
- [密碼重設](#password-reset)
    - [請求密碼重設連結](#requesting-a-password-reset-link)
    - [重設密碼](#resetting-the-password)
    - [自訂密碼重設](#customizing-password-resets)
- [電子郵件驗證](#email-verification)
    - [保護路由](#protecting-routes)
- [密碼確認](#password-confirmation)

<a name="introduction"></a>
## 簡介

[Laravel Fortify](https://github.com/laravel/fortify) 是 Laravel 的前端無關身分驗證後端實作。Fortify 會註冊實作 Laravel 所有身分驗證功能所需的路由與控制器，包括登入、註冊、密碼重設、電子郵件驗證等。安裝 Fortify 之後，您可以執行 `route:list` Artisan 指令，查看 Fortify 已註冊的路由。

由於 Fortify 不提供自己的使用者介面，它被設計成與您自己的使用者介面搭配使用，由您的介面向它註冊的路由發出請求。在這份說明文件的其餘部分，我們將詳細討論如何向這些路由發出請求。

> [!NOTE]
> 請記住，Fortify 是一個旨在讓您在實作 Laravel 身分驗證功能時搶得先機的套件。**您並非必須使用它。** 您隨時可以依照[身分驗證](/docs/{{version}}/authentication)、[密碼重設](/docs/{{version}}/passwords)和[電子郵件驗證](/docs/{{version}}/verification)說明文件，手動與 Laravel 的身分驗證服務互動。

<a name="what-is-fortify"></a>
### Fortify 是什麼？

如先前所述，Laravel Fortify 是 Laravel 的前端無關身分驗證後端實作。Fortify 會註冊實作 Laravel 所有身分驗證功能所需的路由與控制器，包括登入、註冊、密碼重設、電子郵件驗證等。

**您並非必須使用 Fortify 才能使用 Laravel 的身分驗證功能。** 您隨時可以依照[身分驗證](/docs/{{version}}/authentication)、[密碼重設](/docs/{{version}}/passwords)和[電子郵件驗證](/docs/{{version}}/verification)說明文件，手動與 Laravel 的身分驗證服務互動。

如果您是 Laravel 新手，不妨探索[我們的應用程式入門套件](/docs/{{version}}/starter-kits)。Laravel 的應用程式入門套件在內部使用 Fortify，為您的應用程式提供身分驗證骨架，其中包含以 [Tailwind CSS](https://tailwindcss.com) 建置的使用者介面。這讓您可以研究並熟悉 Laravel 的身分驗證功能。

Laravel Fortify 基本上就是將我們應用程式入門套件的路由與控制器，以不包含使用者介面的套件形式提供。這讓您仍能快速為應用程式的身分驗證層搭建後端實作骨架，而不必受限於任何特定的前端偏好。

<a name="when-should-i-use-fortify"></a>
### 什麼時候該使用 Fortify？

您可能想知道什麼時候適合使用 Laravel Fortify。首先，如果您使用 Laravel 的其中一個[應用程式入門套件](/docs/{{version}}/starter-kits)，您不需要安裝 Laravel Fortify，因為所有 Laravel 應用程式入門套件都已使用 Fortify，並且已提供完整的身分驗證實作。

如果您未使用應用程式入門套件，而您的應用程式需要身分驗證功能，您有兩個選擇：手動實作應用程式的身分驗證功能，或使用 Laravel Fortify 提供這些功能的後端實作。

如果您選擇安裝 Fortify，您的使用者介面將向本說明文件詳述的 Fortify 身分驗證路由發出請求，以進行使用者的身分驗證與註冊。

如果您選擇手動與 Laravel 的身分驗證服務互動，而不是使用 Fortify，您可以依照[身分驗證](/docs/{{version}}/authentication)、[密碼重設](/docs/{{version}}/passwords)和[電子郵件驗證](/docs/{{version}}/verification)說明文件進行。

<a name="laravel-fortify-and-laravel-sanctum"></a>
#### Laravel Fortify 與 Laravel Sanctum

有些開發人員會對 [Laravel Sanctum](/docs/{{version}}/sanctum) 與 Laravel Fortify 之間的差異感到困惑。由於這兩個套件解決的是兩個不同但相關的問題，Laravel Fortify 與 Laravel Sanctum 並不是互斥或互相競爭的套件。

Laravel Sanctum 僅負責管理 API 權杖，以及使用工作階段 Cookie 或權杖對現有使用者進行身分驗證。Sanctum 不提供任何處理使用者註冊、密碼重設等的路由。

如果您正試圖為提供 API 的應用程式或作為單頁應用程式後端的應用程式，手動建構身分驗證層，您很有可能會同時使用 Laravel Fortify（用於使用者註冊、密碼重設等）與 Laravel Sanctum（API 權杖管理、工作階段身分驗證）。

<a name="installation"></a>
## 安裝

首先，請使用 Composer 套件管理員安裝 Fortify：

```shell
composer require laravel/fortify
```

接著，使用 `fortify:install` Artisan 指令發佈 Fortify 的資源：

```shell
php artisan fortify:install
```

此指令會將 Fortify 的動作發佈到您的 `app/Actions` 目錄，若該目錄不存在則會建立它。此外，`FortifyServiceProvider`、設定檔以及所有必要的資料庫遷移也都會被發佈。

接著，您應該遷移資料庫：

```shell
php artisan migrate
```

<a name="fortify-features"></a>
### Fortify 功能

`fortify` 設定檔包含一個 `features` 設定陣列。此陣列定義 Fortify 預設會公開哪些後端路由 / 功能。我們建議您只啟用以下功能，這些是大多數 Laravel 應用程式所提供的基本身分驗證功能：

```php
'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),
],
```

<a name="disabling-views"></a>
### 停用視圖

根據預設，Fortify 會定義預期傳回視圖的路由，例如登入畫面或註冊畫面。不過，如果您正在建置由 JavaScript 驅動的單頁應用程式，您可能不需要這些路由。因此，您可以將應用程式 `config/fortify.php` 設定檔中的 `views` 設定值設為 `false`，以完全停用這些路由：

```php
'views' => false,
```

<a name="disabling-views-and-password-reset"></a>
#### 停用視圖與密碼重設

如果您選擇停用 Fortify 的視圖，而您將為應用程式實作密碼重設功能，您仍應定義一個名為 `password.reset` 的路由，負責顯示應用程式的「重設密碼」視圖。這是必要的，因為 Laravel 的 `Illuminate\Auth\Notifications\ResetPassword` 通知會透過 `password.reset` 具名路由產生密碼重設 URL。

<a name="authentication"></a>
## 身分驗證

首先，我們需要告訴 Fortify 如何傳回我們的「登入」視圖。請記住，Fortify 是一個無頭身分驗證程式庫。如果您想要 Laravel 身分驗證功能中已經為您完成的前端實作，您應該使用[應用程式入門套件](/docs/{{version}}/starter-kits)。

所有身分驗證視圖的渲染邏輯，都可以使用 `Laravel\Fortify\Fortify` 類別上可用的對應方法來自訂。通常，您應該從應用程式 `App\Providers\FortifyServiceProvider` 類別的 `boot` 方法呼叫此方法。Fortify 會負責定義傳回此視圖的 `/login` 路由：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::loginView(function () {
        return view('auth.login');
    });

    // ...
}
```

您的登入範本應包含一個表單，該表單會向 `/login` 發出 POST 請求。`/login` 端點預期接收字串 `email` / `username` 以及 `password`。電子郵件 / 使用者名稱欄位的名稱應與 `config/fortify.php` 設定檔中的 `username` 值相符。此外，可以提供布林值 `remember` 欄位，用以表示使用者想要使用 Laravel 提供的「記住我」功能。

如果登入嘗試成功，Fortify 會將您重新導向至應用程式 `fortify` 設定檔中 `home` 設定選項所設定的 URI。如果登入請求是 XHR 請求，則會傳回 200 HTTP 回應。

如果請求未成功，使用者會被重新導向回登入畫面，而驗證錯誤會透過共用的 `$errors` [Blade 範本變數](/docs/{{version}}/validation#quick-displaying-the-validation-errors)提供給您。或者，若為 XHR 請求，驗證錯誤會隨 422 HTTP 回應一併傳回。

<a name="customizing-user-authentication"></a>
### 自訂使用者身分驗證

Fortify 會根據提供的認證資料以及為應用程式設定的身分驗證守衛，自動擷取使用者並對其進行身分驗證。不過，您有時可能會希望完全自訂登入認證資料的驗證方式以及使用者的擷取方式。所幸，Fortify 讓您可以透過 `Fortify::authenticateUsing` 方法輕鬆完成此事。

此方法接受一個閉包，該閉包會接收傳入的 HTTP 請求。此閉包負責驗證附加到請求的登入認證資料，並傳回相關聯的使用者執行個體。如果認證資料無效或找不到使用者，閉包應傳回 `null` 或 `false`。通常，您應該從 `FortifyServiceProvider` 的 `boot` 方法呼叫此方法：

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::authenticateUsing(function (Request $request) {
        $user = User::where('email', $request->email)->first();

        if ($user &&
            Hash::check($request->password, $user->password)) {
            return $user;
        }
    });

    // ...
}
```

<a name="authentication-guard"></a>
#### 身分驗證守衛

您可以在應用程式的 `fortify` 設定檔中自訂 Fortify 使用的身分驗證守衛。不過，您應確保所設定的守衛是 `Illuminate\Contracts\Auth\StatefulGuard` 的實作。如果您試圖使用 Laravel Fortify 來對 SPA 進行身分驗證，您應該搭配 [Laravel Sanctum](https://laravel.com/docs/sanctum) 使用 Laravel 預設的 `web` 守衛。

<a name="customizing-the-authentication-pipeline"></a>
### 自訂身分驗證管線

Laravel Fortify 會透過一連串可叫用的類別所組成的管線來驗證登入請求。如果您願意，您可以定義自訂的類別管線，讓登入請求依序通過。每個類別都應該有一個 `__invoke` 方法，該方法會接收傳入的 `Illuminate\Http\Request` 執行個體，以及（如同[中介層](/docs/{{version}}/middleware)）一個 `$next` 變數，該變數會被叫用以將請求傳遞給管線中的下一個類別。

若要定義自訂管線，您可以使用 `Fortify::authenticateThrough` 方法。此方法接受一個閉包，該閉包應傳回讓登入請求通過的類別陣列。通常，您應該從 `App\Providers\FortifyServiceProvider` 類別的 `boot` 方法呼叫此方法。

以下範例包含預設的管線定義，您可以在進行自己的修改時將其作為起點：

```php
use Laravel\Fortify\Actions\AttemptToAuthenticate;
use Laravel\Fortify\Actions\CanonicalizeUsername;
use Laravel\Fortify\Actions\EnsureLoginIsNotThrottled;
use Laravel\Fortify\Actions\PrepareAuthenticatedSession;
use Laravel\Fortify\Actions\RedirectIfTwoFactorAuthenticatable;
use Laravel\Fortify\Features;
use Laravel\Fortify\Fortify;
use Illuminate\Http\Request;

Fortify::authenticateThrough(function (Request $request) {
    return array_filter([
            config('fortify.limiters.login') ? null : EnsureLoginIsNotThrottled::class,
            config('fortify.lowercase_usernames') ? CanonicalizeUsername::class : null,
            Features::enabled(Features::twoFactorAuthentication()) ? RedirectIfTwoFactorAuthenticatable::class : null,
            AttemptToAuthenticate::class,
            PrepareAuthenticatedSession::class,
    ]);
});
```

#### 身分驗證節流

根據預設，Fortify 會使用 `EnsureLoginIsNotThrottled` 中介層對身分驗證嘗試進行節流。此中介層會以使用者名稱與 IP 位址的組合為基準，對嘗試進行節流。

有些應用程式可能需要以不同方式對身分驗證嘗試進行節流，例如僅依 IP 位址進行節流。因此，Fortify 允許您透過 `fortify.limiters.login` 設定選項指定自己的[速率限制器](/docs/{{version}}/routing#rate-limiting)。

當設定自訂的登入速率限制器時，Fortify 會自動將對應的 `throttle` 中介層套用至其登入路由，因此您不需要手動附加此中介層。

此設定選項位於應用程式的 `config/fortify.php` 設定檔中。

> [!NOTE]
> 混合使用節流、[雙因素驗證](/docs/{{version}}/fortify#two-factor-authentication)以及外部網頁應用程式防火牆（WAF），將為您的合法應用程式使用者提供最強健的防護。

<a name="customizing-authentication-redirects"></a>
### 自訂重新導向

如果登入嘗試成功，Fortify 會將您重新導向至應用程式 `fortify` 設定檔中 `home` 設定選項所設定的 URI。如果登入請求是 XHR 請求，則會傳回 200 HTTP 回應。使用者登出應用程式後，會被重新導向至 `/` URI。

如果您需要對此行為進行進階自訂，您可以將 `LoginResponse` 和 `LogoutResponse` 契約的實作繫結到 Laravel [服務容器](/docs/{{version}}/container)中。通常，這應該在應用程式 `App\Providers\FortifyServiceProvider` 類別的 `register` 方法中完成：

```php
use Laravel\Fortify\Contracts\LogoutResponse;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->instance(LogoutResponse::class, new class implements LogoutResponse {
        public function toResponse($request)
        {
            return redirect('/');
        }
    });
}
```

<a name="two-factor-authentication"></a>
## 雙因素驗證

當 Fortify 的雙因素驗證功能啟用時，使用者必須在身分驗證過程中輸入六位數的數字權杖。此權杖是使用以時間為基礎的一次性密碼（TOTP）產生，您可以從任何支援 TOTP 的行動身分驗證應用程式（例如 Google Authenticator）取得。

在開始之前，您應先確保應用程式的 `App\Models\User` 模型使用 `Laravel\Fortify\TwoFactorAuthenticatable` trait：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Fortify\TwoFactorAuthenticatable;

class User extends Authenticatable
{
    use Notifiable, TwoFactorAuthenticatable;
}
```

接著，您應該在應用程式中建置一個畫面，讓使用者可以管理其雙因素驗證設定。此畫面應允許使用者啟用及停用雙因素驗證，以及重新產生其雙因素驗證復原碼。

> 根據預設，`fortify` 設定檔的 `features` 陣列會指示 Fortify 的雙因素驗證設定在修改前需要密碼確認。因此，您的應用程式應先實作 Fortify 的[密碼確認](#password-confirmation)功能，再繼續進行。

<a name="enabling-two-factor-authentication"></a>
### 啟用雙因素驗證

若要開始啟用雙因素驗證，您的應用程式應向 Fortify 定義的 `/user/two-factor-authentication` 端點發出 POST 請求。如果請求成功，使用者會被重新導向回先前的 URL，且 `status` 工作階段變數會被設為 `two-factor-authentication-enabled`。您可以在範本中偵測此 `status` 工作階段變數，以顯示適當的成功訊息。如果請求是 XHR 請求，則會傳回 `200` HTTP 回應。

在選擇啟用雙因素驗證之後，使用者仍必須提供有效的雙因素驗證碼，以「確認」其雙因素驗證設定。因此，您的「成功」訊息應指示使用者仍需完成雙因素驗證確認：

```html
@if (session('status') == 'two-factor-authentication-enabled')
    <div class="mb-4 font-medium text-sm">
        Please finish configuring two-factor authentication below.
    </div>
@endif
```

接著，您應該顯示雙因素驗證 QR 碼，讓使用者掃描到其驗證器應用程式中。如果您使用 Blade 來渲染應用程式的前端，您可以使用使用者執行個體上可用的 `twoFactorQrCodeSvg` 方法取得 QR 碼 SVG：

```php
$request->user()->twoFactorQrCodeSvg();
```

如果您正在建置由 JavaScript 驅動的前端，您可以向 `/user/two-factor-qr-code` 端點發出 XHR GET 請求，以取得使用者的雙因素驗證 QR 碼。此端點會傳回包含 `svg` 鍵的 JSON 物件。

<a name="confirming-two-factor-authentication"></a>
#### 確認雙因素驗證

除了顯示使用者的雙因素驗證 QR 碼之外，您還應提供一個文字輸入欄位，讓使用者可以輸入有效的驗證碼來「確認」其雙因素驗證設定。此驗證碼應透過向 Fortify 定義的 `/user/confirmed-two-factor-authentication` 端點發出 POST 請求，提供給 Laravel 應用程式。

如果請求成功，使用者會被重新導向回先前的 URL，且 `status` 工作階段變數會被設為 `two-factor-authentication-confirmed`：

```html
@if (session('status') == 'two-factor-authentication-confirmed')
    <div class="mb-4 font-medium text-sm">
        Two-factor authentication confirmed and enabled successfully.
    </div>
@endif
```

如果向雙因素驗證確認端點發出的請求是透過 XHR 請求進行，則會傳回 `200` HTTP 回應。

<a name="displaying-the-recovery-codes"></a>
#### 顯示復原碼

您還應顯示使用者的雙因素復原碼。這些復原碼讓使用者在無法存取其行動裝置時仍能進行身分驗證。如果您使用 Blade 來渲染應用程式的前端，您可以透過已驗證的使用者執行個體存取復原碼：

```php
(array) $request->user()->recoveryCodes();
```

如果您正在建置由 JavaScript 驅動的前端，您可以向 `/user/two-factor-recovery-codes` 端點發出 XHR GET 請求。此端點會傳回包含使用者復原碼的 JSON 陣列。

若要重新產生使用者的復原碼，您的應用程式應向 `/user/two-factor-recovery-codes` 端點發出 POST 請求。

<a name="authenticating-with-two-factor-authentication"></a>
### 使用雙因素驗證進行身分驗證

在身分驗證過程中，Fortify 會自動將使用者重新導向至應用程式的雙因素驗證挑戰畫面。不過，如果您的應用程式正在發出 XHR 登入請求，則成功的身分驗證嘗試後所傳回的 JSON 回應會包含一個具有 `two_factor` 布林屬性的 JSON 物件。您應檢查此值，以了解是否應重新導向至應用程式的雙因素驗證挑戰畫面。

若要開始實作雙因素驗證功能，我們需要告訴 Fortify 如何傳回我們的雙因素驗證挑戰視圖。Fortify 所有身分驗證視圖的渲染邏輯，都可以使用 `Laravel\Fortify\Fortify` 類別上可用的對應方法來自訂。通常，您應該從應用程式 `App\Providers\FortifyServiceProvider` 類別的 `boot` 方法呼叫此方法：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::twoFactorChallengeView(function () {
        return view('auth.two-factor-challenge');
    });

    // ...
}
```

Fortify 會負責定義傳回此視圖的 `/two-factor-challenge` 路由。您的 `two-factor-challenge` 範本應包含一個表單，該表單會向 `/two-factor-challenge` 端點發出 POST 請求。`/two-factor-challenge` 動作預期接收包含有效 TOTP 權杖的 `code` 欄位，或包含使用者其中一個復原碼的 `recovery_code` 欄位。

如果登入嘗試成功，Fortify 會將使用者重新導向至應用程式 `fortify` 設定檔中 `home` 設定選項所設定的 URI。如果登入請求是 XHR 請求，則會傳回 204 HTTP 回應。

如果請求未成功，使用者會被重新導向回雙因素驗證挑戰畫面，而驗證錯誤會透過共用的 `$errors` [Blade 範本變數](/docs/{{version}}/validation#quick-displaying-the-validation-errors)提供給您。或者，若為 XHR 請求，驗證錯誤會隨 422 HTTP 回應一併傳回。

<a name="disabling-two-factor-authentication"></a>
### 停用雙因素驗證

若要停用雙因素驗證，您的應用程式應向 `/user/two-factor-authentication` 端點發出 DELETE 請求。請記住，Fortify 的雙因素驗證端點在被呼叫之前需要[密碼確認](#password-confirmation)。

<a name="passkeys"></a>
## 通行密鑰

Fortify 使用 WebAuthn 支援通行密鑰身分驗證。通行密鑰讓使用者無需密碼即可進行身分驗證，使用的是 Face ID、Touch ID、Windows Hello 或硬體安全金鑰等平台驗證器。

<a name="enabling-passkeys"></a>
### 啟用通行密鑰

首先，請確保應用程式的 `fortify` 設定檔中已啟用 `passkeys` 功能：

```php
use Laravel\Fortify\Features;

'features' => [
    // ...
    Features::passkeys([
        'confirmPassword' => true,
    ]),
],
```

`confirmPassword` 選項決定 Fortify 在可註冊或刪除通行密鑰之前是否需要[密碼確認](#password-confirmation)。

接著，請確保應用程式的 `App\Models\User` 模型實作 `Laravel\Fortify\Contracts\PasskeyUser`，並使用 `Laravel\Fortify\PasskeyAuthenticatable` trait：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Fortify\Contracts\PasskeyUser;
use Laravel\Fortify\PasskeyAuthenticatable;

class User extends Authenticatable implements PasskeyUser
{
    use Notifiable, PasskeyAuthenticatable;
}
```

Fortify 的通行密鑰設定選項可以使用應用程式 `config/fortify.php` 檔案中的 `passkeys` 設定陣列來自訂：

```php
'passkeys' => [
    'relying_party_id' => parse_url(config('app.url'), PHP_URL_HOST),
    'allowed_origins' => [config('app.url')],
    'user_handle_secret' => config('app.key'),
    'timeout' => 60000,
],
```

> [!NOTE]
> Fortify 封裝了 `laravel/passkeys` Composer 套件並為您進行設定。如果您使用 Fortify 的通行密鑰功能，您應使用應用程式的 `config/fortify.php` 檔案來設定通行密鑰。您不需要發佈 `laravel/passkeys` 設定檔，其中定義的任何值都會被 Fortify 覆寫。

`relying_party_id` 應與應用程式的網域相符。`allowed_origins` 陣列列出可完成通行密鑰註冊與身分驗證的瀏覽器來源。`user_handle_secret` 用於衍生不透明的使用者識別碼，確保同一個使用者在不同通行密鑰註冊之間都能被辨識。`timeout` 選項控制通行密鑰註冊與身分驗證作業可以保持作用中的時間長度。

Fortify 會為其通行密鑰登入、確認與註冊路由套用專用的通行密鑰速率限制器。如有需要，您可以使用 `fortify.limiters.passkeys` 設定選項以及對應的 `RateLimiter::for(...)` 定義來自訂它。

<a name="passkeys-javascript-client"></a>
### JavaScript 用戶端

如果您正在建置自訂前端，包括含有瀏覽器端指令碼的 Blade 應用程式，您可以使用官方的 [`@laravel/passkeys`](https://www.npmjs.com/package/@laravel/passkeys) 套件。此套件會處理瀏覽器 WebAuthn 流程，並向 Fortify 的通行密鑰端點發出請求。

透過 npm 安裝此套件：

```shell
npm install @laravel/passkeys
```

接著，您可以從前端啟動通行密鑰註冊與驗證：

```js
import { Passkeys } from "@laravel/passkeys";

await Passkeys.register({ name: "MacBook Pro" });
await Passkeys.verify();
```

如果您的應用程式使用自訂的通行密鑰端點 URI，您可以在每次呼叫時分別覆寫路由：

```js
await Passkeys.verify({
    routes: {
        options: "/passkeys/confirm/options",
        submit: "/passkeys/confirm",
    },
});

await Passkeys.register({
    name: "MacBook Pro",
    routes: {
        options: "/user/passkeys/options",
        submit: "/user/passkeys",
    },
});
```

此套件也透過 `@laravel/passkeys/react`、`@laravel/passkeys/vue` 和 `@laravel/passkeys/svelte` 提供 React、Vue 和 Svelte 輔助函式。

<a name="authenticating-with-passkeys"></a>
### 使用通行密鑰進行身分驗證

若要使用通行密鑰驗證使用者，您的應用程式應先向 `/passkeys/login/options` 端點發出 GET 請求。此端點會傳回 WebAuthn 挑戰選項，您的前端應將其傳遞給 `navigator.credentials.get(...)`。

瀏覽器傳回憑證之後，您的應用程式應向 `/passkeys/login` 發出 POST 請求，並附上該憑證的酬載。您也可以加入布林值 `remember` 欄位。

如果請求成功，Fortify 會使用所設定的守衛將使用者登入，並傳回下列其中一項：

<div class="content-list" markdown="1">

- 針對標準請求，重新導向至您預期目的地的回應。
- 針對 XHR 請求，包含 `redirect` 鍵之 JSON 酬載的 `200` HTTP 回應。

</div>

<a name="confirming-password-with-passkeys"></a>
### 使用通行密鑰確認密碼

對於已驗證的工作階段，Fortify 提供通行密鑰確認端點，以滿足 Laravel 對目前工作階段的密碼確認要求。

若要使用通行密鑰進行確認，您的應用程式應先向 `/passkeys/confirm/options` 發出 GET 請求。此端點會傳回 WebAuthn 挑戰選項，您的前端應將其傳遞給 `navigator.credentials.get(...)`。

瀏覽器傳回憑證之後，您的應用程式應向 `/passkeys/confirm` 發出 POST 請求，並附上該憑證的酬載。

如果請求成功，Fortify 會將目前工作階段標記為已確認密碼，並傳回下列其中一項：

<div class="content-list" markdown="1">

- 針對標準請求，重新導向至您預期目的地的回應。
- 針對 XHR 請求，包含 `redirect` 鍵之 JSON 酬載的 `200` HTTP 回應。

</div>

<a name="registering-passkeys"></a>
### 註冊通行密鑰

若要為已驗證的使用者註冊通行密鑰，您的應用程式應先向 `/user/passkeys/options` 發出 GET 請求。此端點會傳回 WebAuthn 建立選項，您的前端應將其傳遞給 `navigator.credentials.create(...)`。

瀏覽器傳回憑證之後，您的應用程式應向 `/user/passkeys` 發出 POST 請求，並附上 `name` 欄位以及包含 `navigator.credentials.create(...)` 所傳回之序列化 [`PublicKeyCredential`](https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredential) 物件的 `credential` 欄位。

如果請求成功，Fortify 會傳回下列其中一項：

<div class="content-list" markdown="1">

- 針對標準請求，重新導向回上一頁並在工作階段中帶有 `passkey-registered` 狀態的回應。
- 包含 `status` 鍵以及新註冊通行密鑰之 `id` 與 `name` 的 JSON 酬載的 `200` HTTP 回應。

</div>

<a name="deleting-passkeys"></a>
### 刪除通行密鑰

若要刪除通行密鑰，您的應用程式應向 `/user/passkeys/{passkey}` 發出 DELETE 請求。

如果請求成功，Fortify 會傳回下列其中一項：

<div class="content-list" markdown="1">

- 針對標準請求，重新導向回上一頁並在工作階段中帶有 `passkey-deleted` 狀態的回應。
- 針對 XHR 請求，包含 `status` 鍵之 JSON 酬載的 `200` HTTP 回應。

</div>

<a name="registration"></a>
## 註冊

若要開始實作應用程式的註冊功能，我們需要告訴 Fortify 如何傳回我們的「註冊」視圖。請記住，Fortify 是一個無頭身分驗證程式庫。如果您想要 Laravel 身分驗證功能中已經為您完成的前端實作，您應該使用[應用程式入門套件](/docs/{{version}}/starter-kits)。

Fortify 所有視圖的渲染邏輯，都可以使用 `Laravel\Fortify\Fortify` 類別上可用的對應方法來自訂。通常，您應該從應用程式 `App\Providers\FortifyServiceProvider` 類別的 `boot` 方法呼叫此方法：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::registerView(function () {
        return view('auth.register');
    });

    // ...
}
```

Fortify 會負責定義傳回此視圖的 `/register` 路由。您的 `register` 範本應包含一個表單，該表單會向 Fortify 定義的 `/register` 端點發出 POST 請求。

`/register` 端點預期接收字串 `name`、字串電子郵件地址 / 使用者名稱、`password` 和 `password_confirmation` 欄位。電子郵件 / 使用者名稱欄位的名稱應與應用程式 `fortify` 設定檔中定義的 `username` 設定值相符。

如果註冊嘗試成功，Fortify 會將使用者重新導向至應用程式 `fortify` 設定檔中 `home` 設定選項所設定的 URI。如果請求是 XHR 請求，則會傳回 201 HTTP 回應。

如果請求未成功，使用者會被重新導向回註冊畫面，而驗證錯誤會透過共用的 `$errors` [Blade 範本變數](/docs/{{version}}/validation#quick-displaying-the-validation-errors)提供給您。或者，若為 XHR 請求，驗證錯誤會隨 422 HTTP 回應一併傳回。

<a name="customizing-registration"></a>
### 自訂註冊

您可以修改安裝 Laravel Fortify 時產生的 `App\Actions\Fortify\CreateNewUser` 動作，來自訂使用者的驗證與建立程序。

<a name="password-reset"></a>
## 密碼重設

<a name="requesting-a-password-reset-link"></a>
### 請求密碼重設連結

若要開始實作應用程式的密碼重設功能，我們需要告訴 Fortify 如何傳回我們的「忘記密碼」視圖。請記住，Fortify 是一個無頭身分驗證程式庫。如果您想要 Laravel 身分驗證功能中已經為您完成的前端實作，您應該使用[應用程式入門套件](/docs/{{version}}/starter-kits)。

Fortify 所有視圖的渲染邏輯，都可以使用 `Laravel\Fortify\Fortify` 類別上可用的對應方法來自訂。通常，您應該從應用程式 `App\Providers\FortifyServiceProvider` 類別的 `boot` 方法呼叫此方法：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::requestPasswordResetLinkView(function () {
        return view('auth.forgot-password');
    });

    // ...
}
```

Fortify 會負責定義傳回此視圖的 `/forgot-password` 端點。您的 `forgot-password` 範本應包含一個表單，該表單會向 `/forgot-password` 端點發出 POST 請求。

`/forgot-password` 端點預期接收字串 `email` 欄位。此欄位 / 資料庫欄位的名稱應與應用程式 `fortify` 設定檔中的 `email` 設定值相符。

<a name="handling-the-password-reset-link-request-response"></a>
#### 處理密碼重設連結請求的回應

如果密碼重設連結請求成功，Fortify 會將使用者重新導向回 `/forgot-password` 端點，並傳送一封電子郵件給使用者，內容包含可用來重設密碼的安全連結。如果請求是 XHR 請求，則會傳回 200 HTTP 回應。

在成功請求後被重新導向回 `/forgot-password` 端點之後，可以使用 `status` 工作階段變數來顯示密碼重設連結請求嘗試的狀態。

`$status` 工作階段變數的值會與應用程式 `passwords` [語言檔案](/docs/{{version}}/localization)中定義的其中一個翻譯字串相符。如果您想要自訂此值，且尚未發佈 Laravel 的語言檔案，您可以透過 `lang:publish` Artisan 指令進行：

```html
@if (session('status'))
    <div class="mb-4 font-medium text-sm text-green-600">
        {{ session('status') }}
    </div>
@endif
```

如果請求未成功，使用者會被重新導向回請求密碼重設連結畫面，而驗證錯誤會透過共用的 `$errors` [Blade 範本變數](/docs/{{version}}/validation#quick-displaying-the-validation-errors)提供給您。或者，若為 XHR 請求，驗證錯誤會隨 422 HTTP 回應一併傳回。

<a name="resetting-the-password"></a>
### 重設密碼

若要完成應用程式密碼重設功能的實作，我們需要告訴 Fortify 如何傳回我們的「重設密碼」視圖。

Fortify 所有視圖的渲染邏輯，都可以使用 `Laravel\Fortify\Fortify` 類別上可用的對應方法來自訂。通常，您應該從應用程式 `App\Providers\FortifyServiceProvider` 類別的 `boot` 方法呼叫此方法：

```php
use Laravel\Fortify\Fortify;
use Illuminate\Http\Request;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::resetPasswordView(function (Request $request) {
        return view('auth.reset-password', ['request' => $request]);
    });

    // ...
}
```

Fortify 會負責定義顯示此視圖的路由。您的 `reset-password` 範本應包含一個表單，該表單會向 `/reset-password` 發出 POST 請求。

`/reset-password` 端點預期接收字串 `email` 欄位、`password` 欄位、`password_confirmation` 欄位，以及包含 `request()->route('token')` 值的隱藏欄位 `token`。「email」欄位 / 資料庫欄位的名稱應與應用程式 `fortify` 設定檔中定義的 `email` 設定值相符。

<a name="handling-the-password-reset-response"></a>
#### 處理密碼重設回應

如果密碼重設請求成功，Fortify 會重新導向回 `/login` 路由，讓使用者可以使用新密碼登入。此外，會設定 `status` 工作階段變數，讓您可以在登入畫面顯示重設成功的狀態：

```blade
@if (session('status'))
    <div class="mb-4 font-medium text-sm text-green-600">
        {{ session('status') }}
    </div>
@endif
```

如果請求是 XHR 請求，則會傳回 200 HTTP 回應。

如果請求未成功，使用者會被重新導向回重設密碼畫面，而驗證錯誤會透過共用的 `$errors` [Blade 範本變數](/docs/{{version}}/validation#quick-displaying-the-validation-errors)提供給您。或者，若為 XHR 請求，驗證錯誤會隨 422 HTTP 回應一併傳回。

<a name="customizing-password-resets"></a>
### 自訂密碼重設

您可以修改安裝 Laravel Fortify 時產生的 `App\Actions\Fortify\ResetUserPassword` 動作，來自訂密碼重設程序。

<a name="email-verification"></a>
## 電子郵件驗證

註冊之後，您可能希望使用者在繼續存取應用程式之前先驗證其電子郵件地址。若要開始，請確保 `fortify` 設定檔的 `features` 陣列中已啟用 `emailVerification` 功能。接著，您應該確保 `App\Models\User` 類別實作 `Illuminate\Contracts\Auth\MustVerifyEmail` 介面。

完成這兩個設定步驟之後，新註冊的使用者會收到一封電子郵件，提示他們驗證其電子郵件地址的所有權。不過，我們需要告訴 Fortify 如何顯示電子郵件驗證畫面，此畫面會告知使用者需要點擊電子郵件中的驗證連結。

Fortify 所有視圖的渲染邏輯，都可以使用 `Laravel\Fortify\Fortify` 類別上可用的對應方法來自訂。通常，您應該從應用程式 `App\Providers\FortifyServiceProvider` 類別的 `boot` 方法呼叫此方法：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::verifyEmailView(function () {
        return view('auth.verify-email');
    });

    // ...
}
```

Fortify 會負責定義在使用者被 Laravel 內建的 `verified` 中介層重新導向至 `/email/verify` 端點時顯示此視圖的路由。

您的 `verify-email` 範本應包含一則資訊訊息，指示使用者點擊已傳送至其電子郵件地址的電子郵件驗證連結。

<a name="resending-email-verification-links"></a>
#### 重新傳送電子郵件驗證連結

如果您願意，您可以將按鈕加入應用程式的 `verify-email` 範本中，該按鈕會觸發向 `/email/verification-notification` 端點發出的 POST 請求。當此端點收到請求時，會將新的驗證電子郵件連結透過電子郵件寄送給使用者，讓使用者在先前的連結被不小心刪除或遺失時，可以取得新的驗證連結。

如果重新傳送驗證連結電子郵件的請求成功，Fortify 會將使用者重新導向回 `/email/verify` 端點，並設定 `status` 工作階段變數，讓您可以向使用者顯示一則資訊訊息，告知操作成功。如果請求是 XHR 請求，則會傳回 202 HTTP 回應：

```blade
@if (session('status') == 'verification-link-sent')
    <div class="mb-4 font-medium text-sm text-green-600">
        A new email verification link has been emailed to you!
    </div>
@endif
```

<a name="protecting-routes"></a>
### 保護路由

若要指定某個路由或一組路由要求使用者已驗證其電子郵件地址，您應將 Laravel 內建的 `verified` 中介層附加至該路由。`verified` 中介層別名會由 Laravel 自動註冊，並作為 `Illuminate\Auth\Middleware\EnsureEmailIsVerified` 中介層的別名：

```php
Route::get('/dashboard', function () {
    // ...
})->middleware(['verified']);
```

<a name="password-confirmation"></a>
## 密碼確認

在建置應用程式時，您偶爾可能會有某些動作要求使用者在執行動作之前確認其密碼。通常，這些路由會受到 Laravel 內建的 `password.confirm` 中介層保護。

若要開始實作密碼確認功能，我們需要告訴 Fortify 如何傳回應用程式的「密碼確認」視圖。請記住，Fortify 是一個無頭身分驗證程式庫。如果您想要 Laravel 身分驗證功能中已經為您完成的前端實作，您應該使用[應用程式入門套件](/docs/{{version}}/starter-kits)。

Fortify 所有視圖的渲染邏輯，都可以使用 `Laravel\Fortify\Fortify` 類別上可用的對應方法來自訂。通常，您應該從應用程式 `App\Providers\FortifyServiceProvider` 類別的 `boot` 方法呼叫此方法：

```php
use Laravel\Fortify\Fortify;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Fortify::confirmPasswordView(function () {
        return view('auth.confirm-password');
    });

    // ...
}
```

Fortify 會負責定義傳回此視圖的 `/user/confirm-password` 端點。您的 `confirm-password` 範本應包含一個表單，該表單會向 `/user/confirm-password` 端點發出 POST 請求。`/user/confirm-password` 端點預期接收包含使用者目前密碼的 `password` 欄位。

如果密碼與使用者目前的密碼相符，Fortify 會將使用者重新導向至他們原本嘗試存取的路由。如果請求是 XHR 請求，則會傳回 201 HTTP 回應。

如果請求未成功，使用者會被重新導向回確認密碼畫面，而驗證錯誤會透過共用的 `$errors` Blade 範本變數提供給您。或者，若為 XHR 請求，驗證錯誤會隨 422 HTTP 回應一併傳回。
