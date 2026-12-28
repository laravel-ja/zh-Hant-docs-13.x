# 搜尋

- [簡介](#introduction)
    - [全文搜尋](#introduction-full-text-search)
    - [語意／向量搜尋](#introduction-semantic-vector-search)
    - [重新排序](#introduction-reranking)
    - [Scout 搜尋引擎](#introduction-scout-search-engines)
- [全文搜尋](#full-text-search)
    - [新增全文索引](#adding-full-text-indexes)
    - [執行全文查詢](#running-full-text-queries)
- [語意／向量搜尋](#semantic-vector-search)
    - [產生嵌入](#generating-embeddings)
    - [儲存與索引向量](#storing-and-indexing-vectors)
    - [依相似度查詢](#querying-by-similarity)
- [重新排序結果](#reranking-results)
- [Laravel Scout](#laravel-scout)
    - [資料庫引擎](#database-engine)
    - [第三方引擎](#third-party-engines)
- [結合各種技術](#combining-techniques)

<a name="introduction"></a>
## 簡介

幾乎每個應用程式都需要搜尋功能。不論您的使用者是在知識庫中搜尋相關文章、瀏覽產品目錄，還是針對文件語料提出自然語言問題，Laravel 都提供內建工具來處理這些情境——而且通常不需要任何外部服務就能達成。

大多數應用程式會發現，Laravel 提供以資料庫為基礎的內建選項已經非常足夠——只有在應用程式規模極大、需要分面篩選或地理搜尋等功能時，才需要外部搜尋服務。

<a name="introduction-full-text-search"></a>
#### 全文搜尋

當您需要關鍵字相關性排序時——也就是由資料庫依據結果與搜尋詞的符合程度來評分並排序——Laravel 的 `whereFullText` 查詢建構器方法會利用 MariaDB、MySQL 與 PostgreSQL 上的原生全文索引。全文搜尋能理解詞語邊界與詞幹處理，因此搜尋「running」可以比對到包含「run」的記錄。不需要任何外部服務。

<a name="introduction-semantic-vector-search"></a>
#### 語意／向量搜尋

若您想要 AI 驅動的語意搜尋，依*意義*而非完全相符的關鍵字來比對結果，`whereVectorSimilarTo` 查詢建構器方法會使用儲存在搭配 `pgvector` 擴充功能的 PostgreSQL 或 MariaDB 中的向量嵌入。例如，搜尋「best wineries in Napa Valley」可以找到標題為「Top Vineyards to Visit」的文章——即使兩者的詞語完全沒有重疊。向量搜尋需要搭配 `pgvector` 擴充功能的 PostgreSQL 或 MariaDB 11.7 以上版本，以及 [Laravel AI SDK](/docs/{{version}}/ai-sdk)。

<a name="introduction-reranking"></a>
#### 重新排序

Laravel 的 [AI SDK](/docs/{{version}}/ai-sdk) 提供重新排序功能，使用 AI 模型依查詢的語意相關性重新排列任何一組結果。重新排序特別強大，適合用來作為快速初步擷取步驟（例如全文搜尋）之後的第二階段——讓您同時兼顧速度與語意準確性。

<a name="introduction-scout-search-engines"></a>
#### Laravel Scout 搜尋

對於想要透過 `Searchable` trait 自動讓搜尋索引與 Eloquent 模型保持同步的應用程式，[Laravel Scout](/docs/{{version}}/scout) 同時提供內建的資料庫引擎，以及 Algolia、Meilisearch、Typesense 與 Turbopuffer 等第三方服務的驅動程式。

<a name="full-text-search"></a>
## 全文搜尋

雖然 `LIKE` 查詢很適合簡單的子字串比對，但它們並不理解語言。以 `LIKE` 搜尋「running」不會找到包含「run」的記錄，而且結果不會依相關性排序——只會按照資料庫找到資料的順序直接傳回。全文搜尋透過能理解詞語邊界、詞幹處理與相關性計分的專用索引，解決了這兩個問題，讓資料庫能優先傳回最相關的結果。

快速的全文搜尋已內建於 MariaDB、MySQL 與 PostgreSQL——不需要任何外部搜尋服務。您只需要為想搜尋的欄位新增全文索引，然後使用 `whereFullText` 查詢建構器方法來搜尋它們即可。

> [!WARNING]
> 全文搜尋目前由 MariaDB、MySQL 與 PostgreSQL 支援。

<a name="adding-full-text-indexes"></a>
### 新增全文索引

若要使用全文搜尋，首先請為想搜尋的欄位新增全文索引。您可以將索引新增到單一欄位，或傳入欄位陣列來建立複合索引，一次搜尋多個欄位：

```php
Schema::create('articles', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('body');
    $table->timestamps();

    $table->fullText(['title', 'body']);
});
```

在 PostgreSQL 上，您可以為索引指定語言設定，用來控制詞語的詞幹處理方式：

```php
$table->fullText('body')->language('english');
```

如需有關建立索引的更多資訊，請參閱[遷移說明文件](/docs/{{version}}/migrations#available-index-types)。

<a name="running-full-text-queries"></a>
### 執行全文查詢

索引建立好之後，請使用 `whereFullText` 查詢建構器方法對它進行搜尋。Laravel 會為您的資料庫驅動程式產生適當的 SQL——例如在 MariaDB 與 MySQL 上產生 `MATCH(...) AGAINST(...)`，在 PostgreSQL 上產生 `to_tsvector(...) @@ plainto_tsquery(...)`：

```php
$articles = Article::whereFullText('body', 'web developer')->get();
```

使用 MariaDB 與 MySQL 時，結果會自動依相關性分數排序。在 PostgreSQL 上，`whereFullText` 會篩選出符合的記錄，但不會依相關性排序——如果您在 PostgreSQL 上需要自動的相關性排序，可以考慮使用 [Scout 的資料庫引擎](#database-engine)，它會為您處理這項工作。

如果您在多個欄位上建立了複合全文索引，可以將相同的欄位陣列傳給 `whereFullText`，一次搜尋所有欄位：

```php
$articles = Article::whereFullText(
    ['title', 'body'], 'web developer'
)->get();
```

`orWhereFullText` 方法可用來將全文搜尋子句新增為「or」條件。如需完整詳細資訊，請參閱[查詢建構器說明文件](/docs/{{version}}/queries#full-text-where-clauses)。

<a name="semantic-vector-search"></a>
## 語意／向量搜尋

全文搜尋依賴關鍵字的比對——查詢中的詞語必須（以某種形式）出現在資料中。語意搜尋採用截然不同的方式：它使用 AI 產生的向量嵌入，將文字的*意義*表示為數字陣列，然後找出意義與查詢最相似的結果。例如，搜尋「best wineries in Napa Valley」可以找到標題為「Top Vineyards to Visit」的文章——即使兩者的詞語完全沒有重疊。

向量搜尋的基本流程是：為每筆內容產生嵌入（數值陣列）並與您的資料一起儲存，然後在搜尋時為使用者的查詢產生嵌入，並找出在向量空間中最接近它的已儲存嵌入。

> [!NOTE]
> 向量搜尋需要 [Laravel AI SDK](/docs/{{version}}/ai-sdk)，並支援 PostgreSQL（需要 `pgvector` 擴充功能）、MariaDB 11.7 以上版本與 MongoDB（需要 [Laravel MongoDB 套件](https://laravel.com/docs/13.x/mongodb)）。[Laravel Cloud](https://laravel.com/cloud) 上的所有 Postgres 資料庫都已安裝 `pgvector`。

<a name="generating-embeddings"></a>
### 產生嵌入

嵌入是高維度的數值陣列（通常包含數百或數千個數字），用來表示一段文字的語意。您可以使用 `toEmbeddings` 方法為字串產生嵌入，該方法提供於 Laravel 的 `Stringable` 類別上：

```php
use Illuminate\Support\Str;

$embedding = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

若要一次為多個輸入產生嵌入——由於只需要對嵌入服務提供者發出一次 API 呼叫，因此比逐一產生更有效率——請使用 `Embeddings` 類別：

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for([
    'Napa Valley has great wine.',
    'Laravel is a PHP framework.',
])->generate();

$response->embeddings; // [[0.123, 0.456, ...], [0.789, 0.012, ...]]
```

如需有關設定嵌入服務提供者、自訂維度與快取的更多詳細資訊，請參閱 [AI SDK 說明文件](/docs/{{version}}/ai-sdk#embeddings)。

<a name="storing-and-indexing-vectors"></a>
### 儲存與索引向量

若要儲存向量嵌入，請在遷移中定義 `vector` 欄位，並指定與您的嵌入服務提供者輸出相符的維度數量（例如 OpenAI 的 `text-embedding-3-small` 模型為 1536）。您也應該在該欄位上呼叫 `index` 來建立 HNSW（Hierarchical Navigable Small World）索引，這能大幅加快大型資料集上的相似度搜尋：

```php
Schema::ensureVectorExtensionExists();

Schema::create('documents', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('content');
    $table->vector('embedding', dimensions: 1536)->index();
    $table->timestamps();
});
```

`Schema::ensureVectorExtensionExists` 方法可確保在建立資料表之前，您的 PostgreSQL 資料庫已啟用 `pgvector` 擴充功能。

在您的 Eloquent 模型上，請使用 `AsVector` 轉型，讓 Laravel 自動處理 PHP 陣列與資料庫向量格式之間的轉換：

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

如需有關向量欄位與索引的更多詳細資訊，請參閱[遷移說明文件](/docs/{{version}}/migrations#available-column-types)。

<a name="querying-by-similarity"></a>
### 依相似度查詢

為內容儲存嵌入之後，您可以使用 `whereVectorSimilarTo` 方法搜尋相似的記錄。此方法會使用餘弦相似度，將指定的嵌入與已儲存的向量進行比較，篩選掉低於 `minSimilarity` 臨界值的結果，並自動依相關性排序結果——最相似的記錄排在前面。臨界值應為 `0.0` 與 `1.0` 之間的值，其中 `1.0` 代表向量完全相同：

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

為方便起見，當傳入的是純字串而非嵌入陣列時，Laravel 會使用您設定的嵌入服務提供者自動為您產生嵌入。這表示您可以直接傳入使用者的搜尋查詢，而不必先手動將它轉換成嵌入：

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', 'best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

若需要對向量查詢進行更低階的控制，也可以使用 `whereVectorDistanceLessThan`、`selectVectorDistance` 與 `orderByVectorDistance` 方法。這些方法讓您直接處理距離值而非相似度分數、將計算出的距離選取為結果中的欄位，或手動控制排序方式。如需完整詳細資訊，請參閱[查詢建構器說明文件](/docs/{{version}}/queries#vector-similarity-clauses)與 [AI SDK 說明文件](/docs/{{version}}/ai-sdk#querying-embeddings)。

<a name="reranking-results"></a>
## 重新排序結果

重新排序是一種技術，由 AI 模型依每筆結果與指定查詢的語意相關程度，重新排列一組結果。不同於向量搜尋需要預先計算並儲存嵌入，重新排序可套用於任何文字集合——它將原始內容與查詢作為輸入，並傳回依相關性排序後的項目。

重新排序特別強大，適合當作快速初步擷取步驟之後的第二階段。例如，您可以使用全文搜尋，快速從數千筆記錄中縮小到前 50 個候選項目，然後使用重新排序，將最相關的結果排在前面。這種「先擷取再重新排序」的模式，讓您同時兼顧速度與語意準確性。

您可以使用 `Reranking` 類別重新排序字串陣列：

```php
use Laravel\Ai\Reranking;

$response = Reranking::of([
    'Django is a Python web framework.',
    'Laravel is a PHP web application framework.',
    'React is a JavaScript library for building user interfaces.',
])->rerank('PHP frameworks');

$response->first()->document; // "Laravel is a PHP web application framework."
```

Laravel 集合也提供了 `rerank` 巨集，接受欄位名稱（或閉包）與查詢，讓您可以輕鬆地重新排序 Eloquent 結果：

```php
$articles = Article::all()
    ->rerank('body', 'Laravel tutorials');
```

如需有關設定重新排序服務提供者與可用選項的完整詳細資訊，請參閱 [AI SDK 說明文件](/docs/{{version}}/ai-sdk#reranking)。

<a name="laravel-scout"></a>
## Laravel Scout

上述的搜尋技術都是您在程式碼中直接呼叫的查詢建構器方法。[Laravel Scout](/docs/{{version}}/scout) 採用了不同的方式：它提供可加入 Eloquent 模型的 `Searchable` trait，而 Scout 會在記錄建立、更新與刪除時，自動讓搜尋索引保持同步。當您希望模型一律可被搜尋，又不想手動管理索引更新時，這特別方便。

<a name="database-engine"></a>
### 資料庫引擎

Scout 內建的資料庫引擎會針對您現有的資料庫執行全文與 `LIKE` 搜尋——不需要外部服務或額外的基礎架構。只需要將 `Searchable` trait 加入您的模型，並定義 `toSearchableArray` 方法，傳回您希望可被搜尋的欄位即可。

您可以使用 PHP 屬性來控制每個欄位的搜尋策略。`SearchUsingFullText` 會使用您資料庫的全文索引，`SearchUsingPrefix` 只會從字串的開頭進行比對（`example%`），而未加上屬性的欄位則使用預設的 `LIKE` 策略，在兩側加上萬用字元（`%example%`）：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;
use Laravel\Scout\Searchable;

class Article extends Model
{
    use Searchable;

    #[SearchUsingPrefix(['id'])]
    #[SearchUsingFullText(['title', 'body'])]
    public function toSearchableArray(): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'body' => $this->body,
        ];
    }
}
```

> [!WARNING]
> 在指定某個欄位應使用全文查詢條件約束之前，請確保該欄位已建立[全文索引](/docs/{{version}}/migrations#available-index-types)。

加入 trait 之後，您可以使用 Scout 的 `search` 方法搜尋模型。即使在 PostgreSQL 上，Scout 的資料庫引擎也會自動依相關性排序結果：

```php
$articles = Article::search('Laravel')->get();
```

當您的搜尋需求不大，又希望能享有 Scout 自動同步索引的便利，且不需要部署外部服務時，資料庫引擎是絕佳的選擇。它能妥善處理最常見的搜尋使用情境，包括篩選、分頁與軟刪除記錄的處理。如需完整詳細資訊，請參閱 [Scout 說明文件](/docs/{{version}}/scout#database-engine)。

在 PostgreSQL 上，Scout 也支援[加權全文搜尋與拼字容錯](/docs/{{version}}/scout#postgresql-full-text-search)，使用儲存的 `tsvector` 欄位與 `pg_trgm` 擴充功能。

<a name="third-party-engines"></a>
### 第三方引擎

Scout 也支援第三方搜尋引擎，例如 [Algolia](https://www.algolia.com/)、[Meilisearch](https://www.meilisearch.com) 與 [Typesense](https://typesense.org)。這些專用的搜尋服務提供拼字容錯、分面篩選、地理搜尋與自訂排名規則等進階功能——這些功能在規模極大時，或是您需要高度完善的隨打即搜體驗時，會變得相當重要。

由於 Scout 為所有驅動程式提供統一的 API，日後要從資料庫引擎切換到第三方引擎，只需要極少的程式碼變更。您可以先從資料庫引擎開始，只有在應用程式的需求超出資料庫所能提供的範圍時，才遷移到第三方服務。

如需有關設定第三方引擎的完整詳細資訊，請參閱 [Scout 說明文件](/docs/{{version}}/scout)。

> [!NOTE]
> 許多應用程式從不需要外部搜尋引擎。本頁所述的內建技術已涵蓋絕大多數的使用情境。

<a name="combining-techniques"></a>
## 結合各種技術

本頁所述的搜尋技術並非互斥——將它們組合使用通常能獲得最佳結果。以下是兩個常見的模式，展示這些工具如何相輔相成。

**全文擷取 + 重新排序**

使用全文搜尋快速將大型資料集縮小成候選集合，然後套用重新排序，依語意相關性排序這些候選項目。這讓您兼具資料庫原生全文搜尋的速度，以及 AI 相關性計分的準確性：

```php
$articles = Article::query()
    ->whereFullText('body', $request->input('query'))
    ->limit(50)
    ->get()
    ->rerank('body', $request->input('query'), limit: 10);
```

**向量搜尋 + 傳統篩選條件**

將向量相似度與標準的 `where` 子句結合，將語意搜尋的範圍限制在記錄的子集內。當您想要以意義為基礎的搜尋，但又需要依擁有權、類別或任何其他屬性來限制結果時，這非常有用：

```php
$documents = Document::query()
    ->where('team_id', $user->team_id)
    ->whereVectorSimilarTo('embedding', $request->input('query'))
    ->limit(10)
    ->get();
```
