# Laravel Sanctum

- [簡介](#introduction)
    - [運作方式](#how-it-works)
- [安裝](#installation)
- [設定](#configuration)
    - [覆寫預設模型](#overriding-default-models)
- [API 權杖身分驗證](#api-token-authentication)
    - [簽發 API 權杖](#issuing-api-tokens)
    - [權杖能力](#token-abilities)
    - [保護路由](#protecting-routes)
    - [撤銷權杖](#revoking-tokens)
    - [權杖到期](#token-expiration)
- [SPA 身分驗證](#spa-authentication)
    - [設定](#spa-configuration)
    - [進行身分驗證](#spa-authenticating)
    - [保護路由](#protecting-spa-routes)
    - [授權私有廣播頻道](#authorizing-private-broadcast-channels)
- [行動應用程式身分驗證](#mobile-application-authentication)
    - [簽發 API 權杖](#issuing-mobile-api-tokens)
    - [保護路由](#protecting-mobile-api-routes)
    - [撤銷權杖](#revoking-mobile-api-tokens)
- [測試](#testing)

<a name="introduction"></a>
## 簡介

[Laravel Sanctum](https://github.com/laravel/sanctum) 為 SPA（單頁應用程式）、行動應用程式以及簡單的權杖式 API 提供一套輕量級的身分驗證系統。Sanctum 可讓您應用程式的每位使用者為其帳戶產生多個 API 權杖。這些權杖可被授予能力 / 範圍，用來指定權杖允許執行的動作。

<a name="how-it-works"></a>
### 運作方式

Laravel Sanctum 的存在是為了分別解決兩個獨立的問題。在深入探究此程式庫之前，讓我們先討論這兩個問題。

<a name="how-it-works-api-tokens"></a>
#### API 權杖

首先，Sanctum 是一個簡單的套件，您可以用來向使用者簽發 API 權杖，而不必處理 OAuth 的繁雜細節。此功能靈感來自 GitHub 及其他會簽發「個人存取權杖」的應用程式。舉例來說，假設您應用程式的「帳戶設定」中有一個畫面，讓使用者可以為其帳戶產生 API 權杖。您可以使用 Sanctum 來產生與管理這些權杖。這些權杖通常有非常長的到期時間（數年），但使用者可以隨時手動撤銷。

Laravel Sanctum 的這項功能，是將使用者的 API 權杖儲存在單一資料表，並透過 `Authorization` 標頭驗證傳入的 HTTP 請求，該標頭應包含有效的 API 權杖。

<a name="how-it-works-spa-authentication"></a>
#### SPA 身分驗證

其次，Sanctum 的存在是為了提供簡單的方式，對需要與 Laravel 驅動的 API 通訊的單頁應用程式（SPA）進行身分驗證。這些 SPA 可能與您的 Laravel 應用程式位於同一個儲存庫，也可能是完全獨立的儲存庫，例如使用 Next.js 或 Nuxt 建立的 SPA。

針對此功能，Sanctum 不使用任何形式的權杖。取而代之的是，Sanctum 使用 Laravel 內建的以 Cookie 為基礎的工作階段身分驗證服務。通常，Sanctum 會利用 Laravel 的 `web` 身分驗證守衛來完成這件事。這提供了 CSRF 保護、工作階段身分驗證的好處，也能防止身分驗證認證資料透過 XSS 外洩。

只有當傳入的請求來自您自己的 SPA 前端時，Sanctum 才會嘗試使用 Cookie 進行身分驗證。當 Sanctum 檢查傳入的 HTTP 請求時，會先檢查是否有身分驗證 Cookie；若沒有，Sanctum 接著會檢查 `Authorization` 標頭中是否有有效的 API 權杖。

> [!NOTE]
> 您完全可以只將 Sanctum 用於 API 權杖身分驗證，或只用於 SPA 身分驗證。使用 Sanctum 並不表示您必須同時使用它提供的兩項功能。

<a name="installation"></a>
## 安裝

您可以透過 `install:api` Artisan 指令安裝 Laravel Sanctum：

```shell
php artisan install:api
```

接下來，如果您打算使用 Sanctum 來對 SPA 進行身分驗證，請參閱本說明文件的 [SPA 身分驗證](#spa-authentication) 一節。

<a name="configuration"></a>
## 設定

<a name="overriding-default-models"></a>
### 覆寫預設模型

雖然通常不需要，但您可以自由擴充 Sanctum 內部使用的 `PersonalAccessToken` 模型：

```php
use Laravel\Sanctum\PersonalAccessToken as SanctumPersonalAccessToken;

class PersonalAccessToken extends SanctumPersonalAccessToken
{
    // ...
}
```

然後，您可以透過 Sanctum 提供的 `usePersonalAccessTokenModel` 方法，指示 Sanctum 使用您的自訂模型。通常，您應該在應用程式 `AppServiceProvider` 檔案的 `boot` 方法中呼叫此方法：

```php
use App\Models\Sanctum\PersonalAccessToken;
use Laravel\Sanctum\Sanctum;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Sanctum::usePersonalAccessTokenModel(PersonalAccessToken::class);
}
```

<a name="api-token-authentication"></a>
## API 權杖身分驗證

> [!NOTE]
> 您不應該使用 API 權杖來驗證您自己的第一方 SPA。取而代之的是，請使用 Sanctum 內建的 [SPA 身分驗證功能](#spa-authentication)。

<a name="issuing-api-tokens"></a>
### 簽發 API 權杖

Sanctum 可讓您簽發 API 權杖 / 個人存取權杖，用來對向您的應用程式發出的 API 請求進行身分驗證。使用 API 權杖發出請求時，權杖應以 `Bearer` 權杖的形式包含在 `Authorization` 標頭中。

若要開始為使用者簽發權杖，您的 User 模型應該使用 `Laravel\Sanctum\HasApiTokens` trait：

```php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
}
```

若要簽發權杖，您可以使用 `createToken` 方法。`createToken` 方法會傳回 `Laravel\Sanctum\NewAccessToken` 執行個體。API 權杖在儲存到資料庫之前會先使用 SHA-256 雜湊處理，但您可以透過 `NewAccessToken` 執行個體的 `plainTextToken` 屬性存取權杖的純文字值。您應該在權杖建立後立即向使用者顯示此值：

```php
use Illuminate\Http\Request;

Route::post('/tokens/create', function (Request $request) {
    $token = $request->user()->createToken($request->token_name);

    return ['token' => $token->plainTextToken];
});
```

您可以透過 `HasApiTokens` trait 提供的 `tokens` Eloquent 關聯存取使用者的所有權杖：

```php
foreach ($user->tokens as $token) {
    // ...
}
```

<a name="token-abilities"></a>
### 權杖能力

Sanctum 可讓您為權杖指派「能力」。能力的用途與 OAuth 的「範圍」類似。您可以將字串能力陣列作為第二個引數傳遞給 `createToken` 方法：

```php
return $user->createToken('token-name', ['server:update'])->plainTextToken;
```

當處理經 Sanctum 驗證的傳入請求時，您可以使用 `tokenCan` 或 `tokenCant` 方法判斷權杖是否具有指定的能力：

```php
if ($user->tokenCan('server:update')) {
    // ...
}

if ($user->tokenCant('server:update')) {
    // ...
}
```

<a name="token-ability-middleware"></a>
#### 權杖能力中介層

Sanctum 還包含兩個中介層，可用來確認傳入的請求是否以已獲授予指定能力的權杖進行身分驗證。若要開始使用，請在應用程式的 `bootstrap/app.php` 檔案中定義以下中介層別名：

```php
use Laravel\Sanctum\Http\Middleware\CheckAbilities;
use Laravel\Sanctum\Http\Middleware\CheckForAnyAbility;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'abilities' => CheckAbilities::class,
        'ability' => CheckForAnyAbility::class,
    ]);
})
```

您可以將 `abilities` 中介層指派給路由，以確認傳入請求的權杖具有所有列出的能力：

```php
Route::get('/orders', function () {
    // Token has both "check-status" and "place-orders" abilities...
})->middleware(['auth:sanctum', 'abilities:check-status,place-orders']);
```

您可以將 `ability` 中介層指派給路由，以確認傳入請求的權杖具有所列能力中的*至少一個*：

```php
Route::get('/orders', function () {
    // Token has the "check-status" or "place-orders" ability...
})->middleware(['auth:sanctum', 'ability:check-status,place-orders']);
```

<a name="first-party-ui-initiated-requests"></a>
#### 第一方 UI 發起的請求

為了方便，如果傳入的已驗證請求來自您的第一方 SPA，且您使用的是 Sanctum 內建的 [SPA 身分驗證](#spa-authentication)，`tokenCan` 方法將一律傳回 `true`。

不過，這並不一定表示您的應用程式必須允許使用者執行該動作。通常，您應用程式的[授權原則](/docs/{{version}}/authorization#creating-policies)會判斷權杖是否已獲授予執行這些能力的權限，同時也會檢查使用者執行個體本身是否應被允許執行該動作。

舉例來說，假設有一個管理伺服器的應用程式，這可能表示要檢查權杖是否已獲授權更新伺服器 **且** 該伺服器屬於該使用者：

```php
return $request->user()->id === $server->user_id &&
       $request->user()->tokenCan('server:update');
```

起初，允許對第一方 UI 發起的請求呼叫 `tokenCan` 方法並一律傳回 `true` 可能看起來很奇怪；然而，能夠一律假設有可用的 API 權杖，且可透過 `tokenCan` 方法檢查，是很方便的。採取這種做法後，您一律可以在應用程式的授權原則中呼叫 `tokenCan` 方法，而不必擔心請求是從應用程式的 UI 觸發，還是由 API 的第三方取用者發起。

<a name="protecting-routes"></a>
### 保護路由

若要保護路由，使所有傳入的請求都必須通過身分驗證，您應該在 `routes/web.php` 與 `routes/api.php` 路由檔案中，將 `sanctum` 身分驗證守衛附加到受保護的路由。此守衛會確保傳入的請求會以具狀態、經 Cookie 驗證的請求進行身分驗證，或者在請求來自第三方時，包含有效的 API 權杖標頭。

您可能會想，為什麼我們建議您在應用程式的 `routes/web.php` 檔案中使用 `sanctum` 守衛來驗證路由。請記得，Sanctum 會先嘗試使用 Laravel 一般的工作階段身分驗證 Cookie 來驗證傳入的請求。如果該 Cookie 不存在，Sanctum 會嘗試使用請求 `Authorization` 標頭中的權杖來驗證該請求。此外，使用 Sanctum 驗證所有請求可確保我們一律可以對目前已驗證的使用者執行個體呼叫 `tokenCan` 方法：

```php
use Illuminate\Http\Request;

Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

<a name="revoking-tokens"></a>
### 撤銷權杖

您可以透過 `Laravel\Sanctum\HasApiTokens` trait 提供的 `tokens` 關聯，從資料庫中刪除權杖來「撤銷」權杖：

```php
// Revoke all tokens...
$user->tokens()->delete();

// Revoke the token that was used to authenticate the current request...
$request->user()->currentAccessToken()->delete();

// Revoke a specific token...
$user->tokens()->where('id', $tokenId)->delete();
```

<a name="token-expiration"></a>
### 權杖到期

根據預設，Sanctum 權杖永遠不會到期，只能透過[撤銷權杖](#revoking-tokens)使其失效。不過，如果您想為應用程式的 API 權杖設定到期時間，可以透過應用程式 `sanctum` 設定檔中定義的 `expiration` 設定選項來進行。此設定選項定義了已簽發的權杖在被視為到期之前的分鐘數：

```php
'expiration' => 525600,
```

如果您想個別指定每個權杖的到期時間，可以將到期時間作為第三個引數提供給 `createToken` 方法：

```php
return $user->createToken(
    'token-name', ['*'], now()->plus(weeks: 1)
)->plainTextToken;
```

如果您已為應用程式設定權杖到期時間，您可能也會想要[排程任務](/docs/{{version}}/scheduling)來修剪應用程式中已到期的權杖。幸運的是，Sanctum 包含 `sanctum:prune-expired` Artisan 指令，您可以用來完成這件事。例如，您可以設定一個排程任務，刪除所有已到期至少 24 小時的過期權杖資料庫記錄：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('sanctum:prune-expired --hours=24')->daily();
```

<a name="spa-authentication"></a>
## SPA 身分驗證

Sanctum 的存在也是為了提供簡單的方法，對需要與 Laravel 驅動的 API 通訊的單頁應用程式（SPA）進行身分驗證。這些 SPA 可能與您的 Laravel 應用程式位於同一個儲存庫，也可能是完全獨立的儲存庫。

針對此功能，Sanctum 不使用任何形式的權杖。取而代之的是，Sanctum 使用 Laravel 內建的以 Cookie 為基礎的工作階段身分驗證服務。這種身分驗證方式提供了 CSRF 保護、工作階段身分驗證的好處，也能防止身分驗證認證資料透過 XSS 外洩。

> [!WARNING]
> 為了進行身分驗證，您的 SPA 與 API 必須共用相同的頂層網域。不過，它們可以位於不同的子網域。此外，您應確保在請求中傳送 `Accept: application/json` 標頭，以及 `Referer` 或 `Origin` 標頭。

<a name="spa-configuration"></a>
### 設定

<a name="configuring-your-first-party-domains"></a>
#### 設定您的第一方網域

首先，您應該設定您的 SPA 將從哪些網域發出請求。您可以使用 `sanctum` 設定檔中的 `stateful` 設定選項來設定這些網域。此設定會決定當向您的 API 發出請求時，哪些網域會使用 Laravel 工作階段 Cookie 來維持「具狀態」身分驗證。

為了協助您設定第一方的具狀態網域，Sanctum 提供了兩個輔助函式，您可以將其包含在設定中。首先，`Sanctum::currentApplicationUrlWithPort()` 會從 `APP_URL` 環境變數傳回目前的應用程式 URL，而 `Sanctum::currentRequestHost()` 會將預留位置注入具狀態網域清單，該預留位置會在執行階段被目前請求的主機取代，以便所有來自相同網域的請求都被視為具狀態。

> [!WARNING]
> 如果您透過包含連接埠的 URL（`127.0.0.1:8000`）存取應用程式，您應確保在網域中包含連接埠號碼。

<a name="sanctum-middleware"></a>
#### Sanctum 中介層

接下來，您應該指示 Laravel，來自您 SPA 的傳入請求可以使用 Laravel 的工作階段 Cookie 進行身分驗證，同時仍允許來自第三方或行動應用程式的請求使用 API 權杖進行身分驗證。這可以透過在應用程式的 `bootstrap/app.php` 檔案中叫用 `statefulApi` 中介層方法輕鬆完成：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->statefulApi();
})
```

<a name="cors-and-cookies"></a>
#### CORS 與 Cookie

如果您的 SPA 執行在獨立的子網域上，而您在向應用程式進行身分驗證時遇到問題，您可能設定錯了 CORS（跨來源資源共用）或工作階段 Cookie 設定。

`config/cors.php` 設定檔預設不會發佈。如果您需要自訂 Laravel 的 CORS 選項，您應該使用 `config:publish` Artisan 指令發佈完整的 `cors` 設定檔：

```shell
php artisan config:publish cors
```

接下來，您應確保應用程式的 CORS 設定會傳回值為 `True` 的 `Access-Control-Allow-Credentials` 標頭。這可以透過將應用程式 `config/cors.php` 設定檔中的 `supports_credentials` 選項設為 `true` 來完成。

此外，您應該在應用程式的全域 `axios` 執行個體上啟用 `withCredentials` 與 `withXSRFToken` 選項。這可以在您的 `resources/js/app.js` 檔案中進行。如果您不使用 Axios 從前端發出 HTTP 請求，您應該在自己的 HTTP 用戶端上進行對等的設定：

```js
axios.defaults.withCredentials = true;
axios.defaults.withXSRFToken = true;
```

最後，您應確保應用程式的工作階段 Cookie 網域設定支援根網域的任何子網域。您可以在應用程式 `config/session.php` 設定檔中，在網域開頭加上 `.` 來完成這件事：

```php
'domain' => '.domain.com',
```

<a name="spa-authenticating"></a>
### 進行身分驗證

<a name="csrf-protection"></a>
#### CSRF 保護

為了對您的 SPA 進行身分驗證，您 SPA 的「登入」頁面應先向 `/sanctum/csrf-cookie` 端點發出請求，以初始化應用程式的 CSRF 保護：

```js
axios.get('/sanctum/csrf-cookie').then(response => {
    // Login...
});
```

在此請求期間，Laravel 會設定一個 `XSRF-TOKEN` Cookie，其中包含目前的 CSRF 權杖。此權杖接著應經過 URL 解碼，並在後續請求中透過 `X-XSRF-TOKEN` 標頭傳遞；像 Axios 與 Angular HttpClient 等部分 HTTP 用戶端程式庫會自動為您完成這件事。如果您的 JavaScript HTTP 程式庫不會為您設定該值，您將需要手動設定 `X-XSRF-TOKEN` 標頭，使其符合此路由所設定的 `XSRF-TOKEN` Cookie 經 URL 解碼後的值。

<a name="logging-in"></a>
#### 登入

一旦 CSRF 保護初始化完成，您應該向 Laravel 應用程式的 `/login` 路由發出 `POST` 請求。此 `/login` 路由可以[手動實作](/docs/{{version}}/authentication#authenticating-users)，或使用像 [Laravel Fortify](/docs/{{version}}/fortify) 這樣的無頭身分驗證套件。

如果登入請求成功，您將通過身分驗證，之後對應用程式路由的請求將自動透過 Laravel 應用程式發給您用戶端的工作階段 Cookie 進行身分驗證。此外，由於您的應用程式已經向 `/sanctum/csrf-cookie` 路由發出請求，只要您的 JavaScript HTTP 用戶端在 `X-XSRF-TOKEN` 標頭中傳送 `XSRF-TOKEN` Cookie 的值，後續請求就應自動獲得 CSRF 保護。

當然，如果使用者的工作階段因閒置過久而過期，後續對 Laravel 應用程式的請求可能會收到 401 或 419 HTTP 錯誤回應。在這種情況下，您應該將使用者重新導向至 SPA 的登入頁面。

由於這種 SPA 身分驗證方式是以工作階段為基礎，您可以使用 Laravel 標準的身分驗證服務，包括[「記住我」](/docs/{{version}}/authentication#remembering-users)功能。

> [!WARNING]
> 您可以自由撰寫自己的 `/login` 端點；不過，您應確保它使用 Laravel 提供的標準[以工作階段為基礎的身分驗證服務](/docs/{{version}}/authentication#authenticating-users)來驗證使用者。通常，這表示使用 `web` 身分驗證守衛。

<a name="protecting-spa-routes"></a>
### 保護路由

若要保護路由，使所有傳入的請求都必須通過身分驗證，您應該在 `routes/api.php` 檔案中，將 `sanctum` 身分驗證守衛附加到您的 API 路由。此守衛會確保傳入的請求會以來自 SPA 的具狀態已驗證請求進行身分驗證，或者在請求來自第三方時，包含有效的 API 權杖標頭：

```php
use Illuminate\Http\Request;

Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

<a name="authorizing-private-broadcast-channels"></a>
### 授權私有廣播頻道

如果您的 SPA 需要向[私有 / 在場廣播頻道](/docs/{{version}}/broadcasting#authorizing-channels)進行身分驗證，您應該從應用程式 `bootstrap/app.php` 檔案中的 `withRouting` 方法移除 `channels` 項目。取而代之的是，您應該叫用 `withBroadcasting` 方法，以便為應用程式的廣播路由指定正確的中介層：

```php
return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        // ...
    )
    ->withBroadcasting(
        __DIR__.'/../routes/channels.php',
        ['prefix' => 'api', 'middleware' => ['api', 'auth:sanctum']],
    )
    ->create();
```

接下來，為了讓 Pusher 的授權請求成功，您需要在初始化 [Laravel Echo](/docs/{{version}}/broadcasting#client-side-installation) 時提供自訂的 Pusher `authorizer`。這可讓您的應用程式設定 Pusher 使用[已針對跨網域請求正確設定](#cors-and-cookies)的 `axios` 執行個體：

```js
window.Echo = new Echo({
    broadcaster: "pusher",
    cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    encrypted: true,
    key: import.meta.env.VITE_PUSHER_APP_KEY,
    authorizer: (channel, options) => {
        return {
            authorize: (socketId, callback) => {
                axios.post('/api/broadcasting/auth', {
                    socket_id: socketId,
                    channel_name: channel.name
                })
                .then(response => {
                    callback(false, response.data);
                })
                .catch(error => {
                    callback(true, error);
                });
            }
        };
    },
})
```

<a name="mobile-application-authentication"></a>
## 行動應用程式身分驗證

您也可以使用 Sanctum 權杖，對行動應用程式向 API 發出的請求進行身分驗證。行動應用程式請求的身分驗證程序與第三方 API 請求類似；不過，在簽發 API 權杖的方式上有一些細微差異。

<a name="issuing-mobile-api-tokens"></a>
### 簽發 API 權杖

若要開始，請建立一個接受使用者電子郵件 / 使用者名稱、密碼與裝置名稱的路由，然後以這些認證資料換取新的 Sanctum 權杖。提供給此端點的「裝置名稱」僅供參考，可以是您想要的任何值。一般而言，裝置名稱值應該是使用者能夠辨識的名稱，例如「Nuno 的 iPhone 17」。

通常，您會從行動應用程式的「登入」畫面向權杖端點發出請求。該端點會傳回純文字 API 權杖，接著可以將其儲存在行動裝置上，並用來發出其他 API 請求：

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\ValidationException;

Route::post('/sanctum/token', function (Request $request) {
    $request->validate([
        'email' => 'required|email',
        'password' => 'required',
        'device_name' => 'required',
    ]);

    $user = User::where('email', $request->email)->first();

    if (! $user || ! Hash::check($request->password, $user->password)) {
        throw ValidationException::withMessages([
            'email' => ['The provided credentials are incorrect.'],
        ]);
    }

    return $user->createToken($request->device_name)->plainTextToken;
});
```

當行動應用程式使用權杖向您的應用程式發出 API 請求時，應以 `Bearer` 權杖的形式將權杖傳遞到 `Authorization` 標頭中。

> [!NOTE]
> 為行動應用程式簽發權杖時，您也可以自由指定[權杖能力](#token-abilities)。

<a name="protecting-mobile-api-routes"></a>
### 保護路由

如先前文件所述，您可以將 `sanctum` 身分驗證守衛附加到路由，來保護路由使所有傳入的請求都必須通過身分驗證：

```php
Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

<a name="revoking-mobile-api-tokens"></a>
### 撤銷權杖

若要允許使用者撤銷簽發給行動裝置的 API 權杖，您可以在網頁應用程式 UI 的「帳戶設定」區段中依名稱列出這些權杖，並附上一個「撤銷」按鈕。當使用者按下「撤銷」按鈕時，您就可以從資料庫中刪除該權杖。請記得，您可以透過 `Laravel\Sanctum\HasApiTokens` trait 提供的 `tokens` 關聯存取使用者的 API 權杖：

```php
// Revoke all tokens...
$user->tokens()->delete();

// Revoke a specific token...
$user->tokens()->where('id', $tokenId)->delete();
```

<a name="testing"></a>
## 測試

在測試期間，可以使用 `Sanctum::actingAs` 方法對使用者進行身分驗證，並指定應授予其權杖哪些能力：

```php tab=Pest
use App\Models\User;
use Laravel\Sanctum\Sanctum;

test('task list can be retrieved', function () {
    Sanctum::actingAs(
        User::factory()->create(),
        ['view-tasks']
    );

    $response = $this->get('/api/task');

    $response->assertOk();
});
```

```php tab=PHPUnit
use App\Models\User;
use Laravel\Sanctum\Sanctum;

public function test_task_list_can_be_retrieved(): void
{
    Sanctum::actingAs(
        User::factory()->create(),
        ['view-tasks']
    );

    $response = $this->get('/api/task');

    $response->assertOk();
}
```

如果您想授予權杖所有能力，您應該在提供給 `actingAs` 方法的能力清單中包含 `*`：

```php
Sanctum::actingAs(
    User::factory()->create(),
    ['*']
);
```
