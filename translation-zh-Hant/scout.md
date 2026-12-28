# Laravel Scout

- [簡介](#introduction)
- [安裝](#installation)
    - [佇列處理](#queueing)
- [驅動程式先決條件](#driver-prerequisites)
    - [Algolia](#algolia)
    - [Meilisearch](#meilisearch)
    - [Typesense](#typesense)
    - [Turbopuffer](#turbopuffer)
- [設定](#configuration)
    - [設定可搜尋資料](#configuring-searchable-data)
- [資料庫 / 集合引擎](#database-and-collection-engines)
    - [資料庫引擎](#database-engine)
    - [集合引擎](#collection-engine)
- [第三方引擎設定](#third-party-engine-configuration)
    - [設定模型索引](#configuring-model-indexes)
    - [Algolia](#algolia-configuration)
    - [Meilisearch](#meilisearch-configuration)
    - [Typesense](#typesense-configuration)
    - [Turbopuffer](#turbopuffer-configuration)
- [第三方引擎索引](#indexing)
    - [批次匯入](#batch-import)
    - [新增記錄](#adding-records)
    - [更新記錄](#updating-records)
    - [移除記錄](#removing-records)
    - [暫停索引](#pausing-indexing)
    - [條件式可搜尋的模型執行個體](#conditionally-searchable-model-instances)
- [搜尋](#searching)
    - [Where 子句](#where-clauses)
    - [語意搜尋](#semantic-search)
    - [分頁](#pagination)
    - [軟刪除](#soft-deleting)
    - [自訂引擎搜尋](#customizing-engine-searches)
- [自訂引擎](#custom-engines)

<a name="introduction"></a>
## 簡介

[Laravel Scout](https://github.com/laravel/scout) 提供簡單、以驅動程式為基礎的解決方案，可為您的 [Eloquent 模型](/docs/{{version}}/eloquent) 加入全文搜尋功能。透過模型觀察器，Scout 會自動讓搜尋索引與您的 Eloquent 記錄保持同步。

Scout 內建 `database` 引擎，會使用 MySQL / PostgreSQL 全文索引與 `LIKE` 子句來搜尋您現有的資料庫，不需要任何外部服務。對大多數應用程式而言，這樣就足夠了。如需 Laravel 中所有可用搜尋選項的概覽，請參閱[搜尋說明文件](/docs/{{version}}/search)。

Scout 也內含 [Algolia](https://www.algolia.com/)、[Meilisearch](https://www.meilisearch.com)、[Typesense](https://typesense.org) 與 [Turbopuffer](https://turbopuffer.com) 的驅動程式，適合需要拼字容錯、分面篩選、向量搜尋或大規模地理搜尋等功能的場合。另外也提供「collection」驅動程式供本機開發使用，您也可以自由撰寫[自訂引擎](#custom-engines)。

<a name="installation"></a>
## 安裝

首先，請透過 Composer 套件管理器安裝 Scout：

```shell
composer require laravel/scout
```

安裝 Scout 後，您應使用 `vendor:publish` Artisan 指令發佈 Scout 設定檔。此指令會將 `scout.php` 設定檔發佈到應用程式的 `config` 目錄：

```shell
php artisan vendor:publish --provider="Laravel\Scout\ScoutServiceProvider"
```

最後，將 `Laravel\Scout\Searchable` trait 加入您想設為可搜尋的模型。此 trait 會註冊模型觀察器，自動讓模型與您的搜尋驅動程式保持同步：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;
}
```

<a name="queueing"></a>
### 佇列處理

當使用的引擎不是 `database` 或 `collection` 引擎時，強烈建議您在使用此程式庫之前先設定[佇列驅動程式](/docs/{{version}}/queues)。執行佇列工作者可讓 Scout 將所有同步模型資訊到搜尋索引的操作排入佇列，從而大幅改善應用程式網頁介面的回應時間。

設定好佇列驅動程式後，請在 `config/scout.php` 設定檔中將 `queue` 選項的值設為 `true`：

```php
'queue' => true,
```

即使 `queue` 選項設為 `false`，仍請務必記住：Algolia 與 Meilisearch 等部分 Scout 驅動程式一律以非同步方式為記錄建立索引。換句話說，即使索引作業已在您的 Laravel 應用程式內完成，搜尋引擎本身可能不會立即反映新增與更新的記錄。

若要指定 Scout 任務所使用的連線與佇列，您可以將 `queue` 設定選項定義為陣列：

```php
'queue' => [
    'connection' => 'redis',
    'queue' => 'scout'
],
```

當然，如果您自訂了 Scout 任務所使用的連線與佇列，就應執行佇列工作者來處理該連線與佇列上的任務：

```shell
php artisan queue:work redis --queue=scout
```

<a name="unique-jobs"></a>
#### 唯一任務

在寫入頻繁的應用程式中，您可能希望防止 Scout 為相同的模型記錄排入重複的任務。您可以註冊 `MakeSearchableUniquely` 與 `RemoveFromSearchUniquely` 任務類別（通常放在服務提供者的 `boot` 方法內）來選擇使用唯一索引任務：

```php
use Laravel\Scout\Jobs\MakeSearchableUniquely;
use Laravel\Scout\Jobs\RemoveFromSearchUniquely;
use Laravel\Scout\Scout;

Scout::makeSearchableUsing(MakeSearchableUniquely::class);
Scout::removeFromSearchUsing(RemoveFromSearchUniquely::class);
```

這些任務使用 Laravel 的[唯一任務鎖](/docs/{{version}}/queues#unique-jobs)，在已有相符任務排入佇列時，避免為相同的可搜尋模型記錄派送重複的佇列索引操作。

<a name="job-attempts-and-backoff"></a>
#### 任務嘗試與退避

搜尋引擎有時可能會暫時無法使用或回應緩慢，導致 Scout 的索引任務失敗。為了讓搜尋引擎有時間復原，您可以在 `config/scout.php` 設定檔中新增 `jobs` 選項，來設定 `MakeSearchable` 與 `RemoveFromSearch` 任務的[最大嘗試次數](/docs/{{version}}/queues#max-attempts)、[退避](/docs/{{version}}/queues#dealing-with-failed-jobs)與[最大例外數](/docs/{{version}}/queues#max-exceptions)：

```php
'jobs' => [
    'tries' => 3,
    'backoff' => [1, 5, 10],
    'max_exceptions' => 2,
],
```

如果您已使用 `Scout::makeSearchableUsing` 或 `Scout::removeFromSearchUsing` 方法註冊自訂任務類別，則這些類別所定義的任何 `tries`、`backoff` 或 `maxExceptions` 值將優先於上述選項。

<a name="driver-prerequisites"></a>
## 驅動程式先決條件

<a name="algolia"></a>
### Algolia

使用 Algolia 驅動程式時，您應在 `config/scout.php` 設定檔中設定 Algolia 的 `id` 與 `secret` 認證資料。設定好認證資料後，您還需要透過 Composer 套件管理器安裝 Algolia PHP SDK：

```shell
composer require algolia/algoliasearch-client-php
```

<a name="meilisearch"></a>
### Meilisearch

[Meilisearch](https://www.meilisearch.com) 是快速且開源的搜尋引擎，支援全文、語意與混合搜尋。如果您不確定如何在本機安裝 Meilisearch，可以使用 [Laravel Sail](/docs/{{version}}/sail#meilisearch)，這是 Laravel 官方支援的 Docker 開發環境。在正式環境中，您可以[自行託管](https://www.meilisearch.com/docs/learn/self_hosted/getting_started_with_self_hosted_meilisearch) Meilisearch，或使用 [Meilisearch Cloud](https://www.meilisearch.com/cloud)。

使用 Meilisearch 驅動程式時，您需要透過 Composer 套件管理器安裝 Meilisearch PHP SDK：

```shell
composer require meilisearch/meilisearch-php http-interop/http-factory-guzzle
```

接著，請在應用程式的 `.env` 檔案中設定 `SCOUT_DRIVER` 環境變數，以及 Meilisearch 的 `host` 與 `key` 認證資料：

```ini
SCOUT_DRIVER=meilisearch
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=masterKey
```

如需 Meilisearch 的更多資訊，請參閱 [Meilisearch 說明文件](https://www.meilisearch.com/docs/getting_started/overview)。

<a name="typesense"></a>
### Typesense

[Typesense](https://typesense.org) 是速度極快的開源搜尋引擎，支援關鍵字搜尋、語意搜尋、地理搜尋與向量搜尋。

您可以[自行託管](https://typesense.org/docs/guide/install-typesense.html#option-2-local-machine-self-hosting) Typesense，或使用 [Typesense Cloud](https://cloud.typesense.org)。

若要搭配 Scout 開始使用 Typesense，請透過 Composer 套件管理器安裝 Typesense PHP SDK：

```shell
composer require typesense/typesense-php
```

接著，請在應用程式的 .env 檔案中設定 `SCOUT_DRIVER` 環境變數，以及 Typesense 的主機與 API 金鑰等認證資料：

```ini
SCOUT_DRIVER=typesense
TYPESENSE_API_KEY=masterKey
TYPESENSE_HOST=localhost
```

如果您使用 [Laravel Sail](/docs/{{version}}/sail)，可能需要調整 `TYPESENSE_HOST` 環境變數以符合 Docker 容器名稱。您也可以選擇指定安裝的連接埠、路徑與協定：

```ini
TYPESENSE_PORT=8108
TYPESENSE_PATH=
TYPESENSE_PROTOCOL=http
```

Typesense 集合的其他設定與結構描述定義，可以在應用程式的 `config/scout.php` 設定檔中找到。如需 Typesense 的更多資訊，請參閱 [Typesense 說明文件](https://typesense.org/docs/guide/#quick-start)。

<a name="turbopuffer"></a>
### Turbopuffer

[Turbopuffer](https://turbopuffer.com) 是支援全文、語意與混合搜尋的搜尋引擎。若要使用 Turbopuffer 驅動程式，請設定 `SCOUT_DRIVER` 環境變數並提供您的 Turbopuffer API 金鑰：

```ini
SCOUT_DRIVER=turbopuffer
TURBOPUFFER_API_KEY=tpuf_...
TURBOPUFFER_REGION=gcp-us-central1
```

`TURBOPUFFER_REGION` 環境變數是選用的，預設值為 `gcp-us-central1`。

<a name="configuration"></a>
## 設定

<a name="configuring-searchable-data"></a>
### 設定可搜尋資料

預設情況下，指定模型的完整 `toArray` 形式會儲存到其搜尋索引。如果您想自訂同步到搜尋索引的資料，可以在模型上覆寫 `toSearchableArray` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;

    /**
     * Get the indexable data array for the model.
     *
     * @return array<string, mixed>
     */
    public function toSearchableArray(): array
    {
        $array = $this->toArray();

        // Customize the data array...

        return $array;
    }
}
```

或者，您也可以使用 `SearchUsing` 屬性列出模型的可搜尋欄位。Scout 會由這些欄位建立模型的可搜尋陣列，因此您不需要定義 `toSearchableArray` 方法。您可以使用「點」記法納入關聯模型的屬性，並使用 `->` 運算子納入 JSON 欄位內的值：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchUsing;
use Laravel\Scout\Searchable;

#[SearchUsing(['title', 'body', 'meta->subtitle', 'author.name', 'tags.name'])]
class Post extends Model
{
    use Searchable;
}
```

此模型的可搜尋陣列會包含文章的 `title` 與 `body`、其 `meta` JSON 欄位中的 `subtitle`、作者名稱，以及其標籤名稱的清單。Scout 會在為模型建立索引之前，預先載入 `author` 與 `tags` 關聯。使用[資料庫引擎](#database-engine)時，關聯欄位會對關聯模型的資料表以「where exists」查詢來搜尋。

`SearchUsing` 屬性會被繼承，因此繼承 `Post` 的模型將以相同的欄位進行搜尋。

關聯欄位與 JSON 欄位會以巢狀物件的形式建立索引，因此上述的可搜尋陣列會包含一個帶有 `name` 鍵的 `author` 物件。如果您想改以扁平的名稱建立索引，請使用字串鍵給予它別名：

```php
#[SearchUsing(['title', 'body', 'subtitle' => 'meta->subtitle', 'author' => 'author.name', 'tags' => 'tags.name'])]
class Post extends Model
{
    use Searchable;
}
```

有別名的欄位會以其別名建立索引，因此此模型的可搜尋陣列會包含 `subtitle`、`author` 與 `tags` 鍵。您可以在每個引擎的 [where 子句](#where-clauses)中使用此別名，也可以在任何接受欄位路徑的地方使用，例如 `SearchUsingPrefix` 屬性。使用資料庫引擎或集合引擎時，Scout 會將別名上的 where 子句轉譯為對關聯模型或 JSON 欄位的查詢：

```php
$posts = Post::search('Laravel')->where('author', 'Taylor Otwell')->get();
```

> [!NOTE]
> 第三方引擎只能依模型可搜尋陣列中的欄位進行篩選，因此您用來篩選的任何欄位都必須列在 `SearchUsing` 屬性中。

<a name="configuring-search-engines-per-model"></a>
#### 設定模型引擎

搜尋時，Scout 通常會使用應用程式 `scout` 設定檔中指定的預設搜尋引擎。不過，特定模型的搜尋引擎可以透過覆寫模型上的 `searchableUsing` 方法來變更：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Engines\Engine;
use Laravel\Scout\Scout;
use Laravel\Scout\Searchable;

class User extends Model
{
    use Searchable;

    /**
     * Get the engine used to index the model.
     */
    public function searchableUsing(): Engine
    {
        return Scout::engine('meilisearch');
    }
}
```

<a name="database-and-collection-engines"></a>
## 資料庫 / 集合引擎

<a name="database-engine"></a>
### 資料庫引擎

> [!WARNING]
> 資料庫引擎目前支援 MySQL 與 PostgreSQL，兩者都支援快速的全文欄位索引。

`database` 引擎會使用 MySQL / PostgreSQL 全文索引與 `LIKE` 子句直接搜尋您現有的資料庫。對許多應用程式而言，這是加入搜尋功能最簡單也最務實的方式——不需要外部服務或額外的基礎架構。

若要使用資料庫引擎，請將 `SCOUT_DRIVER` 環境變數設為 `database`：

```ini
SCOUT_DRIVER=database
```

設定完成後，您就可以[定義可搜尋資料](#configuring-searchable-data)，並開始對模型[執行搜尋查詢](#searching)。與第三方引擎不同，資料庫引擎不需要另外的索引步驟——它會直接搜尋您的資料表。

<a name="database-semantic-and-hybrid-search"></a>
#### 語意與混合搜尋

資料庫引擎在搭配 `pgvector` 擴充功能使用 PostgreSQL 時，支援語意與混合搜尋。若要開始使用，請為模型的資料表新增可為 null 的向量欄位與全文索引。向量欄位必須可為 null，因為 Scout 會在模型儲存後才存放嵌入：

```php
Schema::ensureVectorExtensionExists();

Schema::table('articles', function (Blueprint $table) {
    // ...

    $table->vector('embedding', dimensions: 1536)->nullable();
    $table->vectorIndex('embedding');
    $table->fullText(['title', 'body']);
});
```

接著，在模型上定義 `toSearchableEmbedding` 方法。此方法可以傳回 Scout 應嵌入的來源文字，或預先計算好的嵌入陣列。Scout 預設會將嵌入存放在 `embedding` 欄位；若要使用其他欄位，請在模型上定義 `searchableEmbeddingColumn` 方法。

#### 自訂資料庫搜尋策略

預設情況下，資料庫引擎會對您[設定為可搜尋](#configuring-searchable-data)的每個模型屬性執行 `LIKE` 查詢。不過，您可以為特定欄位指定更有效率的搜尋策略。`SearchUsingFullText` 屬性會為該欄位使用資料庫的全文索引，而 `SearchUsingPrefix` 只會比對字串的開頭（`example%`），而不是在整個字串內搜尋（`%example%`）。

若要定義此行為，請將 PHP 屬性指定給模型的 `toSearchableArray` 方法。任何未指定屬性的欄位將繼續使用預設的 `LIKE` 策略：

```php
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;

/**
 * Get the indexable data array for the model.
 *
 * @return array<string, mixed>
 */
#[SearchUsingPrefix(['id', 'email'])]
#[SearchUsingFullText(['bio'])]
public function toSearchableArray(): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'bio' => $this->bio,
    ];
}
```

這些屬性也可以指定給模型類別，與 [SearchUsing](#configuring-searchable-data) 屬性並列。當 `toSearchableArray` 方法被指定相同的屬性時，方法上的屬性優先：

```php
use Laravel\Scout\Attributes\SearchUsing;
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;

#[SearchUsing(['id', 'name', 'email', 'bio', 'company.name'])]
#[SearchUsingPrefix(['id', 'email', 'company.name'])]
#[SearchUsingFullText(['bio'])]
class User extends Model
{
    use Searchable;
}
```

搜尋關聯欄位（例如 `company.name`）時，Scout 會使用關聯模型的搜尋策略。例如，如果 `Company` 模型為其 `name` 欄位指定 `SearchUsingFullText` 屬性，則 `company.name` 欄位將使用全文索引來搜尋。您也可以直接在關聯欄位上指定 `SearchUsingPrefix` 屬性。

> [!WARNING]
> 在指定欄位應使用全文查詢條件約束之前，請確保該欄位已指派[全文索引](/docs/{{version}}/migrations#available-index-types)。

<a name="postgresql-full-text-search"></a>
#### PostgreSQL 全文搜尋

使用 PostgreSQL 時，Scout 可以搜尋已儲存的 `tsvector` 欄位，以進行已建立索引且加權的全文搜尋。若要開始使用，請在遷移中使用 `searchable` 方法來新增產生的 `search_vector` 欄位及其 GIN 索引：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('posts', function (Blueprint $table) {
    $table->searchable(['title' => 'A', 'body' => 'D']);
});
```

欄位權重範圍從 `A`（最高）到 `D`（最低）。您也可以傳入不含權重的欄位名稱清單，例如 `['title', 'body']`，將每個欄位指派預設權重 `D`。當來源欄位變更時，PostgreSQL 會自動更新此產生的欄位。

接著，將 `SearchUsingFullText` 屬性套用到模型的 `toSearchableArray` 方法，並將 `vector` 選項設為 `true`：

```php
use Laravel\Scout\Attributes\SearchUsingFullText;

/**
 * Get the indexable data array for the model.
 *
 * @return array<string, mixed>
 */
#[SearchUsingFullText(['search_vector'], ['vector' => true])]
public function toSearchableArray(): array
{
    return ['search_vector' => null];
}
```

只需要欄位名稱；Scout 會直接搜尋已儲存的值。請只傳回向量欄位，以避免為其他屬性加入 `LIKE` 子句，因為這可能導致 PostgreSQL 無法使用 GIN 索引。

`searchable` 方法也接受文字搜尋設定、用於三元組索引的欄位，以及自訂的向量欄位名稱：

```php
$table->searchable(
    columns: ['title' => 'A', 'body' => 'D'],
    language: 'english',
    trigram: ['title'],
    tsvector: 'search_vector',
);
```

若要回溯遷移時移除產生的欄位及其索引，請使用 `dropSearchable` 方法，並傳入相同的三元組欄位與向量欄位名稱：

```php
Schema::table('posts', function (Blueprint $table) {
    $table->dropSearchable(trigram: ['title'], tsvector: 'search_vector');
});
```

#### PostgreSQL 搜尋選項

您可以使用 `SearchUsingFullText` 屬性的第二個引數來自訂 PostgreSQL 全文搜尋：

| 選項 | 說明 | 預設值 |
| --- | --- | --- |
| `vector` | 全文欄位是否為已儲存的 `tsvector` 欄位。 | `false` |
| `language` | 文字搜尋設定，例如 `english` 或 `public.english_unaccent`。 | `english` |
| `mode` | 查詢語法：`plain`、`phrase`、`websearch` 或 `raw`。 | `plain` |
| `rank` | 排名函式：`ts_rank` 或 `ts_rank_cd`。 | `ts_rank` |
| `trigram` | 用於拼字容錯比對的欄位名稱或欄位陣列。 | 無 |
| `trigram_mode` | 三元組比對是作為 `fallback` 使用，或使用 `blend` 與全文比對混合。 | `fallback` |

`plain` 模式會搜尋所有查詢詞彙，而 `phrase` 會依序比對詞彙。`websearch` 模式支援網頁搜尋語法，例如加引號的片語與排除的詞彙，而 `raw` 則接受 PostgreSQL 的 `tsquery` 語法。搜尋已儲存的向量欄位時，`language` 必須與產生該欄位時所用的文字搜尋設定相符。

若要啟用拼字容錯，請在遷移與屬性選項兩者中都指定三元組欄位：

```php
#[SearchUsingFullText(['search_vector'], ['vector' => true, 'trigram' => ['title']])]
public function toSearchableArray(): array
{
    return ['search_vector' => null];
}
```

預設情況下，Scout 只會在初次搜尋沒有結果時，才使用三元組比對重試搜尋。將 `trigram_mode` 設為 `blend`，即可在全文比對之外一併納入三元組比對，並將三元組相似度納入相關性排名。

> [!WARNING]
> 三元組比對需要 `pg_trgm` 擴充功能位於連線的搜尋路徑上。當提供三元組欄位時，`searchable` 遷移方法會建立此擴充功能，因此執行遷移的資料庫使用者必須擁有建立它的權限。

您可以使用 `options` 方法為個別搜尋覆寫 `mode`、`language`、`rank`、`trigram` 與 `trigram_mode` 選項：

```php
$posts = Post::search('"laravel scout"')->options(['mode' => 'websearch'])->get();
```

<a name="collection-engine"></a>
### 集合引擎

「collection」引擎適用於快速原型、極小型的資料集（數百筆記錄）或執行測試。它會從您的資料庫擷取所有可能的記錄，並使用 Laravel 的 `Str::is` 輔助函式在 PHP 中進行篩選，因此不需要任何索引或資料庫特定的功能。除了簡單的用途之外，其他情況都應改用[資料庫引擎](#database-engine)。

若要使用集合引擎，您只需將 `SCOUT_DRIVER` 環境變數的值設為 `collection`，或直接在應用程式的 `scout` 設定檔中指定 `collection` 驅動程式：

```ini
SCOUT_DRIVER=collection
```

將集合驅動程式指定為偏好驅動程式後，您就可以開始對模型[執行搜尋查詢](#searching)。使用集合引擎時，不需要為搜尋引擎建立索引，例如為了初始化 Algolia、Meilisearch 或 Typesense 索引所需的索引作業。

#### 與資料庫引擎的差異

資料庫引擎使用全文索引與 `LIKE` 子句來有效找出相符的記錄，而集合引擎則會取出所有記錄並在 PHP 中進行篩選。集合引擎是最具可移植性的選項，因為它適用於 Laravel 支援的所有關聯式資料庫（包括 SQLite 與 SQL Server）；不過，它的效率遠低於資料庫引擎，因此不應使用於大型資料集。

<a name="third-party-engine-configuration"></a>
## 第三方引擎設定

以下設定選項僅適用於使用 Algolia、Meilisearch 或 Typesense 等第三方搜尋引擎時。如果您使用[資料庫引擎](#database-engine)，可以略過本節。

<a name="configuring-model-indexes"></a>
### 設定模型索引

使用第三方引擎時，每個 Eloquent 模型都會與指定的搜尋「索引」同步，該索引包含該模型的所有可搜尋記錄。預設情況下，每個模型會儲存到與模型慣用「資料表」名稱相符的索引。通常這是模型名稱的複數形；不過，您可以覆寫模型上的 `searchableAs` 方法來自由自訂模型的索引：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;

    /**
     * Get the name of the index associated with the model.
     */
    public function searchableAs(): string
    {
        return 'posts_index';
    }
}
```

或者，您也可以使用 `SearchableAs` 屬性指定模型的索引。使用此屬性時，應用程式 `scout` 設定檔中定義的 `prefix` 仍會加在索引名稱前面：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchableAs;
use Laravel\Scout\Searchable;

#[SearchableAs('posts_index')]
class Post extends Model
{
    use Searchable;
}
```

> [!NOTE]
> 使用資料庫引擎時，`searchableAs` 方法與 `SearchableAs` 屬性不會有任何效果，因為資料庫引擎一律直接搜尋模型的資料表。

<a name="configuring-the-model-id"></a>
#### 設定模型 ID

預設情況下，Scout 會使用模型的主鍵作為儲存在搜尋索引中的模型唯一 ID／鍵。如果您在使用第三方引擎時需要自訂此行為，可以覆寫模型上的 `getScoutKey`、`getScoutKeyName` 與 `getScoutKeyType` 方法。`getScoutKeyType` 方法會告知 Scout 如何查詢符合搜尋結果的模型，因此當您的自訂鍵不是整數時，它應傳回 `string`：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class User extends Model
{
    use Searchable;

    /**
     * Get the value used to index the model.
     */
    public function getScoutKey(): mixed
    {
        return $this->email;
    }

    /**
     * Get the key name used to index the model.
     */
    public function getScoutKeyName(): mixed
    {
        return 'email';
    }

    /**
     * Get the key type used to query the model.
     */
    public function getScoutKeyType(): string
    {
        return 'string';
    }
}
```

<a name="algolia-configuration"></a>
### Algolia

<a name="algolia-index-settings"></a>
#### 索引設定

有時您可能想在 Algolia 索引上設定其他選項。雖然您可以透過 Algolia 介面管理這些設定，但有時直接從應用程式的 `config/scout.php` 設定檔管理索引設定的期望狀態會更有效率。

這種做法讓您可以透過應用程式的自動化部署流程部署這些設定，避免手動設定，並確保多個環境之間的一致性。您可以設定可篩選屬性、排名、分面，或[任何其他支援的設定](https://www.algolia.com/doc/rest-api/search/#tag/Indices/operation/setSettings)。

若要開始使用，請在應用程式的 `config/scout.php` 設定檔中為每個索引新增設定：

```php
use App\Models\User;
use App\Models\Flight;

'algolia' => [
    'id' => env('ALGOLIA_APP_ID', ''),
    'secret' => env('ALGOLIA_SECRET', ''),
    'index-settings' => [
        User::class => [
            'searchableAttributes' => ['id', 'name', 'email'],
            'attributesForFaceting'=> ['filterOnly(email)'],
            // Other settings fields...
        ],
        Flight::class => [
            'searchableAttributes'=> ['id', 'destination'],
        ],
    ],
],
```

如果指定索引所依據的模型可軟刪除，且該模型已包含在 `index-settings` 陣列中，Scout 會自動在該索引加入對軟刪除模型進行分面的支援。如果您沒有其他要為可軟刪除模型索引定義的分面屬性，只需在該模型的 `index-settings` 陣列中加入空項目即可：

```php
'index-settings' => [
    Flight::class => []
],
```

設定好應用程式的索引設定後，您必須執行 `scout:sync-index-settings` Artisan 指令。此指令會將您目前設定的索引設定通知 Algolia。為了方便，您可能想將此指令納入您的部署流程：

```shell
php artisan scout:sync-index-settings
```

<a name="algolia-identifying-users"></a>
#### 識別使用者

Scout 讓您在使用 Algolia 時自動識別使用者。將通過身分驗證的使用者與搜尋操作建立關聯，在 Algolia 儀表板中檢視搜尋分析時可能會有幫助。您可以將應用程式 `.env` 檔案中的 `SCOUT_IDENTIFY` 環境變數定義為 `true` 來啟用使用者識別：

```ini
SCOUT_IDENTIFY=true
```

啟用此功能也會將請求的 IP 位址與您通過身分驗證之使用者的主要識別碼傳遞給 Algolia，讓這些資料與該使用者所做的任何搜尋請求建立關聯。

<a name="meilisearch-configuration"></a>
### Meilisearch

<a name="meilisearch-index-settings"></a>
#### 索引設定

Meilisearch 要求您預先定義索引搜尋設定，例如可篩選屬性、可排序屬性，以及[其他支援的設定欄位](https://docs.meilisearch.com/reference/api/settings.html)。

可篩選屬性是您呼叫 Scout 的 `where` 方法時打算用來篩選的任何屬性，而可排序屬性則是您呼叫 Scout 的 `orderBy` 方法時打算用來排序的任何屬性。若要定義索引設定，請調整應用程式 `scout` 設定檔中 `meilisearch` 設定項目的 `index-settings` 部分：

```php
use App\Models\User;
use App\Models\Flight;

'meilisearch' => [
    'host' => env('MEILISEARCH_HOST', 'http://localhost:7700'),
    'key' => env('MEILISEARCH_KEY', null),
    'index-settings' => [
        User::class => [
            'filterableAttributes'=> ['id', 'name', 'email'],
            'sortableAttributes' => ['created_at'],
            // Other settings fields...
        ],
        Flight::class => [
            'filterableAttributes'=> ['id', 'destination'],
            'sortableAttributes' => ['updated_at'],
        ],
    ],
],
```

如果指定索引所依據的模型可軟刪除，且該模型已包含在 `index-settings` 陣列中，Scout 會自動在該索引加入對軟刪除模型進行篩選的支援。如果您沒有其他要為可軟刪除模型索引定義的可篩選或可排序屬性，只需在該模型的 `index-settings` 陣列中加入空項目即可：

```php
'index-settings' => [
    Flight::class => []
],
```

設定好應用程式的索引設定後，您必須執行 `scout:sync-index-settings` Artisan 指令。此指令會將您目前設定的索引設定通知 Meilisearch。為了方便，您可能想將此指令納入您的部署流程：

```shell
php artisan scout:sync-index-settings
```

<a name="meilisearch-semantic-and-hybrid-search"></a>
#### 語意與混合搜尋

若要在 Meilisearch 中使用語意或混合搜尋，請在索引設定中設定嵌入器，並為每個可搜尋模型設定嵌入設定：

```php
'meilisearch' => [
    // ...
    'index-settings' => [
        Article::class => [
            'embedders' => [
                'default' => [
                    'source' => 'userProvided',
                    'dimensions' => 1536,
                ],
            ],
        ],
    ],
    'model-settings' => [
        Article::class => [
            'embedding' => [
                'embedder' => 'default',
                'dimensions' => 1536,
            ],
        ],
    ],
],
```

模型的 `toSearchableEmbedding` 方法可以傳回來源文字（Scout 會使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk) 將其嵌入），或預先計算好的嵌入陣列。更新設定後，請執行 `scout:sync-index-settings` 指令。

或者，您可以將嵌入的 `driver` 設為 `meilisearch`，以使用 Meilisearch 的原生嵌入。在此模式下，Meilisearch 會使用設定的嵌入器產生文件與查詢的嵌入，因此不需要 `dimensions` 選項與 `toSearchableEmbedding` 方法：

```php
'meilisearch' => [
    'index-settings' => [
        Article::class => [
            'embedders' => [
                'default' => [
                    'source' => 'openAi',
                    'apiKey' => env('OPENAI_API_KEY'),
                    'model' => 'text-embedding-3-small',
                    'documentTemplate' => 'An article titled {{ doc.title }}: {{ doc.body }}',
                ],
            ],
        ],
    ],
    'model-settings' => [
        Article::class => [
            'embedding' => [
                'embedder' => 'default',
                'driver' => 'meilisearch',
            ],
        ],
    ],
],
```

使用原生嵌入時，Scout 不會產生向量，也不會為已建立索引的文件加入向量。您仍可使用 `vector` 搜尋選項提供預先計算好的查詢向量。與其他索引設定一樣，更新嵌入器設定後，請執行 `scout:sync-index-settings` 指令。

如需可用的嵌入器來源及其選項的更多資訊，請參閱 [Meilisearch 混合搜尋說明文件](https://www.meilisearch.com/docs/capabilities/hybrid_search/getting_started)。

<a name="meilisearch-data-types"></a>
#### 可搜尋資料類型

Meilisearch 只會對正確類型的資料執行篩選操作（`>`、`<` 等）。自訂可搜尋資料時，您應確保數值轉型為正確的類型：

```php
public function toSearchableArray()
{
    return [
        'id' => (int) $this->id,
        'name' => $this->name,
        'price' => (float) $this->price,
    ];
}
```

<a name="typesense-configuration"></a>
### Typesense

<a name="typesense-searchable-data"></a>
#### 準備可搜尋資料

使用 Typesense 時，您的可搜尋模型必須定義 `toSearchableArray` 方法，將模型的主鍵轉型為字串，並將建立日期轉型為 UNIX 時間戳記：

```php
/**
 * Get the indexable data array for the model.
 *
 * @return array<string, mixed>
 */
public function toSearchableArray(): array
{
    return array_merge($this->toArray(),[
        'id' => (string) $this->id,
        'created_at' => $this->created_at->timestamp,
    ]);
}
```

您也應在應用程式的 `config/scout.php` 檔案中定義 Typesense 集合的結構描述。集合結構描述會描述可透過 Typesense 搜尋的每個欄位其資料類型。如需所有可用結構描述選項的更多資訊，請參閱 [Typesense 說明文件](https://typesense.org/docs/latest/api/collections.html#schema-parameters)。

如果您需要在定義結構描述後變更 Typesense 集合的結構描述，可以執行 `scout:flush` 與 `scout:import`，這會刪除所有現有的已索引資料並重新建立結構描述。或者，您也可以使用 Typesense 的 API 修改集合的結構描述，而不移除任何已索引的資料。

如果您的可搜尋模型可軟刪除，您應在應用程式 `config/scout.php` 設定檔中，於該模型對應的 Typesense 結構描述內定義 `__soft_deleted` 欄位：

```php
User::class => [
    'collection-schema' => [
        'fields' => [
            // ...
            [
                'name' => '__soft_deleted',
                'type' => 'int32',
                'optional' => true,
            ],
        ],
    ],
],
```

<a name="typesense-embeddings"></a>
#### 嵌入

若要啟用語意與混合搜尋，請在模型的 Typesense 設定中定義 `embedding` 設定與向量欄位。預設情況下，Scout 會使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk) 來產生嵌入：

```php
use App\Models\Article;

'model-settings' => [
    Article::class => [
        'collection-schema' => [
            'fields' => [
                ['name' => 'title', 'type' => 'string'],
                ['name' => 'embedding', 'type' => 'float[]', 'num_dim' => 1536],
            ],
        ],
        'search-parameters' => ['query_by' => 'title'],
        'embedding' => [
            'attribute' => 'embedding',
            'dimensions' => 1536,
        ],
    ],
],
```

模型的 `toSearchableEmbedding` 方法應傳回 Scout 應嵌入的來源文字，或預先計算好的嵌入陣列：

```php
public function toSearchableEmbedding(): string|array
{
    return $this->title.' '.$this->body;
}
```

<a name="typesense-dynamic-search-parameters"></a>
#### 動態搜尋參數

Typesense 讓您可以在透過 `options` 方法執行搜尋操作時，動態修改[搜尋參數](https://typesense.org/docs/latest/api/search.html#search-parameters)：

```php
use App\Models\Todo;

Todo::search('Groceries')->options([
    'query_by' => 'title, description'
])->get();
```

<a name="turbopuffer-configuration"></a>
### Turbopuffer

Turbopuffer 需要為每個模型定義結構描述與可搜尋屬性。請在 `scout` 設定檔內 `turbopuffer` 設定的 `model-settings` 陣列中定義它們：

```php
use App\Models\Article;

'turbopuffer' => [
    // ...
    'model-settings' => [
        Article::class => [
            'searchable-attributes' => [
                'title' => 3,
                'body' => 1,
            ],
            'schema' => [
                'title' => ['type' => 'string', 'full_text_search' => true],
                'body' => ['type' => 'string', 'full_text_search' => true],
                'status' => ['type' => 'string'],
            ],
        ],
    ],
],
```

指派給 `searchable-attributes` 的數值為相對的 BM25 權重。在上述範例中，文章標題中的相符項貢獻的分數是內文相符項的三倍。

若要啟用語意與混合搜尋，請在模型設定中新增 `embedding` 設定與向量結構描述：

```php
'turbopuffer' => [
    // ...
    'model-settings' => [
        Article::class => [
            'searchable-attributes' => [
                'title' => 3,
                'body' => 1,
            ],
            'embedding' => [
                'attribute' => 'embedding',
                'dimensions' => 1536,
            ],
            'schema' => [
                'title' => ['type' => 'string', 'full_text_search' => true],
                'body' => ['type' => 'string', 'full_text_search' => true],
                'embedding' => ['type' => '[1536]f32', 'ann' => true],
            ],
        ],
    ],
],
```

模型的 `toSearchableEmbedding` 方法應傳回 Scout 應嵌入的來源文字，或預先計算好的嵌入陣列。Scout 會使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk) 產生來源文字的嵌入。

或者，您也可以使用 Turbopuffer 的原生嵌入，而不需安裝 Laravel AI SDK 或定義 `toSearchableEmbedding` 方法。將嵌入驅動程式設為 `turbopuffer`，並在可搜尋的來源屬性上設定 `embed` 結構描述：

```php
'embedding' => [
    'driver' => 'turbopuffer',
    'attribute' => 'embedding_text',
],

'schema' => [
    // ...
    'embedding_text' => [
        'type' => 'string',
        'embed' => [
            'model' => 'voyage/voyage-4',
            'dimensions' => 1024,
            'attribute' => 'embedding',
        ],
    ],
],
```

來源屬性必須包含在模型的 `toSearchableArray` 輸出中。

<a name="indexing"></a>
## 第三方引擎索引

> [!NOTE]
> 本節所述的索引功能主要適用於使用第三方引擎（Algolia、Meilisearch、Typesense 或 Turbopuffer）時。資料庫引擎會直接搜尋您的資料表，因此不需要手動管理索引。

<a name="batch-import"></a>
### 批次匯入

如果您要將 Scout 安裝到既有的專案中，可能已經有需要匯入索引的資料庫記錄。Scout 提供 `scout:import` Artisan 指令，您可以用它將所有現有記錄匯入搜尋索引：

```shell
php artisan scout:import "App\Models\Post"
```

`scout:queue-import` 指令可用來透過[佇列任務](/docs/{{version}}/queues)匯入您所有現有的記錄：

```shell
php artisan scout:queue-import "App\Models\Post" --chunk=500
```

`flush` 指令可用來從搜尋索引中移除某個模型的所有記錄：

```shell
php artisan scout:flush "App\Models\Post"
```

<a name="modifying-the-import-query"></a>
#### 修改匯入查詢

如果您想修改用來擷取所有模型以進行批次匯入的查詢，可以在模型上定義 `makeAllSearchableUsing` 方法。若要在匯入模型前加入可能需要的任何關聯預先載入，這裡是很好的位置：

```php
use Illuminate\Database\Eloquent\Builder;

/**
 * Modify the query used to retrieve models when making all of the models searchable.
 */
protected function makeAllSearchableUsing(Builder $query): Builder
{
    return $query->with('author');
}
```

> [!WARNING]
> 使用佇列批次匯入模型時，透過 `makeAllSearchableUsing` 方法預先載入的關聯，會在處理任務時[再次完整地擷取](/docs/{{version}}/queues#handling-relationships)，因此套用於它們的任何條件約束都會失效。如果您需要對關聯加上條件約束，請改在 [`makeSearchableUsing`](#modifying-records-before-importing) 方法中預先載入，該方法會在任務內執行。

<a name="adding-records"></a>
### 新增記錄

將 `Laravel\Scout\Searchable` trait 加入模型後，您只需要 `save` 或 `create` 模型執行個體，它就會自動加入搜尋索引。如果您已設定 Scout [使用佇列](#queueing)，此操作會由佇列工作者在背景執行：

```php
use App\Models\Order;

$order = new Order;

// ...

$order->save();
```

<a name="adding-records-via-query"></a>
#### 透過查詢新增記錄

如果您想透過 Eloquent 查詢將一組模型加入搜尋索引，可以將 `searchable` 方法串接到 Eloquent 查詢上。`searchable` 方法會[將查詢的結果分塊處理](/docs/{{version}}/eloquent#chunking-results)，並將記錄加入搜尋索引。同樣地，如果您已設定 Scout 使用佇列，所有區塊都會由佇列工作者在背景匯入：

```php
use App\Models\Order;

Order::where('price', '>', 100)->searchable();
```

您也可以在 Eloquent 關聯執行個體上呼叫 `searchable` 方法：

```php
$user->orders()->searchable();
```

或者，如果您記憶體中已經有 Eloquent 模型的集合，可以在該集合執行個體上呼叫 `searchable` 方法，將模型執行個體加入其對應的索引：

```php
$orders->searchable();
```

> [!NOTE]
> `searchable` 方法可以視為「upsert」操作。換句話說，如果模型記錄已經在您的索引中，它會被更新；如果它不存在於搜尋索引中，就會被加入索引。

<a name="updating-records"></a>
### 更新記錄

若要更新可搜尋的模型，您只需要更新模型執行個體的屬性，並將模型 `save` 到您的資料庫。Scout 會自動將變更保存到搜尋索引：

```php
use App\Models\Order;

$order = Order::find(1);

// Update the order...

$order->save();
```

您也可以在 Eloquent 查詢執行個體上呼叫 `searchable` 方法，以更新一組模型。如果模型不存在於搜尋索引中，它們會被建立：

```php
Order::where('price', '>', 100)->searchable();
```

如果您想更新某個關聯中所有模型的搜尋索引記錄，可以在該關聯執行個體上呼叫 `searchable`：

```php
$user->orders()->searchable();
```

或者，如果您記憶體中已經有 Eloquent 模型的集合，可以在該集合執行個體上呼叫 `searchable` 方法，以更新其對應索引中的模型執行個體：

```php
$orders->searchable();
```

<a name="modifying-records-before-importing"></a>
#### 匯入前修改記錄

有時您可能需要在模型設為可搜尋之前先準備模型集合。例如，您可能想預先載入某個關聯，以便有效率地將關聯資料加入搜尋索引。若要達成此目的，請在對應的模型上定義 `makeSearchableUsing` 方法：

```php
use Illuminate\Database\Eloquent\Collection;

/**
 * Modify the collection of models being made searchable.
 */
public function makeSearchableUsing(Collection $models): Collection
{
    return $models->load('author');
}
```

<a name="conditionally-updating-the-search-index"></a>
#### 條件式更新搜尋索引

預設情況下，Scout 會為更新過的模型重新建立索引，不論修改了哪些屬性。如果您想自訂此行為，可以在模型上定義 `searchIndexShouldBeUpdated` 方法：

```php
/**
 * Determine if the search index should be updated.
 */
public function searchIndexShouldBeUpdated(): bool
{
    return $this->wasRecentlyCreated || $this->wasChanged(['title', 'body']);
}
```

<a name="removing-records"></a>
### 移除記錄

若要從索引移除記錄，您只需從資料庫 `delete` 該模型即可。即使您使用的是[軟刪除](/docs/{{version}}/eloquent#soft-deleting)模型，也可以這麼做：

```php
use App\Models\Order;

$order = Order::find(1);

$order->delete();
```

如果您不想在刪除記錄前先擷取模型，可以在 Eloquent 查詢執行個體上使用 `unsearchable` 方法：

```php
Order::where('price', '>', 100)->unsearchable();
```

如果您想移除某個關聯中所有模型的搜尋索引記錄，可以在該關聯執行個體上呼叫 `unsearchable`：

```php
$user->orders()->unsearchable();
```

或者，如果您記憶體中已經有 Eloquent 模型的集合，可以在該集合執行個體上呼叫 `unsearchable` 方法，從其對應的索引中移除模型執行個體：

```php
$orders->unsearchable();
```

若要從對應的索引中移除模型的所有記錄，您可以呼叫 `removeAllFromSearch` 方法：

```php
Order::removeAllFromSearch();
```

<a name="pausing-indexing"></a>
### 暫停索引

有時您可能需要在模型上執行一批 Eloquent 操作，而不將模型資料同步到搜尋索引。您可以使用 `withoutSyncingToSearch` 方法來做到這一點。此方法接受單一閉包，並會立即執行。在該閉包內發生的任何模型操作都不會被同步到模型的索引：

```php
use App\Models\Order;

Order::withoutSyncingToSearch(function () {
    // Perform model actions...
});
```

<a name="conditionally-searchable-model-instances"></a>
### 條件式可搜尋的模型執行個體

有時您可能只需要讓模型在某些條件下可搜尋。例如，假設您有一個 `App\Models\Post` 模型，它可能處於兩種狀態之一：「draft」與「published」。您可能只想允許「published」的文章可被搜尋。若要達成此目的，可以在模型上定義 `shouldBeSearchable` 方法：

```php
/**
 * Determine if the model should be searchable.
 */
public function shouldBeSearchable(): bool
{
    return $this->isPublished();
}
```

`shouldBeSearchable` 方法只會在透過 `save` 與 `create` 方法、查詢或關聯操作模型時套用。直接使用 `searchable` 方法將模型或集合設為可搜尋，會覆寫 `shouldBeSearchable` 方法的結果。

> [!WARNING]
> 使用 Scout 的「database」引擎時不適用 `shouldBeSearchable` 方法，因為所有可搜尋資料一律儲存在資料庫中。若要在使用資料庫引擎時達到類似的行為，應改用 [where 子句](#where-clauses)。

<a name="searching"></a>
## 搜尋

您可以使用 `search` 方法開始搜尋模型。search 方法接受單一字串，該字串將用於搜尋您的模型。接著您應將 `get` 方法串接到搜尋查詢上，以擷取符合指定搜尋查詢的 Eloquent 模型：

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->get();
```

由於 Scout 搜尋會傳回 Eloquent 模型的集合，您甚至可以從路由或控制器直接傳回結果，它們會自動被轉換為 JSON：

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/search', function (Request $request) {
    return Order::search($request->search)->get();
});
```

如果您想在搜尋結果被轉換為 Eloquent 模型之前取得原始搜尋結果，可以使用 `raw` 方法：

```php
$orders = Order::search('Star Trek')->raw();
```

<a name="semantic-search"></a>
### 語意搜尋

資料庫、Meilisearch、Typesense 與 Turbopuffer 引擎支援語意搜尋，會依查詢的意義來比對記錄。當 Scout 產生嵌入時，語意與混合搜尋需要 [Laravel AI SDK](/docs/{{version}}/ai-sdk)。[Typesense 的原生嵌入](#typesense-embeddings)、[Turbopuffer 的原生嵌入](#turbopuffer-configuration) 以及預先計算好的查詢向量則不需要 Laravel AI SDK。

為所選引擎設定嵌入後，請在搜尋查詢上呼叫 `semantic` 方法：

```php
$articles = Article::search('staying cool in the summer')
    ->semantic()
    ->get();
```

當所選引擎支援時，您可以提供最低相似度臨界值：

```php
$articles = Article::search('renewable energy storage')
    ->semantic(minSimilarity: 0.6)
    ->get();
```

若要結合全文與語意搜尋，請使用 `hybrid` 方法。它的前兩個引數控制文字與語意結果的相對權重：

```php
$articles = Article::search('renewable energy storage')
    ->hybrid(textWeight: 1, semanticWeight: 2)
    ->get();
```

<a name="custom-indexes"></a>
#### 自訂索引

使用第三方引擎搜尋時，搜尋查詢通常會在模型的 [searchableAs](#configuring-model-indexes) 方法所指定的索引上執行。不過，您可以使用 `within` 方法指定應改用其他自訂索引來搜尋：

```php
$orders = Order::search('Star Trek')
    ->within('tv_shows_popularity_desc')
    ->get();
```

<a name="where-clauses"></a>
### Where 子句

Scout 讓您可以在搜尋查詢中加入「where」子句。例如，基本的相等性檢查可用於依擁有者 ID 來限定搜尋查詢的範圍：

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->where('user_id', 1)->get();
```

您也可以使用 `=`、`!=`、`<`、`>`、`>=`、`<=` 比較運算子來建構更進階的查詢：

```php
Order::search('Star Trek')
  ->where('status', '=', 'completed')
  ->where('is_refunded', '!=', true)
  ->where('total_price', '>', 100)
  ->where('shipping_cost', '<', 20)
  ->where('discount_percent', '>=', 10)
  ->where('item_count', '<=', 5)
  ->get();
```

此外，`whereIn` 方法可用來確認指定欄位的值是否包含在指定的陣列中：

```php
$orders = Order::search('Star Trek')->whereIn(
    'status', ['open', 'paid']
)->get();
```

`whereNotIn` 方法會確認指定欄位的值不在指定的陣列中：

```php
$orders = Order::search('Star Trek')->whereNotIn(
    'status', ['closed']
)->get();
```

> [!WARNING]
> 如果您的應用程式使用 Meilisearch，在使用 Scout 的「where」子句之前，必須先設定應用程式的[可篩選屬性](#meilisearch-index-settings)。

<a name="customizing-the-eloquent-results-query"></a>
#### 自訂 Eloquent 結果查詢

在 Scout 從應用程式的搜尋引擎擷取相符的 Eloquent 模型清單後，會使用 Eloquent 依主鍵擷取所有相符的模型。您可以透過呼叫 `query` 方法來自訂此查詢。`query` 方法接受一個閉包，該閉包會以 Eloquent 查詢建構器執行個體作為引數：

```php
use App\Models\Order;
use Illuminate\Database\Eloquent\Builder;

$orders = Order::search('Star Trek')
    ->query(fn (Builder $query) => $query->with('invoices'))
    ->get();
```

使用第三方引擎時，此回呼會在相關模型已從搜尋引擎擷取之後才被呼叫，因此不應把它用於「篩選」結果——請改用 [Scout where 子句](#where-clauses)。不過，使用資料庫引擎時，`query` 方法的條件約束會直接套用到資料庫查詢，因此您也可以用它來進行篩選。

<a name="pagination"></a>
### 分頁

除了擷取模型集合之外，您也可以使用 `paginate` 方法為搜尋結果分頁。此方法會傳回一個 `Illuminate\Pagination\LengthAwarePaginator` 執行個體，就如同您[為傳統 Eloquent 查詢分頁](/docs/{{version}}/pagination)一樣：

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->paginate();
```

您可以將每頁要擷取的模型數量作為第一個引數傳入 `paginate` 方法：

```php
$orders = Order::search('Star Trek')->paginate(15);
```

使用資料庫引擎時，您也可以使用 `simplePaginate` 方法。`paginate` 會擷取相符記錄的總數以便顯示頁碼，而 `simplePaginate` 只會判斷目前頁面之後是否還有更多結果——這讓它在只需要「上一頁」與「下一頁」連結的大型資料集上更有效率：

```php
$orders = Order::search('Star Trek')->simplePaginate(15);
```

擷取結果後，您可以使用 [Blade](/docs/{{version}}/blade) 顯示結果並渲染頁面連結，就如同您為傳統 Eloquent 查詢分頁一樣：

```html
<div class="container">
    @foreach ($orders as $order)
        {{ $order->price }}
    @endforeach
</div>

{{ $orders->links() }}
```

當然，如果您想以 JSON 取得分頁結果，可以直接從路由或控制器傳回分頁器執行個體：

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/orders', function (Request $request) {
    return Order::search($request->input('query'))->paginate(15);
});
```

> [!WARNING]
> 由於搜尋引擎並不知道您的 Eloquent 模型的全域範圍定義，因此在使用 Scout 分頁的應用程式中不應使用全域範圍。或者，您應在透過 Scout 搜尋時重新建立全域範圍的條件約束。

<a name="soft-deleting"></a>
### 軟刪除

如果您的已索引模型使用[軟刪除](/docs/{{version}}/eloquent#soft-deleting)，而您需要搜尋軟刪除的模型，請將 `config/scout.php` 設定檔的 `soft_delete` 選項設為 `true`：

```php
'soft_delete' => true,
```

當此設定選項為 `true` 時，Scout 不會從搜尋索引移除軟刪除的模型。取而代之，它會在已索引的記錄上設定隱藏的 `__soft_deleted` 屬性。接著，您可以在搜尋時使用 `withTrashed` 或 `onlyTrashed` 方法來擷取軟刪除的記錄：

```php
use App\Models\Order;

// Include trashed records when retrieving results...
$orders = Order::search('Star Trek')->withTrashed()->get();

// Only include trashed records when retrieving results...
$orders = Order::search('Star Trek')->onlyTrashed()->get();
```

> [!NOTE]
> 當軟刪除的模型透過 `forceDelete` 被永久刪除時，Scout 會自動將其從搜尋索引移除。

<a name="customizing-engine-searches"></a>
### 自訂引擎搜尋

如果您需要對引擎的搜尋行為進行進階自訂，可以將閉包作為第二個引數傳入 `search` 方法。例如，您可以使用此回呼在搜尋查詢傳遞給 Algolia 之前，將地理位置資料加入搜尋選項：

```php
use Algolia\AlgoliaSearch\SearchIndex;
use App\Models\Order;

Order::search(
    'Star Trek',
    function (SearchIndex $algolia, string $query, array $options) {
        $options['body']['query']['bool']['filter']['geo_distance'] = [
            'distance' => '1000km',
            'location' => ['lat' => 36, 'lon' => 111],
        ];

        return $algolia->search($query, $options);
    }
)->get();
```

<a name="custom-engines"></a>
## 自訂引擎

<a name="writing-the-engine"></a>
#### 撰寫引擎

如果 Scout 內建的搜尋引擎不符合您的需求，您可以撰寫自己的自訂引擎並向 Scout 註冊。您的引擎應繼承 `Laravel\Scout\Engines\Engine` 抽象類別。此抽象類別包含您的自訂引擎必須實作的八個方法：

```php
use Laravel\Scout\Builder;

abstract public function update($models);
abstract public function delete($models);
abstract public function search(Builder $builder);
abstract public function paginate(Builder $builder, $perPage, $page);
abstract public function mapIds($results);
abstract public function map(Builder $builder, $results, $model);
abstract public function getTotalCount($results);
abstract public function flush($model);
```

您可能會發現檢視 `Laravel\Scout\Engines\AlgoliaEngine` 類別上這些方法的實作很有幫助。此類別將為您提供良好的起點，讓您學習如何在您自己的引擎中實作這些方法。

<a name="registering-the-engine"></a>
#### 註冊引擎

撰寫好自訂引擎後，您可以使用 Scout 引擎管理器的 `extend` 方法向 Scout 註冊它。Scout 的引擎管理器可以從 Laravel 服務容器解析。您應在 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中，或應用程式使用的任何其他服務提供者中呼叫 `extend` 方法：

```php
use App\ScoutExtensions\MySqlSearchEngine;
use Laravel\Scout\EngineManager;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    resolve(EngineManager::class)->extend('mysql', function () {
        return new MySqlSearchEngine;
    });
}
```

註冊引擎後，您可以在應用程式的 `config/scout.php` 設定檔中將其指定為預設的 Scout `driver`：

```php
'driver' => 'mysql',
```
