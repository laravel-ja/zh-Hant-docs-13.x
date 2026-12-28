# 廣播

- [簡介](#introduction)
- [快速入門](#quickstart)
- [伺服器端安裝](#server-side-installation)
    - [Reverb](#reverb)
    - [Pusher Channels](#pusher-channels)
    - [Ably](#ably)
    - [Mercure](#mercure)
- [用戶端安裝](#client-side-installation)
    - [Reverb](#client-reverb)
    - [Pusher Channels](#client-pusher-channels)
    - [Ably](#client-ably)
    - [Mercure](#client-mercure)
- [概念概覽](#concept-overview)
    - [使用範例應用程式](#using-example-application)
- [定義廣播事件](#defining-broadcast-events)
    - [廣播名稱](#broadcast-name)
    - [廣播資料](#broadcast-data)
    - [廣播佇列](#broadcast-queue)
    - [廣播條件](#broadcast-conditions)
    - [廣播與資料庫交易](#broadcasting-and-database-transactions)
- [頻道授權](#authorizing-channels)
    - [定義授權回呼](#defining-authorization-callbacks)
    - [定義頻道類別](#defining-channel-classes)
- [廣播事件](#broadcasting-events)
    - [僅向其他人](#only-to-others)
    - [自訂連線](#customizing-the-connection)
    - [匿名事件](#anonymous-events)
    - [廣播救援](#rescuing-broadcasts)
- [接收廣播](#receiving-broadcasts)
    - [監聽事件](#listening-for-events)
    - [離開頻道](#leaving-a-channel)
    - [命名空間](#namespaces)
    - [使用 React、Vue 或 Svelte](#using-react-or-vue)
- [在場頻道](#presence-channels)
    - [在場頻道授權](#authorizing-presence-channels)
    - [加入在場頻道](#joining-presence-channels)
    - [向在場頻道廣播](#broadcasting-to-presence-channels)
- [加密私人頻道](#encrypted-private-channels)
- [模型廣播](#model-broadcasting)
    - [模型廣播慣例](#model-broadcasting-conventions)
    - [監聽模型廣播](#listening-for-model-broadcasts)
- [用戶端事件](#client-events)
- [通知](#notifications)

<a name="introduction"></a>
## 簡介

在許多現代 Web 應用程式中，WebSocket 用於實作即時、持續更新的使用者介面。當伺服器上的某些資料更新時，通常會透過 WebSocket 連線傳送訊息交由用戶端處理。相較於不斷輪詢應用程式伺服器以取得應反映在 UI 中的資料變更，WebSocket 提供了更有效率的替代方案。

例如，假設您的應用程式能將使用者的資料匯出為 CSV 檔案並透過電子郵件寄送給他們。然而，建立此 CSV 檔案需要數分鐘，因此您選擇在[佇列任務](/docs/{{version}}/queues)中建立並寄送 CSV。當 CSV 已建立並寄送給使用者後，我們可以使用事件廣播來派送 `App\Events\UserDataExported` 事件，並由我們應用程式的 JavaScript 接收。一旦收到事件，我們就可以向使用者顯示訊息，告知他們的 CSV 已透過電子郵件寄送給他們，而他們完全不需要重新整理頁面。

為了協助您建置這類功能，Laravel 讓您可以輕鬆地透過 WebSocket 連線「廣播」伺服器端的 Laravel [事件](/docs/{{version}}/events)。廣播 Laravel 事件可讓您在伺服器端的 Laravel 應用程式與用戶端的 JavaScript 應用程式之間共用相同的事件名稱與資料。

廣播背後的核心概念很簡單：用戶端在前端連線至具名頻道，而您的 Laravel 應用程式在後端將事件廣播至這些頻道。這些事件可以包含您希望提供給前端的任何額外資料。

<a name="supported-drivers"></a>
#### 支援的驅動程式

依預設，Laravel 內含四個伺服器端廣播驅動程式供您選擇：[Laravel Reverb](https://reverb.laravel.com)、[Pusher Channels](https://pusher.com/channels)、[Ably](https://ably.com) 與 [Mercure](https://mercure.rocks)。

> [!NOTE]
> 在深入事件廣播之前，請確保您已閱讀 Laravel 關於[事件與監聽器](/docs/{{version}}/events)的說明文件。

<a name="quickstart"></a>
## 快速入門

依預設，新的 Laravel 應用程式不會啟用廣播。您可以使用 `install:broadcasting` Artisan 指令來啟用廣播：

```shell
php artisan install:broadcasting
```

`install:broadcasting` 指令會提示您選擇要使用的事件廣播服務。此外，它會建立 `config/broadcasting.php` 設定檔以及 `routes/channels.php` 檔案，您可以在該檔案中註冊應用程式的廣播授權路由與回呼。

Laravel 內建支援數個廣播驅動程式：[Laravel Reverb](/docs/{{version}}/reverb)、[Pusher Channels](https://pusher.com/channels)、[Ably](https://ably.com)、[Mercure](https://mercure.rocks)，以及供本機開發與偵錯使用的 `log` 驅動程式。此外，還內含一個 `null` 驅動程式，可讓您在測試期間停用廣播。`config/broadcasting.php` 設定檔中為這些驅動程式各自包含了設定範例。

應用程式的所有事件廣播設定都儲存在 `config/broadcasting.php` 設定檔中。如果應用程式中不存在此檔案，請不用擔心；執行 `install:broadcasting` Artisan 指令時就會建立它。

<a name="quickstart-next-steps"></a>
#### 後續步驟

啟用事件廣播後，您就可以進一步了解[定義廣播事件](#defining-broadcast-events)與[監聽事件](#listening-for-events)。如果您使用 Laravel 的 React、Vue 或 Svelte [入門套件](/docs/{{version}}/starter-kits)，您可以使用 Echo 的 [useEcho hook](#using-react-or-vue) 來監聽事件。

> [!NOTE]
> 在廣播任何事件之前，您應該先設定並執行[佇列工作者](/docs/{{version}}/queues)。所有事件廣播都是透過佇列任務完成，這樣您的應用程式回應時間就不會因為正在廣播事件而受到嚴重影響。Mercure 驅動程式是例外，因為它依預設會[同步廣播事件](#mercure-synchronous-broadcasting)。

<a name="server-side-installation"></a>
## 伺服器端安裝

若要開始使用 Laravel 的事件廣播，我們需要在 Laravel 應用程式內進行一些設定，並安裝幾個套件。

事件廣播是由伺服器端廣播驅動程式完成，該驅動程式會廣播您的 Laravel 事件，以便 Laravel Echo（一個 JavaScript 程式庫）能在瀏覽器用戶端中接收它們。請不用擔心，我們會逐步說明安裝程序的每個部分。

<a name="reverb"></a>
### Reverb

若要以 Reverb 作為事件廣播器並快速啟用 Laravel 廣播功能的支援，請使用 `--reverb` 選項叫用 `install:broadcasting` Artisan 指令。此 Artisan 指令會安裝 Reverb 所需的 Composer 與 NPM 套件，並以適當的變數更新應用程式的 `.env` 檔案：

```shell
php artisan install:broadcasting --reverb
```

<a name="reverb-manual-installation"></a>
#### 手動安裝

執行 `install:broadcasting` 指令時，系統會提示您安裝 [Laravel Reverb](/docs/{{version}}/reverb)。當然，您也可以使用 Composer 套件管理器手動安裝 Reverb：

```shell
composer require laravel/reverb
```

套件安裝完成後，您可以執行 Reverb 的安裝指令來發佈設定、加入 Reverb 所需的環境變數，並在應用程式中啟用事件廣播：

```shell
php artisan reverb:install
```

您可以在 [Reverb 說明文件](/docs/{{version}}/reverb)中找到詳細的 Reverb 安裝與使用說明。

<a name="pusher-channels"></a>
### Pusher Channels

若要快速啟用 Laravel 廣播功能的支援，同時使用 Pusher 作為事件廣播器，請使用 `--pusher` 選項叫用 `install:broadcasting` Artisan 指令。此 Artisan 指令會提示您輸入 Pusher 認證資料、安裝 Pusher PHP 與 JavaScript SDK，並以適當的變數更新應用程式的 `.env` 檔案：

```shell
php artisan install:broadcasting --pusher
```

<a name="pusher-manual-installation"></a>
#### 手動安裝

若要手動安裝 Pusher 支援，您應該使用 Composer 套件管理器安裝 Pusher Channels PHP SDK：

```shell
composer require pusher/pusher-php-server
```

接下來，您應該在 `config/broadcasting.php` 設定檔中設定 Pusher Channels 認證資料。此檔案中已包含 Pusher Channels 設定範例，可讓您快速指定金鑰、密鑰與應用程式 ID。通常，您應該在應用程式的 `.env` 檔案中設定 Pusher Channels 認證資料：

```ini
PUSHER_APP_ID="your-pusher-app-id"
PUSHER_APP_KEY="your-pusher-key"
PUSHER_APP_SECRET="your-pusher-secret"
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME="https"
PUSHER_APP_CLUSTER="mt1"
```

`config/broadcasting.php` 檔案的 `pusher` 設定也可以讓您指定 Channels 支援的其他 `options`，例如 cluster。

然後，在應用程式的 `.env` 檔案中將 `BROADCAST_CONNECTION` 環境變數設為 `pusher`：

```ini
BROADCAST_CONNECTION=pusher
```

最後，您就可以安裝並設定 [Laravel Echo](#client-side-installation)，它會在用戶端接收廣播事件。

<a name="pusher-manual-installation-encrypted-private-channels"></a>
#### 加密私人頻道

如果您打算使用[端對端加密私人頻道](#encrypted-private-channels)，您應該在 `pusher` 連線的 `options` 陣列中加入 `encryption_master_key_base64` 選項，其中包含以 base64 編碼的 32 位元組金鑰：

```php
'options' => [
    // ...
    'encryption_master_key_base64' => env('PUSHER_ENCRYPTION_MASTER_KEY'),
],
```

您可以使用 `openssl` 指令產生適合的金鑰：

```shell
openssl rand -base64 32
```

<a name="ably"></a>
### Ably

> [!NOTE]
> 下方的說明文件討論如何在「Pusher 相容」模式下使用 Ably。不過，Ably 團隊建議並維護一個能夠善用 Ably 所提供獨特功能的廣播器與 Echo 用戶端。如需使用 Ably 維護之驅動程式的更多資訊，請[參閱 Ably 的 Laravel 廣播器說明文件](https://github.com/ably/laravel-broadcaster)。

若要快速啟用 Laravel 廣播功能的支援，同時使用 [Ably](https://ably.com) 作為事件廣播器，請使用 `--ably` 選項叫用 `install:broadcasting` Artisan 指令。此 Artisan 指令會提示您輸入 Ably 認證資料、安裝 Ably PHP 與 JavaScript SDK，並以適當的變數更新應用程式的 `.env` 檔案：

```shell
php artisan install:broadcasting --ably
```

**在繼續之前，您應該在 Ably 應用程式設定中啟用 Pusher 協定支援。您可以在 Ably 應用程式設定儀表板的「Protocol Adapter Settings」區段中啟用此功能。**

<a name="ably-manual-installation"></a>
#### 手動安裝

若要手動安裝 Ably 支援，您應該使用 Composer 套件管理器安裝 Ably PHP SDK：

```shell
composer require ably/pubsub-server
```

> [!NOTE]
> `ably/pubsub-server` 套件取代了 `ably/ably-php` 套件。如果您的應用程式目前使用 `ably/ably-php`，您應該將其替換為 `ably/pubsub-server`。如果您的 Ably 設定包含 `environment` 或 `restHost` 選項，您應該將其替換為 `endpoint` 選項，因為 `ably/pubsub-server` 會忽略這些選項。如需更多資訊，請參閱 Ably 的[升級指南](https://github.com/ably/ably-pubsub-php/blob/main/UPDATING.md)。

接下來，您應該在 `config/broadcasting.php` 設定檔中設定 Ably 認證資料。此檔案中已包含 Ably 設定範例，可讓您快速指定金鑰。通常，此值應該透過 `ABLY_KEY` [環境變數](/docs/{{version}}/configuration#environment-configuration)設定：

```ini
ABLY_KEY=your-ably-key
```

然後，在應用程式的 `.env` 檔案中將 `BROADCAST_CONNECTION` 環境變數設為 `ably`：

```ini
BROADCAST_CONNECTION=ably
```

最後，您就可以安裝並設定 [Laravel Echo](#client-side-installation)，它會在用戶端接收廣播事件。

<a name="mercure"></a>
### Mercure

若要快速啟用 Laravel 廣播功能的支援，同時使用 Mercure 作為事件廣播器，請使用 `--mercure` 選項叫用 `install:broadcasting` Artisan 指令。此 Artisan 指令會提示您輸入 Mercure 認證資料、安裝 Mercure PHP 與 JavaScript SDK，並以適當的變數更新應用程式的 `.env` 檔案：

```shell
php artisan install:broadcasting --mercure
```

<a name="mercure-manual-installation"></a>
#### 手動安裝

若要手動安裝 Mercure 支援，您應該安裝 Symfony Mercure 元件與 JWT 程式庫：

```shell
composer require symfony/mercure:^0.8 web-token/jwt-library:^4.1
```

接下來，您應該在應用程式的 `.env` 檔案中設定 Mercure 連線：

```ini
BROADCAST_CONNECTION=mercure

MERCURE_URL=https://mercure.example.com/.well-known/mercure
MERCURE_PUBLIC_URL=https://mercure.example.com/.well-known/mercure
MERCURE_JWT_SECRET=<your-mercure-jwt-secret>
```

`MERCURE_URL` 值是 Laravel 用來發佈更新的 URL，而 `MERCURE_PUBLIC_URL` 則是瀏覽器用戶端用來訂閱的 URL。您的 Mercure Hub 必須以相同的 JWT 密鑰進行設定。

若要使用[端對端加密私人頻道](#encrypted-private-channels)，請設定 32 位元組的 `MERCURE_ENCRYPTION_KEY` 環境變數：

```ini
MERCURE_ENCRYPTION_KEY=<your-32-byte-encryption-key>
```

最後，您就可以安裝並設定 [Laravel Echo](#client-side-installation)，它會在用戶端接收廣播事件。

<a name="mercure-frankenphp"></a>
#### FrankenPHP 內建的 Hub

[FrankenPHP](https://frankenphp.dev) 內建了一個 Mercure Hub。當您的應用程式由 FrankenPHP 提供服務時，您可以將 `MERCURE_URL` 與 `MERCURE_PUBLIC_URL` 環境變數留空。Laravel 便會直接將更新發佈至 Hub，而不需要任何 HTTP 請求，瀏覽器則會訂閱您應用程式網域上的 `/.well-known/mercure`。使用 [Laravel Octane](/docs/{{version}}/octane) 時，內建的 Hub 會自動設定。

只有在 FrankenPHP 提供服務的請求中，才能直接發佈至內建的 Hub。若要從其他處理程序（例如 Artisan 指令或佇列工作者）廣播事件，請設定 Hub 的 URL：

```ini
MERCURE_URL="${APP_URL}/.well-known/mercure"
```

<a name="mercure-synchronous-broadcasting"></a>
#### 同步廣播

與其他驅動程式不同，Mercure 驅動程式會立即廣播事件，而不是將它們排入佇列，因此不需要佇列工作者。發佈更新很快，因為 Hub 會以非同步方式將更新派送給訂閱者。若要改用[佇列](#broadcast-queue)廣播事件，請將 `MERCURE_ASYNC` 環境變數設為 `true`：

```ini
MERCURE_ASYNC=true
```

由於佇列工作者會透過 HTTP 發佈更新，`MERCURE_ASYNC` 需要 `MERCURE_URL` 環境變數。使用 FrankenPHP 內建的 Hub 時，請將其設為 Hub 的 URL，[如上所述](#mercure-frankenphp)。

<a name="client-side-installation"></a>
## 用戶端安裝

<a name="client-reverb"></a>
### Reverb

[Laravel Echo](https://github.com/laravel/echo) 是一個 JavaScript 程式庫，讓訂閱頻道以及監聽伺服器端廣播驅動程式所廣播的事件變得輕鬆容易。

透過 `install:broadcasting` Artisan 指令安裝 Laravel Reverb 時，Reverb 與 Echo 的骨架與設定會自動注入您的應用程式。不過，如果您想手動設定 Laravel Echo，可以遵循下方指示來進行。

<a name="reverb-client-manual-installation"></a>
#### 手動安裝

若要為應用程式前端手動設定 Laravel Echo，首先安裝 `pusher-js` 套件，因為 Reverb 使用 Pusher 協定來處理 WebSocket 訂閱、頻道與訊息：

```shell
npm install --save-dev laravel-echo pusher-js
```

Echo 安裝完成後，您就可以在應用程式的 JavaScript 中建立新的 Echo 執行個體。最好的位置是 Laravel 框架內附的 `resources/js/app.js` 檔案最下方：

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'reverb',
    key: import.meta.env.VITE_REVERB_APP_KEY,
    wsHost: import.meta.env.VITE_REVERB_HOST,
    wsPort: import.meta.env.VITE_REVERB_PORT ?? 80,
    wssPort: import.meta.env.VITE_REVERB_PORT ?? 443,
    forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    enabledTransports: ['ws', 'wss'],
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

接下來，您應該編譯應用程式的資源：

```shell
npm run build
```

> [!WARNING]
> Laravel Echo 的 `reverb` 廣播器需要 laravel-echo v1.16.0 以上版本。

<a name="client-pusher-channels"></a>
### Pusher Channels

[Laravel Echo](https://github.com/laravel/echo) 是一個 JavaScript 程式庫，讓訂閱頻道以及監聽伺服器端廣播驅動程式所廣播的事件變得輕鬆容易。

透過 `install:broadcasting --pusher` Artisan 指令安裝廣播支援時，Pusher 與 Echo 的骨架與設定會自動注入您的應用程式。不過，如果您想手動設定 Laravel Echo，可以遵循下方指示來進行。

<a name="pusher-client-manual-installation"></a>
#### 手動安裝

若要為應用程式前端手動設定 Laravel Echo，首先安裝 `laravel-echo` 與 `pusher-js` 套件，它們使用 Pusher 協定來處理 WebSocket 訂閱、頻道與訊息：

```shell
npm install --save-dev laravel-echo pusher-js
```

Echo 安裝完成後，您就可以在應用程式的 `resources/js/app.js` 檔案中建立新的 Echo 執行個體：

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'pusher',
    key: import.meta.env.VITE_PUSHER_APP_KEY,
    cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    forceTLS: true
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

接下來，您應該在應用程式的 `.env` 檔案中為 Pusher 環境變數定義適當的值。如果 `.env` 檔案中尚未存在這些變數，您應該加入它們：

```ini
PUSHER_APP_ID="your-pusher-app-id"
PUSHER_APP_KEY="your-pusher-key"
PUSHER_APP_SECRET="your-pusher-secret"
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME="https"
PUSHER_APP_CLUSTER="mt1"

VITE_APP_NAME="${APP_NAME}"
VITE_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
VITE_PUSHER_HOST="${PUSHER_HOST}"
VITE_PUSHER_PORT="${PUSHER_PORT}"
VITE_PUSHER_SCHEME="${PUSHER_SCHEME}"
VITE_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```

依照應用程式的需求調整 Echo 設定後，您就可以編譯應用程式的資源：

```shell
npm run build
```

> [!NOTE]
> 若要進一步了解如何編譯應用程式的 JavaScript 資源，請參閱 [Vite](/docs/{{version}}/vite) 的說明文件。

<a name="using-an-existing-client-instance"></a>
#### 使用現有的用戶端執行個體

如果您已經有預先設定好的 Pusher Channels 用戶端執行個體，並希望 Echo 使用它，您可以透過 `client` 設定選項將其傳遞給 Echo：

```js
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

const options = {
    broadcaster: 'pusher',
    key: import.meta.env.VITE_PUSHER_APP_KEY
}

window.Echo = new Echo({
    ...options,
    client: new Pusher(options.key, options)
});
```

<a name="client-ably"></a>
### Ably

> [!NOTE]
> 下方的說明文件討論如何在「Pusher 相容」模式下使用 Ably。不過，Ably 團隊建議並維護一個能夠善用 Ably 所提供獨特功能的廣播器與 Echo 用戶端。如需使用 Ably 維護之驅動程式的更多資訊，請[參閱 Ably 的 Laravel 廣播器說明文件](https://github.com/ably/laravel-broadcaster)。

[Laravel Echo](https://github.com/laravel/echo) 是一個 JavaScript 程式庫，讓訂閱頻道以及監聽伺服器端廣播驅動程式所廣播的事件變得輕鬆容易。

透過 `install:broadcasting --ably` Artisan 指令安裝廣播支援時，Ably 與 Echo 的骨架與設定會自動注入您的應用程式。不過，如果您想手動設定 Laravel Echo，可以遵循下方指示來進行。

<a name="ably-client-manual-installation"></a>
#### 手動安裝

若要為應用程式前端手動設定 Laravel Echo，首先安裝 `laravel-echo` 與 `pusher-js` 套件，它們使用 Pusher 協定來處理 WebSocket 訂閱、頻道與訊息：

```shell
npm install --save-dev laravel-echo pusher-js
```

**在繼續之前，您應該在 Ably 應用程式設定中啟用 Pusher 協定支援。您可以在 Ably 應用程式設定儀表板的「Protocol Adapter Settings」區段中啟用此功能。**

Echo 安裝完成後，您就可以在應用程式的 `resources/js/app.js` 檔案中建立新的 Echo 執行個體：

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'pusher',
    key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    wsHost: 'realtime-pusher.ably.io',
    wsPort: 443,
    disableStats: true,
    encrypted: true,
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

您可能已經注意到，我們的 Ably Echo 設定使用了 `VITE_ABLY_PUBLIC_KEY` 環境變數。此變數的值應該是您的 Ably 公開金鑰。您的公開金鑰是 Ably 金鑰中位於 `:` 字元之前的部分。

依照需求調整 Echo 設定後，您就可以編譯應用程式的資源：

```shell
npm run dev
```

> [!NOTE]
> 若要進一步了解如何編譯應用程式的 JavaScript 資源，請參閱 [Vite](/docs/{{version}}/vite) 的說明文件。

<a name="client-mercure"></a>
### Mercure

若要將 Mercure 與 Laravel Echo 搭配使用，請安裝 `laravel-echo` 套件：

```shell
npm install --save-dev laravel-echo
```

接下來，使用 `mercure` 廣播器建立 Echo 執行個體。`host` 選項依預設為目前來源上的 `/.well-known/mercure`：

```js tab=JavaScript
import Echo from 'laravel-echo';

window.Echo = new Echo({
    broadcaster: 'mercure',
    host: import.meta.env.VITE_MERCURE_HUB_URL,
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "mercure",
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "mercure",
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "mercure",
});
```

在您的 `.env` 檔案中定義 Hub URL：

```ini
VITE_MERCURE_HUB_URL="${MERCURE_PUBLIC_URL}"
```

<a name="concept-overview"></a>
## 概念概覽

Laravel 的事件廣播可讓您使用以驅動程式為基礎的方式，將伺服器端的 Laravel 事件廣播到用戶端的 JavaScript 應用程式。目前，Laravel 內含 [Laravel Reverb](https://reverb.laravel.com)、[Pusher Channels](https://pusher.com/channels)、[Ably](https://ably.com) 與 [Mercure](https://mercure.rocks) 驅動程式。用戶端可以使用 [Laravel Echo](#client-side-installation) JavaScript 套件輕鬆接收這些事件。

事件會透過「頻道」廣播，頻道可以指定為公開或私人。任何造訪您應用程式的訪客都可以在不需要任何身分驗證或授權的情況下訂閱公開頻道；然而，若要訂閱私人頻道，使用者必須通過身分驗證並獲授權監聽該頻道。

<a name="using-example-application"></a>
### 使用範例應用程式

在深入事件廣播的各個元件之前，讓我們以電子商務商店為例進行高層次概覽。

在我們的應用程式中，假設有一個頁面可讓使用者檢視其訂單的出貨狀態。我們也假設當應用程式處理出貨狀態更新時，會觸發 `OrderShipmentStatusUpdated` 事件：

```php
use App\Events\OrderShipmentStatusUpdated;

OrderShipmentStatusUpdated::dispatch($order);
```

<a name="the-shouldbroadcast-interface"></a>
#### `ShouldBroadcast` 介面

當使用者正在檢視其中一筆訂單時，我們不希望他們必須重新整理頁面才能看到狀態更新。相反地，我們希望在更新建立時就廣播給應用程式。因此，我們需要在 `OrderShipmentStatusUpdated` 事件上加上 `ShouldBroadcast` 介面。這會指示 Laravel 在事件觸發時進行廣播：

```php
<?php

namespace App\Events;

use App\Models\Order;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class OrderShipmentStatusUpdated implements ShouldBroadcast
{
    /**
     * The order instance.
     *
     * @var \App\Models\Order
     */
    public $order;
}
```

`ShouldBroadcast` 介面要求我們的事件定義 `broadcastOn` 方法。此方法負責傳回事件應該廣播的頻道。產生的事件類別上已經定義了此方法的空白存根，因此我們只需要填入其細節。我們只希望訂單的建立者能夠檢視狀態更新，因此我們會在與該訂單繫結的私人頻道上廣播事件：

```php
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channel the event should broadcast on.
 */
public function broadcastOn(): Channel
{
    return new PrivateChannel('orders.'.$this->order->id);
}
```

如果您希望事件廣播到多個頻道，可以改為傳回 `array`：

```php
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new PrivateChannel('orders.'.$this->order->id),
        // ...
    ];
}
```

<a name="example-application-authorizing-channels"></a>
#### 頻道授權

請記住，使用者必須獲得授權才能監聽私人頻道。我們可以在應用程式的 `routes/channels.php` 檔案中定義頻道授權規則。在此範例中，我們需要驗證任何嘗試監聽私人 `orders.1` 頻道的使用者確實是該訂單的建立者：

```php
use App\Models\Order;
use App\Models\User;

Broadcast::channel('orders.{orderId}', function (User $user, int $orderId) {
    return $user->id === Order::findOrNew($orderId)->user_id;
});
```

`channel` 方法接受兩個引數：頻道名稱，以及傳回 `true` 或 `false` 以表示使用者是否獲授權監聽該頻道的回呼。

所有授權回呼的第一個引數都是目前通過身分驗證的使用者，後續引數則為任何其他萬用字元參數。在此範例中，我們使用 `{orderId}` 預留位置來表示頻道名稱中的「ID」部分是萬用字元。

<a name="listening-for-event-broadcasts"></a>
#### 監聽事件廣播

接下來，剩下的就是在我們的 JavaScript 應用程式中監聽事件。我們可以使用 [Laravel Echo](#client-side-installation) 來完成。Laravel Echo 內建的 React、Vue 與 Svelte hook 讓入門變得簡單，而且依預設，事件的所有公開屬性都會包含在廣播事件中：

```js tab=React
import { useEcho } from "@laravel/echo-react";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

<a name="defining-broadcast-events"></a>
## 定義廣播事件

若要告知 Laravel 某個事件應該被廣播，您必須在事件類別上實作 `Illuminate\Contracts\Broadcasting\ShouldBroadcast` 介面。框架產生的所有事件類別都已經匯入此介面，因此您可以輕鬆地將其加入任何事件中。

`ShouldBroadcast` 介面要求您實作單一方法：`broadcastOn`。`broadcastOn` 方法應該傳回事件應該廣播的一個頻道或頻道陣列。這些頻道應該是 `Channel`、`PrivateChannel` 或 `PresenceChannel` 的執行個體。`Channel` 的執行個體代表任何使用者都可以訂閱的公開頻道，而 `PrivateChannels` 與 `PresenceChannels` 則代表需要[頻道授權](#authorizing-channels)的私人頻道：

```php
<?php

namespace App\Events;

use App\Models\User;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class ServerCreated implements ShouldBroadcast
{
    use SerializesModels;

    /**
     * Create a new event instance.
     */
    public function __construct(
        public User $user,
    ) {}

    /**
     * Get the channels the event should broadcast on.
     *
     * @return array<int, \Illuminate\Broadcasting\Channel>
     */
    public function broadcastOn(): array
    {
        return [
            new PrivateChannel('user.'.$this->user->id),
        ];
    }
}
```

實作 `ShouldBroadcast` 介面後，您只需要像往常一樣[觸發事件](/docs/{{version}}/events)。事件觸發後，[佇列任務](/docs/{{version}}/queues)會自動使用您指定的廣播驅動程式來廣播該事件。

<a name="broadcast-name"></a>
### 廣播名稱

依預設，Laravel 會使用事件的類別名稱來廣播事件。不過，您可以在事件上定義 `broadcastAs` 方法來自訂廣播名稱：

```php
/**
 * The event's broadcast name.
 */
public function broadcastAs(): string
{
    return 'server.created';
}
```

如果您使用 `broadcastAs` 方法自訂廣播名稱，您應該確保在註冊監聽器時，於名稱開頭加上 `.` 字元。這會指示 Echo 不要在事件名稱前加上應用程式的命名空間：

```js
.listen('.server.created', function (e) {
    // ...
});
```

<a name="broadcast-data"></a>
### 廣播資料

當事件被廣播時，其所有 `public` 屬性都會自動序列化並作為事件的酬載廣播，讓您可以從 JavaScript 應用程式存取其任何公開資料。因此，舉例來說，如果您的事件有一個包含 Eloquent 模型的單一公開 `$user` 屬性，該事件的廣播酬載會是：

```json
{
    "user": {
        "id": 1,
        "name": "Patrick Stewart"
        ...
    }
}
```

不過，如果您希望對廣播酬載有更精細的控制，您可以在事件中加入 `broadcastWith` 方法。此方法應該傳回您希望作為事件酬載廣播的資料陣列：

```php
/**
 * Get the data to broadcast.
 *
 * @return array<string, mixed>
 */
public function broadcastWith(): array
{
    return ['id' => $this->user->id];
}
```

<a name="broadcast-queue"></a>
### 廣播佇列

依預設，每個廣播事件都會放在 `queue.php` 設定檔中所指定預設佇列連線的預設佇列上。您可以在事件類別上使用 `Connection` 與 `Queue` 屬性來自訂廣播器使用的佇列連線與名稱：

```php
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Queue;

#[Connection('redis')]
#[Queue('default')]
class ServerCreated implements ShouldBroadcast
{
    // ...
}
```

或者，您也可以在事件上定義 `broadcastQueue` 方法來自訂佇列名稱：

```php
/**
 * The name of the queue on which to place the broadcasting job.
 */
public function broadcastQueue(): string
{
    return 'default';
}
```

如果您希望所有廣播事件都使用同一個佇列，而不必逐一自訂每個事件類別，您可以改為[將 `ShouldBroadcast` 契約路由到佇列](/docs/{{version}}/queues#queue-routing)。

如果您想使用 `sync` 佇列而非預設佇列驅動程式來廣播事件，您可以實作 `ShouldBroadcastNow` 介面來取代 `ShouldBroadcast`：

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcastNow;

class OrderShipmentStatusUpdated implements ShouldBroadcastNow
{
    // ...
}
```

<a name="broadcast-conditions"></a>
### 廣播條件

有時您只想在特定條件為 true 時才廣播事件。您可以在事件類別中加入 `broadcastWhen` 方法來定義這些條件：

```php
/**
 * Determine if this event should broadcast.
 */
public function broadcastWhen(): bool
{
    return $this->order->value > 100;
}
```

<a name="broadcasting-and-database-transactions"></a>
#### 廣播與資料庫交易

當廣播事件在資料庫交易內派送時，佇列可能會在資料庫交易提交之前處理它們。發生這種情況時，您在資料庫交易期間對模型或資料庫記錄所做的任何更新可能尚未反映在資料庫中。此外，在交易內建立的任何模型或資料庫記錄可能尚不存在於資料庫中。如果您的事件依賴這些模型，處理廣播該事件的任務時可能會發生非預期的錯誤。

如果您佇列連線的 `after_commit` 設定選項設為 `false`，您仍然可以在事件類別上實作 `ShouldDispatchAfterCommit` 介面，表示特定的廣播事件應該在所有開啟中的資料庫交易提交後才派送：

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Queue\SerializesModels;

class ServerCreated implements ShouldBroadcast, ShouldDispatchAfterCommit
{
    use SerializesModels;
}
```

> [!NOTE]
> 若要進一步了解如何因應這些問題，請查看關於[佇列任務與資料庫交易](/docs/{{version}}/queues#jobs-and-database-transactions)的說明文件。

<a name="authorizing-channels"></a>
## 頻道授權

私人頻道要求您授權目前通過身分驗證的使用者確實可以監聽該頻道。這是透過攜帶頻道名稱向您的 Laravel 應用程式發出 HTTP 請求，並讓應用程式判斷該使用者是否可以監聽該頻道來完成。使用 [Laravel Echo](#client-side-installation) 時，用於授權訂閱私人頻道的 HTTP 請求會自動發出。

安裝廣播時，Laravel 會嘗試自動註冊 `/broadcasting/auth` 路由來處理授權請求。如果 Laravel 無法自動註冊這些路由，您可以在應用程式的 `/bootstrap/app.php` 檔案中手動註冊它們：

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    channels: __DIR__.'/../routes/channels.php',
    health: '/up',
)
```

<a name="defining-authorization-callbacks"></a>
### 定義授權回呼

接下來，我們需要定義實際上決定目前通過身分驗證的使用者是否可以監聽特定頻道的邏輯。這是在 `install:broadcasting` Artisan 指令所建立的 `routes/channels.php` 檔案中完成的。在此檔案中，您可以使用 `Broadcast::channel` 方法來註冊頻道授權回呼：

```php
use App\Models\User;

Broadcast::channel('orders.{orderId}', function (User $user, int $orderId) {
    return $user->id === Order::findOrNew($orderId)->user_id;
});
```

`channel` 方法接受兩個引數：頻道名稱，以及傳回 `true` 或 `false` 以表示使用者是否獲授權監聽該頻道的回呼。

所有授權回呼的第一個引數都是目前通過身分驗證的使用者，後續引數則為任何其他萬用字元參數。在此範例中，我們使用 `{orderId}` 預留位置來表示頻道名稱中的「ID」部分是萬用字元。

您可以使用 `channel:list` Artisan 指令檢視應用程式的廣播授權回呼清單：

```shell
php artisan channel:list
```

<a name="authorization-callback-model-binding"></a>
#### 授權回呼模型繫結

就像 HTTP 路由一樣，頻道路由也可以利用隱式與明確的[路由模型繫結](/docs/{{version}}/routing#route-model-binding)。例如，您可以要求實際的 `Order` 模型執行個體，而不是接收字串或數字形式的訂單 ID：

```php
use App\Models\Order;
use App\Models\User;

Broadcast::channel('orders.{order}', function (User $user, Order $order) {
    return $user->id === $order->user_id;
});
```

> [!WARNING]
> 與 HTTP 路由模型繫結不同，頻道模型繫結不支援自動的[隱式模型繫結範圍限制](/docs/{{version}}/routing#implicit-model-binding-scoping)。不過，這很少造成問題，因為大多數頻道都可以根據單一模型的唯一主鍵來限定範圍。

<a name="authorization-callback-authentication"></a>
#### 授權回呼身分驗證

私人與在場廣播頻道會透過應用程式的預設身分驗證守衛來驗證目前的使用者。如果使用者未通過身分驗證，頻道授權會自動被拒絕，且授權回呼永遠不會執行。不過，您可以在必要時指派多個自訂守衛來驗證傳入的請求：

```php
Broadcast::channel('channel', function () {
    // ...
}, ['guards' => ['web', 'admin']]);
```

<a name="defining-channel-classes"></a>
### 定義頻道類別

如果您的應用程式取用許多不同的頻道，`routes/channels.php` 檔案可能會變得臃腫。因此，您可以改用頻道類別來取代使用閉包授權頻道。若要產生頻道類別，請使用 `make:channel` Artisan 指令。此指令會將新的頻道類別放在 `App/Broadcasting` 目錄中。

```shell
php artisan make:channel OrderChannel
```

接下來，在您的 `routes/channels.php` 檔案中註冊頻道：

```php
use App\Broadcasting\OrderChannel;

Broadcast::channel('orders.{order}', OrderChannel::class);
```

最後，您可以將頻道的授權邏輯放在頻道類別的 `join` 方法中。此 `join` 方法會包含您通常會放在頻道授權閉包中的相同邏輯。您也可以利用頻道模型繫結：

```php
<?php

namespace App\Broadcasting;

use App\Models\Order;
use App\Models\User;

class OrderChannel
{
    /**
     * Create a new channel instance.
     */
    public function __construct() {}

    /**
     * Authenticate the user's access to the channel.
     */
    public function join(User $user, Order $order): array|bool
    {
        return $user->id === $order->user_id;
    }
}
```

> [!NOTE]
> 與 Laravel 中許多其他類別一樣，頻道類別會由[服務容器](/docs/{{version}}/container)自動解析。因此，您可以在其建構函式中為頻道所需的任何相依性進行型別提示。

<a name="broadcasting-events"></a>
## 廣播事件

定義事件並以 `ShouldBroadcast` 介面標記後，您只需要使用事件的派送方法來觸發事件。事件派送器會發現該事件已標記 `ShouldBroadcast` 介面，並將事件排入佇列以進行廣播：

```php
use App\Events\OrderShipmentStatusUpdated;

OrderShipmentStatusUpdated::dispatch($order);
```

<a name="only-to-others"></a>
### 僅向其他人

在建置使用事件廣播的應用程式時，您偶爾可能需要將事件廣播給特定頻道的所有訂閱者，但不包含目前使用者。您可以使用 `broadcast` 輔助函式與 `toOthers` 方法來完成：

```php
use App\Events\OrderShipmentStatusUpdated;

broadcast(new OrderShipmentStatusUpdated($update))->toOthers();
```

為了更了解何時可能需要使用 `toOthers` 方法，讓我們想像一個待辦清單應用程式，使用者可以輸入待辦事項名稱來建立新的待辦事項。若要建立待辦事項，您的應用程式可能會向 `/task` URL 發出請求，該請求會廣播待辦事項的建立，並傳回新待辦事項的 JSON 表示法。當您的 JavaScript 應用程式收到來自端點的回應時，可能會像這樣直接將新待辦事項插入其清單中：

```js
axios.post('/task', task)
    .then((response) => {
        this.tasks.push(response.data);
    });
```

不過，請記住我們也廣播了待辦事項的建立。如果您的 JavaScript 應用程式同時也在監聽此事件以將待辦事項加入清單，清單中就會出現重複的待辦事項：一個來自端點，另一個來自廣播。您可以透過 `toOthers` 方法指示廣播器不要向目前使用者廣播事件來解決這個問題。

> [!WARNING]
> 您的事件必須使用 `Illuminate\Broadcasting\InteractsWithSockets` trait 才能呼叫 `toOthers` 方法。

<a name="only-to-others-configuration"></a>
#### 設定

當您初始化 Laravel Echo 執行個體時，會為連線指派一個通訊端 ID。如果您使用全域 [Axios](https://github.com/axios/axios) 執行個體從 JavaScript 應用程式發出 HTTP 請求，通訊端 ID 會自動以 `X-Socket-ID` 標頭附加到每個傳出的請求上。接著，當您呼叫 `toOthers` 方法時，Laravel 會從標頭擷取通訊端 ID，並指示廣播器不要向具有該通訊端 ID 的任何連線廣播。

如果您沒有使用全域 Axios 執行個體，您需要手動設定您的 JavaScript 應用程式，在所有傳出的請求中傳送 `X-Socket-ID` 標頭。您可以使用 `Echo.socketId` 方法取得通訊端 ID：

```js
var socketId = Echo.socketId();
```

<a name="customizing-the-connection"></a>
### 自訂連線

如果您的應用程式與多個廣播連線互動，且您想使用預設以外的廣播器來廣播事件，您可以使用 `via` 方法指定要將事件推送到哪個連線：

```php
use App\Events\OrderShipmentStatusUpdated;

broadcast(new OrderShipmentStatusUpdated($update))->via('pusher');
```

或者，您可以在事件的建構函式中呼叫 `broadcastVia` 方法來指定事件的廣播連線。不過，在這麼做之前，您應該確保事件類別使用 `InteractsWithBroadcasting` trait：

```php
<?php

namespace App\Events;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithBroadcasting;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class OrderShipmentStatusUpdated implements ShouldBroadcast
{
    use InteractsWithBroadcasting;

    /**
     * Create a new event instance.
     */
    public function __construct()
    {
        $this->broadcastVia('pusher');
    }
}
```

<a name="anonymous-events"></a>
### 匿名事件

有時您可能想將簡單的事件廣播到應用程式的前端，而不建立專用的事件類別。為了因應這種情況，`Broadcast` 門面讓您可以廣播「匿名事件」：

```php
Broadcast::on('orders.'.$order->id)->send();
```

上方的範例會廣播以下事件：

```json
{
    "event": "AnonymousEvent",
    "data": "[]",
    "channel": "orders.1"
}
```

使用 `as` 與 `with` 方法，您可以自訂事件的名稱與資料：

```php
Broadcast::on('orders.'.$order->id)
    ->as('OrderPlaced')
    ->with($order)
    ->send();
```

上方的範例會廣播如下的事件：

```json
{
    "event": "OrderPlaced",
    "data": "{ id: 1, total: 100 }",
    "channel": "orders.1"
}
```

如果您想在私人或在場頻道上廣播匿名事件，您可以使用 `private` 與 `presence` 方法：

```php
Broadcast::private('orders.'.$order->id)->send();
Broadcast::presence('channels.'.$channel->id)->send();
```

使用 `send` 方法廣播匿名事件會將事件派送到應用程式的[佇列](/docs/{{version}}/queues)進行處理。不過，如果您想立即廣播事件，可以使用 `sendNow` 方法：

```php
Broadcast::on('orders.'.$order->id)->sendNow();
```

若要將事件廣播給除了目前通過身分驗證的使用者以外的所有頻道訂閱者，您可以叫用 `toOthers` 方法：

```php
Broadcast::on('orders.'.$order->id)
    ->toOthers()
    ->send();
```

<a name="rescuing-broadcasts"></a>
### 廣播救援

當應用程式的佇列伺服器無法使用，或 Laravel 在廣播事件時遇到錯誤，會擲出例外，通常會導致終端使用者看到應用程式錯誤。由於事件廣播通常是應用程式核心功能的輔助，您可以透過在事件上實作 `ShouldRescue` 介面來防止這些例外中斷使用者體驗。

實作 `ShouldRescue` 介面的事件會在廣播嘗試期間自動使用 Laravel 的 [rescue 輔助函式](/docs/{{version}}/helpers#method-rescue)。此輔助函式會捕捉任何例外、將它們回報給應用程式的例外處理常式以寫入日誌，並讓應用程式繼續正常執行，而不中斷使用者的工作流程：

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Contracts\Broadcasting\ShouldRescue;

class ServerCreated implements ShouldBroadcast, ShouldRescue
{
    // ...
}
```

<a name="receiving-broadcasts"></a>
## 接收廣播

<a name="listening-for-events"></a>
### 監聽事件

當您[安裝並具現化 Laravel Echo](#client-side-installation)後，就可以開始監聽從 Laravel 應用程式廣播的事件。首先，使用 `channel` 方法取得頻道執行個體，然後呼叫 `listen` 方法來監聽指定的事件：

```js
Echo.channel(`orders.${this.order.id}`)
    .listen('OrderShipmentStatusUpdated', (e) => {
        console.log(e.order.name);
    });
```

如果您想在私人頻道上監聽事件，請改用 `private` 方法。您可以繼續串接對 `listen` 方法的呼叫，以在單一頻道上監聽多個事件：

```js
Echo.private(`orders.${this.order.id}`)
    .listen(/* ... */)
    .listen(/* ... */)
    .listen(/* ... */);
```

<a name="stop-listening-for-events"></a>
#### 停止監聽事件

如果您想停止監聽特定事件而不[離開頻道](#leaving-a-channel)，您可以使用 `stopListening` 方法：

```js
Echo.private(`orders.${this.order.id}`)
    .stopListening('OrderShipmentStatusUpdated');
```

<a name="leaving-a-channel"></a>
### 離開頻道

若要離開頻道，您可以在 Echo 執行個體上呼叫 `leaveChannel` 方法：

```js
Echo.leaveChannel(`orders.${this.order.id}`);
```

如果您想離開頻道以及其相關聯的私人與在場頻道，您可以呼叫 `leave` 方法：

```js
Echo.leave(`orders.${this.order.id}`);
```
<a name="namespaces"></a>
### 命名空間

您可能已經注意到，在上方範例中，我們沒有為事件類別指定完整的 `App\Events` 命名空間。這是因為 Echo 會自動假設事件位於 `App\Events` 命名空間中。不過，您可以在具現化 Echo 時傳入 `namespace` 設定選項來設定根命名空間：

```js
window.Echo = new Echo({
    broadcaster: 'pusher',
    // ...
    namespace: 'App.Other.Namespace'
});
```

或者，您可以在使用 Echo 訂閱事件類別時，在事件類別前加上 `.`。這可讓您一律指定完整限定的類別名稱：

```js
Echo.channel('orders')
    .listen('.Namespace\\Event\\Class', (e) => {
        // ...
    });
```

<a name="using-react-or-vue"></a>
### 使用 React、Vue 或 Svelte

Laravel Echo 包含 React、Vue 與 Svelte hook，讓監聽事件變得輕鬆容易。若要開始使用，請叫用 `useEcho` hook，它用於監聽私人事件。當取用該 hook 的元件卸載時，`useEcho` hook 會自動離開頻道：

```js tab=React
import { useEcho } from "@laravel/echo-react";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

您可以為 `useEcho` 提供事件陣列來監聽多個事件：

```js
useEcho(
    `orders.${orderId}`,
    ["OrderShipmentStatusUpdated", "OrderShipped"],
    (e) => {
        console.log(e.order);
    },
);
```

您也可以指定廣播事件酬載資料的結構，提供更高的型別安全與編輯便利性：

```ts
type OrderData = {
    order: {
        id: number;
        user: {
            id: number;
            name: string;
        };
        created_at: string;
    };
};

useEcho<OrderData>(`orders.${orderId}`, "OrderShipmentStatusUpdated", (e) => {
    console.log(e.order.id);
    console.log(e.order.user.id);
});
```

當取用該 hook 的元件卸載時，`useEcho` hook 會自動離開頻道；不過，您可以在必要時使用傳回的函式以程式設計方式手動停止／開始監聽頻道：

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Stop listening without leaving channel...
stopListening();

// Start listening again...
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Stop listening without leaving channel...
stopListening();

// Start listening again...
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Stop listening without leaving channel...
stopListening();

// Start listening again...
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
</script>
```

<a name="react-vue-connecting-to-public-channels"></a>
#### 連線至公開頻道

若要連線至公開頻道，您可以使用 `useEchoPublic` hook：

```js tab=React
import { useEchoPublic } from "@laravel/echo-react";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoPublic } from "@laravel/echo-vue";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoPublic } from "@laravel/echo-svelte";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

<a name="react-vue-connecting-to-presence-channels"></a>
#### 連線至在場頻道

若要連線至在場頻道，您可以使用 `useEchoPresence` hook：

```js tab=React
import { useEchoPresence } from "@laravel/echo-react";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoPresence } from "@laravel/echo-vue";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoPresence } from "@laravel/echo-svelte";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

<a name="react-vue-connection-status"></a>
#### 連線狀態

您可以使用 `useConnectionStatus` hook 取得目前的 WebSocket 連線狀態，它提供反應式狀態，會在連線狀態變更時自動更新：

```js tab=React
import { useConnectionStatus } from "@laravel/echo-react";

function ConnectionIndicator() {
    const status = useConnectionStatus();

    return <div>Connection: {status}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useConnectionStatus } from "@laravel/echo-vue";

const status = useConnectionStatus();
</script>

<template>
    <div>Connection: {{ status }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useConnectionStatus } from "@laravel/echo-svelte";

const status = useConnectionStatus();
</script>

<div>Connection: {status()}</div>
```

可能的狀態值如下：

<div class="content-list" markdown="1">

- `connected` - 已成功連線至 WebSocket 伺服器。
- `connecting` - 正在嘗試初始連線。
- `reconnecting` - 中斷連線後正在嘗試重新連線。
- `disconnected` - 未連線且未嘗試重新連線。
- `failed` - 連線失敗且不會重試。

</div>

<a name="react-vue-socket-id"></a>
#### 通訊端 ID

您可以使用 `useSocketId` hook 取得目前的 WebSocket 通訊端 ID，它提供反應式值，會在連線以新的通訊端 ID 重新連線時自動更新：

```js tab=React
import { useSocketId } from "@laravel/echo-react";

function SocketIndicator() {
    const socketId = useSocketId();

    return <div>Socket ID: {socketId}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useSocketId } from "@laravel/echo-vue";

const socketId = useSocketId();
</script>

<template>
    <div>Socket ID: {{ socketId }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useSocketId } from "@laravel/echo-svelte";

const socketId = useSocketId();
</script>

<div>Socket ID: {socketId()}</div>
```

<a name="presence-channels"></a>
## 在場頻道

在場頻道建構在私人頻道的安全性之上，同時額外提供知道誰訂閱了該頻道的功能。這讓建置強大且具協作性的應用程式功能變得容易，例如在其他使用者檢視同一頁面時通知使用者，或列出聊天室的成員。

<a name="authorizing-presence-channels"></a>
### 在場頻道授權

所有在場頻道也是私人頻道；因此，使用者必須[獲授權才能存取它們](#authorizing-channels)。不過，在為在場頻道定義授權回呼時，如果使用者獲授權加入頻道，您不會傳回 `true`。相反地，您應該傳回包含使用者相關資料的陣列。

授權回呼傳回的資料會提供給您的 JavaScript 應用程式中的在場頻道事件監聽器使用。如果使用者未獲授權加入在場頻道，您應該傳回 `false` 或 `null`：

```php
use App\Models\User;

Broadcast::channel('chat.{roomId}', function (User $user, int $roomId) {
    if ($user->canJoinRoom($roomId)) {
        return ['id' => $user->id, 'name' => $user->name];
    }
});
```

<a name="joining-presence-channels"></a>
### 加入在場頻道

若要加入在場頻道，您可以使用 Echo 的 `join` 方法。`join` 方法會傳回 `PresenceChannel` 實作，除了公開 `listen` 方法外，還可讓您訂閱 `here`、`joining` 與 `leaving` 事件。

```js
Echo.join(`chat.${roomId}`)
    .here((users) => {
        // ...
    })
    .joining((user) => {
        console.log(user.name);
    })
    .leaving((user) => {
        console.log(user.name);
    })
    .error((error) => {
        console.error(error);
    });
```

`here` 回呼會在頻道成功加入後立即執行，並會收到包含目前訂閱該頻道之所有其他使用者資訊的陣列。當有新使用者加入頻道時會執行 `joining` 方法，而當使用者離開頻道時則會執行 `leaving` 方法。當身分驗證端點傳回 200 以外的 HTTP 狀態碼，或解析傳回的 JSON 發生問題時，會執行 `error` 方法。

<a name="broadcasting-to-presence-channels"></a>
### 向在場頻道廣播

在場頻道可以像公開或私人頻道一樣接收事件。以聊天室為例，我們可能想將 `NewMessage` 事件廣播到聊天室的在場頻道。為此，我們會從事件的 `broadcastOn` 方法傳回 `PresenceChannel` 的執行個體：

```php
/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new PresenceChannel('chat.'.$this->message->room_id),
    ];
}
```

與其他事件一樣，您可以使用 `broadcast` 輔助函式與 `toOthers` 方法讓目前使用者不會收到廣播：

```php
broadcast(new NewMessage($message));

broadcast(new NewMessage($message))->toOthers();
```

如同其他類型的事件，您可以使用 Echo 的 `listen` 方法來監聽傳送到在場頻道的事件：

```js
Echo.join(`chat.${roomId}`)
    .here(/* ... */)
    .joining(/* ... */)
    .leaving(/* ... */)
    .listen('NewMessage', (e) => {
        // ...
    });
```

<a name="encrypted-private-channels"></a>
## 加密私人頻道

私人頻道確保只有獲授權的使用者可以監聽頻道。不過，事件資料本身仍會以純文字通過您的廣播服務。使用 Pusher Channels 或 Mercure 時，您可以使用端對端加密私人頻道，讓只有您的應用程式及其獲授權的用戶端能夠讀取事件的資料。

若要開始，請為 [Pusher Channels](#pusher-manual-installation) 或 [Mercure](#mercure-manual-installation) 設定加密金鑰。然後，從事件的 `broadcastOn` 方法傳回 `EncryptedPrivateChannel` 的執行個體：

```php
use Illuminate\Broadcasting\EncryptedPrivateChannel;

/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new EncryptedPrivateChannel('orders.'.$this->order->id),
    ];
}
```

加密私人頻道的授權方式與私人頻道完全相同，因此應用程式 `routes/channels.php` 檔案中的 `orders.{orderId}` 授權回呼也會授權加密的 `orders.1` 頻道。

在您的 JavaScript 應用程式中，您可以使用 Echo 的 `encryptedPrivate` 方法訂閱頻道：

```js
Echo.encryptedPrivate(`orders.${orderId}`)
    .listen('OrderShipmentStatusUpdated', (e) => {
        console.log(e.order);
    });
```

使用 Pusher Channels 時，預設的 `pusher-js` 建置版本不包含解密訊息所需的程式碼。相反地，您應該在[設定 Echo](#pusher-client-manual-installation) 時匯入 `with-encryption` 建置版本：

```js
import Pusher from 'pusher-js/with-encryption';
window.Pusher = Pusher;
```

<a name="model-broadcasting"></a>
## 模型廣播

> [!NOTE]
> 在閱讀以下關於模型廣播的說明文件之前，我們建議您先熟悉 Laravel 模型廣播服務的一般概念，以及如何手動建立與監聽廣播事件。

當應用程式的 [Eloquent 模型](/docs/{{version}}/eloquent)被建立、更新或刪除時廣播事件是很常見的。當然，這可以透過手動[為 Eloquent 模型狀態變更定義自訂事件](/docs/{{version}}/eloquent#events)並以 `ShouldBroadcast` 介面標記這些事件來輕鬆完成。

不過，如果您沒有將這些事件用於應用程式中的任何其他用途，僅為了廣播而建立事件類別可能會很麻煩。為了解決這個問題，Laravel 可讓您指示 Eloquent 模型自動廣播其狀態變更。

若要開始，您的 Eloquent 模型應該使用 `Illuminate\Database\Eloquent\BroadcastsEvents` trait。此外，模型應該定義 `broadcastOn` 方法，它會傳回模型事件應該廣播的頻道陣列：

```php
<?php

namespace App\Models;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Database\Eloquent\BroadcastsEvents;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Post extends Model
{
    use BroadcastsEvents, HasFactory;

    /**
     * Get the user that the post belongs to.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    /**
     * Get the channels that model events should broadcast on.
     *
     * @return array<int, \Illuminate\Broadcasting\Channel|\Illuminate\Database\Eloquent\Model>
     */
    public function broadcastOn(string $event): array
    {
        return [$this, $this->user];
    }
}
```

一旦您的模型包含此 trait 並定義其廣播頻道後，當模型執行個體被建立、更新、刪除、丟進垃圾桶或還原時，就會開始自動廣播事件。

此外，您可能已經注意到 `broadcastOn` 方法接收一個字串 `$event` 引數。此引數包含模型上發生的事件類型，其值會是 `created`、`updated`、`deleted`、`trashed` 或 `restored`。透過檢查此變數的值，您可以判斷模型應該為特定事件廣播到哪些頻道（如果有）：

```php
/**
 * Get the channels that model events should broadcast on.
 *
 * @return array<string, array<int, \Illuminate\Broadcasting\Channel|\Illuminate\Database\Eloquent\Model>>
 */
public function broadcastOn(string $event): array
{
    return match ($event) {
        'deleted' => [],
        default => [$this, $this->user],
    };
}
```

<a name="customizing-model-broadcasting-event-creation"></a>
#### 自訂模型廣播事件的建立

偶爾，您可能想自訂 Laravel 建立底層模型廣播事件的方式。您可以在 Eloquent 模型上定義 `newBroadcastableEvent` 方法來完成。此方法應該傳回 `Illuminate\Database\Eloquent\BroadcastableModelEventOccurred` 執行個體：

```php
use Illuminate\Database\Eloquent\BroadcastableModelEventOccurred;

/**
 * Create a new broadcastable model event for the model.
 */
protected function newBroadcastableEvent(string $event): BroadcastableModelEventOccurred
{
    return (new BroadcastableModelEventOccurred(
        $this, $event
    ))->dontBroadcastToCurrentUser();
}
```

<a name="model-broadcasting-conventions"></a>
### 模型廣播慣例

<a name="model-broadcasting-channel-conventions"></a>
#### 頻道慣例

您可能已經注意到，上方模型範例中的 `broadcastOn` 方法沒有傳回 `Channel` 執行個體。相反地，它直接傳回了 Eloquent 模型。如果模型的 `broadcastOn` 方法傳回 Eloquent 模型執行個體（或該方法傳回的陣列中包含它），Laravel 會自動使用模型的類別名稱與主鍵識別碼作為頻道名稱，為該模型具現化私人頻道執行個體。

因此，`id` 為 `1` 的 `App\Models\User` 模型會被轉換成名稱為 `App.Models.User.1` 的 `Illuminate\Broadcasting\PrivateChannel` 執行個體。當然，除了從模型的 `broadcastOn` 方法傳回 Eloquent 模型執行個體外，您也可以傳回完整的 `Channel` 執行個體，以便完全控制模型的頻道名稱：

```php
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channels that model events should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(string $event): array
{
    return [
        new PrivateChannel('user.'.$this->id)
    ];
}
```

如果您打算從模型的 `broadcastOn` 方法明確傳回頻道執行個體，您可以將 Eloquent 模型執行個體傳遞給頻道的建構函式。這麼做時，Laravel 會使用上述的模型頻道慣例，將 Eloquent 模型轉換成頻道名稱字串：

```php
return [new Channel($this->user)];
```

如果您需要判斷模型的頻道名稱，您可以在任何模型執行個體上呼叫 `broadcastChannel` 方法。例如，對於 `id` 為 `1` 的 `App\Models\User` 模型，此方法會傳回字串 `App.Models.User.1`：

```php
$user->broadcastChannel();
```

<a name="model-broadcasting-event-conventions"></a>
#### 事件慣例

由於模型廣播事件與應用程式 `App\Events` 目錄中的「實際」事件沒有關聯，它們會依慣例被指派名稱與酬載。Laravel 的慣例是使用模型的類別名稱（不包含命名空間）以及觸發廣播的模型事件名稱來廣播事件。

因此，舉例來說，對 `App\Models\Post` 模型的更新會以 `PostUpdated` 向您的用戶端應用程式廣播事件，酬載如下：

```json
{
    "model": {
        "id": 1,
        "title": "My first post"
        ...
    },
    ...
    "socket": "someSocketId"
}
```

刪除 `App\Models\User` 模型會廣播名為 `UserDeleted` 的事件。

如果您願意，您可以在模型中加入 `broadcastAs` 與 `broadcastWith` 方法來定義自訂的廣播名稱與酬載。這些方法會接收正在發生的模型事件／操作名稱，讓您可以為每個模型操作自訂事件的名稱與酬載。如果 `broadcastAs` 方法傳回 `null`，Laravel 在廣播事件時會使用上述的模型廣播事件名稱慣例：

```php
/**
 * The model event's broadcast name.
 */
public function broadcastAs(string $event): string|null
{
    return match ($event) {
        'created' => 'post.created',
        default => null,
    };
}

/**
 * Get the data to broadcast for the model.
 *
 * @return array<string, mixed>
 */
public function broadcastWith(string $event): array
{
    return match ($event) {
        'created' => ['title' => $this->title],
        default => ['model' => $this],
    };
}
```

<a name="listening-for-model-broadcasts"></a>
### 監聽模型廣播

將 `BroadcastsEvents` trait 加入模型並定義模型的 `broadcastOn` 方法後，您就可以在用戶端應用程式中開始監聽廣播的模型事件。在開始之前，您可能想先查看關於[監聽事件](#listening-for-events)的完整說明文件。

首先，使用 `private` 方法取得頻道執行個體，然後呼叫 `listen` 方法來監聽指定的事件。通常，傳遞給 `private` 方法的頻道名稱應該與 Laravel 的[模型廣播慣例](#model-broadcasting-conventions)相符。

取得頻道執行個體後，您可以使用 `listen` 方法來監聽特定事件。由於模型廣播事件與應用程式 `App\Events` 目錄中的「實際」事件沒有關聯，[事件名稱](#model-broadcasting-event-conventions)必須以 `.` 作為前置字元，表示它不屬於特定的命名空間。每個模型廣播事件都有一個 `model` 屬性，其中包含模型的所有可廣播屬性：

```js
Echo.private(`App.Models.User.${this.user.id}`)
    .listen('.UserUpdated', (e) => {
        console.log(e.model);
    });
```

<a name="model-broadcasts-with-react-or-vue"></a>
#### 使用 React、Vue 或 Svelte

如果您使用 React、Vue 或 Svelte，您可以使用 Laravel Echo 內附的 `useEchoModel` hook 輕鬆監聽模型廣播：

```js tab=React
import { useEchoModel } from "@laravel/echo-react";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoModel } from "@laravel/echo-vue";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoModel } from "@laravel/echo-svelte";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
</script>
```

您也可以指定模型事件酬載資料的形狀，提供更高的型別安全與編輯便利性：

```ts
type User = {
    id: number;
    name: string;
    email: string;
};

useEchoModel<User, "App.Models.User">("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model.id);
    console.log(e.model.name);
});
```

<a name="client-events"></a>
## 用戶端事件

> [!NOTE]
> 使用 [Pusher Channels](https://pusher.com/channels) 時，您必須在[應用程式儀表板](https://dashboard.pusher.com/)的「App Settings」區段中啟用「Client Events」選項，才能傳送用戶端事件。

有時您可能想將事件廣播給其他已連線的用戶端，而完全不經過您的 Laravel 應用程式。這對於「輸入中」通知等情況特別有用，您想提醒應用程式的使用者，另一位使用者正在特定畫面上輸入訊息。

若要廣播用戶端事件，您可以使用 Echo 的 `whisper` 方法：

```js tab=JavaScript
Echo.private(`chat.${roomId}`)
    .whisper('typing', {
        name: this.user.name
    });
```

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
</script>
```

若要監聽用戶端事件，您可以使用 `listenForWhisper` 方法：

```js tab=JavaScript
Echo.private(`chat.${roomId}`)
    .listenForWhisper('typing', (e) => {
        console.log(e.name);
    });
```

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
</script>
```

<a name="notifications"></a>
## 通知

將事件廣播與[通知](/docs/{{version}}/notifications)搭配使用，您的 JavaScript 應用程式就能在發生新通知時收到它們，而不需要重新整理頁面。在開始之前，請務必閱讀關於使用[廣播通知管道](/docs/{{version}}/notifications#broadcast-notifications)的說明文件。

設定通知使用廣播頻道後，您可以使用 Echo 的 `notification` 方法來監聽廣播事件。請記住，頻道名稱應該與接收通知之實體的類別名稱相符：

```js tab=JavaScript
Echo.private(`App.Models.User.${userId}`)
    .notification((notification) => {
        console.log(notification.type);
    });
```

```js tab=React
import { useEchoModel } from "@laravel/echo-react";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoModel } from "@laravel/echo-vue";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoModel } from "@laravel/echo-svelte";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
</script>
```

在此範例中，透過 `broadcast` 頻道傳送給 `App\Models\User` 執行個體的所有通知都會由該回呼接收。應用程式的 `routes/channels.php` 檔案中已包含 `App.Models.User.{id}` 頻道的頻道授權回呼。

<a name="stop-listening-for-notifications"></a>
#### 停止監聽通知

如果您想停止監聽通知而不[離開頻道](#leaving-a-channel)，您可以使用 `stopListeningForNotification` 方法：

```js
const callback = (notification) => {
    console.log(notification.type);
}

// Start listening...
Echo.private(`App.Models.User.${userId}`)
    .notification(callback);

// Stop listening (callback must be the same)...
Echo.private(`App.Models.User.${userId}`)
    .stopListeningForNotification(callback);
```
