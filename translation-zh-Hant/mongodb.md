# MongoDB

- [簡介](#introduction)
- [安裝](#installation)
    - [MongoDB 驅動程式](#mongodb-driver)
    - [啟動 MongoDB 伺服器](#starting-a-mongodb-server)
    - [安裝 Laravel MongoDB 套件](#install-the-laravel-mongodb-package)
- [設定](#configuration)
- [功能](#features)

<a name="introduction"></a>
## 簡介

[MongoDB](https://www.mongodb.com/resources/products/fundamentals/why-use-mongodb) 是最受歡迎的 NoSQL 文件導向資料庫之一，因具備高寫入負載（適用於分析或 IoT）與高可用性（易於設定具自動容錯移轉的複本集）而廣受採用。它也能輕鬆地為資料庫分片以實現水平擴充，並擁有強大的查詢語言，可用於執行彙總、文字搜尋或地理空間查詢。

MongoDB 資料庫不會像 SQL 資料庫那樣將資料儲存在由資料列或欄位組成的資料表中，而是將每筆記錄儲存為以 BSON（資料的二進位表示法）描述的文件。應用程式接著便能以 JSON 格式擷取這些資訊。它支援種類繁多的資料類型，包括文件、陣列、內嵌文件與二進位資料。

在 Laravel 中使用 MongoDB 之前，我們建議透過 Composer 安裝並使用 `mongodb/laravel-mongodb` 套件。`laravel-mongodb` 套件由 MongoDB 官方維護，而且儘管 PHP 已透過 MongoDB 驅動程式原生支援 MongoDB，[Laravel MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/) 套件仍提供與 Eloquent 及其他 Laravel 功能更豐富的整合：

```shell
composer require mongodb/laravel-mongodb
```

<a name="installation"></a>
## 安裝

<a name="mongodb-driver"></a>
### MongoDB 驅動程式

若要連線至 MongoDB 資料庫，必須安裝 `mongodb` PHP 擴充功能。如果您使用 [Laravel Herd](https://herd.laravel.com) 進行本機開發，或透過 `php.new` 安裝 PHP，則系統上已經安裝了此擴充功能。不過，如果您需要手動安裝此擴充功能，可以透過 PECL 安裝：

```shell
pecl install mongodb
```

或者，您也可以使用 [PIE](https://github.com/php/pie)（官方的 PHP 擴充功能安裝程式）來安裝此擴充功能：

```shell
pie install mongodb/mongodb-extension
```

如需安裝 MongoDB PHP 擴充功能的更多資訊，請參閱 [MongoDB PHP 擴充功能的安裝說明](https://www.php.net/manual/en/mongodb.installation.php)。

<a name="starting-a-mongodb-server"></a>
### 啟動 MongoDB 伺服器

MongoDB Community Server 可用於在本機執行 MongoDB，可安裝於 Windows、macOS、Linux，或是以 Docker 容器的方式安裝。若要了解如何安裝 MongoDB，請參閱[官方 MongoDB Community 安裝指南](https://docs.mongodb.com/manual/administration/install-community/)。

MongoDB 伺服器的連線字串可在您的 `.env` 檔案中設定：

```ini
MONGODB_URI="mongodb://localhost:27017"
MONGODB_DATABASE="laravel_app"
```

若要在雲端託管 MongoDB，可以考慮使用 [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)。
若要從您的應用程式在本機存取 MongoDB Atlas 叢集，您必須在叢集的網路設定中，[將您自己的 IP 位址加入](https://www.mongodb.com/docs/atlas/security/add-ip-address-to-list/)專案的 IP 存取清單。

MongoDB Atlas 的連線字串同樣可以在您的 `.env` 檔案中設定：

```ini
MONGODB_URI="mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>?retryWrites=true&w=majority"
MONGODB_DATABASE="laravel_app"
```

<a name="install-the-laravel-mongodb-package"></a>
### 安裝 Laravel MongoDB 套件

最後，使用 Composer 安裝 Laravel MongoDB 套件：

```shell
composer require mongodb/laravel-mongodb
```

> [!NOTE]
> 如果未安裝 `mongodb` PHP 擴充功能，此套件的安裝將會失敗。CLI 與網頁伺服器的 PHP 設定可能不同，因此請確保這兩種設定都已啟用此擴充功能。

<a name="configuration"></a>
## 設定

您可以透過應用程式的 `config/database.php` 設定檔來設定 MongoDB 連線。在此檔案中，新增使用 `mongodb` 驅動程式的 `mongodb` 連線：

```php
'connections' => [
    'mongodb' => [
        'driver' => 'mongodb',
        'dsn' => env('MONGODB_URI', 'mongodb://localhost:27017'),
        'database' => env('MONGODB_DATABASE', 'laravel_app'),
    ],
],
```

<a name="features"></a>
## 功能

完成設定後，您就可以在應用程式中使用 `mongodb` 套件與資料庫連線，以善用各種強大的功能：

- [使用 Eloquent](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/eloquent-models/)，模型可以儲存在 MongoDB 集合中。除了標準的 Eloquent 功能之外，Laravel MongoDB 套件還提供內嵌關聯等額外功能。此外，此套件也提供對 MongoDB 驅動程式的直接存取，可用於執行原始查詢與彙總管線等操作。
- 使用查詢建構器[撰寫複雜的查詢](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/query-builder/)。
- 使用向量嵌入與 `vectorSearch` Eloquent 方法進行[相似度／向量搜尋](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/fundamentals/vector-search/)。
- `mongodb` [快取驅動程式](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/cache/)經過最佳化，可運用 TTL 索引等 MongoDB 功能，自動清除過期的快取項目。
- 使用 `mongodb` 佇列驅動程式[派送與處理佇列任務](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/queues/)。
- 透過 [Flysystem 的 GridFS 介面卡](https://flysystem.thephpleague.com/docs/adapter/gridfs/)，[將檔案儲存在 GridFS 中](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/filesystems/)。
- 使用 `mongodb` Scout 引擎進行[全文搜尋](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/scout/)。
- 大多數使用資料庫連線或 Eloquent 的第三方套件，都可以與 MongoDB 搭配使用。

若要繼續學習如何使用 MongoDB 與 Laravel，請參閱 MongoDB 的[快速入門指南](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/quick-start/)。
