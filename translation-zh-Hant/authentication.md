# 身分驗證

- [簡介](#introduction)
    - [入門套件](#starter-kits)
    - [資料庫考量](#introduction-database-considerations)
    - [生態系統概覽](#ecosystem-overview)
- [身分驗證快速入門](#authentication-quickstart)
    - [安裝入門套件](#install-a-starter-kit)
    - [取得已驗證的使用者](#retrieving-the-authenticated-user)
    - [保護路由](#protecting-routes)
    - [登入節流](#login-throttling)
- [手動驗證使用者](#authenticating-users)
    - [記住使用者](#remembering-users)
    - [其他身分驗證方法](#other-authentication-methods)
- [HTTP 基本驗證](#http-basic-authentication)
    - [無狀態 HTTP 基本驗證](#stateless-http-basic-authentication)
- [登出](#logging-out)
    - [讓其他裝置上的工作階段失效](#invalidating-sessions-on-other-devices)
- [密碼確認](#password-confirmation)
    - [設定](#password-confirmation-configuration)
    - [路由](#password-confirmation-routing)
    - [保護路由](#password-confirmation-protecting-routes)
- [新增自訂守衛](#adding-custom-guards)
    - [閉包請求守衛](#closure-request-guards)
- [新增自訂使用者服務提供者](#adding-custom-user-providers)
    - [使用者服務提供者契約](#the-user-provider-contract)
    - [Authenticatable 契約](#the-authenticatable-contract)
- [自動重新雜湊密碼](#automatic-password-rehashing)
- [社群身分驗證](/docs/{{version}}/socialite)
- [事件](#events)

<a name="introduction"></a>
## 簡介

許多網頁應用程式提供讓使用者向應用程式進行身分驗證並「登入」的方式。在網頁應用程式中實作此功能，可能是一項複雜且潛藏風險的工作。因此，Laravel 致力於提供您所需的工具，讓您能夠快速、安全且輕鬆地實作身分驗證。

從本質上來說，Laravel 的身分驗證機制是由「守衛」與「服務提供者」所組成。守衛定義了每個請求的使用者身分驗證方式。例如，Laravel 隨附一個 `session` 守衛，它會使用工作階段儲存與 Cookie 來維護狀態。

服務提供者定義如何從您的永久儲存空間取得使用者。Laravel 隨附支援使用 [Eloquent](/docs/{{version}}/eloquent) 與資料庫查詢建構器來取得使用者。不過，您可以視應用程式的需求自由定義其他服務提供者。

您應用程式的身分驗證設定檔位於 `config/auth.php`。此檔案包含數個說明詳盡的選項，可用於調整 Laravel 身分驗證服務的行為。

> [!NOTE]
> 請勿將守衛與服務提供者跟「角色」與「權限」混為一談。若要深入了解如何透過權限授權使用者動作，請參閱[授權](/docs/{{version}}/authorization)說明文件。

<a name="starter-kits"></a>
### 入門套件

想要快速開始嗎？在全新的 Laravel 應用程式中安裝 [Laravel 應用程式入門套件](/docs/{{version}}/starter-kits)。遷移資料庫之後，請在瀏覽器中導覽至 `/register` 或指派給您應用程式的任何其他 URL。入門套件會負責為您的整個身分驗證系統搭建骨架！

**即使您選擇不在最終的 Laravel 應用程式中使用入門套件，安裝[入門套件](/docs/{{version}}/starter-kits)仍是絕佳的機會，可讓您學習如何在實際的 Laravel 專案中實作 Laravel 的所有身分驗證功能。** 由於 Laravel 入門套件已為您包含身分驗證控制器、路由與視圖，您可以檢視這些檔案中的程式碼，了解 Laravel 身分驗證功能的實作方式。

<a name="introduction-database-considerations"></a>
### 資料庫考量

根據預設，Laravel 會在您的 `app/Models` 目錄中包含一個 `App\Models\User` [Eloquent 模型](/docs/{{version}}/eloquent)。此模型可與預設的 Eloquent 身分驗證驅動程式搭配使用。

如果您的應用程式未使用 Eloquent，您可以使用 `database` 身分驗證服務提供者，它會使用 Laravel 查詢建構器。如果您的應用程式使用 MongoDB，請查看 MongoDB 官方的 [Laravel 使用者身分驗證說明文件](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/user-authentication/)。

為 `App\Models\User` 模型建構資料庫結構描述時，請確保密碼欄位的長度至少為 60 個字元。當然，新 Laravel 應用程式隨附的 `users` 資料表遷移所建立的欄位長度已超過此限制。

此外，您應確認您的 `users`（或同等）資料表包含一個可空、長度為 100 個字元的字串 `remember_token` 欄位。此欄位用於為在登入應用程式時選取「記住我」選項的使用者儲存權杖。同樣地，新 Laravel 應用程式隨附的預設 `users` 資料表遷移已包含此欄位。

<a name="ecosystem-overview"></a>
### 生態系統概覽

Laravel 提供數個與身分驗證相關的套件。在繼續之前，我們會回顧 Laravel 中一般的身分驗證生態系統，並討論每個套件的預定用途。

首先，想想身分驗證如何運作。使用網頁瀏覽器時，使用者會透過登入表單提供其使用者名稱與密碼。如果這些認證資料正確，應用程式會將已驗證使用者的資訊儲存在使用者的[工作階段](/docs/{{version}}/session)中。發給瀏覽器的 Cookie 包含工作階段 ID，以便後續對應用程式的請求能將使用者與正確的工作階段建立關聯。收到工作階段 Cookie 之後，應用程式會依據工作階段 ID 取得工作階段資料，注意到身分驗證資訊已儲存在工作階段中，並將該使用者視為「已驗證」。

當遠端服務需要進行身分驗證以存取 API 時，通常不會使用 Cookie 來驗證，因為沒有網頁瀏覽器。相反地，遠端服務會在每個請求中傳送 API 權杖給 API。應用程式可以將傳入的權杖與有效 API 權杖的資料表進行比對，並將請求「驗證」為與該 API 權杖相關聯的使用者所執行。

<a name="laravels-built-in-browser-authentication-services"></a>
#### Laravel 內建的瀏覽器身分驗證服務

Laravel 包含內建的身分驗證與工作階段服務，通常透過 `Auth` 與 `Session` 門面來存取。這些功能會為從網頁瀏覽器發起的請求提供以 Cookie 為基礎的身分驗證。它們提供方法，讓您驗證使用者的認證資料並驗證該使用者。此外，這些服務會自動將適當的身分驗證資料儲存在使用者的工作階段中，並發行使用者的工作階段 Cookie。本說明文件包含如何使用這些服務的討論。

**應用程式入門套件**

如本說明文件所述，您可以手動與這些身分驗證服務互動，以建構您應用程式自己的身分驗證層。不過，為了協助您更快開始，我們推出了[免費入門套件](/docs/{{version}}/starter-kits)，提供整個身分驗證層穩健而現代的骨架。

<a name="laravels-api-authentication-services"></a>
#### Laravel 的 API 身分驗證服務

Laravel 提供兩個選用套件，協助您管理 API 權杖並驗證使用 API 權杖發出的請求：[Passport](/docs/{{version}}/passport) 與 [Sanctum](/docs/{{version}}/sanctum)。請注意，這些程式庫與 Laravel 內建的以 Cookie 為基礎的身分驗證程式庫並不互斥。這些程式庫主要著重於 API 權杖身分驗證，而內建的身分驗證服務則著重於以 Cookie 為基礎的瀏覽器身分驗證。許多應用程式會同時使用 Laravel 內建的以 Cookie 為基礎的身分驗證服務，以及 Laravel 的其中一個 API 身分驗證套件。

**Passport**

Passport 是 OAuth2 身分驗證服務提供者，提供各種 OAuth2「授予類型」，讓您能簽發各種類型的權杖。一般而言，這是一個穩健且複雜的 API 身分驗證套件。然而，大多數應用程式不需要 OAuth2 規格所提供的複雜功能，這些功能可能會讓使用者與開發人員感到困惑。此外，開發人員長久以來一直對如何使用像 Passport 這類 OAuth2 身分驗證服務提供者來驗證 SPA 應用程式或行動應用程式感到困惑。

**Sanctum**

為了因應 OAuth2 的複雜性與開發人員的困惑，我們著手打造一個更簡單、更精簡的身分驗證套件，能夠同時處理來自網頁瀏覽器的第一方網頁請求，以及透過權杖發出的 API 請求。這個目標隨著 [Laravel Sanctum](/docs/{{version}}/sanctum) 的推出而實現。對於除了 API 之外還提供第一方網頁介面的應用程式、由與後端 Laravel 應用程式分開存在的單頁應用程式 (SPA) 所驅動的應用程式，或提供行動用戶端的應用程式，都應將 Sanctum 視為首選且推薦的身分驗證套件。

Laravel Sanctum 是混合式網頁 / API 身分驗證套件，可以管理您應用程式的整個身分驗證程序。之所以可行，是因為當以 Sanctum 為基礎的應用程式收到請求時，Sanctum 會先判斷請求是否包含參照已驗證工作階段的工作階段 Cookie。Sanctum 透過呼叫我們先前討論的 Laravel 內建身分驗證服務來完成此事。如果請求不是透過工作階段 Cookie 進行身分驗證，Sanctum 會檢查請求中是否有 API 權杖。如果存在 API 權杖，Sanctum 會使用該權杖驗證請求。若要深入了解此程序，請參閱 Sanctum 的[「運作方式」](/docs/{{version}}/sanctum#how-it-works)說明文件。

<a name="summary-choosing-your-stack"></a>
#### 總結與選擇您的技術堆疊

總而言之，如果您的應用程式將使用瀏覽器來存取，且您正在建構單體式 Laravel 應用程式，您的應用程式將會使用 Laravel 內建的身分驗證服務。

接下來，如果您的應用程式提供供第三方使用的 API，您將在 [Passport](/docs/{{version}}/passport) 或 [Sanctum](/docs/{{version}}/sanctum) 之間選擇，以為您的應用程式提供 API 權杖身分驗證。一般而言，應盡可能優先選用 Sanctum，因為它是 API 身分驗證、SPA 身分驗證與行動身分驗證的簡單且完整解決方案，包括支援「範圍」或「能力」。

如果您正在建構由 Laravel 後端驅動的單頁應用程式 (SPA)，您應使用 [Laravel Sanctum](/docs/{{version}}/sanctum)。使用 Sanctum 時，您將需要[手動實作自己的後端身分驗證路由](#authenticating-users)，或使用 [Laravel Fortify](/docs/{{version}}/fortify) 作為無頭身分驗證後端服務，為註冊、密碼重設、電子郵件驗證等功能提供路由與控制器。

當您的應用程式絕對需要 OAuth2 規格提供的所有功能時，可以選擇 Passport。此外，如果您正在建構將由 AI 用戶端存取的 [MCP 伺服器](/docs/{{version}}/mcp)，您應使用 Passport，因為 MCP 用戶端通常預期[使用 OAuth 進行身分驗證](/docs/{{version}}/mcp#oauth)。

而且，如果您想要快速開始，我們樂意推薦[我們的應用程式入門套件](/docs/{{version}}/starter-kits)，作為快速啟動新 Laravel 應用程式的方式，該應用程式已經使用我們偏好的身分驗證技術堆疊，即 Laravel 內建的身分驗證服務。

<a name="authentication-quickstart"></a>
## 身分驗證快速入門

> [!NOTE]
> 本部分說明文件討論如何透過 [Laravel 應用程式入門套件](/docs/{{version}}/starter-kits)驗證使用者，這些套件包含可協助您快速開始的 UI 骨架。如果您想直接與 Laravel 的身分驗證系統整合，請查看[手動驗證使用者](#authenticating-users)的說明文件。

<a name="install-a-starter-kit"></a>
### 安裝入門套件

首先，您應[安裝 Laravel 應用程式入門套件](/docs/{{version}}/starter-kits)。我們的入門套件提供設計精美的起點，可將身分驗證納入您全新的 Laravel 應用程式。

<a name="retrieving-the-authenticated-user"></a>
### 取得已驗證的使用者

從入門套件建立應用程式並讓使用者註冊及通過應用程式的身分驗證之後，您經常需要與目前驗證的使用者互動。處理傳入的請求時，您可以透過 `Auth` 門面的 `user` 方法存取已驗證的使用者：

```php
use Illuminate\Support\Facades\Auth;

// Retrieve the currently authenticated user...
$user = Auth::user();

// Retrieve the currently authenticated user's ID...
$id = Auth::id();
```

或者，使用者通過驗證之後，您可以透過 `Illuminate\Http\Request` 執行個體存取已驗證的使用者。請記住，有型別提示的類別會自動注入您的控制器方法中。透過對 `Illuminate\Http\Request` 物件進行型別提示，您可以從應用程式中的任何控制器方法，透過請求的 `user` 方法方便地存取已驗證的使用者：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class FlightController extends Controller
{
    /**
     * Update the flight information for an existing flight.
     */
    public function update(Request $request): RedirectResponse
    {
        $user = $request->user();

        // ...

        return redirect('/flights');
    }
}
```

<a name="determining-if-the-current-user-is-authenticated"></a>
#### 判斷目前使用者是否已驗證

若要判斷提出傳入 HTTP 請求的使用者是否已驗證，您可以使用 `Auth` 門面上的 `check` 方法。如果使用者已驗證，此方法會傳回 `true`：

```php
use Illuminate\Support\Facades\Auth;

if (Auth::check()) {
    // The user is logged in...
}
```

> [!NOTE]
> 雖然可以使用 `check` 方法判斷使用者是否已驗證，但您通常會使用中介層來確認使用者已驗證，再允許使用者存取特定路由 / 控制器。若要深入了解，請查看[保護路由](/docs/{{version}}/authentication#protecting-routes)的說明文件。

<a name="protecting-routes"></a>
### 保護路由

[路由中介層](/docs/{{version}}/middleware)可用來僅允許已驗證的使用者存取指定路由。Laravel 隨附一個 `auth` 中介層，它是 `Illuminate\Auth\Middleware\Authenticate` 類別的[中介層別名](/docs/{{version}}/middleware#middleware-aliases)。由於此外中介層已由 Laravel 在內部設定別名，您只需要將該中介層附加到路由定義即可：

```php
Route::get('/flights', function () {
    // Only authenticated users may access this route...
})->middleware('auth');
```

<a name="redirecting-unauthenticated-users"></a>
#### 重新導向未驗證的使用者

當 `auth` 中介層偵測到未驗證的使用者時，會將使用者重新導向至 `login` [具名路由](/docs/{{version}}/routing#named-routes)。您可以在應用程式的 `bootstrap/app.php` 檔案中使用 `redirectGuestsTo` 方法修改此行為：

```php
use Illuminate\Http\Request;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->redirectGuestsTo('/login');

    // Using a closure...
    $middleware->redirectGuestsTo(fn (Request $request) => route('login'));
})
```

<a name="redirecting-authenticated-users"></a>
#### 重新導向已驗證的使用者

當 `guest` 中介層偵測到已驗證的使用者時，會將使用者重新導向至 `dashboard` 或 `home` 具名路由。您可以在應用程式的 `bootstrap/app.php` 檔案中使用 `redirectUsersTo` 方法修改此行為：

```php
use Illuminate\Http\Request;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->redirectUsersTo('/panel');

    // Using a closure...
    $middleware->redirectUsersTo(fn (Request $request) => route('panel'));
})
```

<a name="specifying-a-guard"></a>
#### 指定守衛

將 `auth` 中介層附加到路由時，您也可以指定應使用哪個「守衛」來驗證使用者。指定的守衛應對應您 `auth.php` 設定檔中 `guards` 陣列的其中一個索引鍵：

```php
Route::get('/flights', function () {
    // Only authenticated users may access this route...
})->middleware('auth:admin');
```

<a name="login-throttling"></a>
### 登入節流

如果您使用我們的其中一個[應用程式入門套件](/docs/{{version}}/starter-kits)，速率限制會自動套用至登入嘗試。根據預設，如果使用者在幾次嘗試後仍未能提供正確的認證資料，將無法登入一分鐘。此節流限制會針對使用者的使用者名稱 / 電子郵件地址及其 IP 位址個別套用。

> [!NOTE]
> 如果您想對應用程式中的其他路由進行速率限制，請查看[速率限制說明文件](/docs/{{version}}/routing#rate-limiting)。

<a name="authenticating-users"></a>
## 手動驗證使用者

您並非必須使用 Laravel [應用程式入門套件](/docs/{{version}}/starter-kits)所包含的身分驗證骨架。如果您選擇不使用此骨架，您將需要直接使用 Laravel 身分驗證類別來管理使用者身分驗證。別擔心，這非常簡單！

我們將透過 `Auth` [門面](/docs/{{version}}/facades)存取 Laravel 的身分驗證服務，因此我們需要確保在類別頂端匯入 `Auth` 門面。接下來，讓我們看看 `attempt` 方法。`attempt` 方法通常用於處理來自應用程式「登入」表單的身分驗證嘗試。如果身分驗證成功，您應重新產生使用者的[工作階段](/docs/{{version}}/session)，以防止[工作階段固定攻擊](https://en.wikipedia.org/wiki/Session_fixation)：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Auth;

class LoginController extends Controller
{
    /**
     * Handle an authentication attempt.
     */
    public function authenticate(Request $request): RedirectResponse
    {
        $credentials = $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required'],
        ]);

        if (Auth::attempt($credentials)) {
            $request->session()->regenerate();

            return redirect()->intended('dashboard');
        }

        return back()->withErrors([
            'email' => 'The provided credentials do not match our records.',
        ])->onlyInput('email');
    }
}
```

`attempt` 方法接受鍵 / 值對的陣列作為其第一個引數。陣列中的值將用於在您的資料庫資料表中尋找使用者。因此，在上述範例中，系統會依 `email` 欄位的值來取得使用者。如果找到使用者，儲存在資料庫中的雜湊密碼將與透過陣列傳遞給方法的 `password` 值進行比較。您不應對傳入請求的 `password` 值進行雜湊，因為框架會在將該值與資料庫中的雜湊密碼比較之前自動進行雜湊。如果兩個雜湊密碼相符，將會為使用者啟動已驗證的工作階段。

請記住，Laravel 的身分驗證服務會依據身分驗證守衛的「服務提供者」設定，從您的資料庫中取得使用者。在預設的 `config/auth.php` 設定檔中，已指定 Eloquent 使用者服務提供者，並指示在取得使用者時使用 `App\Models\User` 模型。您可以依據應用程式的需求，在設定檔中變更這些值。

如果身分驗證成功，`attempt` 方法會傳回 `true`。否則，將傳回 `false`。

Laravel 重新導向器提供的 `intended` 方法會將使用者重新導向至他們在被身分驗證中介層攔截之前嘗試存取的 URL。如果預定目的地無法使用，可以將備援 URI 傳遞給此方法。

<a name="specifying-additional-conditions"></a>
#### 指定其他條件

如果您願意，除了使用者的電子郵件與密碼之外，您也可以將額外的查詢條件新增至身分驗證查詢中。要做到這一點，我們只需將查詢條件新增至傳遞給 `attempt` 方法的陣列即可。例如，我們可以確認使用者被標記為「啟用中」：

```php
if (Auth::attempt(['email' => $email, 'password' => $password, 'active' => 1])) {
    // Authentication was successful...
}
```

對於複雜的查詢條件，您可以在認證資料陣列中提供閉包。此閉包會以查詢執行個體來呼叫，讓您可以依據應用程式的需求自訂查詢：

```php
use Illuminate\Database\Eloquent\Builder;

if (Auth::attempt([
    'email' => $email,
    'password' => $password,
    fn (Builder $query) => $query->has('activeSubscription'),
])) {
    // Authentication was successful...
}
```

> [!NOTE]
> 在這些範例中，`email` 並非必要選項，僅用作範例。您應使用資料庫資料表中對應「使用者名稱」的欄位名稱。

`attemptWhen` 方法接受閉包作為其第二個引數，可在實際驗證使用者之前，對可能的使用者執行更廣泛的檢查。該閉包會接收可能的使用者，並應傳回 `true` 或 `false`，以表示該使用者是否可通過驗證：

```php
if (Auth::attemptWhen([
    'email' => $email,
    'password' => $password,
], function (User $user) {
    return $user->isNotBanned();
})) {
    // Authentication was successful...
}
```

<a name="accessing-specific-guard-instances"></a>
#### 存取特定守衛執行個體

透過 `Auth` 門面的 `guard` 方法，您可以指定在驗證使用者時要使用哪個守衛執行個體。這可讓您使用完全獨立的可驗證模型或使用者資料表，為應用程式的不同部分管理身分驗證。

傳遞給 `guard` 方法的守衛名稱應對應您 `auth.php` 設定檔中設定的其中一個守衛：

```php
if (Auth::guard('admin')->attempt($credentials)) {
    // ...
}
```

<a name="remembering-users"></a>
### 記住使用者

許多網頁應用程式會在登入表單上提供「記住我」核取方塊。如果您想在應用程式中提供「記住我」功能，可以將布林值作為第二個引數傳遞給 `attempt` 方法。

當此值為 `true` 時，Laravel 會讓使用者無限期保持驗證狀態，直到使用者手動登出為止。您的 `users` 資料表必須包含字串 `remember_token` 欄位，用來儲存「記住我」權杖。新 Laravel 應用程式隨附的 `users` 資料表遷移已包含此欄位：

```php
use Illuminate\Support\Facades\Auth;

if (Auth::attempt(['email' => $email, 'password' => $password], $remember)) {
    // The user is being remembered...
}
```

如果您的應用程式提供「記住我」功能，您可以使用 `viaRemember` 方法來判斷目前驗證的使用者是否透過「記住我」Cookie 進行驗證：

```php
use Illuminate\Support\Facades\Auth;

if (Auth::viaRemember()) {
    // ...
}
```

<a name="other-authentication-methods"></a>
### 其他身分驗證方法

<a name="authenticate-a-user-instance"></a>
#### 驗證使用者執行個體

如果您需要將現有的使用者執行個體設定為目前驗證的使用者，可以將使用者執行個體傳遞給 `Auth` 門面的 `login` 方法。指定的使用者執行個體必須是 `Illuminate\Contracts\Auth\Authenticatable` [契約](/docs/{{version}}/contracts)的實作。Laravel 隨附的 `App\Models\User` 模型已實作此介面。當您已經有有效的使用者執行個體時（例如使用者剛在您的應用程式中註冊完成之後），這種身分驗證方法很有用：

```php
use Illuminate\Support\Facades\Auth;

Auth::login($user);
```

您可以將布林值作為第二個引數傳遞給 `login` 方法。此值表示已驗證的工作階段是否需要「記住我」功能。請記住，這表示工作階段將無限期保持驗證狀態，直到使用者手動登出應用程式為止：

```php
Auth::login($user, $remember = true);
```

如有需要，您可以在呼叫 `login` 方法之前指定身分驗證守衛：

```php
Auth::guard('admin')->login($user);
```

<a name="authenticate-a-user-by-id"></a>
#### 依 ID 驗證使用者

若要使用使用者的資料庫記錄主鍵來驗證使用者，您可以使用 `loginUsingId` 方法。此方法接受您要驗證的使用者主鍵：

```php
Auth::loginUsingId(1);
```

您可以將布林值傳遞給 `loginUsingId` 方法的 `remember` 引數。此值表示已驗證的工作階段是否需要「記住我」功能。請記住，這表示工作階段將無限期保持驗證狀態，直到使用者手動登出應用程式為止：

```php
Auth::loginUsingId(1, remember: true);
```

<a name="authenticate-a-user-once"></a>
#### 驗證使用者一次

您可以使用 `once` 方法，以單一請求讓使用者通過應用程式的身分驗證。呼叫此方法時不會使用工作階段或 Cookie，且不會派送 `Login` 事件：

```php
if (Auth::once($credentials)) {
    // ...
}
```

<a name="http-basic-authentication"></a>
## HTTP 基本驗證

[HTTP 基本驗證](https://en.wikipedia.org/wiki/Basic_access_authentication)提供一種快速的方法來驗證應用程式的使用者，而不需要設定專用的「登入」頁面。若要開始使用，請將 `auth.basic` [中介層](/docs/{{version}}/middleware)附加至路由。`auth.basic` 中介層已包含在 Laravel 框架中，因此您不需要定義它：

```php
Route::get('/profile', function () {
    // Only authenticated users may access this route...
})->middleware('auth.basic');
```

將中介層附加至路由後，當您在瀏覽器中存取該路由時，系統會自動提示您輸入認證資料。根據預設，`auth.basic` 中介層會假設您 `users` 資料庫資料表上的 `email` 欄位就是使用者的「使用者名稱」。

<a name="a-note-on-fastcgi"></a>
#### FastCGI 注意事項

如果您使用 [PHP FastCGI](https://www.php.net/manual/en/install.fpm.php) 與 Apache 來提供 Laravel 應用程式，HTTP 基本驗證可能無法正常運作。為修正這些問題，可以將下列程式碼行新增至應用程式的 `.htaccess` 檔案：

```apache
RewriteCond %{HTTP:Authorization} ^(.+)$
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
```

<a name="stateless-http-basic-authentication"></a>
### 無狀態 HTTP 基本驗證

您也可以使用 HTTP 基本驗證，而不在工作階段中設定使用者識別碼 Cookie。如果您選擇使用 HTTP 驗證來驗證對應用程式 API 的請求，這特別有幫助。若要達成此目的，請[定義一個中介層](/docs/{{version}}/middleware)，呼叫 `onceBasic` 方法。如果 `onceBasic` 方法未傳回回應，則可以將請求繼續傳遞至應用程式內部：

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Symfony\Component\HttpFoundation\Response;

class AuthenticateOnceWithBasicAuth
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        return Auth::onceBasic() ?: $next($request);
    }

}
```

接下來，將中介層附加至路由：

```php
Route::get('/api/user', function () {
    // Only authenticated users may access this route...
})->middleware(AuthenticateOnceWithBasicAuth::class);
```

<a name="logging-out"></a>
## 登出

若要手動將使用者登出應用程式，您可以使用 `Auth` 門面提供的 `logout` 方法。這會從使用者的工作階段中移除身分驗證資訊，使後續的請求不再通過驗證。

除了呼叫 `logout` 方法之外，建議您讓使用者的工作階段失效，並重新產生其 [CSRF 權杖](/docs/{{version}}/csrf)。將使用者登出後，您通常會將使用者重新導向至應用程式的根目錄：

```php
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Auth;

/**
 * Log the user out of the application.
 */
public function logout(Request $request): RedirectResponse
{
    Auth::logout();

    $request->session()->invalidate();

    $request->session()->regenerateToken();

    return redirect('/');
}
```

<a name="invalidating-sessions-on-other-devices"></a>
### 讓其他裝置上的工作階段失效

Laravel 也提供一種機制，可讓使用者在其他裝置上作用中的工作階段失效並「登出」，而不會使其目前裝置上的工作階段失效。此功能通常用於當使用者變更或更新密碼，而您希望讓其他裝置上的工作階段失效，同時讓目前裝置保持已驗證狀態時。

在開始之前，您應確保 `Illuminate\Session\Middleware\AuthenticateSession` 中介層包含在應接收工作階段身分驗證的路由上。通常，您應將此中介層放在路由群組定義上，以便套用至應用程式的大部分路由。根據預設，可以使用 `auth.session` [中介層別名](/docs/{{version}}/middleware#middleware-aliases)將 `AuthenticateSession` 中介層附加至路由：

```php
Route::middleware(['auth', 'auth.session'])->group(function () {
    Route::get('/', function () {
        // ...
    });
});
```

接著，您可以使用 `Auth` 門面提供的 `logoutOtherDevices` 方法。此方法要求使用者確認其目前密碼，您的應用程式應透過輸入表單接受此密碼：

```php
use Illuminate\Support\Facades\Auth;

Auth::logoutOtherDevices($currentPassword);
```

當呼叫 `logoutOtherDevices` 方法時，使用者其他的工作階段將完全失效，這表示他們將從先前通過驗證的所有守衛中「登出」。

<a name="password-confirmation"></a>
## 密碼確認

在建構應用程式時，您偶爾會有需要使用者先確認密碼才能執行的動作，或在使用者被重新導向至應用程式的敏感區域之前需要確認密碼。Laravel 包含內建的中介層，讓此程序變得輕而易舉。實作此功能將需要您定義兩個路由：一個路由用於顯示要求使用者確認密碼的視圖，另一個路由用於確認密碼是否有效並將使用者重新導向至其預定目的地。

> [!NOTE]
> 下列說明文件討論如何直接與 Laravel 的密碼確認功能整合；不過，如果您想要更快速開始，[Laravel 應用程式入門套件](/docs/{{version}}/starter-kits)已包含對此功能的支援！

<a name="password-confirmation-configuration"></a>
### 設定

使用者確認密碼後，三小時內不會再被要求確認密碼。不過，您可以透過變更應用程式 `config/auth.php` 設定檔中的 `password_timeout` 設定值，來設定再次提示使用者輸入密碼之前的時間長度。

<a name="password-confirmation-routing"></a>
### 路由

<a name="the-password-confirmation-form"></a>
#### 密碼確認表單

首先，我們將定義一個路由來顯示要求使用者確認密碼的視圖：

```php
Route::get('/confirm-password', function () {
    return view('auth.confirm-password');
})->middleware('auth')->name('password.confirm');
```

如您所預期，此路由傳回的視圖應包含一個具有 `password` 欄位的表單。此外，歡迎您在視圖中加入文字，說明使用者正在進入應用程式的受保護區域，且必須確認其密碼。

<a name="confirming-the-password"></a>
#### 確認密碼

接下來，我們將定義一個路由，用於處理來自「確認密碼」視圖的表單請求。此路由將負責驗證密碼，並將使用者重新導向至其預定目的地：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;

Route::post('/confirm-password', function (Request $request) {
    if (! Hash::check($request->password, $request->user()->password)) {
        return back()->withErrors([
            'password' => ['The provided password does not match our records.']
        ]);
    }

    $request->session()->passwordConfirmed();

    return redirect()->intended();
})->middleware(['auth', 'throttle:6,1']);
```

在繼續之前，讓我們更詳細地檢視此路由。首先，會判斷請求的 `password` 欄位是否確實符合已驗證使用者的密碼。如果密碼有效，我們需要通知 Laravel 的工作階段該使用者已確認其密碼。`passwordConfirmed` 方法會在使用者的工作階段中設定時間戳記，Laravel 可用此時間戳記判斷使用者上次確認密碼的時間。最後，我們可以將使用者重新導向至其預定目的地。

<a name="password-confirmation-protecting-routes"></a>
### 保護路由

您應確保任何執行需要近期密碼確認之動作的路由，都被指派 `password.confirm` 中介層。此中介層已包含在 Laravel 的預設安裝中，並會自動將使用者的預定目的地儲存在工作階段中，以便使用者在確認密碼後被重新導向至該位置。將使用者的預定目的地儲存在工作階段後，此中介層會將使用者重新導向至 `password.confirm` [具名路由](/docs/{{version}}/routing#named-routes)：

```php
Route::get('/settings', function () {
    // ...
})->middleware(['password.confirm']);

Route::post('/settings', function () {
    // ...
})->middleware(['password.confirm']);
```

<a name="adding-custom-guards"></a>
## 新增自訂守衛

您可以使用 `Auth` 門面上的 `extend` 方法定義自己的身分驗證守衛。您應將對 `extend` 方法的呼叫放在[服務提供者](/docs/{{version}}/providers)中。由於 Laravel 已隨附 `AppServiceProvider`，我們可以將程式碼放在該服務提供者中：

```php
<?php

namespace App\Providers;

use App\Services\Auth\JwtGuard;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    // ...

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Auth::extend('jwt', function (Application $app, string $name, array $config) {
            // Return an instance of Illuminate\Contracts\Auth\Guard...

            return new JwtGuard(Auth::createUserProvider($config['provider']));
        });
    }
}
```

如您在上方範例中所見，傳遞給 `extend` 方法的回呼應傳回 `Illuminate\Contracts\Auth\Guard` 的實作。此介面包含幾個您需要實作以定義自訂守衛的方法。定義自訂守衛後，您可以在 `auth.php` 設定檔的 `guards` 設定中參照該守衛：

```php
'guards' => [
    'api' => [
        'driver' => 'jwt',
        'provider' => 'users',
    ],
],
```

<a name="closure-request-guards"></a>
### 閉包請求守衛

實作自訂、以 HTTP 請求為基礎的身分驗證系統最簡單的方式，是使用 `Auth::viaRequest` 方法。此方法可讓您使用單一閉包快速定義身分驗證程序。

若要開始使用，請在應用程式 `AppServiceProvider` 的 `boot` 方法中呼叫 `Auth::viaRequest` 方法。`viaRequest` 方法接受身分驗證驅動程式名稱作為其第一個引數。此名稱可以是任何描述您自訂守衛的字串。傳遞給方法的第二個引數應為閉包，該閉包會接收傳入的 HTTP 請求並傳回使用者執行個體，或者，如果身分驗證失敗，則傳回 `null`：

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Auth::viaRequest('custom-token', function (Request $request) {
        return User::where('token', (string) $request->token)->first();
    });
}
```

定義自訂身分驗證驅動程式後，您可以在 `auth.php` 設定檔的 `guards` 設定中將其設定為驅動程式：

```php
'guards' => [
    'api' => [
        'driver' => 'custom-token',
    ],
],
```

最後，您可以將身分驗證中介層指派給路由時參照該守衛：

```php
Route::middleware('auth:api')->group(function () {
    // ...
});
```

<a name="adding-custom-user-providers"></a>
## 新增自訂使用者服務提供者

如果您不使用傳統的關聯式資料庫來儲存使用者，您將需要使用自己的身分驗證使用者服務提供者來擴充 Laravel。我們將使用 `Auth` 門面上的 `provider` 方法來定義自訂使用者服務提供者。使用者服務提供者解析器應傳回 `Illuminate\Contracts\Auth\UserProvider` 的實作：

```php
<?php

namespace App\Providers;

use App\Extensions\MongoUserProvider;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    // ...

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Auth::provider('mongo', function (Application $app, array $config) {
            // Return an instance of Illuminate\Contracts\Auth\UserProvider...

            return new MongoUserProvider($app->make('mongo.connection'));
        });
    }
}
```

使用 `provider` 方法註冊服務提供者之後，您可以在 `auth.php` 設定檔中切換至新的使用者服務提供者。首先，定義一個使用新驅動程式的 `provider`：

```php
'providers' => [
    'users' => [
        'driver' => 'mongo',
    ],
],
```

最後，您可以在 `guards` 設定中參照此服務提供者：

```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],
],
```

<a name="the-user-provider-contract"></a>
### 使用者服務提供者契約

`Illuminate\Contracts\Auth\UserProvider` 的實作負責從持續性儲存系統（例如 MySQL、MongoDB 等）中取出 `Illuminate\Contracts\Auth\Authenticatable` 的實作。這兩個介面讓 Laravel 身分驗證機制能夠繼續運作，而不論使用者資料的儲存方式，或使用哪種類別來代表已驗證的使用者：

讓我們來看看 `Illuminate\Contracts\Auth\UserProvider` 契約：

```php
<?php

namespace Illuminate\Contracts\Auth;

interface UserProvider
{
    public function retrieveById($identifier);
    public function retrieveByToken($identifier, $token);
    public function updateRememberToken(Authenticatable $user, $token);
    public function retrieveByCredentials(array $credentials);
    public function validateCredentials(Authenticatable $user, array $credentials);
    public function rehashPasswordIfRequired(Authenticatable $user, array $credentials, bool $force = false);
}
```

`retrieveById` 函式通常會接收代表使用者的索引鍵，例如 MySQL 資料庫中的自動遞增 ID。符合該 ID 的 `Authenticatable` 實作應由此方法取得並傳回。

`retrieveByToken` 函式會透過使用者唯一的 `$identifier` 與「記住我」`$token` 來取得使用者，這些資料通常儲存在像 `remember_token` 這樣的資料庫欄位中。與前一個方法相同，具有相符權杖值的 `Authenticatable` 實作應由此方法傳回。

`updateRememberToken` 方法會以新的 `$token` 更新 `$user` 執行個體的 `remember_token`。當使用者透過「記住我」成功驗證，或使用者登出時，會為使用者指派新的權杖。

`retrieveByCredentials` 方法會接收在嘗試向應用程式進行身分驗證時，傳遞給 `Auth::attempt` 方法的認證資料陣列。此方法接著應「查詢」基礎的持續性儲存空間，找出符合這些認證資料的使用者。通常，此方法會執行帶有「where」條件的查詢，搜尋「使用者名稱」符合 `$credentials['username']` 值的使用者記錄。此方法應傳回 `Authenticatable` 的實作。**此方法不應嘗試進行任何密碼驗證或身分驗證。**

`validateCredentials` 方法應將指定的 `$user` 與 `$credentials` 進行比較，以驗證使用者。例如，此方法通常會使用 `Hash::check` 方法，將 `$user->getAuthPassword()` 的值與 `$credentials['password']` 的值進行比較。此方法應傳回 `true` 或 `false`，以指出密碼是否有效。

如有需要且受支援，`rehashPasswordIfRequired` 方法應重新雜湊指定 `$user` 的密碼。例如，此方法通常會使用 `Hash::needsRehash` 方法，判斷 `$credentials['password']` 值是否需要重新雜湊。如果密碼需要重新雜湊，此方法應使用 `Hash::make` 方法重新雜湊密碼，並更新基礎持續性儲存空間中的使用者記錄。

<a name="the-authenticatable-contract"></a>
### Authenticatable 契約

既然我們已經探討了 `UserProvider` 上的每個方法，讓我們來看看 `Authenticatable` 契約。請記住，使用者服務提供者應從 `retrieveById`、`retrieveByToken` 與 `retrieveByCredentials` 方法傳回此介面的實作：

```php
<?php

namespace Illuminate\Contracts\Auth;

interface Authenticatable
{
    public function getAuthIdentifierName();
    public function getAuthIdentifier();
    public function getAuthPasswordName();
    public function getAuthPassword();
    public function getRememberToken();
    public function setRememberToken($value);
    public function getRememberTokenName();
}
```

此介面很簡單。`getAuthIdentifierName` 方法應傳回使用者「主鍵」欄位的名稱，而 `getAuthIdentifier` 方法應傳回使用者的「主鍵」。使用 MySQL 後端時，這很可能是指派給使用者記錄的自動遞增主鍵。`getAuthPasswordName` 方法應傳回使用者密碼欄位的名稱。`getAuthPassword` 方法應傳回使用者的雜湊密碼。

此介面讓身分驗證系統能與任何「使用者」類別搭配運作，而不論您使用的是哪種 ORM 或儲存抽象層。根據預設，Laravel 在 `app/Models` 目錄中包含一個實作此介面的 `App\Models\User` 類別。

<a name="automatic-password-rehashing"></a>
## 自動重新雜湊密碼

Laravel 預設的密碼雜湊演算法是 bcrypt。bcrypt 雜湊的「工作因子」可以透過應用程式的 `config/hashing.php` 設定檔或 `BCRYPT_ROUNDS` 環境變數來調整。

通常，隨著 CPU / GPU 處理能力提升，bcrypt 工作因子應隨時間增加。如果您提高應用程式的 bcrypt 工作因子，當使用者透過 Laravel 入門套件進行應用程式身分驗證，或您透過 `attempt` 方法[手動驗證使用者](#authenticating-users)時，Laravel 會平順地自動重新雜湊使用者密碼。

通常，自動重新雜湊密碼不應干擾您的應用程式；不過，您可以透過發佈 `hashing` 設定檔來停用此行為：

```shell
php artisan config:publish hashing
```

設定檔發佈後，您可以將 `rehash_on_login` 設定值設為 `false`：

```php
'rehash_on_login' => false,
```

<a name="events"></a>
## 事件

Laravel 會在身分驗證程序中派送各種[事件](/docs/{{version}}/events)。您可以為下列任何事件[定義監聽器](/docs/{{version}}/events)：

<div class="overflow-auto">

| 事件名稱                                       |
| ---------------------------------------------- |
| `Illuminate\Auth\Events\Registered`            |
| `Illuminate\Auth\Events\Attempting`            |
| `Illuminate\Auth\Events\Authenticated`         |
| `Illuminate\Auth\Events\Login`                 |
| `Illuminate\Auth\Events\Failed`                |
| `Illuminate\Auth\Events\Validated`             |
| `Illuminate\Auth\Events\Verified`              |
| `Illuminate\Auth\Events\Logout`                |
| `Illuminate\Auth\Events\CurrentDeviceLogout`   |
| `Illuminate\Auth\Events\OtherDeviceLogout`     |
| `Illuminate\Auth\Events\Lockout`               |
| `Illuminate\Auth\Events\PasswordReset`         |
| `Illuminate\Auth\Events\PasswordResetLinkSent` |

</div>
