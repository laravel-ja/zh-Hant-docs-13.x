# Laravel Socialite

- [簡介](#introduction)
- [安裝](#installation)
- [升級 Socialite](#upgrading-socialite)
- [設定](#configuration)
- [身分驗證](#authentication)
    - [路由](#routing)
    - [身分驗證與儲存](#authentication-and-storage)
    - [存取範圍](#access-scopes)
    - [Slack 機器人範圍](#slack-bot-scopes)
    - [選擇性參數](#optional-parameters)
- [取得使用者詳細資料](#retrieving-user-details)
- [測試](#testing)

<a name="introduction"></a>
## 簡介

除了典型的表單式身分驗證之外，Laravel 還提供了一種簡單、便利的方式，可使用 [Laravel Socialite](https://github.com/laravel/socialite) 透過 OAuth 服務提供者進行身分驗證。Socialite 目前支援透過 Facebook、X、LinkedIn、Google、GitHub、GitLab、Bitbucket 與 Slack 進行身分驗證。

> [!NOTE]
> 其他平台的介面卡可透過社群驅動的 [Socialite Providers](https://socialiteproviders.com/) 網站取得。

<a name="installation"></a>
## 安裝

若要開始使用 Socialite，請使用 Composer 套件管理器將此套件新增至專案的相依套件中：

```shell
composer require laravel/socialite
```

<a name="upgrading-socialite"></a>
## 升級 Socialite

當您升級至 Socialite 的新主版本時，請務必仔細閱讀[升級指南](https://github.com/laravel/socialite/blob/master/UPGRADE.md)。

<a name="configuration"></a>
## 設定

在使用 Socialite 之前，您需要為應用程式所使用的 OAuth 服務提供者新增認證資料。一般而言，這些認證資料可以透過在您要進行身分驗證的服務之儀表板中建立「開發者應用程式」來取得。

這些認證資料應放在應用程式的 `config/services.php` 設定檔中，並依據應用程式所需的服務提供者，使用 `facebook`、`x`、`linkedin-openid`、`google`、`github`、`gitlab`、`bitbucket`、`slack` 或 `slack-openid` 鍵：

```php
'github' => [
    'client_id' => env('GITHUB_CLIENT_ID'),
    'client_secret' => env('GITHUB_CLIENT_SECRET'),
    'redirect' => 'http://example.com/callback-url',
],
```

> [!NOTE]
> 如果 `redirect` 選項包含相對路徑，系統會自動將其解析為完整的 URL。

<a name="authentication"></a>
## 身分驗證

<a name="routing"></a>
### 路由

若要使用 OAuth 服務提供者對使用者進行身分驗證，您需要兩個路由：一個用於將使用者重新導向至 OAuth 服務提供者，另一個用於在身分驗證之後接收來自服務提供者的回呼。下列範例路由示範了這兩個路由的實作：

```php
use Laravel\Socialite\Socialite;

Route::get('/auth/redirect', function () {
    return Socialite::driver('github')->redirect();
});

Route::get('/auth/callback', function () {
    $user = Socialite::driver('github')->user();

    // $user->token
});
```

`Socialite` 門面所提供的 `redirect` 方法會負責將使用者重新導向至 OAuth 服務提供者，而 `user` 方法則會檢查傳入的請求，並在使用者核准身分驗證請求之後，從服務提供者取得使用者的資訊。

<a name="authentication-and-storage"></a>
### 身分驗證與儲存

從 OAuth 服務提供者取得使用者之後，您可以判斷該使用者是否存在於應用程式的資料庫中，並[對該使用者進行身分驗證](/docs/{{version}}/authentication#authenticate-a-user-instance)。如果使用者不存在於應用程式的資料庫中，您通常會在資料庫中建立一筆新記錄來代表該使用者：

```php
use App\Models\User;
use Illuminate\Support\Facades\Auth;
use Laravel\Socialite\Socialite;

Route::get('/auth/callback', function () {
    $githubUser = Socialite::driver('github')->user();

    $user = User::updateOrCreate([
        'github_id' => $githubUser->id,
    ], [
        'name' => $githubUser->name,
        'email' => $githubUser->email,
        'github_token' => $githubUser->token,
        'github_refresh_token' => $githubUser->refreshToken,
    ]);

    Auth::login($user);

    return redirect('/dashboard');
});
```

> [!NOTE]
> 如需深入了解特定 OAuth 服務提供者提供哪些使用者資訊，請參閱[取得使用者詳細資料](#retrieving-user-details)的說明文件。

<a name="access-scopes"></a>
### 存取範圍

在重新導向使用者之前，您可以使用 `scopes` 方法指定應包含在身分驗證請求中的「範圍」。此方法會將先前指定的所有範圍與您指定的範圍合併：

```php
use Laravel\Socialite\Socialite;

return Socialite::driver('github')
    ->scopes(['read:user', 'public_repo'])
    ->redirect();
```

您可以使用 `setScopes` 方法覆寫身分驗證請求上所有現有的範圍：

```php
return Socialite::driver('github')
    ->setScopes(['read:user', 'public_repo'])
    ->redirect();
```

<a name="slack-bot-scopes"></a>
### Slack 機器人範圍

Slack 的 API 提供[不同類型的存取權杖](https://api.slack.com/authentication/token-types)，每種類型都有各自的一組[權限範圍](https://api.slack.com/scopes)。Socialite 與下列兩種 Slack 存取權杖類型都相容：

<div class="content-list" markdown="1">

- 機器人（前置詞為 `xoxb-`）
- 使用者（前置詞為 `xoxp-`）

</div>

根據預設，`slack` 驅動程式會產生 `user` 權杖，而叫用該驅動程式的 `user` 方法會傳回使用者的詳細資料。

如果您的應用程式將傳送通知至由應用程式使用者所擁有的外部 Slack 工作區，機器人權杖主要就派得上用場。若要產生機器人權杖，請在將使用者重新導向至 Slack 進行身分驗證之前叫用 `asBotUser` 方法：

```php
return Socialite::driver('slack')
    ->asBotUser()
    ->setScopes(['chat:write', 'chat:write.public', 'chat:write.customize'])
    ->redirect();
```

此外，Slack 在身分驗證後將使用者重新導向回您的應用程式之後，您必須在叫用 `user` 方法之前先叫用 `asBotUser` 方法：

```php
$user = Socialite::driver('slack')->asBotUser()->user();
```

產生機器人權杖時，`user` 方法仍會傳回 `Laravel\Socialite\Two\User` 執行個體；不過，只有 `token` 屬性會被填入。此權杖可以儲存起來，以便[傳送通知至已驗證使用者的 Slack 工作區](/docs/{{version}}/notifications#notifying-external-slack-workspaces)。

<a name="optional-parameters"></a>
### 選擇性參數

許多 OAuth 服務提供者支援在重新導向請求上使用其他選擇性參數。若要將任何選擇性參數包含在請求中，請以關聯式陣列呼叫 `with` 方法：

```php
use Laravel\Socialite\Socialite;

return Socialite::driver('google')
    ->with(['hd' => 'example.com'])
    ->redirect();
```

> [!WARNING]
> 使用 `with` 方法時，請注意不要傳入任何保留關鍵字，例如 `state` 或 `response_type`。

<a name="retrieving-user-details"></a>
## 取得使用者詳細資料

在使用者被重新導向回應用程式的身分驗證回呼路由之後，您可以使用 Socialite 的 `user` 方法取得使用者的詳細資料。`user` 方法傳回的使用者物件提供各種屬性與方法，您可以用來將使用者的資訊儲存在自己的資料庫中。

視您進行身分驗證的 OAuth 服務提供者是支援 OAuth 1.0 還是 OAuth 2.0 而定，此物件上可能提供不同的屬性與方法：

```php
use Laravel\Socialite\Socialite;

Route::get('/auth/callback', function () {
    $user = Socialite::driver('github')->user();

    // OAuth 2.0 providers...
    $token = $user->token;
    $refreshToken = $user->refreshToken;
    $expiresIn = $user->expiresIn;

    // OAuth 1.0 providers...
    $token = $user->token;
    $tokenSecret = $user->tokenSecret;

    // All providers...
    $user->getId();
    $user->getNickname();
    $user->getName();
    $user->getEmail();
    $user->getAvatar();
});
```

<a name="retrieving-user-details-from-a-token-oauth2"></a>
#### 從權杖取得使用者詳細資料

如果您已經擁有某位使用者的有效存取權杖，您可以使用 Socialite 的 `userFromToken` 方法取得該使用者的詳細資料：

```php
use Laravel\Socialite\Socialite;

$user = Socialite::driver('github')->userFromToken($token);
```

如果您透過 iOS 應用程式使用 Facebook Limited Login，Facebook 會傳回 OIDC 權杖而非存取權杖。若要從 OIDC 權杖取得使用者詳細資料，請將用於啟動登入的 nonce 提供給 `userFromToken` 方法：

```php
$user = Socialite::driver('facebook')->userFromToken($token, $nonce);
```

<a name="stateless-authentication"></a>
#### 無狀態身分驗證

`stateless` 方法可用於停用工作階段狀態驗證。當您要在未使用以 Cookie 為基礎之工作階段的無狀態 API 中新增社群身分驗證時，這相當實用：

```php
use Laravel\Socialite\Socialite;

return Socialite::driver('google')->stateless()->user();
```

<a name="testing"></a>
## 測試

Laravel Socialite 提供了便利的方式，可在不向 OAuth 服務提供者發出實際請求的情況下測試 OAuth 身分驗證流程。`fake` 方法可讓您模擬 OAuth 服務提供者的行為，並定義應傳回的使用者資料。

<a name="faking-the-redirect"></a>
#### 模擬重新導向

若要測試您的應用程式是否正確地將使用者重新導向至 OAuth 服務提供者，您可以在向重新導向路由發出請求之前叫用 `fake` 方法。這會讓 Socialite 傳回重新導向至模擬授權 URL 的回應，而不是重新導向至實際的 OAuth 服務提供者：

```php
use Laravel\Socialite\Socialite;

test('user is redirected to github', function () {
    Socialite::fake('github');

    $response = $this->get('/auth/github/redirect');

    $response->assertRedirect();
});
```

<a name="faking-the-callback"></a>
#### 模擬回呼

若要測試應用程式的回呼路由，您可以叫用 `fake` 方法，並提供當應用程式向服務提供者請求使用者詳細資料時應傳回的 `User` 執行個體。`User` 執行個體可以使用 `fake` 方法建立：

```php
use Laravel\Socialite\Socialite;
use Laravel\Socialite\Two\User;

test('user can login with github', function () {
    Socialite::fake('github', User::fake([
        'id' => 'github-123',
        'name' => 'Jason Beggs',
        'email' => 'jason@example.com',
    ]));

    $response = $this->get('/auth/github/callback');

    $response->assertRedirect('/dashboard');

    $this->assertDatabaseHas('users', [
        'name' => 'Jason Beggs',
        'email' => 'jason@example.com',
        'github_id' => 'github-123',
    ]);
});
```

根據預設，`User` 執行個體會包含模擬的 OAuth 權杖值。如有需要，您可以將其他屬性傳遞給 `fake` 方法來覆寫這些值：

```php
$fakeUser = User::fake([
    'id' => 'github-123',
    'name' => 'Jason Beggs',
    'email' => 'jason@example.com',
    'token' => 'fake-token',
    'refreshToken' => 'fake-refresh-token',
    'expiresIn' => 3600,
    'approvedScopes' => ['read', 'write'],
]);
```

OAuth 1 的使用者可以使用 `Laravel\Socialite\One\User` 類別來模擬。
