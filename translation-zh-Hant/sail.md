# Laravel Sail

- [簡介](#introduction)
- [安裝與設定](#installation)
    - [重建 Sail 映像檔](#rebuilding-sail-images)
    - [設定 Shell 別名](#configuring-a-shell-alias)
- [啟動與停止 Sail](#starting-and-stopping-sail)
- [執行指令](#executing-sail-commands)
    - [執行 PHP 指令](#executing-php-commands)
    - [執行 Composer 指令](#executing-composer-commands)
    - [執行 Artisan 指令](#executing-artisan-commands)
    - [執行 Node / NPM 指令](#executing-node-npm-commands)
- [與資料庫互動](#interacting-with-sail-databases)
    - [MySQL](#mysql)
    - [MongoDB](#mongodb)
    - [Redis](#redis)
    - [Valkey](#valkey)
    - [Meilisearch](#meilisearch)
    - [Typesense](#typesense)
- [檔案儲存](#file-storage)
- [執行測試](#running-tests)
    - [Laravel Dusk](#laravel-dusk)
- [預覽電子郵件](#previewing-emails)
- [容器 CLI](#sail-container-cli)
- [PHP 版本](#sail-php-versions)
    - [其他 PHP 擴充功能](#sail-php-extensions)
- [Node 版本](#sail-node-versions)
- [分享您的網站](#sharing-your-site)
- [使用 Xdebug 除錯](#debugging-with-xdebug)
    - [Xdebug CLI 用法](#xdebug-cli-usage)
    - [Xdebug 瀏覽器用法](#xdebug-browser-usage)
- [自訂](#sail-customization)

<a name="introduction"></a>
## 簡介

[Laravel Sail](https://github.com/laravel/sail) 是一個輕量的命令列介面，用來與 Laravel 預設的 Docker 開發環境互動。Sail 提供了絕佳的起點，讓您使用 PHP、MySQL 與 Redis 建置 Laravel 應用程式，而無須事先具備 Docker 經驗。

本質上，Sail 就是儲存在您專案根目錄的 `compose.yaml` 檔案與 `sail` 指令碼。`sail` 指令碼提供一個 CLI，內含便利的方法，可與 `compose.yaml` 檔案所定義的 Docker 容器互動。

Laravel Sail 支援 macOS、Linux 與 Windows（透過 [WSL2](https://docs.microsoft.com/en-us/windows/wsl/about)）。

<a name="installation"></a>
## 安裝與設定

您可以使用 Composer 套件管理工具來安裝 Sail：

```shell
composer require laravel/sail --dev
```

安裝 Sail 之後，您可以執行 `sail:install` Artisan 指令。此指令會將 Sail 的 `compose.yaml` 檔案發佈至您的應用程式根目錄，並修改您的 `.env` 檔案，加入連線至 Docker 服務所需的環境變數：

```shell
php artisan sail:install
```

最後，您可以啟動 Sail。若要繼續學習如何使用 Sail，請繼續閱讀本說明文件的其餘部分：

```shell
./vendor/bin/sail up
```

> [!WARNING]
> 如果您在 Linux 上使用 Docker Desktop，您應該執行下列指令來使用 `default` Docker 環境（context）：`docker context use default`。此外，如果您在容器內遇到檔案權限錯誤，您可能需要將 `SUPERVISOR_PHP_USER` 環境變數設定為 `root`。

<a name="adding-additional-services"></a>
#### 新增其他服務

如果您想將其他服務新增至現有的 Sail 安裝，您可以執行 `sail:add` Artisan 指令：

```shell
php artisan sail:add
```

<a name="using-devcontainers"></a>
#### 使用 Devcontainers

如果您想在 [Devcontainer](https://code.visualstudio.com/docs/remote/containers) 中開發，您可以為 `sail:install` 指令提供 `--devcontainer` 選項。`--devcontainer` 選項會指示 `sail:install` 指令將預設的 `.devcontainer/devcontainer.json ` 檔案發佈至您的應用程式根目錄：

```shell
php artisan sail:install --devcontainer
```

<a name="rebuilding-sail-images"></a>
### 重建 Sail 映像檔

有時您可能想完全重建 Sail 映像檔，以確保映像檔中的所有套件與軟體都是最新狀態。您可以使用 `build` 指令來完成：

```shell
docker compose down -v

sail build --no-cache

sail up
```

<a name="configuring-a-shell-alias"></a>
### 設定 Shell 別名

預設情況下，Sail 指令是透過所有新 Laravel 應用程式皆包含的 `vendor/bin/sail` 指令碼來叫用：

```shell
./vendor/bin/sail up
```

然而，您可能不想反覆輸入 `vendor/bin/sail` 來執行 Sail 指令，而是希望設定一個 Shell 別名，讓您能更輕鬆地執行 Sail 的指令：

```shell
alias sail='sh $([ -f sail ] && echo sail || echo vendor/bin/sail)'
```

為了確保這個別名隨時可用，您可以將其加入您主目錄中的 Shell 設定檔（例如 `~/.zshrc` 或 `~/.bashrc`），然後重新啟動您的 Shell。

設定好 Shell 別名後，您只要輸入 `sail` 即可執行 Sail 指令。本說明文件其餘的範例將假設您已設定此別名：

```shell
sail up
```

<a name="starting-and-stopping-sail"></a>
## 啟動與停止 Sail

Laravel Sail 的 `compose.yaml` 檔案定義了多種協同運作的 Docker 容器，協助您建置 Laravel 應用程式。這些容器各自是您 `compose.yaml` 檔案中 `services` 設定內的一個項目。`laravel.test` 容器是主要的應用程式容器，將會用來提供您的應用程式服務。

啟動 Sail 之前，您應確保本機上沒有其他網頁伺服器或資料庫正在執行。若要啟動應用程式 `compose.yaml` 檔案中定義的所有 Docker 容器，您應該執行 `up` 指令：

```shell
sail up
```

若要在背景啟動所有 Docker 容器，您可以「detached」模式啟動 Sail：

```shell
sail up -d
```

應用程式的容器啟動後，您可以在網頁瀏覽器中透過 http://localhost 存取專案。

若要停止所有容器，您只要按 Control + C 即可停止容器的執行。或者，如果容器在背景執行，您可以使用 `stop` 指令：

```shell
sail stop
```

<a name="executing-sail-commands"></a>
## 執行指令

使用 Laravel Sail 時，您的應用程式是在 Docker 容器內執行，並與您的本機隔離。不過，Sail 提供了便利的方式，可對您的應用程式執行各種指令，例如任意的 PHP 指令、Artisan 指令、Composer 指令與 Node / NPM 指令。

**閱讀 Laravel 說明文件時，您經常會看到未提及 Sail 的 Composer、Artisan 與 Node / NPM 指令參考。** 那些範例假設這些工具已安裝在您的本機上。如果您使用 Sail 作為本機的 Laravel 開發環境，您應該改用 Sail 來執行這些指令：

```shell
# Running Artisan commands locally...
php artisan queue:work

# Running Artisan commands within Laravel Sail...
sail artisan queue:work
```

<a name="executing-php-commands"></a>
### 執行 PHP 指令

PHP 指令可以使用 `php` 指令來執行。當然，這些指令會使用為您的應用程式設定的 PHP 版本來執行。若要進一步了解 Laravel Sail 可用的 PHP 版本，請參閱 [PHP 版本說明文件](#sail-php-versions)：

```shell
sail php --version

sail php script.php
```

<a name="executing-composer-commands"></a>
### 執行 Composer 指令

Composer 指令可以使用 `composer` 指令來執行。Laravel Sail 的應用程式容器包含 Composer 安裝：

```shell
sail composer require laravel/sanctum
```

<a name="executing-artisan-commands"></a>
### 執行 Artisan 指令

Laravel Artisan 指令可以使用 `artisan` 指令來執行：

```shell
sail artisan queue:work
```

<a name="executing-node-npm-commands"></a>
### 執行 Node / NPM 指令

Node 指令可以使用 `node` 指令來執行，而 NPM 指令則可以使用 `npm` 指令來執行：

```shell
sail node --version

sail npm run dev
```

如果您願意，也可以使用 Yarn 取代 NPM：

```shell
sail yarn
```

<a name="interacting-with-sail-databases"></a>
## 與資料庫互動

<a name="mysql"></a>
### MySQL

您可能已經注意到，應用程式的 `compose.yaml` 檔案包含 MySQL 容器的項目。此容器使用 [Docker 磁碟區](https://docs.docker.com/storage/volumes/)，因此即使停止並重新啟動容器，儲存在資料庫中的資料仍會保留。

此外，MySQL 容器第一次啟動時，會為您建立兩個資料庫。第一個資料庫以 `DB_DATABASE` 環境變數的值命名，用於您的本機開發。第二個是名為 `testing` 的專用測試資料庫，可確保您的測試不會干擾您的開發資料。

啟動容器後，您可以將應用程式 `.env` 檔案中的 `DB_HOST` 環境變數設定為 `mysql`，即可連線至應用程式內的 MySQL 執行個體。

若要從您的本機連線至應用程式的 MySQL 資料庫，您可以使用圖形化資料庫管理應用程式，例如 [TablePlus](https://tableplus.com)。預設情況下，MySQL 資料庫可透過 `localhost` 的 3306 連接埠存取，而存取認證資料對應於您的 `DB_USERNAME` 與 `DB_PASSWORD` 環境變數的值。或者，您也可以 `root` 使用者身分連線，其密碼同樣使用您的 `DB_PASSWORD` 環境變數的值。

<a name="mongodb"></a>
### MongoDB

如果您在安裝 Sail 時選擇安裝 [MongoDB](https://www.mongodb.com/) 服務，應用程式的 `compose.yaml` 檔案會包含 [MongoDB Atlas Local](https://www.mongodb.com/docs/atlas/cli/current/atlas-cli-local-cloud/) 容器的項目，該容器提供具備 [Search Indexes](https://www.mongodb.com/docs/atlas/atlas-search/) 等 Atlas 功能的 MongoDB 文件資料庫。此容器使用 [Docker 磁碟區](https://docs.docker.com/storage/volumes/)，因此即使停止並重新啟動容器，儲存在資料庫中的資料仍會保留。

啟動容器後，您可以將應用程式 `.env` 檔案中的 `MONGODB_URI` 環境變數設定為 `mongodb://mongodb:27017`，即可連線至應用程式內的 MongoDB 執行個體。身分驗證預設為停用，但您可以在啟動 `mongodb` 容器前設定 `MONGODB_USERNAME` 與 `MONGODB_PASSWORD` 環境變數來啟用身分驗證。然後，將認證資料加入連線字串：

```ini
MONGODB_USERNAME=user
MONGODB_PASSWORD=laravel
MONGODB_URI=mongodb://${MONGODB_USERNAME}:${MONGODB_PASSWORD}@mongodb:27017
```

若要讓 MongoDB 與您的應用程式無縫整合，您可以安裝 [由 MongoDB 維護的官方套件](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/)。

若要從您的本機連線至應用程式的 MongoDB 資料庫，您可以使用圖形化介面，例如 [Compass](https://www.mongodb.com/products/tools/compass)。預設情況下，MongoDB 資料庫可透過 `localhost` 的 `27017` 連接埠存取。

<a name="redis"></a>
### Redis

您的應用程式 `compose.yaml` 檔案也包含 [Redis](https://redis.io) 容器的項目。此容器使用 [Docker 磁碟區](https://docs.docker.com/storage/volumes/)，因此即使停止並重新啟動容器，儲存在您 Redis 執行個體中的資料仍會保留。啟動容器後，您可以將應用程式 `.env` 檔案中的 `REDIS_HOST` 環境變數設定為 `redis`，即可連線至應用程式內的 Redis 執行個體。

若要從您的本機連線至應用程式的 Redis 資料庫，您可以使用圖形化資料庫管理應用程式，例如 [TablePlus](https://tableplus.com)。預設情況下，Redis 資料庫可透過 `localhost` 的 6379 連接埠存取。

<a name="valkey"></a>
### Valkey

如果您在安裝 Sail 時選擇安裝 Valkey 服務，應用程式的 `compose.yaml` 檔案將包含 [Valkey](https://valkey.io/) 的項目。此容器使用 [Docker 磁碟區](https://docs.docker.com/storage/volumes/)，因此即使停止並重新啟動容器，儲存在您 Valkey 執行個體中的資料仍會保留。您可以將應用程式 `.env` 檔案中的 `REDIS_HOST` 環境變數設定為 `valkey`，即可在應用程式中連線至此容器。

若要從您的本機連線至應用程式的 Valkey 資料庫，您可以使用圖形化資料庫管理應用程式，例如 [TablePlus](https://tableplus.com)。預設情況下，Valkey 資料庫可透過 `localhost` 的 6379 連接埠存取。

<a name="meilisearch"></a>
### Meilisearch

如果您在安裝 Sail 時選擇安裝 [Meilisearch](https://www.meilisearch.com) 服務，應用程式的 `compose.yaml` 檔案將包含這個強大搜尋引擎的項目，它與 [Laravel Scout](/docs/{{version}}/scout) 整合。啟動容器後，您可以將 `MEILISEARCH_HOST` 環境變數設定為 `http://meilisearch:7700`，即可連線至應用程式內的 Meilisearch 執行個體。

從您的本機，您可以將網頁瀏覽器導覽至 `http://localhost:7700`，存取 Meilisearch 的網頁式管理面板。

<a name="typesense"></a>
### Typesense

如果您在安裝 Sail 時選擇安裝 [Typesense](https://typesense.org) 服務，應用程式的 `compose.yaml` 檔案將包含這個極速的開源搜尋引擎項目，它已原生整合 [Laravel Scout](/docs/{{version}}/scout#typesense)。啟動容器後，您可以設定下列環境變數，即可連線至應用程式內的 Typesense 執行個體：

```ini
TYPESENSE_HOST=typesense
TYPESENSE_PORT=8108
TYPESENSE_PROTOCOL=http
TYPESENSE_API_KEY=xyz
```

從您的本機，您可以透過 `http://localhost:8108` 存取 Typesense 的 API。

<a name="file-storage"></a>
## 檔案儲存

如果您打算在正式環境中執行應用程式時使用 Amazon S3 儲存檔案，您可能想在安裝 Sail 時安裝 [RustFS](https://rustfs.com) 服務。RustFS 提供與 S3 相容的 API，您可以用它搭配 Laravel 的 `s3` 檔案儲存驅動程式進行本機開發，而不必在您的正式 S3 環境中建立「測試」用的儲存桶。如果您在安裝 Sail 時選擇安裝 RustFS，應用程式的 `compose.yaml` 檔案中會新增 RustFS 設定區段。

預設情況下，應用程式的 `filesystems` 設定檔已包含 `s3` 磁碟的磁碟設定。除了使用此磁碟與 Amazon S3 互動，您也可以只修改控制其設定的相關環境變數，將它用於與任何 S3 相容的檔案儲存服務（例如 RustFS）互動。例如，使用 RustFS 時，您的檔案系統環境變數設定應定義如下：

```ini
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=sail
AWS_SECRET_ACCESS_KEY=password
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=local
AWS_ENDPOINT=http://rustfs:9000
AWS_USE_PATH_STYLE_ENDPOINT=true
```

<a name="running-tests"></a>
## 執行測試

Laravel 內建出色的測試支援，您可以使用 Sail 的 `test` 指令來執行應用程式的 [功能測試與單元測試](/docs/{{version}}/testing)。Pest / PHPUnit 所接受的任何 CLI 選項也可以傳遞給 `test` 指令：

```shell
sail test

sail test --group orders
```

Sail 的 `test` 指令等同於執行 `test` Artisan 指令：

```shell
sail artisan test
```

預設情況下，Sail 會建立專用的 `testing` 資料庫，讓您的測試不會干擾您資料庫目前的狀態。在預設的 Laravel 安裝中，Sail 也會設定您的 `phpunit.xml` 檔案，讓它在執行測試時使用此資料庫：

```xml
<env name="DB_DATABASE" value="testing"/>
```

<a name="laravel-dusk"></a>
### Laravel Dusk

[Laravel Dusk](/docs/{{version}}/dusk) 提供具表達力且易於使用的瀏覽器自動化與測試 API。得益於 Sail，您不需要在本機上安裝 Selenium 或其他工具，就能執行這些測試。若要開始，請取消註解應用程式 `compose.yaml` 檔案中的 Selenium 服務：

```yaml
selenium:
    image: 'selenium/standalone-chrome'
    extra_hosts:
      - 'host.docker.internal:host-gateway'
    volumes:
        - '/dev/shm:/dev/shm'
    networks:
        - sail
```

接著，請確保應用程式 `compose.yaml` 檔案中的 `laravel.test` 服務有 `selenium` 的 `depends_on` 項目：

```yaml
depends_on:
    - mysql
    - redis
    - selenium
```

最後，您可以啟動 Sail 並執行 `dusk` 指令，來執行您的 Dusk 測試套件：

```shell
sail dusk
```

<a name="selenium-on-apple-silicon"></a>
#### Apple Silicon 上的 Selenium

如果您的本機含有 Apple Silicon 晶片，您的 `selenium` 服務必須使用 `selenium/standalone-chromium` 映像檔：

```yaml
selenium:
    image: 'selenium/standalone-chromium'
    extra_hosts:
        - 'host.docker.internal:host-gateway'
    volumes:
        - '/dev/shm:/dev/shm'
    networks:
        - sail
```

<a name="previewing-emails"></a>
## 預覽電子郵件

Laravel Sail 的預設 `compose.yaml` 檔案包含 [Mailpit](https://github.com/axllent/mailpit) 的服務項目。Mailpit 會攔截您的應用程式在本機開發期間寄出的電子郵件，並提供便利的網頁介面，讓您在瀏覽器中預覽電子郵件訊息。使用 Sail 時，Mailpit 的預設主機為 `mailpit`，並可透過 1025 連接埠使用：

```ini
MAIL_HOST=mailpit
MAIL_PORT=1025
MAIL_ENCRYPTION=null
```

Sail 執行時，您可以透過 http://localhost:8025 存取 Mailpit 網頁介面。

如果您在安裝 Sail 時選擇安裝 [Mailtrap Local](https://github.com/mailtrap/mailtrap-local) 服務，或之後使用 `sail:add` Artisan 指令將其新增，應用程式的 `compose.yaml` 檔案將改為包含此郵件捕捉器的項目。Mailtrap Local 的預設主機為 `mailtrap-local`，並可透過 3535 連接埠使用：

```ini
MAIL_HOST=mailtrap-local
MAIL_PORT=3535
```

Sail 執行時，您可以透過 http://localhost:3550 存取 Mailtrap Local 網頁介面。

<a name="sail-container-cli"></a>
## 容器 CLI

有時您可能想在應用程式的容器內啟動 Bash 工作階段。您可以使用 `shell` 指令連線至應用程式的容器，讓您檢查容器內的檔案與已安裝的服務，並在容器內執行任意的 Shell 指令：

```shell
sail shell

sail root-shell
```

若要啟動新的 [Laravel Tinker](https://github.com/laravel/tinker) 工作階段，您可以執行 `tinker` 指令：

```shell
sail tinker
```

<a name="sail-php-versions"></a>
## PHP 版本

Sail 目前支援以 PHP 8.5、8.4、8.3、8.2、8.1 或 PHP 8.0 提供您的應用程式服務。Sail 目前使用的預設 PHP 版本為 PHP 8.5。若要變更用來提供應用程式服務的 PHP 版本，您應該更新應用程式 `compose.yaml` 檔案中 `laravel.test` 容器的 `build` 定義：

```yaml
# PHP 8.5
context: ./vendor/laravel/sail/runtimes/8.5

# PHP 8.4
context: ./vendor/laravel/sail/runtimes/8.4

# PHP 8.3
context: ./vendor/laravel/sail/runtimes/8.3

# PHP 8.2
context: ./vendor/laravel/sail/runtimes/8.2

# PHP 8.1
context: ./vendor/laravel/sail/runtimes/8.1

# PHP 8.0
context: ./vendor/laravel/sail/runtimes/8.0
```

此外，您可能想更新 `image` 名稱，以反映您的應用程式所使用的 PHP 版本。此選項也定義在應用程式的 `compose.yaml` 檔案中：

```yaml
image: sail-8.2/app
```

更新應用程式的 `compose.yaml` 檔案後，您應該重建您的容器映像檔：

```shell
sail build --no-cache

sail up
```

<a name="sail-php-extensions"></a>
### 其他 PHP 擴充功能

Sail 的執行階段映像檔包含一組常見的 PHP 擴充功能。如果您的應用程式需要其他擴充功能，您可以在建置映像檔時，將以空格分隔的 `PHP_EXTENSIONS` 建置引數加入應用程式 `compose.yaml` 檔案中的 `laravel.test` 服務，來安裝這些擴充功能：

```yaml
build:
    args:
        WWWGROUP: '${WWWGROUP}'
        PHP_EXTENSIONS: 'gmp imagick'
```

更新應用程式的 `compose.yaml` 檔案後，您應該重建您的容器映像檔。

<a name="sail-node-versions"></a>
## Node 版本

Sail 預設會安裝 Node 24。若要變更建置映像檔時所安裝的 Node 版本，您可以更新應用程式 `compose.yaml` 檔案中 `laravel.test` 服務的 `build.args` 定義：

```yaml
build:
    args:
        WWWGROUP: '${WWWGROUP}'
        NODE_VERSION: '18'
```

更新應用程式的 `compose.yaml` 檔案後，您應該重建您的容器映像檔：

```shell
sail build --no-cache

sail up
```

<a name="sharing-your-site"></a>
## 分享您的網站

有時您可能需要公開分享您的網站，以便為同事預覽您的網站，或測試與您的應用程式的 webhook 整合。若要分享您的網站，您可以使用 `share` 指令。執行此指令後，您會取得一個隨機的 `laravel-sail.site` URL，可用來存取您的應用程式：

```shell
sail share
```

透過 `share` 指令分享網站時，您應該在應用程式的 `bootstrap/app.php` 檔案中，使用 `trustProxies` 中介層方法設定應用程式的受信任代理。否則，像是 `url` 與 `route` 等 URL 產生輔助函式將無法判斷在產生 URL 時應使用的正確 HTTP 主機：

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: '*');
})
```

如果您想為分享的網站選擇子網域，您可以在執行 `share` 指令時提供 `subdomain` 選項：

```shell
sail share --subdomain=my-sail-site
```

> [!NOTE]
> `share` 指令由 [Expose](https://github.com/beyondcode/expose) 提供技術支援，這是由 [BeyondCode](https://beyondco.de) 提供的開源通道服務。

<a name="debugging-with-xdebug"></a>
## 使用 Xdebug 除錯

Laravel Sail 的 Docker 設定包含對 [Xdebug](https://xdebug.org/) 的支援，這是一個受歡迎且功能強大的 PHP 除錯器。若要啟用 Xdebug，請確保您已[發佈您的 Sail 設定](#sail-customization)。然後，將下列變數加入應用程式的 `.env` 檔案，以設定 Xdebug：

```ini
SAIL_XDEBUG_MODE=develop,debug,coverage
```

接著，請確保您已發佈的 `php.ini` 檔案包含下列設定，以便在指定的模式下啟用 Xdebug：

```ini
[xdebug]
xdebug.mode=${XDEBUG_MODE}
```

修改 `php.ini` 檔案後，請記得重建您的 Docker 映像檔，讓您對 `php.ini` 檔案的變更生效：

```shell
sail build --no-cache
```

#### Linux 主機 IP 設定

在內部，`XDEBUG_CONFIG` 環境變數定義為 `client_host=host.docker.internal`，以便為 Mac 與 Windows（WSL2）正確設定 Xdebug。如果您的本機執行 Linux 且使用 Docker 20.10+，`host.docker.internal` 即可使用，無須手動設定。

對於早於 20.10 的 Docker 版本，Linux 不支援 `host.docker.internal`，您將需要手動定義主機 IP。若要這麼做，請在您的 `compose.yaml` 檔案中定義自訂網路，為您的容器設定靜態 IP：

```yaml
networks:
  custom_network:
    ipam:
      config:
        - subnet: 172.20.0.0/16

services:
  laravel.test:
    networks:
      custom_network:
        ipv4_address: 172.20.0.2
```

設定靜態 IP 後，請在應用程式的 .env 檔案中定義 SAIL_XDEBUG_CONFIG 變數：

```ini
SAIL_XDEBUG_CONFIG="client_host=172.20.0.2"
```

<a name="xdebug-cli-usage"></a>
### Xdebug CLI 用法

在執行 Artisan 指令時，可以使用 `sail debug` 指令來啟動除錯工作階段：

```shell
# Run an Artisan command without Xdebug...
sail artisan migrate

# Run an Artisan command with Xdebug...
sail debug migrate
```

<a name="xdebug-browser-usage"></a>
### Xdebug 瀏覽器用法

若要在透過網頁瀏覽器與應用程式互動時除錯您的應用程式，請依照 [Xdebug 提供的指示](https://xdebug.org/docs/step_debug#web-application) 來從網頁瀏覽器起始 Xdebug 工作階段。

如果您使用 PhpStorm，請參閱 JetBrains 關於[零組態除錯](https://www.jetbrains.com/help/phpstorm/zero-configuration-debugging.html)的說明文件。

> [!WARNING]
> Laravel Sail 依賴 `artisan serve` 來提供您的應用程式服務。自 Laravel 8.53.0 版起，`artisan serve` 指令僅接受 `XDEBUG_CONFIG` 與 `XDEBUG_MODE` 變數。較舊的 Laravel 版本（8.52.0 及更早）不支援這些變數，並且不會接受除錯連線。

<a name="sail-customization"></a>
## 自訂

由於 Sail 本質上就是 Docker，您可以自由地自訂幾乎所有內容。若要發佈 Sail 自己的 Dockerfile，您可以執行 `sail:publish` 指令：

```shell
sail artisan sail:publish
```

執行此指令後，Laravel Sail 所使用的 Dockerfile 與其他設定檔將放置在您應用程式根目錄的 `docker` 目錄中。自訂 Sail 安裝後，您可能想變更應用程式 `compose.yaml` 檔案中應用程式容器的映像檔名稱。這麼做之後，請使用 `build` 指令重建您的應用程式容器。如果您使用 Sail 在同一台機器上開發多個 Laravel 應用程式，為應用程式映像檔指派唯一名稱特別重要：

```shell
sail build --no-cache
```
