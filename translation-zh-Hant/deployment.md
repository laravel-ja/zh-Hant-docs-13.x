# 部署

- [簡介](#introduction)
- [伺服器需求](#server-requirements)
    - [Laravel PHP 需求](#laravel-php-requirements)
- [伺服器設定](#server-configuration)
    - [Nginx](#nginx)
    - [FrankenPHP](#frankenphp)
    - [目錄權限](#directory-permissions)
- [最佳化](#optimization)
    - [快取設定](#optimizing-configuration-loading)
    - [快取事件](#caching-events)
    - [快取路由](#optimizing-route-loading)
    - [快取視圖](#optimizing-view-loading)
- [重新載入服務](#reloading-services)
- [除錯模式](#debug-mode)
- [健康狀態路由](#the-health-route)
- [使用 Laravel Cloud 或 Forge 部署](#deploying-with-cloud-or-forge)

<a name="introduction"></a>
## 簡介

當您準備將 Laravel 應用程式部署到正式環境時，您可以採取一些重要措施，確保應用程式盡可能有效率地運作。在本文件中，我們將介紹一些實用的起點，協助您確保 Laravel 應用程式能夠正確地部署。

<a name="server-requirements"></a>
## 伺服器需求

<a name="laravel-php-requirements"></a>
### Laravel PHP 需求

Laravel 13 需要 PHP 8.3 或更高版本。您的伺服器必須執行受支援的 PHP 版本，並具備 Laravel 框架所需的 PHP 擴充功能。

對 Laravel 13 而言，最低的 PHP 需求為：

<div class="content-list" markdown="1">

- PHP >= 8.3

</div>

Laravel 另外還需要下列 PHP 擴充功能：

<div class="content-list" markdown="1">

- Ctype PHP 擴充功能
- cURL PHP 擴充功能
- DOM PHP 擴充功能
- Fileinfo PHP 擴充功能
- Filter PHP 擴充功能
- Hash PHP 擴充功能
- Mbstring PHP 擴充功能
- OpenSSL PHP 擴充功能
- PCRE PHP 擴充功能
- PDO PHP 擴充功能
- Session PHP 擴充功能
- Tokenizer PHP 擴充功能
- XML PHP 擴充功能

</div>

您可以使用下列方式檢查伺服器上安裝的 PHP 版本：

```shell
php -v
```

您的 PHP 版本必須為 8.3 或更高版本，才能執行 Laravel 13。

<a name="server-configuration"></a>
## 伺服器設定

<a name="nginx"></a>
### Nginx

如果您要將應用程式部署到執行 Nginx 的伺服器，您可以將下列設定檔作為設定網頁伺服器的起點。這個檔案很可能需要依您伺服器的設定進行自訂。**如果您希望有人協助管理伺服器，不妨考慮使用全代管的 Laravel 平台，例如 [Laravel Cloud](https://cloud.laravel.com)。**

請確保您的網頁伺服器（如下列設定所示）將所有請求導向應用程式的 `public/index.php` 檔案。您絕不應該嘗試將 `index.php` 檔案移到專案的根目錄，因為從專案根目錄提供應用程式服務，會讓許多敏感的設定檔暴露於公開的網際網路中：

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com;
    root /srv/example.com/public;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_buffer_size 32k;
        fastcgi_buffers 8 32k;
        fastcgi_busy_buffers_size 64k;
        fastcgi_hide_header X-Powered-By;
    }

    location ~ \.php$ {
        return 404;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

<a name="frankenphp"></a>
### FrankenPHP

[FrankenPHP](https://frankenphp.dev/) 也可以用來提供 Laravel 應用程式的服務。FrankenPHP 是一套以 Go 撰寫的現代 PHP 應用程式伺服器。若要使用 FrankenPHP 提供 Laravel PHP 應用程式的服務，您只需叫用其 `php-server` 指令：

```shell
frankenphp php-server -r public/
```

若要善用 FrankenPHP 支援的更強大功能，例如其 [Laravel Octane](/docs/{{version}}/octane) 整合、HTTP/3、現代壓縮，或將 Laravel 應用程式封裝為獨立二進位檔的能力，請參閱 FrankenPHP 的 [Laravel 說明文件](https://frankenphp.dev/docs/laravel/)。

<a name="directory-permissions"></a>
### 目錄權限

Laravel 需要寫入 `bootstrap/cache` 與 `storage` 目錄，因此您應確保網頁伺服器處理程序的擁有者具有寫入這些目錄的權限。

<a name="optimization"></a>
## 最佳化

當您將應用程式部署到正式環境時，有許多檔案應該被快取，包括您的設定、事件、路由與視圖。Laravel 提供了一個方便且單一的 `optimize` Artisan 指令，可快取所有這些檔案。這個指令通常應在應用程式的部署流程中叫用：

```shell
php artisan optimize
```

`optimize:clear` 方法可用來移除 `optimize` 指令產生的所有快取檔案，以及預設快取驅動程式中的所有索引鍵：

```shell
php artisan optimize:clear
```

在下列說明文件中，我們將討論 `optimize` 指令所執行的各個細部最佳化指令。

<a name="optimizing-configuration-loading"></a>
### 快取設定

當您將應用程式部署到正式環境時，您應確保在部署流程中執行 `config:cache` Artisan 指令：

```shell
php artisan config:cache
```

這個指令會將 Laravel 的所有設定檔合併為單一快取檔案，大幅減少框架在載入設定值時必須往返檔案系統的次數。

> [!WARNING]
> 如果您在部署流程中執行 `config:cache` 指令，您應確保只在設定檔內呼叫 `env` 函式。設定一經快取後，`.env` 檔案將不會被載入，而所有針對 `.env` 變數對 `env` 函式的呼叫都會傳回 `null`。

<a name="caching-events"></a>
### 快取事件

您應在部署流程中快取應用程式自動探索的事件與監聽器對應關係。這可以透過在部署期間叫用 `event:cache` Artisan 指令來完成：

```shell
php artisan event:cache
```

<a name="optimizing-route-loading"></a>
### 快取路由

如果您正在建置具有大量路由的大型應用程式，您應確保在部署流程中執行 `route:cache` Artisan 指令：

```shell
php artisan route:cache
```

這個指令會將您所有的路由註冊精簡為快取檔案中的單一方法呼叫，在註冊數百個路由時提升路由註冊的效能。

<a name="optimizing-view-loading"></a>
### 快取視圖

當您將應用程式部署到正式環境時，您應確保在部署流程中執行 `view:cache` Artisan 指令：

```shell
php artisan view:cache
```

這個指令會預先編譯您所有的 Blade 視圖，使其不需要視需要編譯，進而提升每個傳回視圖之請求的效能。

<a name="reloading-services"></a>
## 重新載入服務

> [!NOTE]
> 當部署到 [Laravel Cloud](https://cloud.laravel.com) 時，不需要使用 `reload` 指令，因為所有服務的優雅重新載入會自動處理。

部署應用程式的新版本後，任何長時間執行的服務（例如佇列工作者、Laravel Reverb 或 Laravel Octane）都應重新載入／重新啟動，以使用新的程式碼。Laravel 提供了單一的 `reload` Artisan 指令，會終止這些服務：

```shell
php artisan reload
```

如果您未使用 [Laravel Cloud](https://cloud.laravel.com)，您應手動設定一個處理程序監視器，能夠偵測您可重新載入的處理程序何時結束，並自動重新啟動它們。

<a name="debug-mode"></a>
## 除錯模式

您 `config/app.php` 設定檔中的除錯選項，決定了錯誤實際上會向使用者顯示多少資訊。根據預設，這個選項會依循儲存在應用程式 `.env` 檔案中的 `APP_DEBUG` 環境變數值。

> [!WARNING]
> **在您的正式環境中，這個值應一律為 `false`。如果在正式環境中將 `APP_DEBUG` 變數設為 `true`，您可能會將敏感的設定值暴露給應用程式的終端使用者。**

<a name="the-health-route"></a>
## 健康狀態路由

Laravel 內建了一個健康檢查路由，可用來監控應用程式的狀態。在正式環境中，這個路由可用來向運作時間監視器、負載平衡器，或 Kubernetes 等協調系統回報應用程式的狀態。

根據預設，健康檢查路由提供於 `/up`，如果應用程式在沒有例外的情況下啟動完成，就會傳回 200 HTTP 回應。否則，將會傳回 500 HTTP 回應。您可以在應用程式的 `bootstrap/app` 檔案中設定這個路由的 URI：

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up', // [tl! remove]
    health: '/status', // [tl! add]
)
```

當對這個路由發出 HTTP 請求時，Laravel 也會派送 `Illuminate\Foundation\Events\DiagnosingHealth` 事件，讓您能執行與應用程式相關的其他健康檢查。在此事件的[監聽器](/docs/{{version}}/events)中，您可以檢查應用程式的資料庫或快取狀態。如果您偵測到應用程式有問題，只需從監聽器擲出例外即可。

<a name="deploying-with-cloud-or-forge"></a>
## 使用 Laravel Cloud 或 Forge 部署

<a name="laravel-cloud"></a>
#### Laravel Cloud

如果您想要一個專為 Laravel 調校、全代管且可自動擴充的部署平台，請參考 [Laravel Cloud](https://cloud.laravel.com)。Laravel Cloud 是一個強健的 Laravel 部署平台，提供代管運算、資料庫、快取與物件儲存。

在 Cloud 上啟動您的 Laravel 應用程式，體驗可擴充的簡潔性所帶來的魅力。Laravel Cloud 由 Laravel 的創作者精心調校，能與框架無縫搭配運作，讓您可以照常撰寫 Laravel 應用程式，就像您習慣的一樣。

<a name="laravel-forge"></a>
#### Laravel Forge

如果您偏好管理自己的伺服器，但對於設定執行強健 Laravel 應用程式所需的各種服務感到不拿手，[Laravel Forge](https://forge.laravel.com) 是適用於 Laravel 應用程式的 VPS 伺服器管理平台。

Laravel Forge 可以在各種基礎設施提供者（例如 DigitalOcean、Linode、AWS 等）上建立伺服器。此外，Forge 會安裝並管理建置強健 Laravel 應用程式所需的所有工具，例如 Nginx、MySQL、Redis、Memcached、Beanstalk 等。
