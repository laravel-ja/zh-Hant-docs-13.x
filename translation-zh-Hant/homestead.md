# Laravel Homestead

- [簡介](#introduction)
- [安裝與設定](#installation-and-setup)
    - [第一步](#first-steps)
    - [設定 Homestead](#configuring-homestead)
    - [設定 Nginx 網站](#configuring-nginx-sites)
    - [設定服務](#configuring-services)
    - [啟動 Vagrant box](#launching-the-vagrant-box)
    - [個別專案安裝](#per-project-installation)
    - [安裝選用功能](#installing-optional-features)
    - [別名](#aliases)
- [更新 Homestead](#updating-homestead)
- [日常使用](#daily-usage)
    - [透過 SSH 連線](#connecting-via-ssh)
    - [新增其他網站](#adding-additional-sites)
    - [環境變數](#environment-variables)
    - [連接埠](#ports)
    - [PHP 版本](#php-versions)
    - [連線至資料庫](#connecting-to-databases)
    - [資料庫備份](#database-backups)
    - [設定 Cron 排程](#configuring-cron-schedules)
    - [設定 Mailpit](#configuring-mailpit)
    - [設定 Minio](#configuring-minio)
    - [Laravel Dusk](#laravel-dusk)
    - [分享您的環境](#sharing-your-environment)
- [除錯與效能剖析](#debugging-and-profiling)
    - [使用 Xdebug 對網頁請求除錯](#debugging-web-requests)
    - [對 CLI 應用程式除錯](#debugging-cli-applications)
    - [使用 Blackfire 剖析應用程式](#profiling-applications-with-blackfire)
- [網路介面](#network-interfaces)
- [擴充 Homestead](#extending-homestead)
- [提供者特定設定](#provider-specific-settings)
    - [VirtualBox](#provider-specific-virtualbox)

<a name="introduction"></a>
## 簡介

> [!WARNING]
> Laravel Homestead 是舊版套件，已不再積極維護。[Laravel Sail](/docs/{{version}}/sail) 可作為現代的替代方案。

Laravel 致力於讓整個 PHP 開發體驗充滿樂趣，包括您的本機開發環境。[Laravel Homestead](https://github.com/laravel/homestead) 是官方預先封裝的 Vagrant box，提供絕佳的開發環境，您無須在本機安裝 PHP、網頁伺服器或任何其他伺服器軟體。

[Vagrant](https://www.vagrantup.com) 提供簡單、優雅的方式來管理及佈建虛擬機器。Vagrant box 是完全拋棄式的。若發生問題，您可以在幾分鐘內銷毀並重新建立 box！

Homestead 可在任何 Windows、macOS 或 Linux 系統上執行，並包含 Nginx、PHP、MySQL、PostgreSQL、Redis、Memcached、Node，以及開發出色 Laravel 應用程式所需的所有其他軟體。

> [!WARNING]
> 如果您使用 Windows，您可能需要啟用硬體虛擬化 (VT-x)。通常可以透過 BIOS 啟用。如果您在 UEFI 系統上使用 Hyper-V，您可能還需要停用 Hyper-V 才能存取 VT-x。

<a name="included-software"></a>
### 內含軟體

<style>
    #software-list > ul {
        column-count: 2; -moz-column-count: 2; -webkit-column-count: 2;
        column-gap: 5em; -moz-column-gap: 5em; -webkit-column-gap: 5em;
        line-height: 1.9;
    }
</style>

<div id="software-list" markdown="1">

- Ubuntu 22.04
- Git
- PHP 8.3
- PHP 8.2
- PHP 8.1
- PHP 8.0
- PHP 7.4
- PHP 7.3
- PHP 7.2
- PHP 7.1
- PHP 7.0
- PHP 5.6
- Nginx
- MySQL 8.0
- lmm
- Sqlite3
- PostgreSQL 15
- Composer
- Docker
- Node（含 Yarn、Bower、Grunt 與 Gulp）
- Redis
- Memcached
- Beanstalkd
- Mailpit
- avahi
- ngrok
- Xdebug
- XHProf / Tideways / XHGui
- wp-cli

</div>

<a name="optional-software"></a>
### 選用軟體

<style>
    #software-list > ul {
        column-count: 2; -moz-column-count: 2; -webkit-column-count: 2;
        column-gap: 5em; -moz-column-gap: 5em; -webkit-column-gap: 5em;
        line-height: 1.9;
    }
</style>

<div id="software-list" markdown="1">

- Apache
- Blackfire
- Cassandra
- Chronograf
- CouchDB
- Crystal & Lucky Framework
- Elasticsearch
- EventStoreDB
- Flyway
- Gearman
- Go
- Grafana
- InfluxDB
- Logstash
- MariaDB
- Meilisearch
- MinIO
- MongoDB
- Neo4j
- Oh My Zsh
- Open Resty
- PM2
- Python
- R
- RabbitMQ
- Rust
- RVM (Ruby Version Manager)
- Solr
- TimescaleDB
- Trader <small>(PHP 擴充功能)</small>
- Webdriver 與 Laravel Dusk 工具

</div>

<a name="installation-and-setup"></a>
## 安裝與設定

<a name="first-steps"></a>
### 第一步

在啟動您的 Homestead 環境之前，您必須安裝 [Vagrant](https://developer.hashicorp.com/vagrant/downloads) 以及下列其中一個支援的提供者：

- [VirtualBox 6.1.x](https://www.virtualbox.org/wiki/Download_Old_Builds_6_1)
- [Parallels](https://www.parallels.com/products/desktop/)

所有這些軟體套件都為所有常見的作業系統提供易於使用的圖形化安裝程式。

若要使用 Parallels 提供者，您將需要安裝 [Parallels Vagrant 外掛程式](https://github.com/Parallels/vagrant-parallels)。它是免費的。

<a name="installing-homestead"></a>
#### 安裝 Homestead

您可以將 Homestead 儲存庫複製到您的主機上來安裝 Homestead。建議將儲存庫複製到您「家目錄」中的 `Homestead` 資料夾，因為 Homestead 虛擬機器將作為您所有 Laravel 應用程式的主機。在本說明文件中，我們將此目錄稱為您的「Homestead 目錄」：

```shell
git clone https://github.com/laravel/homestead.git ~/Homestead
```

複製 Laravel Homestead 儲存庫後，您應該切換到 `release` 分支。此分支一律包含 Homestead 的最新穩定版本：

```shell
cd ~/Homestead

git checkout release
```

接著，請從 Homestead 目錄執行 `bash init.sh` 指令，以建立 `Homestead.yaml` 設定檔。您將在 `Homestead.yaml` 檔案中設定 Homestead 安裝的所有設定。此檔案會放在 Homestead 目錄中：

```shell
# macOS / Linux...
bash init.sh

# Windows...
init.bat
```

<a name="configuring-homestead"></a>
### 設定 Homestead

<a name="setting-your-provider"></a>
#### 設定您的提供者

`Homestead.yaml` 檔案中的 `provider` 鍵會指出應使用哪個 Vagrant 提供者：`virtualbox` 或 `parallels`：

    provider: virtualbox

> [!WARNING]
> 如果您使用 Apple Silicon，則必須使用 Parallels 提供者。

<a name="configuring-shared-folders"></a>
#### 設定共用資料夾

`Homestead.yaml` 檔案的 `folders` 屬性會列出您希望與 Homestead 環境共用的所有資料夾。當這些資料夾內的檔案變更時，它們會在您的本機與 Homestead 虛擬環境之間保持同步。您可以視需要設定任意數量的共用資料夾：

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
```

> [!WARNING]
> Windows 使用者不應使用 `~/` 路徑語法，而應使用專案的完整路徑，例如 `C:\Users\user\Code\project1`。

您應該一律為每個應用程式設定各自的資料夾對應，而不是對應包含所有應用程式的單一大型目錄。當您對應資料夾時，虛擬機器必須追蹤該資料夾中 *每個* 檔案的所有磁碟 IO。如果資料夾中有大量檔案，您可能會遇到效能降低的情況：

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
    - map: ~/code/project2
      to: /home/vagrant/project2
```

> [!WARNING]
> 使用 Homestead 時，您絕不應該掛載 `.`（目前目錄）。這會導致 Vagrant 無法將目前資料夾對應到 `/vagrant`，並會破壞選用功能且在佈建期間造成非預期的結果。

若要啟用 [NFS](https://developer.hashicorp.com/vagrant/docs/synced-folders/nfs)，您可以在資料夾對應中新增 `type` 選項：

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
      type: "nfs"
```

> [!WARNING]
> 在 Windows 上使用 NFS 時，您應考慮安裝 [vagrant-winnfsd](https://github.com/winnfsd/vagrant-winnfsd) 外掛程式。此外掛程式會為 Homestead 虛擬機器內的檔案與目錄維持正確的使用者／群組權限。

您也可以將 Vagrant [同步資料夾](https://developer.hashicorp.com/vagrant/docs/synced-folders/basic_usage) 支援的任何選項列在 `options` 鍵下：

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
      type: "rsync"
      options:
          rsync__args: ["--verbose", "--archive", "--delete", "-zz"]
          rsync__exclude: ["node_modules"]
```

<a name="configuring-nginx-sites"></a>
### 設定 Nginx 網站

不熟悉 Nginx？沒問題。`Homestead.yaml` 檔案的 `sites` 屬性可讓您輕鬆將「網域」對應到 Homestead 環境中的資料夾。`Homestead.yaml` 檔案中包含範例網站設定。同樣地，您可以視需要將任意數量的網站新增到 Homestead 環境。Homestead 可為您正在處理的每個 Laravel 應用程式提供便利的虛擬化環境：

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
```

如果您在佈建 Homestead 虛擬機器之後變更 `sites` 屬性，您應該在終端機中執行 `vagrant reload --provision` 指令，以更新虛擬機器上的 Nginx 設定。

> [!WARNING]
> Homestead 指令碼的設計盡可能具冪等性。不過，如果您在佈建時遇到問題，您應該執行 `vagrant destroy && vagrant up` 指令來銷毀並重建機器。

<a name="hostname-resolution"></a>
#### 主機名稱解析

Homestead 使用 `mDNS` 發佈主機名稱，以自動解析主機。如果您在 `Homestead.yaml` 檔案中設定 `hostname: homestead`，則可透過 `homestead.local` 存取該主機。macOS、iOS 及 Linux 桌面發行版預設包含 `mDNS` 支援。如果您使用 Windows，您必須安裝 [Bonjour Print Services for Windows](https://support.apple.com/kb/DL999?viewlocale=en_US&locale=en_US)。

使用自動主機名稱最適合 Homestead 的[個別專案安裝](#per-project-installation)。如果您在單一 Homestead 執行個體上託管多個網站，您可以將網站「網域」新增到機器上的 `hosts` 檔案。`hosts` 檔案會將 Homestead 網站的請求重新導向到您的 Homestead 虛擬機器。在 macOS 與 Linux 上，此檔案位於 `/etc/hosts`。在 Windows 上，則位於 `C:\Windows\System32\drivers\etc\hosts`。您新增到此檔案的內容如下所示：

```text
192.168.56.56  homestead.test
```

請確認列出的 IP 位址與您 `Homestead.yaml` 檔案中設定的位址相同。將網域新增到 `hosts` 檔案並啟動 Vagrant box 後，您就可以透過網頁瀏覽器存取網站：

```shell
http://homestead.test
```

<a name="configuring-services"></a>
### 設定服務

Homestead 預設會啟動數個服務；不過，您可以自訂在佈建期間啟用或停用哪些服務。例如，您可以修改 `Homestead.yaml` 檔案中的 `services` 選項來啟用 PostgreSQL 並停用 MySQL：

```yaml
services:
    - enabled:
        - "postgresql"
    - disabled:
        - "mysql"
```

指定的服務將依其在 `enabled` 與 `disabled` 指令中的順序啟動或停止。

<a name="launching-the-vagrant-box"></a>
### 啟動 Vagrant box

將 `Homestead.yaml` 編輯成您喜歡的設定後，請從 Homestead 目錄執行 `vagrant up` 指令。Vagrant 會啟動虛擬機器，並自動設定您的共用資料夾與 Nginx 網站。

若要銷毀機器，您可以使用 `vagrant destroy` 指令。

<a name="per-project-installation"></a>
### 個別專案安裝

與其全域安裝 Homestead 並在所有專案之間共用相同的 Homestead 虛擬機器，您可以改為替每個管理的專案設定一個 Homestead 執行個體。如果您希望隨專案附帶 `Vagrantfile`，讓其他參與專案的人可以在複製專案儲存庫後立即執行 `vagrant up`，則個別專案安裝 Homestead 可能會很有幫助。

您可以使用 Composer 套件管理程式將 Homestead 安裝到您的專案中：

```shell
composer require laravel/homestead --dev
```

Homestead 安裝完成後，請叫用 Homestead 的 `make` 指令，為您的專案產生 `Vagrantfile` 與 `Homestead.yaml` 檔案。這些檔案會放在專案根目錄中。`make` 指令會自動設定 `Homestead.yaml` 檔案中的 `sites` 與 `folders` 指令：

```shell
# macOS / Linux...
php vendor/bin/homestead make

# Windows...
vendor\\bin\\homestead make
```

接著，在終端機中執行 `vagrant up` 指令，並在瀏覽器中透過 `http://homestead.test` 存取您的專案。請記住，如果您不使用自動[主機名稱解析](#hostname-resolution)，您仍然需要在 `/etc/hosts` 檔案中新增 `homestead.test` 或您選擇之網域的項目。

<a name="installing-optional-features"></a>
### 安裝選用功能

選用軟體是使用 `Homestead.yaml` 檔案中的 `features` 選項來安裝。大多數功能可使用布林值啟用或停用，而有些功能允許多個設定選項：

```yaml
features:
    - blackfire:
        server_id: "server_id"
        server_token: "server_value"
        client_id: "client_id"
        client_token: "client_value"
    - cassandra: true
    - chronograf: true
    - couchdb: true
    - crystal: true
    - dragonflydb: true
    - elasticsearch:
        version: 7.9.0
    - eventstore: true
        version: 21.2.0
    - flyway: true
    - gearman: true
    - golang: true
    - grafana: true
    - influxdb: true
    - logstash: true
    - mariadb: true
    - meilisearch: true
    - minio: true
    - mongodb: true
    - neo4j: true
    - ohmyzsh: true
    - openresty: true
    - pm2: true
    - python: true
    - r-base: true
    - rabbitmq: true
    - rustc: true
    - rvm: true
    - solr: true
    - timescaledb: true
    - trader: true
    - webdriver: true
```

<a name="elasticsearch"></a>
#### Elasticsearch

您可以指定受支援的 Elasticsearch 版本，該版本必須是確切的版本號碼 (major.minor.patch)。預設安裝會建立名為 'homestead' 的叢集。您不應將超過作業系統記憶體一半的資源配置給 Elasticsearch，因此請確保您的 Homestead 虛擬機器至少具備 Elasticsearch 配置量兩倍的記憶體。

> [!NOTE]
> 查看 [Elasticsearch 說明文件](https://www.elastic.co/guide/en/elasticsearch/reference/current)，了解如何自訂您的設定。

<a name="mariadb"></a>
#### MariaDB

啟用 MariaDB 會移除 MySQL 並安裝 MariaDB。您的應用程式應使用 `mariadb` 資料庫驅動程式而非 `mysql`：兩者都能連線，但只有 `mariadb` 驅動程式會發出 MariaDB 專屬的 SQL，例如向量距離查詢。

<a name="mongodb"></a>
#### MongoDB

預設的 MongoDB 安裝會將資料庫使用者名稱設為 `homestead`，並將對應的密碼設為 `secret`。

<a name="neo4j"></a>
#### Neo4j

預設的 Neo4j 安裝會將資料庫使用者名稱設為 `homestead`，並將對應的密碼設為 `secret`。若要存取 Neo4j 瀏覽器，請透過網頁瀏覽器造訪 `http://homestead.test:7474`。連接埠 `7687` (Bolt)、`7474` (HTTP) 與 `7473` (HTTPS) 已準備好處理來自 Neo4j 用戶端的請求。

<a name="aliases"></a>
### 別名

您可以修改 Homestead 目錄中的 `aliases` 檔案，將 Bash 別名新增到您的 Homestead 虛擬機器：

```shell
alias c='clear'
alias ..='cd ..'
```

更新 `aliases` 檔案後，您應該使用 `vagrant reload --provision` 指令重新佈建 Homestead 虛擬機器。這可確保新別名可在機器上使用。

<a name="updating-homestead"></a>
## 更新 Homestead

在開始更新 Homestead 之前，您應該先在 Homestead 目錄中執行下列指令，確保已移除目前的虛擬機器：

```shell
vagrant destroy
```

接著，您需要更新 Homestead 原始碼。如果您是透過複製儲存庫的方式安裝，可以在原先複製儲存庫的位置執行下列指令：

```shell
git fetch

git pull origin release
```

這些指令會從 GitHub 儲存庫提取最新的 Homestead 程式碼、擷取最新標籤，然後切換到最新標記的版本。您可以在 Homestead 的 [GitHub 版本頁面](https://github.com/laravel/homestead/releases) 找到最新的穩定版本。

如果您是透過專案的 `composer.json` 檔案安裝 Homestead，您應確保 `composer.json` 檔案包含 `"laravel/homestead": "^12"` 並更新您的相依性：

```shell
composer update
```

接著，您應該使用 `vagrant box update` 指令更新 Vagrant box：

```shell
vagrant box update
```

更新 Vagrant box 後，您應該從 Homestead 目錄執行 `bash init.sh` 指令，以更新 Homestead 的其他設定檔。系統會詢問您是否要覆寫現有的 `Homestead.yaml`、`after.sh` 與 `aliases` 檔案：

```shell
# macOS / Linux...
bash init.sh

# Windows...
init.bat
```

最後，您將需要重新產生 Homestead 虛擬機器，以使用最新的 Vagrant 安裝：

```shell
vagrant up
```

<a name="daily-usage"></a>
## 日常使用

<a name="connecting-via-ssh"></a>
### 透過 SSH 連線

您可以從 Homestead 目錄執行 `vagrant ssh` 終端機指令，以 SSH 登入您的虛擬機器。

<a name="adding-additional-sites"></a>
### 新增其他網站

Homestead 環境完成佈建並執行後，您可能會想為其他 Laravel 專案新增額外的 Nginx 網站。您可以在單一 Homestead 環境上執行任意數量的 Laravel 專案。若要新增額外的網站，請將該網站新增到您的 `Homestead.yaml` 檔案。

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
    - map: another.test
      to: /home/vagrant/project2/public
```

> [!WARNING]
> 在新增網站之前，您應確保已為專案的目錄設定[資料夾對應](#configuring-shared-folders)。

如果 Vagrant 沒有自動管理您的「hosts」檔案，您可能也需要將新網站新增到該檔案。在 macOS 與 Linux 上，此檔案位於 `/etc/hosts`。在 Windows 上，則位於 `C:\Windows\System32\drivers\etc\hosts`：

```text
192.168.56.56  homestead.test
192.168.56.56  another.test
```

新增網站後，請從您的 Homestead 目錄執行 `vagrant reload --provision` 終端機指令。

<a name="site-types"></a>
#### 網站類型

Homestead 支援數種網站「類型」，可讓您輕鬆執行非以 Laravel 為基礎的專案。例如，我們可以使用 `statamic` 網站類型輕鬆地將 Statamic 應用程式新增到 Homestead：

```yaml
sites:
    - map: statamic.test
      to: /home/vagrant/my-symfony-project/web
      type: "statamic"
```

可用的網站類型有：`apache`、`apache-proxy`、`apigility`、`expressive`、`laravel`（預設）、`proxy`（適用於 nginx）、`silverstripe`、`statamic`、`symfony2`、`symfony4` 與 `zf`。

<a name="site-parameters"></a>
#### 網站參數

您可以透過 `params` 網站指令，為您的網站新增額外的 Nginx `fastcgi_param` 值：

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      params:
          - key: FOO
            value: BAR
```

<a name="environment-variables"></a>
### 環境變數

若要定義全域環境變數，您可以將其新增到 `Homestead.yaml` 檔案中：

```yaml
variables:
    - key: APP_ENV
      value: local
    - key: FOO
      value: bar
```

更新 `Homestead.yaml` 檔案後，請務必執行 `vagrant reload --provision` 指令重新佈建機器。這會更新所有已安裝 PHP 版本的 PHP-FPM 設定，也會更新 `vagrant` 使用者的環境。

<a name="ports"></a>
### 連接埠

依預設，下列連接埠會轉送到您的 Homestead 環境：

<div class="content-list" markdown="1">

- **HTTP:** 8000 &rarr; 轉送至 80
- **HTTPS:** 44300 &rarr; 轉送至 443

</div>

<a name="forwarding-additional-ports"></a>
#### 轉送其他連接埠

如果您願意，可以在 `Homestead.yaml` 檔案中定義 `ports` 設定項目，將其他連接埠轉送到 Vagrant box。更新 `Homestead.yaml` 檔案後，請務必執行 `vagrant reload --provision` 指令重新佈建機器：

```yaml
ports:
    - send: 50000
      to: 5000
    - send: 7777
      to: 777
      protocol: udp
```

以下是您可能希望從主機對應到 Vagrant box 的其他 Homestead 服務連接埠清單：

<div class="content-list" markdown="1">

- **SSH:** 2222 &rarr; 至 22
- **ngrok UI:** 4040 &rarr; 至 4040
- **MySQL:** 33060 &rarr; 至 3306
- **PostgreSQL:** 54320 &rarr; 至 5432
- **MongoDB:** 27017 &rarr; 至 27017
- **Mailpit:** 8025 &rarr; 至 8025
- **Minio:** 9600 &rarr; 至 9600

</div>

<a name="php-versions"></a>
### PHP 版本

Homestead 支援在同一部虛擬機器上執行多個 PHP 版本。您可以在 `Homestead.yaml` 檔案中為指定網站指定要使用的 PHP 版本。可用的 PHP 版本有："5.6"、"7.0"、"7.1"、"7.2"、"7.3"、"7.4"、"8.0"、"8.1"、"8.2" 與 "8.3"（預設）：

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      php: "7.1"
```

[在您的 Homestead 虛擬機器內](#connecting-via-ssh)，您可以透過 CLI 使用任何受支援的 PHP 版本：

```shell
php5.6 artisan list
php7.0 artisan list
php7.1 artisan list
php7.2 artisan list
php7.3 artisan list
php7.4 artisan list
php8.0 artisan list
php8.1 artisan list
php8.2 artisan list
php8.3 artisan list
```

您可以從 Homestead 虛擬機器內發出下列指令，變更 CLI 使用的預設 PHP 版本：

```shell
php56
php70
php71
php72
php73
php74
php80
php81
php82
php83
```

<a name="connecting-to-databases"></a>
### 連線至資料庫

MySQL 與 PostgreSQL 皆已預先設定好一個 `homestead` 資料庫。若要從主機的資料庫用戶端連線到您的 MySQL 或 PostgreSQL 資料庫，您應該連線到 `127.0.0.1` 的連接埠 `33060` (MySQL) 或 `54320` (PostgreSQL)。這兩個資料庫的使用者名稱與密碼皆為 `homestead` / `secret`。

> [!WARNING]
> 只有在從主機連線到資料庫時，才應使用這些非標準連接埠。在 Laravel 應用程式的 `database` 設定檔中，您將使用預設的 3306 與 5432 連接埠，因為 Laravel 是在虛擬機器*之中*執行。

<a name="database-backups"></a>
### 資料庫備份

當您的 Homestead 虛擬機器被銷毀時，Homestead 可以自動備份您的資料庫。若要使用此功能，您必須使用 Vagrant 2.1.0 或更新版本。或者，如果您使用較舊版本的 Vagrant，您必須安裝 `vagrant-triggers` 外掛程式。若要啟用自動資料庫備份，請將下列這一行新增到您的 `Homestead.yaml` 檔案：

```yaml
backup: true
```

設定完成後，當執行 `vagrant destroy` 指令時，Homestead 會將您的資料庫匯出到 `.backup/mysql_backup` 與 `.backup/postgres_backup` 目錄。這些目錄位於您安裝 Homestead 的資料夾中，或者若您使用[個別專案安裝](#per-project-installation)方式，則位於您的專案根目錄中。

<a name="configuring-cron-schedules"></a>
### 設定 Cron 排程

Laravel 提供便利的方式來[排程 cron 任務](/docs/{{version}}/scheduling)，只需排程單一 `schedule:run` Artisan 指令每分鐘執行一次。`schedule:run` 指令會檢查您 `routes/console.php` 檔案中定義的任務排程，以判斷要執行哪些排程任務。

如果您希望為 Homestead 網站執行 `schedule:run` 指令，您可以在定義網站時將 `schedule` 選項設為 `true`：

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      schedule: true
```

該網站的 cron 任務會定義在 Homestead 虛擬機器的 `/etc/cron.d` 目錄中。

<a name="configuring-mailpit"></a>
### 設定 Mailpit

[Mailpit](https://github.com/axllent/mailpit) 可讓您攔截傳出的電子郵件並加以檢查，而不會實際將郵件寄送給收件者。若要開始使用，請更新您應用程式的 `.env` 檔案，使用下列郵件設定：

```ini
MAIL_MAILER=smtp
MAIL_HOST=localhost
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
```

設定好 Mailpit 後，您可以透過 `http://localhost:8025` 存取 Mailpit 儀表板。

<a name="configuring-minio"></a>
### 設定 Minio

[Minio](https://github.com/minio/minio) 是相容於 Amazon S3 API 的開源物件儲存伺服器。若要安裝 Minio，請在您的 `Homestead.yaml` 檔案中，於 [features](#installing-optional-features) 區段更新下列設定選項：

    minio: true

依預設，Minio 可在連接埠 9600 上使用。您可以造訪 `http://localhost:9600` 來存取 Minio 控制面板。預設存取金鑰為 `homestead`，而預設密鑰為 `secretkey`。存取 Minio 時，您應一律使用區域 `us-east-1`。

若要使用 Minio，請確保您的 `.env` 檔案具有下列選項：

```ini
AWS_USE_PATH_STYLE_ENDPOINT=true
AWS_ENDPOINT=http://localhost:9600
AWS_ACCESS_KEY_ID=homestead
AWS_SECRET_ACCESS_KEY=secretkey
AWS_DEFAULT_REGION=us-east-1
```

若要佈建由 Minio 提供的「S3」儲存桶，請將 `buckets` 指令新增到您的 `Homestead.yaml` 檔案。定義好儲存桶後，您應該在終端機中執行 `vagrant reload --provision` 指令：

```yaml
buckets:
    - name: your-bucket
      policy: public
    - name: your-private-bucket
      policy: none
```

支援的 `policy` 值包括：`none`、`download`、`upload` 與 `public`。

<a name="laravel-dusk"></a>
### Laravel Dusk

若要在 Homestead 內執行 [Laravel Dusk](/docs/{{version}}/dusk) 測試，您應該在 Homestead 設定中啟用 [webdriver 功能](#installing-optional-features)：

```yaml
features:
    - webdriver: true
```

啟用 `webdriver` 功能後，您應該在終端機中執行 `vagrant reload --provision` 指令。

<a name="sharing-your-environment"></a>
### 分享您的環境

有時您可能會想與同事或客戶分享您目前正在處理的內容。Vagrant 透過 `vagrant share` 指令內建對此的支援；不過，如果您在 `Homestead.yaml` 檔案中設定了多個網站，這將無法運作。

為了解決此問題，Homestead 包含自己的 `share` 指令。若要開始使用，請透過 `vagrant ssh` [SSH 登入您的 Homestead 虛擬機器](#connecting-via-ssh)，並執行 `share homestead.test` 指令。此指令會分享您 `Homestead.yaml` 設定檔中的 `homestead.test` 網站。您可以將 `homestead.test` 替換為任何其他已設定的網站：

```shell
share homestead.test
```

執行指令後，您會看到 Ngrok 畫面，其中包含活動日誌以及所分享網站可供公開存取的 URL。如果您想指定自訂區域、子網域或其他 Ngrok 執行階段選項，您可以將它們新增到您的 `share` 指令：

```shell
share homestead.test -region=eu -subdomain=laravel
```

如果您需要透過 HTTPS 而非 HTTP 分享內容，使用 `sshare` 指令取代 `share` 即可達成。

> [!WARNING]
> 請記住，Vagrant 本質上並不安全，執行 `share` 指令時您會將虛擬機器暴露於網際網路。

<a name="debugging-and-profiling"></a>
## 除錯與效能剖析

<a name="debugging-web-requests"></a>
### 使用 Xdebug 對網頁請求除錯

Homestead 包含使用 [Xdebug](https://xdebug.org) 進行逐步除錯的支援。例如，您可以在瀏覽器中存取頁面，PHP 就會連接到您的 IDE，讓您檢查並修改執行中的程式碼。

依預設，Xdebug 已在執行中並準備好接受連線。如果您需要在 CLI 上啟用 Xdebug，請在 Homestead 虛擬機器內執行 `sudo phpenmod xdebug` 指令。接著，依照您 IDE 的指示啟用除錯。最後，使用擴充功能或[書籤小程式](https://www.jetbrains.com/phpstorm/marklets/)設定瀏覽器來觸發 Xdebug。

> [!WARNING]
> Xdebug 會導致 PHP 執行速度明顯變慢。若要停用 Xdebug，請在 Homestead 虛擬機器內執行 `sudo phpdismod xdebug`，然後重新啟動 FPM 服務。

<a name="autostarting-xdebug"></a>
#### 自動啟動 Xdebug

對會向網頁伺服器發出請求的功能測試進行除錯時，自動啟動除錯會比修改測試以傳遞自訂標頭或 cookie 來觸發除錯更容易。若要強制 Xdebug 自動啟動，請修改 Homestead 虛擬機器內的 `/etc/php/7.x/fpm/conf.d/20-xdebug.ini` 檔案，並新增下列設定：

```ini
; If Homestead.yaml contains a different subnet for the IP address, this address may be different...
xdebug.client_host = 192.168.10.1
xdebug.mode = debug
xdebug.start_with_request = yes
```

<a name="debugging-cli-applications"></a>
### 對 CLI 應用程式除錯

若要對 PHP CLI 應用程式除錯，請在 Homestead 虛擬機器內使用 `xphp` shell 別名：

```shell
xphp /path/to/script
```

<a name="profiling-applications-with-blackfire"></a>
### 使用 Blackfire 剖析應用程式

[Blackfire](https://blackfire.io/docs/introduction) 是一項用於剖析網頁請求與 CLI 應用程式的服務。它提供互動式使用者介面，以呼叫圖與時間軸顯示剖析資料。它是針對開發、預備環境與正式環境所打造，且不會為終端使用者帶來額外負擔。此外，Blackfire 會對程式碼及 `php.ini` 設定值提供效能、品質與安全性檢查。

[Blackfire Player](https://blackfire.io/docs/player/index) 是開源的網頁爬取、網頁測試與網頁擷取應用程式，可與 Blackfire 協同運作，以編寫剖析情境的指令碼。

若要啟用 Blackfire，請在 Homestead 設定檔中使用「features」設定：

```yaml
features:
    - blackfire:
        server_id: "server_id"
        server_token: "server_value"
        client_id: "client_id"
        client_token: "client_value"
```

Blackfire 伺服器認證資料與用戶端認證資料[需要 Blackfire 帳戶](https://blackfire.io/signup)。Blackfire 提供多種剖析應用程式的選項，包括 CLI 工具與瀏覽器擴充功能。請[檢閱 Blackfire 說明文件以了解更多詳細資訊](https://blackfire.io/docs/php/integrations/laravel/index)。

<a name="network-interfaces"></a>
## 網路介面

`Homestead.yaml` 檔案的 `networks` 屬性會設定您 Homestead 虛擬機器的網路介面。您可以視需要設定任意數量的介面：

```yaml
networks:
    - type: "private_network"
      ip: "192.168.10.20"
```

若要啟用[橋接](https://developer.hashicorp.com/vagrant/docs/networking/public_network)介面，請為網路設定 `bridge` 設定，並將網路類型變更為 `public_network`：

```yaml
networks:
    - type: "public_network"
      ip: "192.168.10.20"
      bridge: "en1: Wi-Fi (AirPort)"
```

若要啟用 [DHCP](https://developer.hashicorp.com/vagrant/docs/networking/public_network#dhcp)，只需從設定中移除 `ip` 選項：

```yaml
networks:
    - type: "public_network"
      bridge: "en1: Wi-Fi (AirPort)"
```

若要更新網路所使用的裝置，您可以將 `dev` 選項新增到網路的設定。預設的 `dev` 值為 `eth0`：

```yaml
networks:
    - type: "public_network"
      ip: "192.168.10.20"
      bridge: "en1: Wi-Fi (AirPort)"
      dev: "enp2s0"
```

<a name="extending-homestead"></a>
## 擴充 Homestead

您可以使用 Homestead 目錄根目錄中的 `after.sh` 指令碼來擴充 Homestead。在此檔案中，您可以新增任何必要的 shell 指令，以正確設定及自訂您的虛擬機器。

自訂 Homestead 時，Ubuntu 可能會詢問您要保留套件的原始設定，或以新的設定檔覆寫。為避免這種情況，在安裝套件時應使用下列指令，以免覆寫 Homestead 先前寫入的任何設定：

```shell
sudo apt-get -y \
    -o Dpkg::Options::="--force-confdef" \
    -o Dpkg::Options::="--force-confold" \
    install package-name
```

<a name="user-customizations"></a>
### 使用者自訂

與團隊一起使用 Homestead 時，您可能會想調整 Homestead 以更符合您的個人開發風格。若要達成此目的，您可以在 Homestead 目錄（與 `Homestead.yaml` 檔案相同的目錄）的根目錄建立 `user-customizations.sh` 檔案。在此檔案中，您可以進行任何想要的自訂；不過，`user-customizations.sh` 不應納入版本控制。

<a name="provider-specific-settings"></a>
## 提供者特定設定

<a name="provider-specific-virtualbox"></a>
### VirtualBox

<a name="natdnshostresolver"></a>
#### `natdnshostresolver`

依預設，Homestead 會將 `natdnshostresolver` 設定設為 `on`。這可讓 Homestead 使用您主機作業系統的 DNS 設定。如果您想覆寫此行為，請將下列設定選項新增到您的 `Homestead.yaml` 檔案：

```yaml
provider: virtualbox
natdnshostresolver: 'off'
```
