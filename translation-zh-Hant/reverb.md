# Laravel Reverb

- [簡介](#introduction)
- [安裝](#installation)
- [設定](#configuration)
    - [應用程式認證資料](#application-credentials)
    - [允許的來源](#allowed-origins)
    - [其他應用程式](#additional-applications)
    - [SSL](#ssl)
- [執行伺服器](#running-server)
    - [偵錯](#debugging)
    - [重新啟動](#restarting)
- [監控](#monitoring)
- [在正式環境中執行 Reverb](#production)
    - [開啟的檔案](#open-files)
    - [事件迴圈](#event-loop)
    - [Web 伺服器](#web-server)
    - [連接埠](#ports)
    - [處理程序管理](#process-management)
    - [擴充](#scaling)
- [事件](#events)

<a name="introduction"></a>
## 簡介

[Laravel Reverb](https://github.com/laravel/reverb) 將極速且可擴充的即時 WebSocket 通訊直接帶入您的 Laravel 應用程式，並與 Laravel 既有的[事件廣播工具](/docs/{{version}}/broadcasting)套件無縫整合。

<a name="installation"></a>
## 安裝

您可以使用 `install:broadcasting` Artisan 指令來安裝 Reverb：

```shell
php artisan install:broadcasting
```

<a name="configuration"></a>
## 設定

在幕後，`install:broadcasting` Artisan 指令會執行 `reverb:install` 指令，該指令會以一套合理的預設設定選項安裝 Reverb。如果您想進行任何設定變更，可以更新 Reverb 的環境變數，或更新 `config/reverb.php` 設定檔。

<a name="application-credentials"></a>
### 應用程式認證資料

為了與 Reverb 建立連線，用戶端與伺服器之間必須交換一組 Reverb「應用程式」認證資料。這些認證資料在伺服器上設定，並用於驗證來自用戶端的請求。您可以使用下列環境變數來定義這些認證資料：

```ini
REVERB_APP_ID=my-app-id
REVERB_APP_KEY=my-app-key
REVERB_APP_SECRET=my-app-secret
```

<a name="allowed-origins"></a>
### 允許的來源

您也可以透過更新 `config/reverb.php` 設定檔中 `apps` 區段內的 `allowed_origins` 設定值，來定義用戶端請求可能來自的來源。任何未列入您允許來源清單的來源所發出的請求都會被拒絕。您可以使用 `*` 來允許所有來源：

```php
'apps' => [
    [
        'app_id' => 'my-app-id',
        'allowed_origins' => ['laravel.com'],
        // ...
    ]
]
```

<a name="additional-applications"></a>
### 其他應用程式

一般而言，Reverb 會為安裝所在的應用程式提供 WebSocket 伺服器。不過，使用單一 Reverb 安裝來服務多個應用程式是可行的。

例如，您可能希望維護單一 Laravel 應用程式，並透過 Reverb 為多個應用程式提供 WebSocket 連線能力。這可以在應用程式的 `config/reverb.php` 設定檔中定義多個 `apps` 來達成：

```php
'apps' => [
    [
        'app_id' => 'my-app-one',
        // ...
    ],
    [
        'app_id' => 'my-app-two',
        // ...
    ],
],
```

<a name="ssl"></a>
### SSL

在大多數情況下，安全的 WebSocket 連線會由上游的 Web 伺服器（Nginx 等）處理，之後才將請求代理至您的 Reverb 伺服器。

不過，有時（例如在本機開發期間）讓 Reverb 伺服器直接處理安全連線會很方便。如果您使用 [Laravel Herd 的](https://herd.laravel.com)安全網站功能，或您使用 [Laravel Valet](/docs/{{version}}/valet) 並已對應用程式執行[安全化指令](/docs/{{version}}/valet#securing-sites)，就可以使用為您的網站產生的 Herd / Valet 憑證來保護 Reverb 連線。若要這麼做，請將 `REVERB_HOST` 環境變數設為您網站的主機名稱，或在啟動 Reverb 伺服器時明確傳入主機名稱選項：

```shell
php artisan reverb:start --host="0.0.0.0" --port=8080 --hostname="laravel.test"
```

由於 Herd 與 Valet 網域會解析為 `localhost`，執行上述指令後，您的 Reverb 伺服器將可透過安全 WebSocket 協定（`wss`）在 `wss://laravel.test:8080` 存取。

您也可以在應用程式的 `config/reverb.php` 設定檔中定義 `tls` 選項來手動選擇憑證。在 `tls` 選項陣列中，您可以使用 [PHP 的 SSL 情境選項](https://www.php.net/manual/en/context.ssl.php)所支援的任何選項：

```php
'options' => [
    'tls' => [
        'local_cert' => '/path/to/cert.pem'
    ],
],
```

<a name="running-server"></a>
## 執行伺服器

您可以使用 `reverb:start` Artisan 指令來啟動 Reverb 伺服器：

```shell
php artisan reverb:start
```

依預設，Reverb 伺服器會在 `0.0.0.0:8080` 啟動，使其可從所有網路介面存取。

如果您需要指定自訂的主機或連接埠，可以在啟動伺服器時透過 `--host` 與 `--port` 選項來指定：

```shell
php artisan reverb:start --host=127.0.0.1 --port=9000
```

或者，您可以在應用程式的 `.env` 設定檔中定義 `REVERB_SERVER_HOST` 與 `REVERB_SERVER_PORT` 環境變數。

`REVERB_SERVER_HOST` 與 `REVERB_SERVER_PORT` 環境變數不應與 `REVERB_HOST` 及 `REVERB_PORT` 混淆。前者指定執行 Reverb 伺服器本身的主機與連接埠，而後者則指示 Laravel 應該將廣播訊息傳送到何處。例如，在正式環境中，您可以將連接埠 `443` 上公開 Reverb 主機名稱的請求路由到執行於 `0.0.0.0:8080` 的 Reverb 伺服器。在此情況下，您的環境變數會定義如下：

```ini
REVERB_SERVER_HOST=0.0.0.0
REVERB_SERVER_PORT=8080

REVERB_HOST=ws.laravel.com
REVERB_PORT=443
```

<a name="debugging"></a>
### 偵錯

為了提升效能，Reverb 依預設不會輸出任何偵錯資訊。如果您想查看流經 Reverb 伺服器的資料串流，可以為 `reverb:start` 指令提供 `--debug` 選項：

```shell
php artisan reverb:start --debug
```

<a name="restarting"></a>
### 重新啟動

由於 Reverb 是長時間執行的處理程序，除非透過 `reverb:restart` Artisan 指令重新啟動伺服器，否則您的程式碼變更不會生效。

`reverb:restart` 指令會確保在停止伺服器前優雅地終止所有連線。如果您使用 Supervisor 之類的處理程序管理程式來執行 Reverb，則在所有連線終止後，處理程序管理程式會自動重新啟動伺服器：

```shell
php artisan reverb:restart
```

<a name="monitoring"></a>
## 監控

Reverb 可以透過與 [Laravel Pulse](/docs/{{version}}/pulse) 的整合來監控。啟用 Reverb 的 Pulse 整合後，您就可以追蹤伺服器正在處理的連線與訊息數量。

若要啟用此整合，您應先確保已[安裝 Pulse](/docs/{{version}}/pulse#installation)。然後，將 Reverb 的任何記錄器加入應用程式的 `config/pulse.php` 設定檔：

```php
use Laravel\Reverb\Pulse\Recorders\ReverbConnections;
use Laravel\Reverb\Pulse\Recorders\ReverbMessages;

'recorders' => [
    ReverbConnections::class => [
        'sample_rate' => 1,
    ],

    ReverbMessages::class => [
        'sample_rate' => 1,
    ],

    // ...
],
```

接下來，將每個記錄器對應的 Pulse 卡片加入您的 [Pulse 儀表板](/docs/{{version}}/pulse#dashboard-customization)：

```blade
<x-pulse>
    <livewire:reverb.connections cols="full" />
    <livewire:reverb.messages cols="full" />
    ...
</x-pulse>
```

連線活動是透過定期輪詢新的更新來記錄。為了確保此資訊正確顯示在 Pulse 儀表板上，您必須在 Reverb 伺服器上執行 `pulse:check` 常駐程式。如果您以[水平擴充](#scaling)的設定執行 Reverb，則應只在其中一部伺服器上執行此常駐程式。

<a name="production"></a>
## 在正式環境中執行 Reverb

由於 WebSocket 伺服器長時間執行的特性，您可能需要對伺服器與託管環境進行一些最佳化，以確保您的 Reverb 伺服器能依據伺服器的可用資源，有效處理最佳數量的連線。

> [!NOTE]
> [Laravel Cloud](https://cloud.laravel.com) 提供由 Laravel Reverb 叢集驅動的全代管 WebSocket 基礎架構，讓您無須管理基礎架構即可擴充並推出啟用 Reverb 的應用程式。

<a name="open-files"></a>
### 開啟的檔案

每個 WebSocket 連線都會保留在記憶體中，直到用戶端或伺服器中斷連線。在 Unix 與類 Unix 環境中，每個連線都由一個檔案表示。不過，作業系統層級與應用程式層級通常都會限制允許開啟的檔案數量。

<a name="operating-system"></a>
#### 作業系統

在以 Unix 為基礎的作業系統上，您可以使用 `ulimit` 指令來判斷允許開啟的檔案數量：

```shell
ulimit -n
```

此指令會顯示不同使用者允許的開啟檔案限制。您可以透過編輯 `/etc/security/limits.conf` 檔案來更新這些值。例如，將 `forge` 使用者的開啟檔案上限更新為 10,000，看起來會如下所示：

```ini
# /etc/security/limits.conf
forge        soft  nofile  10000
forge        hard  nofile  10000
```

<a name="event-loop"></a>
### 事件迴圈

在底層，Reverb 使用 ReactPHP 事件迴圈來管理伺服器上的 WebSocket 連線。依預設，此事件迴圈由 `stream_select` 驅動，不需要任何額外擴充功能。不過，`stream_select` 通常限制為 1,024 個開啟的檔案。因此，如果您打算處理超過 1,000 個並行連線，就需要使用不受相同限制約束的替代事件迴圈。

Reverb 會在可用時自動切換到由 `ext-uv` 驅動的迴圈。此 PHP 擴充功能可透過 PECL 安裝：

```shell
pecl install uv
```

<a name="web-server"></a>
### Web 伺服器

在大多數情況下，Reverb 會執行在伺服器上一個未對外開放的連接埠。因此，為了將流量路由到 Reverb，您應設定反向代理。假設 Reverb 執行於主機 `0.0.0.0` 與連接埠 `8080`，且您的伺服器使用 Nginx Web 伺服器，則可以使用下列 Nginx 網站設定來為您的 Reverb 伺服器定義反向代理：

```nginx
server {
    ...

    location / {
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header Scheme $scheme;
        proxy_set_header SERVER_PORT $server_port;
        proxy_set_header REMOTE_ADDR $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";

        proxy_pass http://0.0.0.0:8080;
    }

    ...
}
```

> [!WARNING]
> Reverb 在 `/app` 監聽 WebSocket 連線，並在 `/apps` 處理 API 請求。您應確保處理 Reverb 請求的 Web 伺服器能夠提供這兩個 URI 的服務。如果您使用 [Laravel Forge](https://forge.laravel.com) 管理伺服器，您的 Reverb 伺服器依預設就會正確設定。

一般而言，Web 伺服器會設定允許連線數量的限制，以防止伺服器超載。若要將 Nginx Web 伺服器上允許的連線數量提高到 10,000，應更新 `nginx.conf` 檔案中的 `worker_rlimit_nofile` 與 `worker_connections` 值：

```nginx
user forge;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
worker_rlimit_nofile 10000;

events {
  worker_connections 10000;
  multi_accept on;
}
```

上述設定最多可允許每個處理程序產生 10,000 個 Nginx worker。此外，此設定會將 Nginx 的開啟檔案上限設為 10,000。

<a name="ports"></a>
### 連接埠

以 Unix 為基礎的作業系統通常會限制伺服器上可開啟的連接埠數量。您可以透過下列指令查看目前允許的範圍：

```shell
cat /proc/sys/net/ipv4/ip_local_port_range
# 32768	60999
```

上述輸出顯示伺服器最多可處理 28,231（60,999 - 32,768）個連線，因為每個連線都需要一個可用連接埠。雖然我們建議使用[水平擴充](#scaling)來增加允許的連線數量，您仍可以更新伺服器 `/etc/sysctl.conf` 設定檔中允許的連接埠範圍，來增加可用的開放連接埠數量。

<a name="process-management"></a>
### 處理程序管理

在大多數情況下，您應使用 Supervisor 之類的處理程序管理程式來確保 Reverb 伺服器持續執行。如果您使用 Supervisor 執行 Reverb，應更新伺服器 `supervisor.conf` 檔案中的 `minfds` 設定，以確保 Supervisor 能夠開啟處理 Reverb 伺服器連線所需的檔案：

```ini
[supervisord]
...
minfds=10000
```

<a name="scaling"></a>
### 擴充

如果您需要處理超過單一伺服器所能允許的連線數量，您可以水平擴充 Reverb 伺服器。Reverb 利用 Redis 的發佈／訂閱功能，能夠跨多部伺服器管理連線。當您應用程式的其中一部 Reverb 伺服器收到訊息時，該伺服器會使用 Redis 將傳入的訊息發佈到所有其他伺服器。

若要啟用水平擴充，您應在應用程式的 `.env` 設定檔中將 `REVERB_SCALING_ENABLED` 環境變數設為 `true`：

```env
REVERB_SCALING_ENABLED=true
```

接著，您應準備一部專用的集中式 Redis 伺服器，所有 Reverb 伺服器都會與之通訊。Reverb 會使用[應用程式設定的預設 Redis 連線](/docs/{{version}}/redis#configuration)將訊息發佈到所有 Reverb 伺服器。

一旦啟用 Reverb 的擴充選項並設定好 Redis 伺服器後，您只需在能夠與 Redis 伺服器通訊的多部伺服器上叫用 `reverb:start` 指令即可。這些 Reverb 伺服器應放置在負載平衡器後方，由負載平衡器將傳入的請求平均分配給各伺服器。

<a name="events"></a>
## 事件

Reverb 會在連線與訊息處理的生命週期期間派送內部事件。您可以[監聽這些事件](/docs/{{version}}/events)，以便在管理連線或交換訊息時執行動作。

下列事件由 Reverb 派送：

#### `Laravel\Reverb\Events\ChannelCreated`

當頻道建立時派送。這通常發生在第一個連線訂閱特定頻道時。此事件會接收 `Laravel\Reverb\Protocols\Pusher\Channel` 執行個體。

#### `Laravel\Reverb\Events\ChannelRemoved`

當頻道移除時派送。這通常發生在最後一個連線取消訂閱頻道時。此事件會接收 `Laravel\Reverb\Protocols\Pusher\Channel` 執行個體。

#### `Laravel\Reverb\Events\ConnectionPruned`

當伺服器修剪過期連線時派送。此事件會接收 `Laravel\Reverb\Contracts\Connection` 執行個體。

#### `Laravel\Reverb\Events\MessageReceived`

當從用戶端連線收到訊息時派送。此事件會接收 `Laravel\Reverb\Contracts\Connection` 執行個體與原始字串 `$message`。

#### `Laravel\Reverb\Events\MessageSent`

當訊息傳送到用戶端連線時派送。此事件會接收 `Laravel\Reverb\Contracts\Connection` 執行個體與原始字串 `$message`。
