# Laravel Passport

- [簡介](#introduction)
    - [Passport 還是 Sanctum？](#passport-or-sanctum)
- [安裝](#installation)
    - [部署 Passport](#deploying-passport)
    - [升級 Passport](#upgrading-passport)
- [設定](#configuration)
    - [權杖存續時間](#token-lifetimes)
    - [覆寫預設模型](#overriding-default-models)
    - [覆寫路由](#overriding-routes)
- [授權碼授予](#authorization-code-grant)
    - [管理用戶端](#managing-clients)
    - [請求權杖](#requesting-tokens)
    - [管理權杖](#managing-tokens)
    - [更新權杖](#refreshing-tokens)
    - [撤銷權杖](#revoking-tokens)
    - [清除權杖](#purging-tokens)
- [使用 PKCE 的授權碼授予](#code-grant-pkce)
    - [建立用戶端](#creating-a-auth-pkce-grant-client)
    - [請求權杖](#requesting-auth-pkce-grant-tokens)
- [裝置授權授予](#device-authorization-grant)
    - [建立裝置授權授予用戶端](#creating-a-device-authorization-grant-client)
    - [請求權杖](#requesting-device-authorization-grant-tokens)
- [密碼授予](#password-grant)
    - [建立密碼授予用戶端](#creating-a-password-grant-client)
    - [請求權杖](#requesting-password-grant-tokens)
    - [請求所有範圍](#requesting-all-scopes)
    - [自訂使用者服務提供者](#customizing-the-user-provider)
    - [自訂使用者名稱欄位](#customizing-the-username-field)
    - [自訂密碼驗證](#customizing-the-password-validation)
- [隱式授予](#implicit-grant)
- [用戶端憑證授予](#client-credentials-grant)
    - [取得權杖](#retrieving-tokens)
- [個人存取權杖](#personal-access-tokens)
    - [建立個人存取用戶端](#creating-a-personal-access-client)
    - [自訂使用者服務提供者](#customizing-the-user-provider-for-pat)
    - [管理個人存取權杖](#managing-personal-access-tokens)
- [保護路由](#protecting-routes)
    - [透過中介層](#via-middleware)
    - [傳送存取權杖](#passing-the-access-token)
- [權杖範圍](#token-scopes)
    - [定義範圍](#defining-scopes)
    - [預設範圍](#default-scope)
    - [將範圍指派給權杖](#assigning-scopes-to-tokens)
    - [檢查範圍](#checking-scopes)
- [SPA 身分驗證](#spa-authentication)
- [事件](#events)
- [測試](#testing)

<a name="introduction"></a>
## 簡介

[Laravel Passport](https://github.com/laravel/passport) 可在幾分鐘內為您的 Laravel 應用程式提供完整的 OAuth2 伺服器實作。Passport 建構於 [League OAuth2 server](https://github.com/thephpleague/oauth2-server) 之上，該專案由 Andy Millington 與 Simon Hamp 維護。

> [!NOTE]
> 本說明文件假設您已經熟悉 OAuth2。如果您完全不了解 OAuth2，建議在繼續之前先熟悉 OAuth2 的一般[術語](https://oauth2.thephpleague.com/terminology/)與功能。

<a name="passport-or-sanctum"></a>
### Passport 還是 Sanctum？

在開始之前，建議您先判斷您的應用程式使用 Laravel Passport 還是 [Laravel Sanctum](/docs/{{version}}/sanctum) 會更合適。如果您的應用程式絕對需要支援 OAuth2，就應該使用 Laravel Passport。

然而，如果您是要驗證單頁應用程式、行動應用程式，或是簽發 API 權杖，則應該使用 [Laravel Sanctum](/docs/{{version}}/sanctum)。Laravel Sanctum 不支援 OAuth2，但它提供了簡單得多的 API 身分驗證開發體驗。

<a name="installation"></a>
## 安裝

您可以透過 `install:api` Artisan 指令安裝 Laravel Passport：

```shell
php artisan install:api --passport
```

此指令會發佈並執行必要的資料庫遷移，以建立您的應用程式儲存 OAuth2 用戶端與存取權杖所需的資料表。此指令也會建立產生安全存取權杖所需的加密金鑰。

執行 `install:api` 指令後，請將 `Laravel\Passport\HasApiTokens` trait 與 `Laravel\Passport\Contracts\OAuthenticatable` 介面加入您的 `App\Models\User` 模型。此 trait 會為您的模型提供幾個輔助方法，讓您可以檢查已驗證使用者的權杖與範圍：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
}
```

最後，在應用程式的 `config/auth.php` 設定檔中，您應該定義一個 `api` 身分驗證守衛，並將 `driver` 選項設為 `passport`。這會指示您的應用程式在驗證傳入的 API 請求時使用 Passport 的 `TokenGuard`：

```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],

    'api' => [
        'driver' => 'passport',
        'provider' => 'users',
    ],
],
```

<a name="deploying-passport"></a>
### 部署 Passport

首次將 Passport 部署到應用程式的伺服器時，您可能需要執行 `passport:keys` 指令。此指令會產生 Passport 用來產生存取權杖所需的加密金鑰。產生的金鑰通常不會保留在版本控制系統中：

```shell
php artisan passport:keys
```

如有需要，您可以定義 Passport 金鑰的載入路徑。您可以使用 `Passport::loadKeysFrom` 方法來完成。通常，您應該從應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法呼叫此方法：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::loadKeysFrom(__DIR__.'/../secrets/oauth');
}
```

<a name="loading-keys-from-the-environment"></a>
#### 從環境載入金鑰

或者，您可以使用 `vendor:publish` Artisan 指令發佈 Passport 的設定檔：

```shell
php artisan vendor:publish --tag=passport-config
```

設定檔發佈後，您可以將應用程式的加密金鑰定義為環境變數來載入：

```ini
PASSPORT_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
<private key here>
-----END RSA PRIVATE KEY-----"

PASSPORT_PUBLIC_KEY="-----BEGIN PUBLIC KEY-----
<public key here>
-----END PUBLIC KEY-----"
```

<a name="upgrading-passport"></a>
### 升級 Passport

升級到 Passport 的新主要版本時，請務必仔細閱讀[升級指南](https://github.com/laravel/passport/blob/master/UPGRADE.md)。

<a name="configuration"></a>
## 設定

<a name="token-lifetimes"></a>
### 權杖存續時間

預設情況下，Passport 會簽發有效期為一年的長期存取權杖。如果您想要設定更長或更短的權杖存續時間，可以使用 `tokensExpireIn`、`refreshTokensExpireIn` 與 `personalAccessTokensExpireIn` 方法。這些方法應該從應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法呼叫：

```php
use Carbon\CarbonInterval;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::tokensExpireIn(CarbonInterval::days(15));
    Passport::refreshTokensExpireIn(CarbonInterval::days(30));
    Passport::personalAccessTokensExpireIn(CarbonInterval::months(6));
}
```

> [!WARNING]
> Passport 資料庫資料表上的 `expires_at` 欄位是唯讀的，僅供顯示之用。簽發權杖時，Passport 會將到期資訊儲存在已簽章且加密的權杖中。如果您需要讓權杖失效，應該[撤銷它](#revoking-tokens)。

<a name="overriding-default-models"></a>
### 覆寫預設模型

您可以自由定義自己的模型並繼承對應的 Passport 模型，來擴充 Passport 內部使用的模型：

```php
use Laravel\Passport\Client as PassportClient;

class Client extends PassportClient
{
    // ...
}
```

定義模型後，您可以透過 `Laravel\Passport\Passport` 類別指示 Passport 使用您的自訂模型。通常，您應該在應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中告知 Passport 您的自訂模型：

```php
use App\Models\Passport\AuthCode;
use App\Models\Passport\Client;
use App\Models\Passport\DeviceCode;
use App\Models\Passport\RefreshToken;
use App\Models\Passport\Token;
use Laravel\Passport\Passport;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::useTokenModel(Token::class);
    Passport::useRefreshTokenModel(RefreshToken::class);
    Passport::useAuthCodeModel(AuthCode::class);
    Passport::useClientModel(Client::class);
    Passport::useDeviceCodeModel(DeviceCode::class);
}
```

<a name="overriding-routes"></a>
### 覆寫路由

有時您可能會想自訂 Passport 定義的路由。若要這麼做，您必須先將 `Passport::ignoreRoutes` 加入應用程式的 `AppServiceProvider` 的 `register` 方法，藉此忽略 Passport 註冊的路由：

```php
use Laravel\Passport\Passport;

/**
 * Register any application services.
 */
public function register(): void
{
    Passport::ignoreRoutes();
}
```

然後，您可以將 Passport 定義的路由從[其路由檔案](https://github.com/laravel/passport/blob/master/routes/web.php)複製到應用程式的 `routes/web.php` 檔案，並依您的喜好修改：

```php
Route::group([
    'as' => 'passport.',
    'prefix' => config('passport.path', 'oauth'),
    'namespace' => '\Laravel\Passport\Http\Controllers',
], function () {
    // Passport routes...
});
```

<a name="authorization-code-grant"></a>
## 授權碼授予

透過授權碼使用 OAuth2 是大多數開發者最熟悉的 OAuth2 使用方式。使用授權碼時，用戶端應用程式會將使用者重新導向到您的伺服器，使用者會在該處核准或拒絕向用戶端簽發存取權杖的請求。

開始之前，我們需要指示 Passport 如何傳回我們的「授權」視圖。

授權視圖的所有渲染邏輯都可以透過 `Laravel\Passport\Passport` 類別提供的適當方法來自訂。通常，您應該從應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法呼叫此方法：

```php
use Inertia\Inertia;
use Laravel\Passport\Passport;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    // By providing a view name...
    Passport::authorizationView('auth.oauth.authorize');

    // By providing a closure...
    Passport::authorizationView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Authorize', [
            'request' => $parameters['request'],
            'authToken' => $parameters['authToken'],
            'client' => $parameters['client'],
            'user' => $parameters['user'],
            'scopes' => $parameters['scopes'],
        ])
    );
}
```

Passport 會自動定義傳回此視圖的 `/oauth/authorize` 路由。您的 `auth.oauth.authorize` 範本應包含一個向 `passport.authorizations.approve` 路由送出 POST 請求以核准授權的表單，以及一個向 `passport.authorizations.deny` 路由送出 DELETE 請求以拒絕授權的表單。`passport.authorizations.approve` 與 `passport.authorizations.deny` 路由預期接收 `state`、`client_id` 與 `auth_token` 欄位。

<a name="managing-clients"></a>
### 管理用戶端

開發者若想建置需要與您的應用程式 API 互動的應用程式，必須透過建立「用戶端」將其應用程式註冊到您的應用程式。通常，這包括提供其應用程式的名稱，以及一個您的應用程式可在使用者核准其授權請求後重新導向的 URI。

<a name="managing-first-party-clients"></a>
#### 第一方用戶端

建立用戶端最簡單的方式是使用 `passport:client` Artisan 指令。此指令可用於建立第一方用戶端或測試您的 OAuth2 功能。執行 `passport:client` 指令時，Passport 會提示您輸入更多有關用戶端的資訊，並為您提供用戶端 ID 與密鑰：

```shell
php artisan passport:client
```

如果您想為用戶端允許多個重新導向 URI，可以在 `passport:client` 指令提示輸入 URI 時，以逗號分隔的清單指定它們。任何包含逗號的 URI 都應進行 URI 編碼：

```shell
https://third-party-app.com/callback,https://example.com/oauth/redirect
```

<a name="managing-third-party-clients"></a>
#### 第三方用戶端

由於應用程式的使用者無法使用 `passport:client` 指令，您可以使用 `Laravel\Passport\ClientRepository` 類別的 `createAuthorizationCodeGrantClient` 方法，為指定的使用者註冊用戶端：

```php
use App\Models\User;
use Laravel\Passport\ClientRepository;

$user = User::find($userId);

// Creating an OAuth app client that belongs to the given user...
$client = app(ClientRepository::class)->createAuthorizationCodeGrantClient(
    user: $user,
    name: 'Example App',
    redirectUris: ['https://third-party-app.com/callback'],
    confidential: false,
    enableDeviceFlow: true
);

// Retrieving all the OAuth app clients that belong to the user...
$clients = $user->oauthApps()->get();
```

`createAuthorizationCodeGrantClient` 方法會傳回 `Laravel\Passport\Client` 的執行個體。您可以向使用者顯示 `$client->id` 作為用戶端 ID，以及 `$client->plainSecret` 作為用戶端密鑰。

<a name="requesting-tokens"></a>
### 請求權杖

<a name="requesting-tokens-redirecting-for-authorization"></a>
#### 重新導向以進行授權

建立用戶端後，開發者可以使用其用戶端 ID 與密鑰，向您的應用程式請求授權碼與存取權杖。首先，取用方應用程式應向您的應用程式的 `/oauth/authorize` 路由發出重新導向請求，如下所示：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Str;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
        'state' => $state,
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

`prompt` 參數可用來指定 Passport 應用程式的身分驗證行為。

如果 `prompt` 值為 `none`，當使用者尚未在 Passport 應用程式中通過身分驗證時，Passport 一律會引發身分驗證錯誤。如果值為 `consent`，即使所有範圍之前都已授予取用方應用程式，Passport 一律會顯示授權核准畫面。當值為 `login` 時，即使使用者已有現有的工作階段，Passport 應用程式一律會提示使用者重新登入應用程式。

如果未提供 `prompt` 值，只有在使用者之前尚未針對所請求的範圍授權取用方應用程式存取時，才會提示使用者進行授權。

> [!NOTE]
> 請記得，`/oauth/authorize` 路由已由 Passport 定義。您不需要手動定義此路由。

<a name="approving-the-request"></a>
#### 核准請求

收到授權請求時，Passport 會根據 `prompt` 參數的值（若有提供）自動回應，並可能向使用者顯示範本，讓其核准或拒絕授權請求。如果他們核准請求，就會被重新導向回取用方應用程式指定的 `redirect_uri`。`redirect_uri` 必須與建立用戶端時指定的 `redirect` URL 相符。

有時您可能會想略過授權提示，例如授權第一方用戶端時。您可以[擴充 `Client` 模型](#overriding-default-models)並定義 `skipsAuthorization` 方法來完成。如果 `skipsAuthorization` 傳回 `true`，用戶端就會被核准，而使用者會立即被重新導向回 `redirect_uri`，除非取用方應用程式在重新導向以進行授權時明確設定了 `prompt` 參數：

```php
<?php

namespace App\Models\Passport;

use Illuminate\Contracts\Auth\Authenticatable;
use Laravel\Passport\Client as BaseClient;

class Client extends BaseClient
{
    /**
     * Determine if the client should skip the authorization prompt.
     *
     * @param  \Laravel\Passport\Scope[]  $scopes
     */
    public function skipsAuthorization(Authenticatable $user, array $scopes): bool
    {
        return $this->firstParty();
    }
}
```

<a name="requesting-tokens-converting-authorization-codes-to-access-tokens"></a>
#### 將授權碼轉換為存取權杖

如果使用者核准授權請求，他們會被重新導向回取用方應用程式。取用方應先將 `state` 參數與重新導向前儲存的值進行比對。如果 state 參數相符，取用方應向您的應用程式發出 `POST` 請求以請求存取權杖。該請求應包含使用者核准授權請求時您的應用程式所簽發的授權碼：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;

Route::get('/callback', function (Request $request) {
    $state = $request->session()->pull('state');

    throw_unless(
        strlen($state) > 0 && $state === $request->state,
        InvalidArgumentException::class,
        'Invalid state value.'
    );

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'authorization_code',
        'client_id' => 'your-client-id',
        'client_secret' => 'your-client-secret',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'code' => $request->code,
    ]);

    return $response->json();
});
```

此 `/oauth/token` 路由會傳回包含 `access_token`、`refresh_token` 與 `expires_in` 屬性的 JSON 回應。`expires_in` 屬性包含存取權杖到期前的秒數。

> [!NOTE]
> 與 `/oauth/authorize` 路由一樣，`/oauth/token` 路由已由 Passport 為您定義。不需要手動定義此路由。

<a name="managing-tokens"></a>
### 管理權杖

您可以使用 `Laravel\Passport\HasApiTokens` trait 的 `tokens` 方法，取得使用者已授權的權杖。例如，這可以用來為您的使用者提供儀表板，以追蹤他們與第三方應用程式的連線：

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Support\Facades\Date;
use Laravel\Passport\Token;

$user = User::find($userId);

// Retrieving all of the valid tokens for the user...
$tokens = $user->tokens()
    ->where('revoked', false)
    ->where('expires_at', '>', Date::now())
    ->get();

// Retrieving all the user's connections to third-party OAuth app clients...
$connections = $tokens->load('client')
    ->reject(fn (Token $token) => $token->client->firstParty())
    ->groupBy('client_id')
    ->map(fn (Collection $tokens) => [
        'client' => $tokens->first()->client,
        'scopes' => $tokens->pluck('scopes')->flatten()->unique()->values()->all(),
        'tokens_count' => $tokens->count(),
    ])
    ->values();
```

<a name="refreshing-tokens"></a>
### 更新權杖

如果您的應用程式簽發短效期的存取權杖，使用者將需要透過簽發存取權杖時提供給他們的更新權杖，來更新其存取權杖：

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'refresh_token',
    'refresh_token' => 'the-refresh-token',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Required for confidential clients only...
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

此 `/oauth/token` 路由會傳回包含 `access_token`、`refresh_token` 與 `expires_in` 屬性的 JSON 回應。`expires_in` 屬性包含存取權杖到期前的秒數。

<a name="revoking-tokens"></a>
### 撤銷權杖

您可以使用 `Laravel\Passport\Token` 模型上的 `revoke` 方法來撤銷權杖。您可以使用 `Laravel\Passport\RefreshToken` 模型上的 `revoke` 方法來撤銷權杖的更新權杖：

```php
use Laravel\Passport\Passport;
use Laravel\Passport\Token;

$token = Passport::token()->find($tokenId);

// Revoke an access token...
$token->revoke();

// Revoke the token's refresh token...
$token->refreshToken?->revoke();

// Revoke all of the user's tokens...
User::find($userId)->tokens()->each(function (Token $token) {
    $token->revoke();
    $token->refreshToken?->revoke();
});
```

<a name="purging-tokens"></a>
### 清除權杖

當權杖已被撤銷或過期時，您可能會想將它們從資料庫中清除。Passport 內含的 `passport:purge` Artisan 指令可以為您完成此操作：

```shell
# Purge revoked and expired tokens, auth codes, and device codes...
php artisan passport:purge

# Only purge tokens expired for more than 6 hours...
php artisan passport:purge --expired --hours=6

# Only purge revoked tokens, auth codes, and device codes...
php artisan passport:purge --revoked

# Only purge expired tokens, auth codes, and device codes...
php artisan passport:purge --expired
```

您也可以在應用程式的 `routes/console.php` 檔案中設定[排程任務](/docs/{{version}}/scheduling)，讓您的權杖依排程自動修剪：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('passport:purge')->hourly();
```

<a name="code-grant-pkce"></a>
## 使用 PKCE 的授權碼授予

使用「Proof Key for Code Exchange」（PKCE）的授權碼授予是一種安全的方式，可對單頁應用程式或行動應用程式進行身分驗證以存取您的 API。當您無法保證用戶端密鑰會以保密方式儲存，或為了降低授權碼遭攻擊者攔截的威脅時，就應該使用此授予。在將授權碼交換為存取權杖時，會以「程式碼驗證器」與「程式碼挑戰」的組合取代用戶端密鑰。

<a name="creating-a-auth-pkce-grant-client"></a>
### 建立用戶端

在您的應用程式透過使用 PKCE 的授權碼授予簽發權杖之前，您需要建立一個啟用 PKCE 的用戶端。您可以使用 `passport:client` Artisan 指令並加上 `--public` 選項來完成：

```shell
php artisan passport:client --public
```

<a name="requesting-auth-pkce-grant-tokens"></a>
### 請求權杖

<a name="code-verifier-code-challenge"></a>
#### 程式碼驗證器與程式碼挑戰

由於此授權授予不提供用戶端密鑰，開發者需要產生程式碼驗證器與程式碼挑戰的組合，才能請求權杖。

程式碼驗證器應為長度介於 43 到 128 個字元之間的隨機字串，包含字母、數字以及 `"-"`、`"."`、`"_"`、`"~"` 字元，如 [RFC 7636 規格](https://tools.ietf.org/html/rfc7636)所定義。

程式碼挑戰應為使用 URL 與檔名安全字元進行 Base64 編碼的字串。應移除尾端的 `'='` 字元，且不得包含換行、空白或其他額外字元。

```php
$encoded = base64_encode(hash('sha256', $codeVerifier, true));

$codeChallenge = strtr(rtrim($encoded, '='), '+/', '-_');
```

<a name="code-grant-pkce-redirecting-for-authorization"></a>
#### 重新導向以進行授權

建立用戶端後，您可以使用用戶端 ID 以及產生的程式碼驗證器與程式碼挑戰，向您的應用程式請求授權碼與存取權杖。首先，取用方應用程式應向您的應用程式的 `/oauth/authorize` 路由發出重新導向請求：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Str;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $request->session()->put(
        'code_verifier', $codeVerifier = Str::random(128)
    );

    $codeChallenge = strtr(rtrim(
        base64_encode(hash('sha256', $codeVerifier, true))
    , '='), '+/', '-_');

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
        'state' => $state,
        'code_challenge' => $codeChallenge,
        'code_challenge_method' => 'S256',
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

<a name="code-grant-pkce-converting-authorization-codes-to-access-tokens"></a>
#### 將授權碼轉換為存取權杖

如果使用者核准授權請求，他們會被重新導向回取用方應用程式。取用方應將 `state` 參數與重新導向前儲存的值進行比對，如同標準授權碼授予一樣。

如果 state 參數相符，取用方應向您的應用程式發出 `POST` 請求以請求存取權杖。該請求應包含使用者核准授權請求時您的應用程式所簽發的授權碼，以及最初產生的程式碼驗證器：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;

Route::get('/callback', function (Request $request) {
    $state = $request->session()->pull('state');

    $codeVerifier = $request->session()->pull('code_verifier');

    throw_unless(
        strlen($state) > 0 && $state === $request->state,
        InvalidArgumentException::class
    );

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'authorization_code',
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'code_verifier' => $codeVerifier,
        'code' => $request->code,
    ]);

    return $response->json();
});
```

<a name="device-authorization-grant"></a>
## 裝置授權授予

OAuth2 裝置授權授予可讓無瀏覽器或輸入受限的裝置（例如電視與遊戲主機）透過交換「裝置碼」取得存取權杖。使用裝置流程時，裝置用戶端會指示使用者使用次要裝置（例如電腦或智慧型手機）連線到您的伺服器，在該處輸入提供的「使用者碼」，並核准或拒絕存取請求。

開始之前，我們需要指示 Passport 如何傳回我們的「使用者碼」與「授權」視圖。

授權視圖的所有渲染邏輯都可以透過 `Laravel\Passport\Passport` 類別提供的適當方法來自訂。通常，您應該從應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法呼叫此方法。

```php
use Inertia\Inertia;
use Laravel\Passport\Passport;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    // By providing a view name...
    Passport::deviceUserCodeView('auth.oauth.device.user-code');
    Passport::deviceAuthorizationView('auth.oauth.device.authorize');

    // By providing a closure...
    Passport::deviceUserCodeView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Device/UserCode')
    );

    Passport::deviceAuthorizationView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Device/Authorize', [
            'request' => $parameters['request'],
            'authToken' => $parameters['authToken'],
            'client' => $parameters['client'],
            'user' => $parameters['user'],
            'scopes' => $parameters['scopes'],
        ])
    );

    // ...
}
```

Passport 會自動定義傳回這些視圖的路由。您的 `auth.oauth.device.user-code` 範本應包含一個向 `passport.device.authorizations.authorize` 路由送出 GET 請求的表單。`passport.device.authorizations.authorize` 路由預期接收 `user_code` 查詢參數。

您的 `auth.oauth.device.authorize` 範本應包含一個向 `passport.device.authorizations.approve` 路由送出 POST 請求以核准授權的表單，以及一個向 `passport.device.authorizations.deny` 路由送出 DELETE 請求以拒絕授權的表單。`passport.device.authorizations.approve` 與 `passport.device.authorizations.deny` 路由預期接收 `state`、`client_id` 與 `auth_token` 欄位。

<a name="creating-a-device-authorization-grant-client"></a>
### 建立裝置授權授予用戶端

在您的應用程式透過裝置授權授予簽發權杖之前，您需要建立一個啟用裝置流程的用戶端。您可以使用 `passport:client` Artisan 指令並加上 `--device` 選項來完成。此指令會建立啟用裝置流程的第一方用戶端，並為您提供用戶端 ID 與密鑰：

```shell
php artisan passport:client --device
```

此外，您可以使用 `ClientRepository` 類別上的 `createDeviceAuthorizationGrantClient` 方法，註冊屬於指定使用者的第三方用戶端：

```php
use App\Models\User;
use Laravel\Passport\ClientRepository;

$user = User::find($userId);

$client = app(ClientRepository::class)->createDeviceAuthorizationGrantClient(
    user: $user,
    name: 'Example Device',
    confidential: false,
);
```

<a name="requesting-device-authorization-grant-tokens"></a>
### 請求權杖

<a name="device-code"></a>
#### 請求裝置碼

建立用戶端後，開發者可以使用其用戶端 ID 向您的應用程式請求裝置碼。首先，取用裝置應向您的應用程式的 `/oauth/device/code` 路由發出 `POST` 請求以請求裝置碼：

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/device/code', [
    'client_id' => 'your-client-id',
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

這會傳回包含 `device_code`、`user_code`、`verification_uri`、`interval` 與 `expires_in` 屬性的 JSON 回應。`expires_in` 屬性包含裝置碼到期前的秒數。`interval` 屬性包含取用裝置在輪詢 `/oauth/token` 路由時，為避免速率限制錯誤而應在請求之間等待的秒數。

> [!NOTE]
> 請記得，`/oauth/device/code` 路由已由 Passport 定義。您不需要手動定義此路由。

<a name="user-code"></a>
#### 顯示驗證 URI 與使用者碼

取得裝置碼請求後，取用裝置應指示使用者使用另一個裝置，前往提供的 `verification_uri` 並輸入 `user_code`，以核准授權請求。

<a name="polling-token-request"></a>
#### 輪詢權杖請求

由於使用者會使用另一個裝置來授予（或拒絕）存取權，取用裝置應輪詢您的應用程式的 `/oauth/token` 路由，以判斷使用者何時已回應請求。在請求裝置碼時，取用裝置應使用 JSON 回應中提供的最小輪詢 `interval`，以避免速率限制錯誤：

```php
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Sleep;

$interval = 5;

do {
    Sleep::for($interval)->seconds();

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'urn:ietf:params:oauth:grant-type:device_code',
        'client_id' => 'your-client-id',
        'client_secret' => 'your-client-secret', // Required for confidential clients only...
        'device_code' => 'the-device-code',
    ]);

    if ($response->json('error') === 'slow_down') {
        $interval += 5;
    }
} while (in_array($response->json('error'), ['authorization_pending', 'slow_down']));

return $response->json();
```

如果使用者已核准授權請求，這會傳回包含 `access_token`、`refresh_token` 與 `expires_in` 屬性的 JSON 回應。`expires_in` 屬性包含存取權杖到期前的秒數。

<a name="password-grant"></a>
## 密碼授予

> [!WARNING]
> 我們不再建議使用密碼授予權杖。您應該改選 [OAuth2 Server 目前建議的授予類型](https://oauth2.thephpleague.com/authorization-server/which-grant/)。

OAuth2 密碼授予可讓您的其他第一方用戶端（例如行動應用程式）使用電子郵件地址／使用者名稱與密碼取得存取權杖。這可讓您安全地向第一方用戶端簽發存取權杖，而不需要使用者歷經整個 OAuth2 授權碼重新導向流程。

若要啟用密碼授予，請在應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中呼叫 `enablePasswordGrant` 方法：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::enablePasswordGrant();
}
```

<a name="creating-a-password-grant-client"></a>
### 建立密碼授予用戶端

在您的應用程式透過密碼授予簽發權杖之前，您需要建立密碼授予用戶端。您可以使用 `passport:client` Artisan 指令並加上 `--password` 選項來完成。

```shell
php artisan passport:client --password
```

<a name="requesting-password-grant-tokens"></a>
### 請求權杖

啟用授予並建立密碼授予用戶端後，您可以向 `/oauth/token` 路由發出 `POST` 請求，並附上使用者的電子郵件地址與密碼，來請求存取權杖。請記得，此路由已由 Passport 註冊，因此不需要手動定義。如果請求成功，您會在伺服器傳回的 JSON 回應中收到 `access_token` 與 `refresh_token`：

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'password',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Required for confidential clients only...
    'username' => 'taylor@laravel.com',
    'password' => 'my-password',
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

> [!NOTE]
> 請記得，存取權杖預設為長期有效。不過，如有需要，您可以自由[設定存取權杖的最長存續時間](#configuration)。

<a name="requesting-all-scopes"></a>
### 請求所有範圍

使用密碼授予或用戶端憑證授予時，您可能會想為權杖授權您的應用程式支援的所有範圍。您可以透過請求 `*` 範圍來完成。如果您請求 `*` 範圍，權杖實例上的 `can` 方法一律會傳回 `true`。此範圍只能指派給使用 `password` 或 `client_credentials` 授予所簽發的權杖：

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'password',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Required for confidential clients only...
    'username' => 'taylor@laravel.com',
    'password' => 'my-password',
    'scope' => '*',
]);
```

<a name="customizing-the-user-provider"></a>
### 自訂使用者服務提供者

如果您的應用程式使用多個[身分驗證使用者服務提供者](/docs/{{version}}/authentication#introduction)，您可以在透過 `artisan passport:client --password` 指令建立用戶端時提供 `--provider` 選項，以指定密碼授予用戶端要使用哪個使用者服務提供者。指定的服務提供者名稱應與應用程式的 `config/auth.php` 設定檔中定義的有效服務提供者相符。接著您可以[使用中介層保護您的路由](#multiple-authentication-guards)，以確保只有來自守衛所指定服務提供者的使用者才能通過授權。

<a name="customizing-the-username-field"></a>
### 自訂使用者名稱欄位

使用密碼授予進行身分驗證時，Passport 會使用可驗證模型的 `email` 屬性作為「使用者名稱」。不過，您可以透過在模型上定義 `findForPassport` 方法來自訂此行為：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Passport\Bridge\Client;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, Notifiable;

    /**
     * Find the user instance for the given username.
     */
    public function findForPassport(string $username, Client $client): User
    {
        return $this->where('username', $username)->first();
    }
}
```

<a name="customizing-the-password-validation"></a>
### 自訂密碼驗證

使用密碼授予進行身分驗證時，Passport 會使用您模型的 `password` 屬性來驗證提供的密碼。如果您的模型沒有 `password` 屬性，或者您想自訂密碼驗證邏輯，可以在模型上定義 `validateForPassportPasswordGrant` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Support\Facades\Hash;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, Notifiable;

    /**
     * Validate the password of the user for the Passport password grant.
     */
    public function validateForPassportPasswordGrant(string $password): bool
    {
        return Hash::check($password, $this->password);
    }
}
```

<a name="implicit-grant"></a>
## 隱式授予

> [!WARNING]
> 我們不再建議使用隱式授予權杖。您應該改選 [OAuth2 Server 目前建議的授予類型](https://oauth2.thephpleague.com/authorization-server/which-grant/)。

隱式授予與授權碼授予類似，但權杖會直接傳回給用戶端，而不需要交換授權碼。此授予最常用於用戶端憑證無法安全儲存的 JavaScript 或行動應用程式。若要啟用此授予，請在應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中呼叫 `enableImplicitGrant` 方法：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::enableImplicitGrant();
}
```

在您的應用程式透過隱式授予簽發權杖之前，您需要建立隱式授予用戶端。您可以使用 `passport:client` Artisan 指令並加上 `--implicit` 選項來完成。

```shell
php artisan passport:client --implicit
```

啟用授予並建立隱式用戶端後，開發者可以使用其用戶端 ID 向您的應用程式請求存取權杖。取用方應用程式應向您的應用程式的 `/oauth/authorize` 路由發出重新導向請求，如下所示：

```php
use Illuminate\Http\Request;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'token',
        'scope' => 'user:read orders:create',
        'state' => $state,
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

> [!NOTE]
> 請記得，`/oauth/authorize` 路由已由 Passport 定義。您不需要手動定義此路由。

<a name="client-credentials-grant"></a>
## 用戶端憑證授予

用戶端憑證授予適合用於機器對機器的身分驗證。例如，您可能會在透過 API 執行維護任務的排程任務中使用此授予。

在您的應用程式透過用戶端憑證授予簽發權杖之前，您需要建立用戶端憑證授予用戶端。您可以使用 `passport:client` Artisan 指令的 `--client` 選項來完成：

```shell
php artisan passport:client --client
```

接著，將 `Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner` 中介層指派給路由：

```php
use Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner;

Route::get('/orders', function (Request $request) {
    // Access token is valid and the client is resource owner...
})->middleware(EnsureClientIsResourceOwner::class);
```

若要將路由的存取限制為特定範圍，您可以將必要範圍的清單提供給 `using` 方法：

```php
Route::get('/orders', function (Request $request) {
    // Access token is valid, the client is resource owner, and has both "servers:read" and "servers:create" scopes...
})->middleware(EnsureClientIsResourceOwner::using('servers:read', 'servers:create'));
```

> [!WARNING]
> [底層 OAuth2 伺服器](https://oauth2.thephpleague.com/database-setup/#:~:text=Please%20note%20that,the%20bearer%20token.) 針對用戶端憑證權杖，會將其權杖的 `sub` 宣告設為用戶端的識別碼。預設情況下，Passport 為用戶端使用 UUID，因此不會與使用者的整數主鍵衝突。不過，如果您已將 `Passport::$clientUuids` 設為 `false`，用戶端憑證權杖可能會不經意地解析到其 ID 與用戶端 ID 相符的使用者。在這種情況下，使用此中介層無法保證傳入的權杖是用戶端憑證權杖。

<a name="retrieving-tokens"></a>
### 取得權杖

若要使用此授予類型取得權杖，請向 `oauth/token` 端點發出請求：

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'client_credentials',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret',
    'scope' => 'servers:read servers:create',
]);

return $response->json()['access_token'];
```

<a name="personal-access-tokens"></a>
## 個人存取權杖

有時，您的使用者可能會想直接為自己簽發存取權杖，而不經過典型的授權碼重新導向流程。允許使用者透過應用程式的 UI 為自己簽發權杖，有助於讓使用者試用您的 API，或者可作為一般簽發存取權杖的更簡單方式。

> [!NOTE]
> 如果您的應用程式主要使用 Passport 簽發個人存取權杖，請考慮使用 [Laravel Sanctum](/docs/{{version}}/sanctum)，這是 Laravel 用於簽發 API 存取權杖的輕量級第一方程式庫。

<a name="creating-a-personal-access-client"></a>
### 建立個人存取用戶端

在您的應用程式簽發個人存取權杖之前，您需要建立個人存取用戶端。您可以執行 `passport:client` Artisan 指令並加上 `--personal` 選項來完成。如果您已經執行過 `passport:install` 指令，就不需要執行此指令：

```shell
php artisan passport:client --personal
```

<a name="customizing-the-user-provider-for-pat"></a>
### 自訂使用者服務提供者

如果您的應用程式使用多個[身分驗證使用者服務提供者](/docs/{{version}}/authentication#introduction)，您可以在透過 `artisan passport:client --personal` 指令建立用戶端時提供 `--provider` 選項，以指定個人存取授予用戶端要使用哪個使用者服務提供者。指定的服務提供者名稱應與應用程式的 `config/auth.php` 設定檔中定義的有效服務提供者相符。接著您可以[使用中介層保護您的路由](#multiple-authentication-guards)，以確保只有來自守衛所指定服務提供者的使用者才能通過授權。

<a name="managing-personal-access-tokens"></a>
### 管理個人存取權杖

建立個人存取用戶端後，您可以使用 `App\Models\User` 模型執行個體上的 `createToken` 方法，為指定的使用者簽發權杖。`createToken` 方法接受權杖名稱作為第一個參數，以及可選的[範圍](#token-scopes)陣列作為第二個參數：

```php
use App\Models\User;
use Illuminate\Support\Facades\Date;
use Laravel\Passport\Token;

$user = User::find($userId);

// Creating a token without scopes...
$token = $user->createToken('My Token')->accessToken;

// Creating a token with scopes...
$token = $user->createToken('My Token', ['user:read', 'orders:create'])->accessToken;

// Creating a token with all scopes...
$token = $user->createToken('My Token', ['*'])->accessToken;

// Retrieving all the valid personal access tokens that belong to the user...
$tokens = $user->tokens()
    ->with('client')
    ->where('revoked', false)
    ->where('expires_at', '>', Date::now())
    ->get()
    ->filter(fn (Token $token) => $token->client->hasGrantType('personal_access'));
```

<a name="protecting-routes"></a>
## 保護路由

<a name="via-middleware"></a>
### 透過中介層

Passport 包含一個[身分驗證守衛](/docs/{{version}}/authentication#adding-custom-guards)，會在傳入的請求上驗證存取權杖。將 `api` 守衛設定為使用 `passport` 驅動程式後，您只需要在任何需要有效存取權杖的路由上指定 `auth:api` 中介層：

```php
Route::get('/user', function () {
    // Only API authenticated users may access this route...
})->middleware('auth:api');
```

> [!WARNING]
> 如果您使用[用戶端憑證授予](#client-credentials-grant)，您應該改用 [`Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner` 中介層](#client-credentials-grant) 來保護您的路由，而不是 `auth:api` 中介層。

<a name="multiple-authentication-guards"></a>
#### 多個身分驗證守衛

如果您的應用程式驗證不同類型的使用者，而這些使用者可能使用完全不同的 Eloquent 模型，您很可能需要為應用程式中的每種使用者服務提供者類型定義守衛設定。這可讓您保護針對特定使用者服務提供者所設計的請求。例如，假設 `config/auth.php` 設定檔中有以下守衛設定：

```php
'guards' => [
    'api' => [
        'driver' => 'passport',
        'provider' => 'users',
    ],

    'api-customers' => [
        'driver' => 'passport',
        'provider' => 'customers',
    ],
],
```

下列路由將使用 `api-customers` 守衛（其使用 `customers` 使用者服務提供者）來驗證傳入的請求：

```php
Route::get('/customer', function () {
    // ...
})->middleware('auth:api-customers');
```

> [!NOTE]
> 如需在 Passport 中使用多個使用者服務提供者的更多資訊，請參閱[個人存取權杖說明文件](#customizing-the-user-provider-for-pat)與[密碼授予說明文件](#customizing-the-user-provider)。

<a name="passing-the-access-token"></a>
### 傳送存取權杖

呼叫受 Passport 保護的路由時，應用程式的 API 取用方應在其請求的 `Authorization` 標頭中，將其存取權杖指定為 `Bearer` 權杖。例如，使用 `Http` 門面時：

```php
use Illuminate\Support\Facades\Http;

$response = Http::withHeaders([
    'Accept' => 'application/json',
    'Authorization' => "Bearer $accessToken",
])->get('https://passport-app.test/api/user');

return $response->json();
```

<a name="token-scopes"></a>
## 權杖範圍

範圍可讓您的 API 用戶端在請求授權以存取帳戶時，請求一組特定的權限。例如，如果您要建置電子商務應用程式，並非所有 API 取用方都需要下訂單的能力。反之，您可以允許取用方僅請求授權以存取訂單出貨狀態。換句話說，範圍可讓應用程式的使用者限制第三方應用程式代表他們執行的動作。

<a name="defining-scopes"></a>
### 定義範圍

您可以在應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中，使用 `Passport::tokensCan` 方法定義 API 的範圍。`tokensCan` 方法接受範圍名稱與範圍描述的陣列。範圍描述可以是您想要的任何內容，並會在授權核准畫面上顯示給使用者：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::tokensCan([
        'user:read' => 'Retrieve the user info',
        'orders:create' => 'Place orders',
        'orders:read:status' => 'Check order status',
    ]);
}
```

<a name="default-scope"></a>
### 預設範圍

如果用戶端未請求任何特定範圍，您可以設定 Passport 伺服器使用 `defaultScopes` 方法將預設範圍附加到權杖。通常，您應該從應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法呼叫此方法：

```php
use Laravel\Passport\Passport;

Passport::tokensCan([
    'user:read' => 'Retrieve the user info',
    'orders:create' => 'Place orders',
    'orders:read:status' => 'Check order status',
]);

Passport::defaultScopes([
    'user:read',
    'orders:create',
]);
```

<a name="assigning-scopes-to-tokens"></a>
### 將範圍指派給權杖

<a name="when-requesting-authorization-codes"></a>
#### 請求授權碼時

使用授權碼授予請求存取權杖時，取用方應將其所需的範圍指定為 `scope` 查詢字串參數。`scope` 參數應為以空格分隔的範圍清單：

```php
Route::get('/redirect', function () {
    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

<a name="when-issuing-personal-access-tokens"></a>
#### 簽發個人存取權杖時

如果您使用 `App\Models\User` 模型的 `createToken` 方法簽發個人存取權杖，可以將所需範圍的陣列作為第二個參數傳入該方法：

```php
$token = $user->createToken('My Token', ['orders:create'])->accessToken;
```

<a name="checking-scopes"></a>
### 檢查範圍

Passport 包含兩個中介層，可用於驗證傳入的請求是否以已取得指定範圍授權的權杖通過身分驗證。

<a name="check-for-all-scopes"></a>
#### 檢查所有範圍

`Laravel\Passport\Http\Middleware\CheckToken` 中介層可以指派給路由，以驗證傳入請求的存取權杖具有所有列出的範圍：

```php
use Laravel\Passport\Http\Middleware\CheckToken;

Route::get('/orders', function () {
    // Access token has both "orders:read" and "orders:create" scopes...
})->middleware(['auth:api', CheckToken::using('orders:read', 'orders:create')]);
```

<a name="check-for-any-scopes"></a>
#### 檢查任一範圍

`Laravel\Passport\Http\Middleware\CheckTokenForAnyScope` 中介層可以指派給路由，以驗證傳入請求的存取權杖具有所列範圍中的*至少一個*：

```php
use Laravel\Passport\Http\Middleware\CheckTokenForAnyScope;

Route::get('/orders', function () {
    // Access token has either "orders:read" or "orders:create" scope...
})->middleware(['auth:api', CheckTokenForAnyScope::using('orders:read', 'orders:create')]);
```

<a name="scope-attributes"></a>
#### 範圍屬性

如果您的應用程式使用[控制器中介層屬性](/docs/{{version}}/controllers#middleware-attributes)，您可以使用 `Laravel\Passport\Attributes\AuthorizeToken` 屬性作為 Passport 範圍中介層的便利捷徑：

```php
<?php

namespace App\Http\Controllers;

use Laravel\Passport\Attributes\AuthorizeToken;

#[AuthorizeToken('orders:read')]
#[AuthorizeToken('orders:create', only: ['store'])]
class OrderController
{
    #[AuthorizeToken(['orders:read', 'orders:create'], anyScope: true)]
    public function index()
    {
        // Access token has either "orders:read" or "orders:create" scope...
    }

    public function store()
    {
        // Access token has both "orders:read" and "orders:create" scopes...
    }
}
```

預設情況下，`AuthorizeToken` 屬性會要求所有指定的範圍。如果您傳入 `anyScope: true`，當權杖具有至少一個指定範圍時，請求就會通過授權。

<a name="checking-scopes-on-a-token-instance"></a>
#### 檢查權杖執行個體上的範圍

一旦以存取權杖驗證的請求進入您的應用程式，您仍可以使用已驗證的 `App\Models\User` 執行個體上的 `tokenCan` 方法，檢查權杖是否具有指定範圍：

```php
use Illuminate\Http\Request;

Route::get('/orders', function (Request $request) {
    if ($request->user()->tokenCan('orders:create')) {
        // ...
    }
});
```

<a name="additional-scope-methods"></a>
#### 其他範圍方法

`scopeIds` 方法會傳回所有已定義 ID／名稱的陣列：

```php
use Laravel\Passport\Passport;

Passport::scopeIds();
```

`scopes` 方法會以 `Laravel\Passport\Scope` 執行個體的形式，傳回所有已定義範圍的陣列：

```php
Passport::scopes();
```

`scopesFor` 方法會傳回與指定 ID／名稱相符的 `Laravel\Passport\Scope` 執行個體陣列：

```php
Passport::scopesFor(['user:read', 'orders:create']);
```

您可以使用 `hasScope` 方法判斷指定範圍是否已定義：

```php
Passport::hasScope('orders:create');
```

<a name="spa-authentication"></a>
## SPA 身分驗證

建置 API 時，能夠從您的 JavaScript 應用程式取用自己的 API 可能非常有用。這種 API 開發方式可讓您自己的應用程式取用您與全世界分享的相同 API。同一個 API 可以由您的網頁應用程式、行動應用程式、第三方應用程式，以及您發佈到各種套件管理器的任何 SDK 取用。

通常，如果您想從 JavaScript 應用程式取用 API，您需要手動將存取權杖傳送給應用程式，並在對應用程式的每個請求中傳遞它。不過，Passport 包含一個可以為您處理此事的中介層。您只需要將 `CreateFreshApiToken` 中介層附加到應用程式的 `bootstrap/app.php` 檔案中的 `web` 中介層群組：

```php
use Laravel\Passport\Http\Middleware\CreateFreshApiToken;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        CreateFreshApiToken::class,
    ]);
})
```

> [!WARNING]
> 您應確保 `CreateFreshApiToken` 中介層是中介層堆疊中列出的最後一個中介層。

此中介層會將 `laravel_token` Cookie 附加到您的傳出回應。此 Cookie 包含一個加密的 JWT，Passport 會用它來驗證來自 JavaScript 應用程式的 API 請求。JWT 的存續時間等於您的 `session.lifetime` 設定值。由於瀏覽器會在後續所有請求中自動傳送該 Cookie，您不必明確傳遞存取權杖，也能向應用程式的 API 發出請求：

```js
axios.get('/api/user')
    .then(response => {
        console.log(response.data);
    });
```

<a name="customizing-the-cookie-name"></a>
#### 自訂 Cookie 名稱

如有需要，您可以使用 `Passport::cookie` 方法自訂 `laravel_token` Cookie 的名稱。通常，您應該從應用程式的 `App\Providers\AppServiceProvider` 類別的 `boot` 方法呼叫此方法：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::cookie('custom_name');
}
```

<a name="csrf-protection"></a>
#### CSRF 保護

使用這種身分驗證方式時，您需要確保請求中包含有效的 CSRF 權杖標頭。骨架應用程式與所有入門套件隨附的預設 Laravel JavaScript 骨架程式碼包含一個 [Axios](https://github.com/axios/axios) 執行個體，它會在同源請求中自動使用加密的 `XSRF-TOKEN` Cookie 值傳送 `X-XSRF-TOKEN` 標頭。

> [!NOTE]
> 如果您選擇傳送 `X-CSRF-TOKEN` 標頭而非 `X-XSRF-TOKEN`，您將需要使用 `csrf_token()` 提供的未加密權杖。

<a name="events"></a>
## 事件

Passport 在簽發存取權杖與更新權杖時會引發事件。您可以[監聽這些事件](/docs/{{version}}/events)，以修剪或撤銷資料庫中的其他存取權杖：

<div class="overflow-auto">

| 事件名稱                                    |
| --------------------------------------------- |
| `Laravel\Passport\Events\AccessTokenCreated`  |
| `Laravel\Passport\Events\AccessTokenRevoked`  |
| `Laravel\Passport\Events\RefreshTokenCreated` |

</div>

<a name="testing"></a>
## 測試

Passport 的 `actingAs` 方法可用來指定目前通過身分驗證的使用者及其範圍。傳遞給 `actingAs` 方法的第一個參數是使用者執行個體，第二個是要授予該使用者權杖的範圍陣列：

```php tab=Pest
use App\Models\User;
use Laravel\Passport\Passport;

test('orders can be created', function () {
    Passport::actingAs(
        User::factory()->create(),
        ['orders:create']
    );

    $response = $this->post('/api/orders');

    $response->assertStatus(201);
});
```

```php tab=PHPUnit
use App\Models\User;
use Laravel\Passport\Passport;

public function test_orders_can_be_created(): void
{
    Passport::actingAs(
        User::factory()->create(),
        ['orders:create']
    );

    $response = $this->post('/api/orders');

    $response->assertStatus(201);
}
```

Passport 的 `actingAsClient` 方法可用來指定目前通過身分驗證的用戶端及其範圍。傳遞給 `actingAsClient` 方法的第一個參數是用戶端執行個體，第二個是要授予該用戶端權杖的範圍陣列：

```php tab=Pest
use Laravel\Passport\Client;
use Laravel\Passport\Passport;

test('servers can be retrieved', function () {
    Passport::actingAsClient(
        Client::factory()->create(),
        ['servers:read']
    );

    $response = $this->get('/api/servers');

    $response->assertStatus(200);
});
```

```php tab=PHPUnit
use Laravel\Passport\Client;
use Laravel\Passport\Passport;

public function test_servers_can_be_retrieved(): void
{
    Passport::actingAsClient(
        Client::factory()->create(),
        ['servers:read']
    );

    $response = $this->get('/api/servers');

    $response->assertStatus(200);
}
```
