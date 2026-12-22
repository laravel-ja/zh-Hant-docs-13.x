# 雜湊

- [簡介](#introduction)
- [設定](#configuration)
- [基本用法](#basic-usage)
    - [雜湊密碼](#hashing-passwords)
    - [驗證密碼是否符合雜湊](#verifying-that-a-password-matches-a-hash)
    - [判斷密碼是否需要重新雜湊](#determining-if-a-password-needs-to-be-rehashed)
- [雜湊演算法驗證](#hash-algorithm-verification)

<a name="introduction"></a>
## 簡介

Laravel 的 `Hash` [門面](/docs/{{version}}/facades) 提供安全的 Bcrypt 與 Argon2 雜湊，用於儲存使用者的密碼。如果您使用其中一個 [Laravel 應用程式入門套件](/docs/{{version}}/starter-kits)，註冊與身分驗證預設會使用 Bcrypt。

Bcrypt 是雜湊密碼的絕佳選擇，因為它的「工作因子」可以調整，這意味著隨著硬體效能的提升，產生雜湊所需的時間也能隨之增加。雜湊密碼時，慢一點是好事。演算法雜湊密碼所需的時間越長，惡意使用者花費在產生「彩虹表」的時間就越長；所謂彩虹表，是所有可能字串雜湊值的集合，這些雜湊值可能被用於對應用程式進行暴力破解攻擊。

<a name="configuration"></a>
## 設定

根據預設，Laravel 在雜湊資料時會使用 `bcrypt` 雜湊驅動程式。不過，還支援其他數種雜湊驅動程式，包括 [argon](https://en.wikipedia.org/wiki/Argon2) 與 [argon2id](https://en.wikipedia.org/wiki/Argon2)。

您可以使用 `HASH_DRIVER` 環境變數來指定應用程式的雜湊驅動程式。但是，如果您想要自訂 Laravel 所有的雜湊驅動程式選項，您應該使用 `config:publish` Artisan 指令來發佈完整的 `hashing` 設定檔：

```shell
php artisan config:publish hashing
```

<a name="basic-usage"></a>
## 基本用法

<a name="hashing-passwords"></a>
### 雜湊密碼

您可以呼叫 `Hash` 門面上的 `make` 方法來雜湊密碼：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;

class PasswordController extends Controller
{
    /**
     * Update the password for the user.
     */
    public function update(Request $request): RedirectResponse
    {
        // Validate the new password length...

        $request->user()->fill([
            'password' => Hash::make($request->newPassword)
        ])->save();

        return redirect('/profile');
    }
}
```

<a name="adjusting-the-bcrypt-work-factor"></a>
#### 調整 Bcrypt 工作因子

如果您使用 Bcrypt 演算法，`make` 方法可讓您使用 `rounds` 選項來管理演算法的工作因子；不過，Laravel 所管理的預設工作因子對大多數應用程式而言是可接受的：

```php
$hashed = Hash::make('password', [
    'rounds' => 12,
]);
```

<a name="adjusting-the-argon2-work-factor"></a>
#### 調整 Argon2 工作因子

如果您使用 Argon2 演算法，`make` 方法可讓您使用 `memory`、`time` 與 `threads` 選項來管理演算法的工作因子；不過，Laravel 所管理的預設值對大多數應用程式而言是可接受的：

```php
$hashed = Hash::make('password', [
    'memory' => 1024,
    'time' => 2,
    'threads' => 2,
]);
```

> [!NOTE]
> 如需這些選項的詳細資訊，請參閱 [PHP 官方有關 Argon 雜湊的說明文件](https://secure.php.net/manual/en/function.password-hash.php)。

<a name="verifying-that-a-password-matches-a-hash"></a>
### 驗證密碼是否符合雜湊

`Hash` 門面提供的 `check` 方法可讓您驗證指定的純文字字串是否對應到指定的雜湊：

```php
if (Hash::check('plain-text', $hashedPassword)) {
    // The passwords match...
}
```

<a name="determining-if-a-password-needs-to-be-rehashed"></a>
### 判斷密碼是否需要重新雜湊

`Hash` 門面提供的 `needsRehash` 方法可讓您判斷自密碼雜湊以來，雜湊器所使用的工作因子是否已變更。部分應用程式會選擇在應用程式的身分驗證程序中執行這項檢查：

```php
if (Hash::needsRehash($hashed)) {
    $hashed = Hash::make('plain-text');
}
```

<a name="hash-algorithm-verification"></a>
## 雜湊演算法驗證

為了防止雜湊演算法遭到操弄，Laravel 的 `Hash::check` 方法會先驗證指定的雜湊是否使用應用程式所選的雜湊演算法產生。如果演算法不同，將會擲出 `RuntimeException` 例外。

這是大多數應用程式的預期行為，因為這些應用程式通常不預期雜湊演算法會變更，而不同的演算法可能表示遭到惡意攻擊。不過，如果您需要在應用程式中支援多種雜湊演算法，例如從一種演算法遷移至另一種演算法時，您可以將 `HASH_VERIFY` 環境變數設為 `false` 來停用雜湊演算法驗證：

```ini
HASH_VERIFY=false
```
