# 重設密碼

- [簡介](#introduction)
    - [設定](#configuration)
    - [驅動程式先決條件](#driver-prerequisites)
    - [模型準備](#model-preparation)
    - [設定受信任的主機](#configuring-trusted-hosts)
- [路由](#routing)
    - [請求密碼重設連結](#requesting-the-password-reset-link)
    - [重設密碼](#resetting-the-password)
- [刪除過期的權杖](#deleting-expired-tokens)
- [自訂](#password-customization)

<a name="introduction"></a>
## 簡介

大多數網頁應用程式都會提供讓使用者重設其忘記的密碼的方式。Laravel 不必讓您為自己建立的每個應用程式手動重新實作這項功能，而是提供便利的服務來傳送密碼重設連結，並安全地重設密碼。

> [!NOTE]
> 想要快速開始嗎？在全新的 Laravel 應用程式中安裝 Laravel [應用程式入門套件](/docs/{{version}}/starter-kits)。Laravel 的入門套件會負責為您的整個身分驗證系統搭建骨架，包括重設忘記的密碼。

<a name="configuration"></a>
### 設定

應用程式的密碼重設設定檔儲存在 `config/auth.php`。請務必檢閱此檔案中可用的選項。根據預設，Laravel 已設定為使用 `database` 密碼重設驅動程式。

密碼重設的 `driver` 設定選項定義密碼重設資料將儲存在何處。Laravel 包含兩個驅動程式：

<div class="content-list" markdown="1">

- `database` - 密碼重設資料儲存在關聯式資料庫中。
- `cache` - 密碼重設資料儲存在您其中一個以快取為基礎的存放區中。

</div>

<a name="driver-prerequisites"></a>
### 驅動程式先決條件

<a name="database"></a>
#### 資料庫

使用預設的 `database` 驅動程式時，必須建立一個資料表來儲存應用程式的密碼重設權杖。通常，這會包含在 Laravel 預設的 `0001_01_01_000000_create_users_table.php` 資料庫遷移中。

<a name="cache"></a>
#### 快取

另外還有一個快取驅動程式可用來處理密碼重設，它不需要專用的資料庫資料表。項目會以使用者電子郵件地址的 SHA-256 雜湊作為索引鍵：

```php
'passwords' => [
    'users' => [
        'driver' => 'cache',
        'provider' => 'users',
        'store' => 'passwords', // Optional...
        'expire' => 60,
        'throttle' => 60,
    ],
],
```

為了防止呼叫 `artisan cache:clear` 時清除您的密碼重設資料，您可以選擇使用 `store` 設定索引鍵來指定一個獨立的快取存放區。該值應對應到您在 `config/cache.php` 設定檔中設定的存放區。

<a name="model-preparation"></a>
### 模型準備

在使用 Laravel 的密碼重設功能之前，應用程式的 `App\Models\User` 模型必須使用 `Illuminate\Notifications\Notifiable` trait。通常，全新 Laravel 應用程式所建立的預設 `App\Models\User` 模型已包含此 trait。

接下來，請確認您的 `App\Models\User` 模型實作了 `Illuminate\Contracts\Auth\CanResetPassword` 契約。框架隨附的 `App\Models\User` 模型已實作此介面，並使用 `Illuminate\Auth\Passwords\CanResetPassword` trait 來包含實作該介面所需的方法。

<a name="configuring-trusted-hosts"></a>
### 設定受信任的主機

根據預設，無論 HTTP 請求的 `Host` 標頭內容為何，Laravel 都會回應它收到的所有請求。此外，`Host` 標頭的值會在網頁請求期間產生應用程式的絕對 URL 時使用。

通常，您應該設定您的網頁伺服器（例如 Nginx 或 Apache），僅將符合指定主機名稱的請求傳送到您的應用程式。然而，如果您無法直接自訂網頁伺服器，並需要指示 Laravel 僅回應特定主機名稱，您可以透過在應用程式的 `bootstrap/app.php` 檔案中使用 `trustHosts` 中介層方法來達成。當您的應用程式提供密碼重設功能時，這點特別重要。

若要深入了解此中介層方法，請參閱 [TrustHosts 中介層說明文件](/docs/{{version}}/requests#configuring-trusted-hosts)。

<a name="routing"></a>
## 路由

為了正確實作支援使用者重設密碼的功能，我們需要定義數個路由。首先，我們需要一對路由來處理允許使用者透過其電子郵件地址請求密碼重設連結。其次，我們需要一對路由來處理在使用者造訪寄送給他們的密碼重設連結並完成密碼重設表單後，實際重設密碼的動作。

<a name="requesting-the-password-reset-link"></a>
### 請求密碼重設連結

<a name="the-password-reset-link-request-form"></a>
#### 密碼重設連結請求表單

首先，我們將定義請求密碼重設連結所需的路由。若要開始，我們將定義一個路由，傳回包含密碼重設連結請求表單的視圖：

```php
Route::get('/forgot-password', function () {
    return view('auth.forgot-password');
})->middleware('guest')->name('password.request');
```

此路由傳回的視圖應包含一個具有 `email` 欄位的表單，讓使用者可以為指定的電子郵件地址請求密碼重設連結。

<a name="password-reset-link-handling-the-form-submission"></a>
#### 處理表單提交

接下來，我們將定義一個路由來處理來自「忘記密碼」視圖的表單提交請求。此路由將負責驗證電子郵件地址，並將密碼重設請求傳送給對應的使用者：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Password;

Route::post('/forgot-password', function (Request $request) {
    $request->validate(['email' => 'required|email']);

    $status = Password::sendResetLink(
        $request->only('email')
    );

    return $status === Password::ResetLinkSent
        ? back()->with(['status' => __($status)])
        : back()->withErrors(['email' => __($status)]);
})->middleware('guest')->name('password.email');
```

在繼續之前，讓我們更詳細地檢視此路由。首先，會驗證請求的 `email` 屬性。接下來，我們將使用 Laravel 內建的「密碼代理程式」（透過 `Password` 門面）傳送密碼重設連結給使用者。密碼代理程式會負責依指定欄位（在此情況下為電子郵件地址）取得使用者，並透過 Laravel 內建的[通知系統](/docs/{{version}}/notifications)傳送密碼重設連結給使用者。

`sendResetLink` 方法會傳回一個「狀態」代稱（slug）。此狀態可以使用 Laravel 的[在地化](/docs/{{version}}/localization)輔助函式進行翻譯，以便向使用者顯示關於其請求狀態的對使用者友善的訊息。密碼重設狀態的翻譯取決於應用程式的 `lang/{lang}/passwords.php` 語言檔案。每個可能的狀態代稱值，在 `passwords` 語言檔案中都有一個對應的項目。

> [!NOTE]
> 根據預設，Laravel 應用程式骨架不包含 `lang` 目錄。如果您想要自訂 Laravel 的語言檔案，您可以透過 `lang:publish` Artisan 指令發佈它們。

您可能會想知道，在呼叫 `Password` 門面的 `sendResetLink` 方法時，Laravel 如何知道要從應用程式的資料庫取得使用者記錄。Laravel 密碼代理程式會利用您身分驗證系統的「使用者服務提供者」來取得資料庫記錄。密碼代理程式所使用的使用者服務提供者，設定在 `config/auth.php` 設定檔的 `passwords` 設定陣列中。若要深入了解如何撰寫自訂使用者服務提供者，請參閱[身分驗證說明文件](/docs/{{version}}/authentication#adding-custom-user-providers)。

> [!NOTE]
> 當您手動實作密碼重設時，您必須自行定義視圖與路由的內容。如果您想要包含所有必要身分驗證與驗證邏輯的骨架，請查看 [Laravel 應用程式入門套件](/docs/{{version}}/starter-kits)。

<a name="resetting-the-password"></a>
### 重設密碼

<a name="the-password-reset-form"></a>
#### 密碼重設表單

接下來，我們將定義必要的路由，以便在使用者點擊寄送給他們的密碼重設連結並提供新密碼後，實際重設密碼。首先，讓我們定義一個路由，顯示當使用者點擊重設密碼連結時所顯示的重設密碼表單。此路由將接收一個 `token` 參數，我們稍後將使用它來驗證密碼重設請求：

```php
Route::get('/reset-password/{token}', function (string $token) {
    return view('auth.reset-password', ['token' => $token]);
})->middleware('guest')->name('password.reset');
```

此路由傳回的視圖應顯示一個包含 `email` 欄位、`password` 欄位、`password_confirmation` 欄位以及隱藏 `token` 欄位的表單，該隱藏欄位應包含我們路由所接收的密鑰 `$token` 值。

<a name="password-reset-handling-the-form-submission"></a>
#### 處理表單提交

當然，我們需要定義一個路由來實際處理密碼重設表單的提交。此路由將負責驗證傳入的請求，並更新資料庫中使用者的密碼：

```php
use App\Models\User;
use Illuminate\Auth\Events\PasswordReset;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Password;
use Illuminate\Support\Str;

Route::post('/reset-password', function (Request $request) {
    $request->validate([
        'token' => 'required',
        'email' => 'required|email',
        'password' => 'required|min:8|confirmed',
    ]);

    $status = Password::reset(
        $request->only('email', 'password', 'password_confirmation', 'token'),
        function (User $user, string $password) {
            $user->forceFill([
                'password' => Hash::make($password)
            ])->setRememberToken(Str::random(60));

            $user->save();

            event(new PasswordReset($user));
        }
    );

    return $status === Password::PasswordReset
        ? redirect()->route('login')->with('status', __($status))
        : back()->withErrors(['email' => [__($status)]]);
})->middleware('guest')->name('password.update');
```

在繼續之前，讓我們更詳細地檢視此路由。首先，會驗證請求的 `token`、`email` 與 `password` 屬性。接下來，我們將使用 Laravel 內建的「密碼代理程式」（透過 `Password` 門面）來驗證密碼重設請求的認證資料。

如果提供給密碼代理程式的權杖、電子郵件地址與密碼有效，則傳遞給 `reset` 方法的閉包將會被叫用。在此閉包中，它會接收使用者執行個體以及提供給密碼重設表單的純文字密碼，我們可以在其中更新資料庫中使用者的密碼。

`reset` 方法會傳回一個「狀態」代稱（slug）。此狀態可以使用 Laravel 的[在地化](/docs/{{version}}/localization)輔助函式進行翻譯，以便向使用者顯示關於其請求狀態的對使用者友善的訊息。密碼重設狀態的翻譯取決於應用程式的 `lang/{lang}/passwords.php` 語言檔案。每個可能的狀態代稱值，在 `passwords` 語言檔案中都有一個對應的項目。如果您的應用程式不包含 `lang` 目錄，您可以使用 `lang:publish` Artisan 指令建立它。

在繼續之前，您可能會想知道，在呼叫 `Password` 門面的 `reset` 方法時，Laravel 如何知道要從應用程式的資料庫取得使用者記錄。Laravel 密碼代理程式會利用您身分驗證系統的「使用者服務提供者」來取得資料庫記錄。密碼代理程式所使用的使用者服務提供者，設定在 `config/auth.php` 設定檔的 `passwords` 設定陣列中。若要深入了解如何撰寫自訂使用者服務提供者，請參閱[身分驗證說明文件](/docs/{{version}}/authentication#adding-custom-user-providers)。

<a name="deleting-expired-tokens"></a>
## 刪除過期的權杖

如果您使用 `database` 驅動程式，已過期的密碼重設權杖仍會存在於您的資料庫中。不過，您可以使用 `auth:clear-resets` Artisan 指令輕鬆刪除這些記錄：

```shell
php artisan auth:clear-resets
```

如果您想要自動化此程序，可以考慮將指令新增至應用程式的[排程器](/docs/{{version}}/scheduling)：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('auth:clear-resets')->everyFifteenMinutes();
```

<a name="password-customization"></a>
## 自訂

<a name="reset-link-customization"></a>
#### 自訂重設連結

您可以使用 `ResetPassword` 通知類別提供的 `createUrlUsing` 方法自訂密碼重設連結 URL。此方法接受一個閉包，該閉包會接收即將收到通知的使用者執行個體以及密碼重設連結權杖。通常，您應該從應用程式 `AppServiceProvider` 的 `boot` 方法呼叫此方法：

```php
use App\Models\User;
use Illuminate\Auth\Notifications\ResetPassword;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    ResetPassword::createUrlUsing(function (User $user, string $token) {
        return 'https://example.com/reset-password?token='.$token;
    });
}
```

<a name="reset-email-customization"></a>
#### 自訂重設電子郵件

您可以輕鬆修改用於傳送密碼重設連結給使用者的通知類別。若要開始，請覆寫 `App\Models\User` 模型上的 `sendPasswordResetNotification` 方法。在此方法中，您可以使用任何自己建立的[通知類別](/docs/{{version}}/notifications)來傳送通知。密碼重設 `$token` 是此方法接收的第一個引數。您可以使用此 `$token` 建構您選擇的密碼重設 URL，並將您的通知傳送給使用者：

```php
use App\Notifications\ResetPasswordNotification;

/**
 * Send a password reset notification to the user.
 *
 * @param  string  $token
 */
public function sendPasswordResetNotification($token): void
{
    $url = 'https://example.com/reset-password?token='.$token;

    $this->notify(new ResetPasswordNotification($url));
}
```
