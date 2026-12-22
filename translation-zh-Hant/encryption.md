# 加密

- [簡介](#introduction)
- [設定](#configuration)
    - [優雅輪替加密金鑰](#gracefully-rotating-encryption-keys)
- [使用加密器](#using-the-encrypter)

<a name="introduction"></a>
## 簡介

Laravel 的加密服務提供簡單、便利的介面，可透過 OpenSSL 使用 AES-256 與 AES-128 加密來加密與解密文字。Laravel 所有加密後的值都會使用訊息驗證碼（MAC）加以簽章，因此一旦加密，其底層的值就無法被修改或竄改。

<a name="configuration"></a>
## 設定

在使用 Laravel 的加密器之前，您必須在 `config/app.php` 設定檔中設定 `key` 設定選項。此設定值由 `APP_KEY` 環境變數決定。您應該使用 `php artisan key:generate` 指令來產生此變數的值，因為 `key:generate` 指令會使用 PHP 的安全隨機位元組產生器，為您的應用程式建立密碼學上安全的金鑰。通常，`APP_KEY` 環境變數的值會在 [Laravel 的安裝](/docs/{{version}}/installation) 期間為您產生。

<a name="gracefully-rotating-encryption-keys"></a>
### 優雅輪替加密金鑰

如果您變更應用程式的加密金鑰，所有已驗證的使用者工作階段都會被登出您的應用程式。這是因為每個 Cookie（包括工作階段 Cookie）都會由 Laravel 加密。此外，您將無法再解密任何使用先前加密金鑰加密的資料。

為了減輕這個問題，Laravel 可讓您在應用程式的 `APP_PREVIOUS_KEYS` 環境變數中列出先前的加密金鑰。此變數可包含以逗號分隔的所有先前加密金鑰清單：

```ini
APP_KEY="base64:J63qRTDLub5NuZvP+kb8YIorGS6qFYHKVo6u7179stY="
APP_PREVIOUS_KEYS="base64:2nLsGFGzyoae2ax3EF2Lyq/hH6QghBGLIq5uL+Gp8/w="
```

當您設定此環境變數時，Laravel 在加密值時一律會使用「目前」的加密金鑰。不過，在解密值時，Laravel 會先嘗試目前的金鑰；如果使用目前的金鑰解密失敗，Laravel 會嘗試所有先前的金鑰，直到其中一個金鑰能成功解密該值為止。

這種優雅解密的做法可讓使用者不受干擾地繼續使用您的應用程式，即使您的加密金鑰已經輪替。

<a name="using-the-encrypter"></a>
## 使用加密器

<a name="encrypting-a-value"></a>
#### 加密值

您可以使用 `Crypt` 門面提供的 `encryptString` 方法來加密值。所有加密後的值都是使用 OpenSSL 與 AES-256-CBC 加密演算法加密。此外，所有加密後的值都會以訊息驗證碼（MAC）簽章。內建的訊息驗證碼將防止任何遭到惡意使用者竄改的值被解密：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Crypt;

class DigitalOceanTokenController extends Controller
{
    /**
     * Store a DigitalOcean API token for the user.
     */
    public function store(Request $request): RedirectResponse
    {
        $request->user()->fill([
            'token' => Crypt::encryptString($request->token),
        ])->save();

        return redirect('/secrets');
    }
}
```

<a name="decrypting-a-value"></a>
#### 解密值

您可以使用 `Crypt` 門面提供的 `decryptString` 方法來解密值。如果值無法正確解密，例如當訊息驗證碼無效時，將會擲出 `Illuminate\Contracts\Encryption\DecryptException`：

```php
use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Support\Facades\Crypt;

try {
    $decrypted = Crypt::decryptString($encryptedValue);
} catch (DecryptException $e) {
    // ...
}
```
