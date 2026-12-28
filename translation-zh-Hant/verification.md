# 電子郵件驗證

- [簡介](#introduction)
    - [模型準備](#model-preparation)
    - [資料庫準備](#database-preparation)
- [路由](#verification-routing)
    - [電子郵件驗證通知](#the-email-verification-notice)
    - [電子郵件驗證處理常式](#the-email-verification-handler)
    - [重新傳送驗證電子郵件](#resending-the-verification-email)
    - [保護路由](#protecting-routes)
- [自訂](#customization)
- [事件](#events)

<a name="introduction"></a>
## 簡介

許多網頁應用程式會要求使用者先驗證其電子郵件地址，才能使用應用程式。與其讓您為自己建立的每個應用程式重新手動實作這項功能，Laravel 提供了便利的內建服務來傳送與驗證電子郵件驗證請求。

> [!NOTE]
> 想要快速開始嗎？在全新的 Laravel 應用程式中安裝其中一個 [Laravel 應用程式入門套件](/docs/{{version}}/starter-kits)。入門套件會負責為您的整個身分驗證系統搭建骨架，包括電子郵件驗證支援。

<a name="model-preparation"></a>
### 模型準備

開始之前，請確認您的 `App\Models\User` 模型實作 `Illuminate\Contracts\Auth\MustVerifyEmail` 契約：

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable implements MustVerifyEmail
{
    use Notifiable;

    // ...
}
```

一旦將此介面新增至您的模型，新註冊的使用者將會自動收到一封包含電子郵件驗證連結的電子郵件。這個過程會無縫地進行，因為 Laravel 會自動為 `Illuminate\Auth\Events\Registered` 事件註冊 `Illuminate\Auth\Listeners\SendEmailVerificationNotification` [監聽器](/docs/{{version}}/events)。

如果您是在應用程式中手動實作註冊，而不是使用[入門套件](/docs/{{version}}/starter-kits)，您應確保在使用者成功註冊後派送 `Illuminate\Auth\Events\Registered` 事件：

```php
use Illuminate\Auth\Events\Registered;

event(new Registered($user));
```

<a name="database-preparation"></a>
### 資料庫準備

接下來，您的 `users` 資料表必須包含 `email_verified_at` 欄位，用來儲存使用者電子郵件地址驗證的日期與時間。通常，這會包含在 Laravel 預設的 `0001_01_01_000000_create_users_table.php` 資料庫遷移中。

<a name="verification-routing"></a>
## 路由

若要正確實作電子郵件驗證，需要定義三個路由。首先，需要一個路由來向使用者顯示通知，告知他們應點擊 Laravel 在註冊後傳送給他們的驗證電子郵件中的電子郵件驗證連結。

其次，需要一個路由來處理當使用者點擊電子郵件中的電子郵件驗證連結時所產生的請求。

第三，如果使用者不小心遺失第一個驗證連結，需要一個路由來重新傳送驗證連結。

<a name="the-email-verification-notice"></a>
### 電子郵件驗證通知

如前所述，應定義一個路由，傳回一個指示使用者點擊 Laravel 在註冊後以電子郵件寄送給他們的電子郵件驗證連結的視圖。當使用者尚未驗證其電子郵件地址就嘗試存取應用程式的其他部分時，將會向他們顯示此視圖。請記住，只要您的 `App\Models\User` 模型實作 `MustVerifyEmail` 介面，該連結就會自動以電子郵件寄送給使用者：

```php
Route::get('/email/verify', function () {
    return view('auth.verify-email');
})->middleware('auth')->name('verification.notice');
```

傳回電子郵件驗證通知的路由應命名為 `verification.notice`。將這個確切的名稱指派給此路由很重要，因為 [隨附於 Laravel](#protecting-routes) 的 `verified` 中介層會在使用者尚未驗證其電子郵件地址時，自動重新導向至此路由名稱。

> [!NOTE]
> 手動實作電子郵件驗證時，您必須自行定義驗證通知視圖的內容。如果您想要包含所有必要身分驗證與驗證視圖的骨架，請查看 [Laravel 應用程式入門套件](/docs/{{version}}/starter-kits)。

<a name="the-email-verification-handler"></a>
### 電子郵件驗證處理常式

接下來，我們需要定義一個路由來處理當使用者點擊以電子郵件寄送給他們的電子郵件驗證連結時所產生的請求。此路由應命名為 `verification.verify`，並指派 `auth` 與 `signed` 中介層：

```php
use Illuminate\Foundation\Auth\EmailVerificationRequest;

Route::get('/email/verify/{id}/{hash}', function (EmailVerificationRequest $request) {
    $request->fulfill();

    return redirect('/home');
})->middleware(['auth', 'signed'])->name('verification.verify');
```

繼續之前，讓我們仔細看這個路由。首先，您會注意到我們使用 `EmailVerificationRequest` 請求類型，而不是典型的 `Illuminate\Http\Request` 執行個體。`EmailVerificationRequest` 是 Laravel 隨附的[表單請求](/docs/{{version}}/validation#form-request-validation)。此請求會自動處理請求中 `id` 與 `hash` 參數的驗證。

接下來，我們可以直接在請求上呼叫 `fulfill` 方法。此方法會在已驗證的使用者上呼叫 `markEmailAsVerified` 方法，並派送 `Illuminate\Auth\Events\Verified` 事件。`markEmailAsVerified` 方法可透過 `Illuminate\Foundation\Auth\User` 基底類別提供給預設的 `App\Models\User` 模型使用。一旦使用者的電子郵件地址完成驗證，您就可以將他們重新導向到任何您想要的地方。

<a name="resending-the-verification-email"></a>
### 重新傳送驗證電子郵件

有時使用者可能會遺失或不小心刪除電子郵件地址驗證郵件。為了因應這種情況，您可能希望定義一個路由，讓使用者請求重新傳送驗證郵件。接著，您可以透過在[驗證通知視圖](#the-email-verification-notice)中放置一個簡單的表單提交按鈕，向此路由提出請求：

```php
use Illuminate\Http\Request;

Route::post('/email/verification-notification', function (Request $request) {
    $request->user()->sendEmailVerificationNotification();

    return back()->with('message', 'Verification link sent!');
})->middleware(['auth', 'throttle:6,1'])->name('verification.send');
```

<a name="protecting-routes"></a>
### 保護路由

[路由中介層](/docs/{{version}}/middleware)可用來僅允許已驗證的使用者存取指定的路由。Laravel 包含一個 `verified` [中介層別名](/docs/{{version}}/middleware#middleware-aliases)，它是 `Illuminate\Auth\Middleware\EnsureEmailIsVerified` 中介層類別的別名。由於此別名已由 Laravel 自動註冊，您只需要將 `verified` 中介層附加到路由定義即可。通常，此中介層會與 `auth` 中介層搭配使用：

```php
Route::get('/profile', function () {
    // Only verified users may access this route...
})->middleware(['auth', 'verified']);
```

如果未驗證的使用者嘗試存取已指派此中介層的路由，他們將會自動重新導向至 `verification.notice` [具名路由](/docs/{{version}}/routing#named-routes)。

<a name="customization"></a>
## 自訂

<a name="verification-email-customization"></a>
#### 驗證電子郵件自訂

雖然預設的電子郵件驗證通知應能滿足大多數應用程式的需求，但 Laravel 可讓您自訂電子郵件驗證郵件訊息的建構方式。

若要開始，請將閉包傳遞給 `Illuminate\Auth\Notifications\VerifyEmail` 通知提供的 `toMailUsing` 方法。該閉包會收到正在接收通知的可通知模型執行個體，以及使用者必須造訪以驗證其電子郵件地址的已簽章電子郵件驗證 URL。該閉包應傳回 `Illuminate\Notifications\Messages\MailMessage` 的執行個體。通常，您應從應用程式的 `AppServiceProvider` 類別的 `boot` 方法呼叫 `toMailUsing` 方法：

```php
use Illuminate\Auth\Notifications\VerifyEmail;
use Illuminate\Notifications\Messages\MailMessage;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    // ...

    VerifyEmail::toMailUsing(function (object $notifiable, string $url) {
        return (new MailMessage)
            ->subject('Verify Email Address')
            ->line('Click the button below to verify your email address.')
            ->action('Verify Email Address', $url);
    });
}
```

> [!NOTE]
> 若要深入了解郵件通知，請參閱[郵件通知說明文件](/docs/{{version}}/notifications#mail-notifications)。

<a name="events"></a>
## 事件

使用 [Laravel 應用程式入門套件](/docs/{{version}}/starter-kits)時，Laravel 會在電子郵件驗證過程中派送 `Illuminate\Auth\Events\Verified` [事件](/docs/{{version}}/events)。如果您要為應用程式手動處理電子郵件驗證，您可能希望在驗證完成後手動派送這些事件。
