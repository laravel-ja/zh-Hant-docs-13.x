# 資料庫：查詢建構器

- [簡介](#introduction)
- [執行資料庫查詢](#running-database-queries)
    - [將結果分塊處理](#chunking-results)
    - [延遲串流結果](#streaming-results-lazily)
    - [彙總](#aggregates)
- [Select 陳述式](#select-statements)
- [原始運算式](#raw-expressions)
- [聯結](#joins)
- [聯合](#unions)
- [基本 Where 子句](#basic-where-clauses)
    - [Where 子句](#where-clauses)
    - [Or Where 子句](#or-where-clauses)
    - [Where Not 子句](#where-not-clauses)
    - [Where Any / All / None 子句](#where-any-all-none-clauses)
    - [JSON Where 子句](#json-where-clauses)
    - [其他 Where 子句](#additional-where-clauses)
    - [邏輯分組](#logical-grouping)
- [進階 Where 子句](#advanced-where-clauses)
    - [Where Exists 子句](#where-exists-clauses)
    - [子查詢 Where 子句](#subquery-where-clauses)
    - [全文 Where 子句](#full-text-where-clauses)
    - [向量相似度子句](#vector-similarity-clauses)
- [排序、分組、Limit 與 Offset](#ordering-grouping-limit-and-offset)
    - [排序](#ordering)
    - [分組](#grouping)
    - [Limit 與 Offset](#limit-and-offset)
- [條件式子句](#conditional-clauses)
- [插入陳述式](#insert-statements)
    - [Upsert](#upserts)
- [更新陳述式](#update-statements)
    - [更新 JSON 欄位](#updating-json-columns)
    - [遞增與遞減](#increment-and-decrement)
- [刪除陳述式](#delete-statements)
- [悲觀鎖定](#pessimistic-locking)
- [可重複使用的查詢元件](#reusable-query-components)
- [除錯](#debugging)

<a name="introduction"></a>
## 簡介

Laravel 的資料庫查詢建構器提供了方便且流暢的介面，用來建立與執行資料庫查詢。您可以用它在應用程式中執行大多數的資料庫操作，而且它能與 Laravel 支援的所有資料庫系統完美搭配。

Laravel 查詢建構器使用 PDO 參數繫結來保護您的應用程式免受 SQL 插入攻擊。傳遞給查詢建構器作為查詢繫結的字串不需要清理或過濾。

> [!WARNING]
> PDO 不支援繫結欄位名稱。因此，您絕不應允許使用者輸入決定查詢所參照的欄位名稱，包括「order by」欄位。

> [!WARNING]
> 只有 where 子句的值會作為查詢參數繫結。當您將使用者輸入傳遞給同時接受運算子與值的方法時（例如 `whereNot`、`whereRelation` 或 `wherePivot`），您應一律明確指定運算子。例如，請使用 `whereNot('email', '=', $email)` 而非 `whereNot('email', $email)`。若省略運算子，這些方法可能會將 `<>` 之類的值解讀為運算子。

<a name="running-database-queries"></a>
## 執行資料庫查詢

<a name="retrieving-all-rows-from-a-table"></a>
#### 從資料表擷取所有資料列

您可以使用 `DB` 門面提供的 `table` 方法來開始查詢。`table` 方法會傳回指定資料表的流暢查詢建構器執行個體，讓您將更多條件串接至查詢，最後再使用 `get` 方法擷取查詢的結果：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show a list of all of the application's users.
     */
    public function index(): View
    {
        $users = DB::table('users')->get();

        return view('user.index', ['users' => $users]);
    }
}
```

`get` 方法會傳回包含查詢結果的 `Illuminate\Support\Collection` 執行個體，其中每個結果都是 PHP `stdClass` 物件的執行個體。您可以將欄位當作物件的屬性來存取，即可取得該欄位的值：

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')->get();

foreach ($users as $user) {
    echo $user->name;
}
```

> [!NOTE]
> Laravel 集合提供了各種極為強大的方法，用於映射與化簡資料。如需 Laravel 集合的詳細資訊，請參閱[集合說明文件](/docs/{{version}}/collections)。

<a name="retrieving-a-single-row-column-from-a-table"></a>
#### 從資料表擷取單一資料列／欄位

如果您只需要從資料表擷取單一資料列，可以使用 `DB` 門面的 `first` 方法。此方法會傳回單一 `stdClass` 物件：

```php
$user = DB::table('users')->where('name', 'John')->first();

return $user->email;
```

如果您想從資料表擷取單一資料列，但在找不到相符的資料列時擲出 `Illuminate\Database\RecordNotFoundException`，可以使用 `firstOrFail` 方法。若未攔截到 `RecordNotFoundException`，會自動將 404 HTTP 回應傳回給用戶端：

```php
$user = DB::table('users')->where('name', 'John')->firstOrFail();
```

如果您不需要整列資料，可以使用 `value` 方法從記錄中擷取單一值。此方法會直接傳回該欄位的值：

```php
$email = DB::table('users')->where('name', 'John')->value('email');
```

`soleValue` 方法只有在恰好有一個資料列符合查詢時，才會擷取該欄位的值。若找不到相符的資料列，會擲出 `Illuminate\Database\RecordsNotFoundException`。若有多個資料列相符，則會擲出 `Illuminate\Database\MultipleRecordsFoundException`：

```php
$email = DB::table('users')->where('name', 'John')->soleValue('email');
```

若要依 `id` 欄位的值擷取單一資料列，請使用 `find` 方法：

```php
$user = DB::table('users')->find(3);
```

<a name="retrieving-a-list-of-column-values"></a>
#### 擷取欄位值清單

如果您想擷取包含單一欄位值的 `Illuminate\Support\Collection` 執行個體，可以使用 `pluck` 方法。在此範例中，我們會擷取使用者標題的集合：

```php
use Illuminate\Support\Facades\DB;

$titles = DB::table('users')->pluck('title');

foreach ($titles as $title) {
    echo $title;
}
```

您可以傳遞第二個引數給 `pluck` 方法，指定產生的集合應以哪個欄位作為索引鍵：

```php
$titles = DB::table('users')->pluck('title', 'name');

foreach ($titles as $name => $title) {
    echo $title;
}
```

<a name="chunking-results"></a>
### 將結果分塊處理

如果您需要處理數千筆資料庫記錄，可以考慮使用 `DB` 門面提供的 `chunk` 方法。此方法一次擷取一小塊結果，並將每個區塊傳入閉包進行處理。例如，讓我們以每次 100 筆記錄為一塊，擷取整個 `users` 資料表：

```php
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\DB;

DB::table('users')->orderBy('id')->chunk(100, function (Collection $users) {
    foreach ($users as $user) {
        // ...
    }
});
```

您可以從閉包傳回 `false` 來停止處理後續的區塊：

```php
DB::table('users')->orderBy('id')->chunk(100, function (Collection $users) {
    // Process the records...

    return false;
});
```

如果您在分塊處理結果時更新資料庫記錄，分塊結果可能會以非預期的方式變化。如果您打算在分塊時更新擷取到的記錄，最好一律改用 `chunkById` 方法。此方法會根據記錄的主鍵自動分頁結果：

```php
DB::table('users')->where('active', false)
    ->chunkById(100, function (Collection $users) {
        foreach ($users as $user) {
            DB::table('users')
                ->where('id', $user->id)
                ->update(['active' => true]);
        }
    });
```

由於 `chunkById` 與 `lazyById` 方法會將自己的「where」條件新增至正在執行的查詢，您通常應在閉包內[邏輯分組](#logical-grouping)自己的條件：

```php
DB::table('users')->where(function ($query) {
    $query->where('credits', 1)->orWhere('credits', 2);
})->chunkById(100, function (Collection $users) {
    foreach ($users as $user) {
        DB::table('users')
            ->where('id', $user->id)
            ->update(['credits' => 3]);
    }
});
```

> [!WARNING]
> 在區塊回呼內更新或刪除記錄時，對主鍵或外部鍵的任何變更都可能影響分塊查詢。這可能導致記錄未被包含在分塊結果中。

<a name="streaming-results-lazily"></a>
### 延遲串流結果

`lazy` 方法的運作方式與 [chunk 方法](#chunking-results)類似，都會分塊執行查詢。不過，`lazy()` 方法不會將每個區塊傳入回呼，而是傳回 [LazyCollection](/docs/{{version}}/collections#lazy-collections)，讓您以單一串流的方式與結果互動：

```php
use Illuminate\Support\Facades\DB;

DB::table('users')->orderBy('id')->lazy()->each(function (object $user) {
    // ...
});
```

同樣地，如果您打算在迭代擷取到的記錄時更新它們，最好改用 `lazyById` 或 `lazyByIdDesc` 方法。這些方法會根據記錄的主鍵自動分頁結果：

```php
DB::table('users')->where('active', false)
    ->lazyById()->each(function (object $user) {
        DB::table('users')
            ->where('id', $user->id)
            ->update(['active' => true]);
    });
```

> [!WARNING]
> 在迭代記錄時更新或刪除它們，對主鍵或外部鍵的任何變更都可能影響分塊查詢。這可能導致記錄未被包含在結果中。

<a name="aggregates"></a>
### 彙總

查詢建構器也提供各種方法來擷取彙總值，例如 `count`、`max`、`min`、`avg` 與 `sum`。您可以在建構查詢後呼叫其中任何方法：

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')->count();

$price = DB::table('orders')->max('price');
```

當然，您可以將這些方法與其他子句搭配使用，以微調彙總值的計算方式：

```php
$price = DB::table('orders')
    ->where('finalized', 1)
    ->avg('price');
```

<a name="determining-if-records-exist"></a>
#### 判斷記錄是否存在

除了使用 `count` 方法判斷是否有符合查詢條件的記錄存在之外，您也可以使用 `exists` 與 `doesntExist` 方法：

```php
if (DB::table('orders')->where('finalized', 1)->exists()) {
    // ...
}

if (DB::table('orders')->where('finalized', 1)->doesntExist()) {
    // ...
}
```

<a name="select-statements"></a>
## Select 陳述式

<a name="specifying-a-select-clause"></a>
#### 指定 Select 子句

您可能不總是想要從資料表選取所有欄位。使用 `select` 方法，您可以為查詢指定自訂的「select」子句：

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')
    ->select('name', 'email as user_email')
    ->get();
```

`distinct` 方法可讓您強制查詢傳回不重複的結果：

```php
$users = DB::table('users')->distinct()->get();
```

如果您已經有查詢建構器執行個體，並想將欄位新增至其現有的 select 子句，可以使用 `addSelect` 方法：

```php
$query = DB::table('users')->select('name');

$users = $query->addSelect('age')->get();
```

<a name="raw-expressions"></a>
## 原始運算式

有時您可能需要將任意字串插入查詢中。若要建立原始字串運算式，可以使用 `DB` 門面提供的 `raw` 方法：

```php
$users = DB::table('users')
    ->select(DB::raw('count(*) as user_count, status'))
    ->where('status', '<>', 1)
    ->groupBy('status')
    ->get();
```

> [!WARNING]
> 原始陳述式會以字串形式注入查詢中，因此您應格外小心，避免產生 SQL 插入攻擊的漏洞。

<a name="raw-methods"></a>
### 原始方法

除了使用 `DB::raw` 方法之外，您也可以使用下列方法將原始運算式插入查詢的各個部分。**請記住，Laravel 無法保證任何使用原始運算式的查詢都能免於 SQL 插入攻擊的漏洞。**

<a name="selectraw"></a>
#### `selectRaw`

`selectRaw` 方法可用來取代 `addSelect(DB::raw(/* ... */))`。此方法接受選用的繫結陣列作為第二個引數：

```php
$orders = DB::table('orders')
    ->selectRaw('price * ? as price_with_tax', [1.0825])
    ->get();
```

<a name="whereraw-orwhereraw"></a>
#### `whereRaw / orWhereRaw`

`whereRaw` 與 `orWhereRaw` 方法可用來將原始的「where」子句注入查詢中。這些方法接受選用的繫結陣列作為第二個引數：

```php
$orders = DB::table('orders')
    ->whereRaw('price > IF(state = "TX", ?, 100)', [200])
    ->get();
```

<a name="havingraw-orhavingraw"></a>
#### `havingRaw / orHavingRaw`

`havingRaw` 與 `orHavingRaw` 方法可用來將原始字串作為「having」子句的值。這些方法接受選用的繫結陣列作為第二個引數：

```php
$orders = DB::table('orders')
    ->select('department', DB::raw('SUM(price) as total_sales'))
    ->groupBy('department')
    ->havingRaw('SUM(price) > ?', [2500])
    ->get();
```

<a name="orderbyraw"></a>
#### `orderByRaw`

`orderByRaw` 方法可用來將原始字串作為「order by」子句的值：

```php
$orders = DB::table('orders')
    ->orderByRaw('updated_at - created_at DESC')
    ->get();
```

<a name="groupbyraw"></a>
#### `groupByRaw`

`groupByRaw` 方法可用來將原始字串作為 `group by` 子句的值：

```php
$orders = DB::table('orders')
    ->select('city', 'state')
    ->groupByRaw('city, state')
    ->get();
```

<a name="joins"></a>
## 聯結

<a name="inner-join-clause"></a>
#### 內部聯結子句

查詢建構器也可以用來將聯結子句新增至查詢。若要執行基本的「內部聯結」，您可以使用查詢建構器實例上的 `join` 方法。傳遞給 `join` 方法的第一個引數是您要聯結之資料表的名稱，其餘引數則指定聯結的欄位條件。您甚至可以在單一查詢中聯結多個資料表：

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')
    ->join('contacts', 'users.id', '=', 'contacts.user_id')
    ->join('orders', 'users.id', '=', 'orders.user_id')
    ->select('users.*', 'contacts.phone', 'orders.price')
    ->get();
```

<a name="left-join-right-join-clause"></a>
#### 左聯結／右聯結子句

如果您想執行「左聯結」或「右聯結」而非「內部聯結」，請使用 `leftJoin` 或 `rightJoin` 方法。這些方法具有與 `join` 方法相同的簽章：

```php
$users = DB::table('users')
    ->leftJoin('posts', 'users.id', '=', 'posts.user_id')
    ->get();

$users = DB::table('users')
    ->rightJoin('posts', 'users.id', '=', 'posts.user_id')
    ->get();
```

<a name="cross-join-clause"></a>
#### 交叉聯結子句

您可以使用 `crossJoin` 方法執行「交叉聯結」。交叉聯結會在第一個資料表與被聯結的資料表之間產生笛卡兒積：

```php
$sizes = DB::table('sizes')
    ->crossJoin('colors')
    ->get();
```

<a name="advanced-join-clauses"></a>
#### 進階聯結子句

您也可以指定更進階的聯結子句。首先，將閉包傳遞給 `join` 方法作為第二個引數。該閉包會收到 `Illuminate\Database\Query\JoinClause` 執行個體，讓您指定「join」子句的條件：

```php
DB::table('users')
    ->join('contacts', function (JoinClause $join) {
        $join->on('users.id', '=', 'contacts.user_id')->orOn(/* ... */);
    })
    ->get();
```

如果您想在聯結上使用「where」子句，可以使用 `JoinClause` 實例提供的 `where` 與 `orWhere` 方法。這些方法不會比較兩個欄位，而是將欄位與某個值進行比較：

```php
DB::table('users')
    ->join('contacts', function (JoinClause $join) {
        $join->on('users.id', '=', 'contacts.user_id')
            ->where('contacts.user_id', '>', 5);
    })
    ->get();
```

<a name="subquery-joins"></a>
#### 子查詢聯結

您可以使用 `joinSub`、`leftJoinSub` 與 `rightJoinSub` 方法，將查詢聯結至子查詢。這些方法各自接受三個引數：子查詢、其資料表別名，以及定義相關欄位的閉包。在此範例中，我們將擷取使用者集合，其中每筆使用者記錄也包含該使用者最近發佈的部落格文章的 `created_at` 時間戳記：

```php
$latestPosts = DB::table('posts')
    ->select('user_id', DB::raw('MAX(created_at) as last_post_created_at'))
    ->where('is_published', true)
    ->groupBy('user_id');

$users = DB::table('users')
    ->joinSub($latestPosts, 'latest_posts', function (JoinClause $join) {
        $join->on('users.id', '=', 'latest_posts.user_id');
    })->get();
```

<a name="lateral-joins"></a>
#### 側向聯結

> [!WARNING]
> 側向聯結目前由 PostgreSQL、MySQL >= 8.0.14 與 SQL Server 支援。

您可以使用 `joinLateral` 與 `leftJoinLateral` 方法，與子查詢執行「側向聯結」。這些方法各自接受兩個引數：子查詢及其資料表別名。聯結條件應在給定子查詢的 `where` 子句中指定。側向聯結會針對每個資料列進行評估，並可參照子查詢之外的欄位。

在此範例中，我們將擷取使用者集合，以及每位使用者最近的三篇部落格文章。結果集中每位使用者最多可產生三個資料列：分別對應其最近的三篇部落格文章。聯結條件是在子查詢內以 `whereColumn` 子句指定，參照目前的使用者資料列：

```php
$latestPosts = DB::table('posts')
    ->select('id as post_id', 'title as post_title', 'created_at as post_created_at')
    ->whereColumn('user_id', 'users.id')
    ->orderBy('created_at', 'desc')
    ->limit(3);

$users = DB::table('users')
    ->joinLateral($latestPosts, 'latest_posts')
    ->get();
```

<a name="unions"></a>
## 聯合

查詢建構器也提供便利的方法，可將兩個或多個查詢「聯合」在一起。例如，您可以建立初始查詢，並使用 `union` 方法將其與更多查詢聯合：

```php
use Illuminate\Support\Facades\DB;

$usersWithoutFirstName = DB::table('users')
    ->whereNull('first_name');

$users = DB::table('users')
    ->whereNull('last_name')
    ->union($usersWithoutFirstName)
    ->get();
```

除了 `union` 方法之外，查詢建構器還提供 `unionAll` 方法。使用 `unionAll` 方法合併的查詢不會移除重複的結果。`unionAll` 方法具有與 `union` 方法相同的方法簽章。

<a name="basic-where-clauses"></a>
## 基本 Where 子句

<a name="where-clauses"></a>
### Where 子句

您可以使用查詢建構器的 `where` 方法，將「where」子句新增至查詢。最基本的 `where` 方法呼叫需要三個引數。第一個引數是欄位名稱。第二個引數是運算子，可以是資料庫支援的任何運算子。第三個引數是要與欄位值比較的值。

例如，下列查詢會擷取 `votes` 欄位值等於 `100` 且 `age` 欄位值大於 `35` 的使用者：

```php
$users = DB::table('users')
    ->where('votes', '=', 100)
    ->where('age', '>', 35)
    ->get();
```

為方便起見，如果您想確認某個欄位等於（`=`）指定值，可以將該值作為第二個引數傳遞給 `where` 方法。Laravel 會假設您想使用 `=` 運算子：

```php
$users = DB::table('users')->where('votes', 100)->get();
```

您也可以將關聯式陣列傳遞給 `where` 方法，以快速查詢多個欄位：

```php
$users = DB::table('users')->where([
    'first_name' => 'Jane',
    'last_name' => 'Doe',
])->get();
```

如前所述，您可以使用資料庫系統支援的任何運算子：

```php
$users = DB::table('users')
    ->where('votes', '>=', 100)
    ->get();

$users = DB::table('users')
    ->where('votes', '<>', 100)
    ->get();

$users = DB::table('users')
    ->where('name', 'like', 'T%')
    ->get();
```

您也可以將條件陣列傳遞給 `where` 函式。陣列的每個元素都應是包含通常傳遞給 `where` 方法之三個引數的陣列：

```php
$users = DB::table('users')->where([
    ['status', '=', '1'],
    ['subscribed', '<>', '1'],
])->get();
```

> [!WARNING]
> PDO 不支援繫結欄位名稱。因此，您絕不應允許使用者輸入決定查詢所參照的欄位名稱，包括「order by」欄位。

> [!WARNING]
> 在字串與數字比較時，MySQL 與 MariaDB 會自動將字串轉型為整數。在此過程中，非數值字串會被轉換為 `0`，這可能導致非預期的結果。例如，如果您的資料表有一個值為 `aaa` 的 `secret` 欄位，而您執行 `User::where('secret', 0)`，該資料列就會被傳回。為避免此情況，請確保所有值在查詢中使用前都已轉型為適當的型別。

<a name="or-where-clauses"></a>
### Or Where 子句

當您串接對查詢建構器 `where` 方法的呼叫時，「where」子句會使用 `and` 運算子連接在一起。不過，您可以使用 `orWhere` 方法，以 `or` 運算子將子句加入查詢。`orWhere` 方法接受與 `where` 方法相同的引數：

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhere('name', 'John')
    ->get();
```

如果您需要在括號內將「or」條件分組，可以將閉包作為第一個引數傳遞給 `orWhere` 方法：

```php
use Illuminate\Database\Query\Builder;

$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhere(function (Builder $query) {
        $query->where('name', 'Abigail')
            ->where('votes', '>', 50);
        })
    ->get();
```

上述範例會產生下列 SQL：

```sql
select * from users where votes > 100 or (name = 'Abigail' and votes > 50)
```

> [!WARNING]
> 您應一律將 `orWhere` 呼叫分組，以避免套用全域範圍時發生非預期的行為。

<a name="where-not-clauses"></a>
### Where Not 子句

`whereNot` 與 `orWhereNot` 方法可用來將指定的查詢條件群組取反。例如，下列查詢會排除正在清倉或價格低於十的產品：

```php
$products = DB::table('products')
    ->whereNot(function (Builder $query) {
        $query->where('clearance', true)
            ->orWhere('price', '<', 10);
        })
    ->get();
```

`whereNot` 與 `orWhereNot` 方法也接受欄位、運算子與值：

```php
$users = DB::table('users')
    ->whereNot('email', '=', $email)
    ->get();
```

<a name="where-any-all-none-clauses"></a>
### Where Any / All / None 子句

有時您可能需要將相同的查詢條件套用至多個欄位。例如，您可能想擷取指定清單中任何欄位 `LIKE` 指定值的所有記錄。您可以使用 `whereAny` 方法來達成：

```php
$users = DB::table('users')
    ->where('active', true)
    ->whereAny([
        'name',
        'email',
        'phone',
    ], 'like', 'Example%')
    ->get();
```

上述查詢會產生下列 SQL：

```sql
SELECT *
FROM users
WHERE active = true AND (
    name LIKE 'Example%' OR
    email LIKE 'Example%' OR
    phone LIKE 'Example%'
)
```

同樣地，`whereAll` 方法可用來擷取所有指定欄位都符合給定條件的記錄：

```php
$posts = DB::table('posts')
    ->where('published', true)
    ->whereAll([
        'title',
        'content',
    ], 'like', '%Laravel%')
    ->get();
```

上述查詢會產生下列 SQL：

```sql
SELECT *
FROM posts
WHERE published = true AND (
    title LIKE '%Laravel%' AND
    content LIKE '%Laravel%'
)
```

`whereNone` 方法可用來擷取所有指定欄位都不符合給定條件的記錄：

```php
$albums = DB::table('albums')
    ->where('published', true)
    ->whereNone([
        'title',
        'lyrics',
        'tags',
    ], 'like', '%explicit%')
    ->get();
```

上述查詢會產生下列 SQL：

```sql
SELECT *
FROM albums
WHERE published = true AND NOT (
    title LIKE '%explicit%' OR
    lyrics LIKE '%explicit%' OR
    tags LIKE '%explicit%'
)
```

<a name="json-where-clauses"></a>
### JSON Where 子句

在支援 JSON 欄位類型的資料庫上，Laravel 也支援查詢 JSON 欄位類型。目前包括 MariaDB 10.3+、MySQL 8.0+、PostgreSQL 12.0+、SQL Server 2017+ 與 SQLite 3.39.0+。若要查詢 JSON 欄位，請使用 `->` 運算子：

```php
$users = DB::table('users')
    ->where('preferences->dining->meal', 'salad')
    ->get();

$users = DB::table('users')
    ->whereIn('preferences->dining->meal', ['pasta', 'salad', 'sandwiches'])
    ->get();
```

您可以使用 `whereJsonContains` 與 `whereJsonDoesntContain` 方法來查詢 JSON 陣列：

```php
$users = DB::table('users')
    ->whereJsonContains('options->languages', 'en')
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContain('options->languages', 'en')
    ->get();
```

如果您的應用程式使用 MariaDB、MySQL 或 PostgreSQL 資料庫，可以將值陣列傳遞給 `whereJsonContains` 與 `whereJsonDoesntContain` 方法：

```php
$users = DB::table('users')
    ->whereJsonContains('options->languages', ['en', 'de'])
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContain('options->languages', ['en', 'de'])
    ->get();
```

此外，您可以使用 `whereJsonContainsKey` 或 `whereJsonDoesntContainKey` 方法，擷取包含或不包含某個 JSON 鍵的結果：

```php
$users = DB::table('users')
    ->whereJsonContainsKey('preferences->dietary_requirements')
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContainKey('preferences->dietary_requirements')
    ->get();
```

最後，您可以使用 `whereJsonLength` 方法，依 JSON 陣列的長度進行查詢：

```php
$users = DB::table('users')
    ->whereJsonLength('options->languages', 0)
    ->get();

$users = DB::table('users')
    ->whereJsonLength('options->languages', '>', 1)
    ->get();
```

<a name="additional-where-clauses"></a>
### 其他 Where 子句

**whereLike / orWhereLike / whereNotLike / orWhereNotLike**

`whereLike` 方法可讓您將「LIKE」子句新增至查詢以進行模式比對。這些方法提供與資料庫無關的方式來執行字串比對查詢，並可切換是否區分大小寫。預設情況下，字串比對不區分大小寫：

```php
$users = DB::table('users')
    ->whereLike('name', '%John%')
    ->get();
```

您可以透過 `caseSensitive` 引數啟用區分大小寫的搜尋：

```php
$users = DB::table('users')
    ->whereLike('name', '%John%', caseSensitive: true)
    ->get();
```

`orWhereLike` 方法可讓您新增帶有 LIKE 條件的「or」子句：

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhereLike('name', '%John%')
    ->get();
```

`whereNotLike` 方法可讓您將「NOT LIKE」子句新增至查詢：

```php
$users = DB::table('users')
    ->whereNotLike('name', '%John%')
    ->get();
```

同樣地，您可以使用 `orWhereNotLike` 新增帶有 NOT LIKE 條件的「or」子句：

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhereNotLike('name', '%John%')
    ->get();
```

> [!WARNING]
> SQL Server 目前不支援 `whereLike` 的區分大小寫搜尋選項。

**whereIn / whereNotIn / orWhereIn / orWhereNotIn**

`whereIn` 方法會確認指定欄位的值包含在給定的陣列中：

```php
$users = DB::table('users')
    ->whereIn('id', [1, 2, 3])
    ->get();
```

`whereNotIn` 方法會確認指定欄位的值不包含在給定的陣列中：

```php
$users = DB::table('users')
    ->whereNotIn('id', [1, 2, 3])
    ->get();
```

您也可以將查詢物件作為 `whereIn` 方法的第二個引數：

```php
$activeUsers = DB::table('users')->select('id')->where('is_active', 1);

$comments = DB::table('comments')
    ->whereIn('user_id', $activeUsers)
    ->get();
```

上述範例會產生下列 SQL：

```sql
select * from comments where user_id in (
    select id
    from users
    where is_active = 1
)
```

> [!NOTE]
> 如果您要將大量的整數繫結陣列新增至查詢，可以使用 `whereIntegerInRaw` 或 `whereIntegerNotInRaw` 方法來大幅減少記憶體使用量。

**whereBetween / orWhereBetween**

`whereBetween` 方法會確認欄位的值介於兩個值之間：

```php
$users = DB::table('users')
    ->whereBetween('votes', [1, 100])
    ->get();
```

**whereNotBetween / orWhereNotBetween**

`whereNotBetween` 方法會確認欄位的值位於兩個值之外：

```php
$users = DB::table('users')
    ->whereNotBetween('votes', [1, 100])
    ->get();
```

**whereBetweenColumns / whereNotBetweenColumns / orWhereBetweenColumns / orWhereNotBetweenColumns**

`whereBetweenColumns` 方法會確認欄位的值介於同一資料表資料列中兩個欄位的值之間：

```php
$patients = DB::table('patients')
    ->whereBetweenColumns('weight', ['minimum_allowed_weight', 'maximum_allowed_weight'])
    ->get();
```

`whereNotBetweenColumns` 方法會確認欄位的值位於同一資料表資料列中兩個欄位的值之外：

```php
$patients = DB::table('patients')
    ->whereNotBetweenColumns('weight', ['minimum_allowed_weight', 'maximum_allowed_weight'])
    ->get();
```

**whereValueBetween / whereValueNotBetween / orWhereValueBetween / orWhereValueNotBetween**

`whereValueBetween` 方法會確認給定的值介於同一資料表資料列中兩個同類型欄位的值之間：

```php
$products = DB::table('products')
    ->whereValueBetween(100, ['min_price', 'max_price'])
    ->get();
```

`whereValueNotBetween` 方法會確認某個值位於同一資料表資料列中兩個欄位的值之外：

```php
$products = DB::table('products')
    ->whereValueNotBetween(100, ['min_price', 'max_price'])
    ->get();
```

**whereNull / whereNotNull / orWhereNull / orWhereNotNull**

`whereNull` 方法會確認指定欄位的值是 `NULL`：

```php
$users = DB::table('users')
    ->whereNull('updated_at')
    ->get();
```

`whereNotNull` 方法會確認欄位的值不是 `NULL`：

```php
$users = DB::table('users')
    ->whereNotNull('updated_at')
    ->get();
```

**whereNullSafeEquals / orWhereNullSafeEquals**

`whereNullSafeEquals` 與 `orWhereNullSafeEquals` 方法可用來比較欄位的值與給定值，同時將兩個 `NULL` 值視為相等：

```php
$lastLoginIp = $request->input('last_login_ip');

$users = DB::table('users')
    ->whereNullSafeEquals('last_login_ip', $lastLoginIp)
    ->get();
```

**whereDate / whereMonth / whereDay / whereYear / whereTime**

`whereDate` 方法可用來比較欄位的值與日期：

```php
$users = DB::table('users')
    ->whereDate('created_at', '2016-12-31')
    ->get();
```

`whereMonth` 方法可用來比較欄位的值與特定的月份：

```php
$users = DB::table('users')
    ->whereMonth('created_at', '12')
    ->get();
```

`whereDay` 方法可用來比較欄位的值與月份中的特定日期：

```php
$users = DB::table('users')
    ->whereDay('created_at', '31')
    ->get();
```

`whereYear` 方法可用來比較欄位的值與特定的年份：

```php
$users = DB::table('users')
    ->whereYear('created_at', '2016')
    ->get();
```

`whereTime` 方法可用來比較欄位的值與特定的時間：

```php
$users = DB::table('users')
    ->whereTime('created_at', '=', '11:20:45')
    ->get();
```

**wherePast / whereFuture / whereToday / whereBeforeToday / whereAfterToday**

`wherePast` 與 `whereFuture` 方法可用來判斷欄位的值是在過去或未來：

```php
$invoices = DB::table('invoices')
    ->wherePast('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereFuture('due_at')
    ->get();
```

`whereNowOrPast` 與 `whereNowOrFuture` 方法可用來判斷欄位的值是在過去或未來，包含目前的日期與時間：

```php
$invoices = DB::table('invoices')
    ->whereNowOrPast('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereNowOrFuture('due_at')
    ->get();
```

`whereToday`、`whereBeforeToday` 與 `whereAfterToday` 方法可用來判斷欄位的值是今天、今天之前或今天之後：

```php
$invoices = DB::table('invoices')
    ->whereToday('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereBeforeToday('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereAfterToday('due_at')
    ->get();
```

同樣地，`whereTodayOrBefore` 與 `whereTodayOrAfter` 方法可用來判斷欄位的值是在今天之前或今天之後，包含今天的日期：

```php
$invoices = DB::table('invoices')
    ->whereTodayOrBefore('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereTodayOrAfter('due_at')
    ->get();
```

**whereColumn / orWhereColumn**

`whereColumn` 方法可用來確認兩個欄位是否相等：

```php
$users = DB::table('users')
    ->whereColumn('first_name', 'last_name')
    ->get();
```

您也可以將比較運算子傳遞給 `whereColumn` 方法：

```php
$users = DB::table('users')
    ->whereColumn('updated_at', '>', 'created_at')
    ->get();
```

您也可以將欄位比較的陣列傳遞給 `whereColumn` 方法。這些條件會使用 `and` 運算子串接：

```php
$users = DB::table('users')
    ->whereColumn([
        ['first_name', '=', 'last_name'],
        ['updated_at', '>', 'created_at'],
    ])->get();
```

<a name="logical-grouping"></a>
### 邏輯分組

有時您可能需要在括號內將數個「where」子句分組，以達到查詢所需的邏輯分組。事實上，您通常應一律將對 `orWhere` 方法的呼叫放在括號內分組，以避免非預期的查詢行為。若要達成此目的，您可以將閉包傳遞給 `where` 方法：

```php
$users = DB::table('users')
    ->where('name', '=', 'John')
    ->where(function (Builder $query) {
        $query->where('votes', '>', 100)
            ->orWhere('title', '=', 'Admin');
    })
    ->get();
```

如您所見，將閉包傳入 `where` 方法會指示查詢建構器開始一個條件群組。該閉包會收到查詢建構器執行個體，您可以用它設定應包含在括號群組內的條件。上述範例會產生下列 SQL：

```sql
select * from users where name = 'John' and (votes > 100 or title = 'Admin')
```

> [!WARNING]
> 您應一律將 `orWhere` 呼叫分組，以避免套用全域範圍時發生非預期的行為。

<a name="advanced-where-clauses"></a>
## 進階 Where 子句

<a name="where-exists-clauses"></a>
### Where Exists 子句

`whereExists` 方法可讓您撰寫「where exists」SQL 子句。`whereExists` 方法接受一個閉包，該閉包會收到查詢建構器執行個體，讓您定義應放置在「exists」子句內的查詢：

```php
$users = DB::table('users')
    ->whereExists(function (Builder $query) {
        $query->select(DB::raw(1))
            ->from('orders')
            ->whereColumn('orders.user_id', 'users.id');
    })
    ->get();
```

或者，您可以將查詢物件提供給 `whereExists` 方法，而非閉包：

```php
$orders = DB::table('orders')
    ->select(DB::raw(1))
    ->whereColumn('orders.user_id', 'users.id');

$users = DB::table('users')
    ->whereExists($orders)
    ->get();
```

上述兩個範例都會產生下列 SQL：

```sql
select * from users
where exists (
    select 1
    from orders
    where orders.user_id = users.id
)
```

<a name="subquery-where-clauses"></a>
### 子查詢 Where 子句

有時您可能需要建構一個「where」子句，將子查詢的結果與給定值進行比較。您可以將閉包與值傳遞給 `where` 方法來達成。例如，下列查詢會擷取所有具有指定類型之最近「membership」的使用者；

```php
use App\Models\User;
use Illuminate\Database\Query\Builder;

$users = User::where(function (Builder $query) {
    $query->select('type')
        ->from('membership')
        ->whereColumn('membership.user_id', 'users.id')
        ->orderByDesc('membership.start_date')
        ->limit(1);
}, 'Pro')->get();
```

或者，您可能需要建構一個「where」子句，將欄位與子查詢的結果進行比較。您可以將欄位、運算子與閉包傳遞給 `where` 方法來達成。例如，下列查詢會擷取所有金額小於平均值的收入記錄；

```php
use App\Models\Income;
use Illuminate\Database\Query\Builder;

$incomes = Income::where('amount', '<', function (Builder $query) {
    $query->selectRaw('avg(i.amount)')->from('incomes as i');
})->get();
```

<a name="full-text-where-clauses"></a>
### 全文 Where 子句

> [!WARNING]
> 全文 where 子句目前由 MariaDB、MySQL 與 PostgreSQL 支援。

`whereFullText` 與 `orWhereFullText` 方法可用來為具有[全文索引](/docs/{{version}}/migrations#available-index-types)的欄位，將全文「where」子句新增至查詢。Laravel 會將這些方法轉換為適用於底層資料庫系統的 SQL。例如，對於使用 MariaDB 或 MySQL 的應用程式，會產生 `MATCH AGAINST` 子句：

```php
$users = DB::table('users')
    ->whereFullText('bio', 'web developer')
    ->get();
```

<a name="vector-similarity-clauses"></a>
### 向量相似度子句

> [!NOTE]
> 向量相似度子句目前支援使用 `pgvector` 擴充功能的 PostgreSQL 連線，以及 MariaDB 11.7 或更新版本。如需定義向量欄位與索引的資訊，請參閱[遷移說明文件](/docs/{{version}}/migrations#available-column-types)。

`whereVectorSimilarTo` 方法會依與給定向量的餘弦相似度篩選結果，並依相關性排序結果。`minSimilarity` 臨界值應為 `0.0` 到 `1.0` 之間的值，其中 `1.0` 表示完全相同：

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

當以純字串作為向量引數傳入時，Laravel 會使用 [Laravel AI SDK](/docs/{{version}}/ai-sdk#embeddings) 自動為其產生嵌入：

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', 'Best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

預設情況下，`whereVectorSimilarTo` 也會依距離排序結果（最相似者優先）。您可以將 `false` 作為 `order` 引數傳入，停用此排序：

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4, order: false)
    ->orderBy('created_at', 'desc')
    ->limit(10)
    ->get();
```

如果您需要更多控制，可以個別使用 `selectVectorDistance`、`whereVectorDistanceLessThan` 與 `orderByVectorDistance` 方法：

```php
$documents = DB::table('documents')
    ->select('*')
    ->selectVectorDistance('embedding', $queryEmbedding, as: 'distance')
    ->whereVectorDistanceLessThan('embedding', $queryEmbedding, maxDistance: 0.3)
    ->orderByVectorDistance('embedding', $queryEmbedding)
    ->limit(10)
    ->get();
```

使用 PostgreSQL 時，必須先載入 `pgvector` 擴充功能，才能建立 `vector` 欄位：

```php
Schema::ensureVectorExtensionExists();
```

<a name="ordering-grouping-limit-and-offset"></a>
## 排序、分組、Limit 與 Offset

<a name="ordering"></a>
### 排序

<a name="orderby"></a>
#### `orderBy` 方法

`orderBy` 方法可讓您依給定欄位排序查詢的結果。`orderBy` 方法接受的第一個引數應是您要排序的欄位，第二個引數則決定排序方向，可以是 `asc` 或 `desc`：

```php
$users = DB::table('users')
    ->orderBy('name', 'desc')
    ->get();
```

若要依多個欄位排序，您只需視需要多次呼叫 `orderBy`：

```php
$users = DB::table('users')
    ->orderBy('name', 'desc')
    ->orderBy('email', 'asc')
    ->get();
```

排序方向是選用的，預設為遞增。如果您想依遞減順序排序，可以指定 `orderBy` 方法的第二個參數，或直接使用 `orderByDesc`：

```php
$users = DB::table('users')
    ->orderByDesc('verified_at')
    ->get();
```

最後，使用 `->` 運算子，可以依 JSON 欄位內的值排序結果：

```php
$corporations = DB::table('corporations')
    ->where('country', 'US')
    ->orderBy('location->state')
    ->get();
```

<a name="latest-oldest"></a>
#### `latest` 與 `oldest` 方法

`latest` 與 `oldest` 方法可讓您輕鬆依日期排序結果。預設會依資料表的 `created_at` 欄位排序。或者，您可以傳遞您想排序的欄位名稱：

```php
$user = DB::table('users')
    ->latest()
    ->first();
```

<a name="sequence-ordering"></a>
#### 序列排序

`inOrderOf` 方法可讓您使用值的序列（例如字串或列舉）來排序查詢結果：

```php
$orders = DB::table('orders')
    ->inOrderOf('status', [OrderStatus::Shipped, OrderStatus::Delivered, OrderStatus::Cancelled])
    ->get();
```

<a name="random-ordering"></a>
#### 隨機排序

`inRandomOrder` 方法可用來隨機排序查詢結果。例如，您可以使用此方法擷取隨機的使用者：

```php
$randomUser = DB::table('users')
    ->inRandomOrder()
    ->first();
```

<a name="removing-existing-orderings"></a>
#### 移除現有排序

`reorder` 方法會移除先前已套用至查詢的所有「order by」子句：

```php
$query = DB::table('users')->orderBy('name');

$unorderedUsers = $query->reorder()->get();
```

您可以在呼叫 `reorder` 方法時傳遞欄位與方向，以移除所有現有的「order by」子句，並為查詢套用全新的排序：

```php
$query = DB::table('users')->orderBy('name');

$usersOrderedByEmail = $query->reorder('email', 'desc')->get();
```

為方便起見，您可以使用 `reorderDesc` 方法依遞減順序重新排序查詢結果：

```php
$query = DB::table('users')->orderBy('name');

$usersOrderedByEmail = $query->reorderDesc('email')->get();
```

<a name="grouping"></a>
### 分組

<a name="groupby-having"></a>
#### `groupBy` 與 `having` 方法

如您所預期，`groupBy` 與 `having` 方法可用來將查詢結果分組。`having` 方法的簽章與 `where` 方法類似：

```php
$users = DB::table('users')
    ->groupBy('account_id')
    ->having('account_id', '>', 100)
    ->get();
```

您可以使用 `havingBetween` 方法，將結果篩選至給定的範圍內：

```php
$report = DB::table('orders')
    ->selectRaw('count(id) as number_of_orders, customer_id')
    ->groupBy('customer_id')
    ->havingBetween('number_of_orders', [5, 15])
    ->get();
```

您可以傳遞多個引數給 `groupBy` 方法，以依多個欄位分組：

```php
$users = DB::table('users')
    ->groupBy('first_name', 'status')
    ->having('account_id', '>', 100)
    ->get();
```

若要建構更進階的 `having` 陳述式，請參閱 [havingRaw](#raw-methods) 方法。

<a name="limit-and-offset"></a>
### Limit 與 Offset

您可以使用 `limit` 與 `offset` 方法來限制查詢傳回的結果數量，或略過查詢中指定數量的結果：

```php
$users = DB::table('users')
    ->offset(10)
    ->limit(5)
    ->get();
```

<a name="conditional-clauses"></a>
## 條件式子句

有時您可能希望依另一個條件，讓特定查詢子句套用至查詢。例如，您可能只想在傳入的 HTTP 請求中存在給定的輸入值時，才套用 `where` 陳述式。您可以使用 `when` 方法來達成：

```php
$role = $request->input('role');

$users = DB::table('users')
    ->when($role, function (Builder $query, string $role) {
        $query->where('role_id', $role);
    })
    ->get();
```

`when` 方法只有在第一個引數為 `true` 時才會執行給定的閉包。如果第一個引數為 `false`，則不會執行該閉包。因此，在上述範例中，傳遞給 `when` 方法的閉包只有在傳入的請求中存在 `role` 欄位且其值為 `true` 時才會被呼叫。

您可以將另一個閉包作為第三個引數傳遞給 `when` 方法。此閉包只會在第一個引數評估為 `false` 時執行。為了說明如何使用這項功能，我們將用它來設定查詢的預設排序：

```php
$sortByVotes = $request->boolean('sort_by_votes');

$users = DB::table('users')
    ->when($sortByVotes, function (Builder $query, bool $sortByVotes) {
        $query->orderBy('votes');
    }, function (Builder $query) {
        $query->orderBy('name');
    })
    ->get();
```

<a name="insert-statements"></a>
## 插入陳述式

查詢建構器也提供 `insert` 方法，可用來將記錄插入資料表。`insert` 方法接受包含欄位名稱與值的陣列：

```php
DB::table('users')->insert([
    'email' => 'kayla@example.com',
    'votes' => 0
]);
```

您可以傳遞由陣列組成的陣列，一次插入多筆記錄。每個陣列代表一筆應插入資料表的記錄：

```php
DB::table('users')->insert([
    ['email' => 'picard@example.com', 'votes' => 0],
    ['email' => 'janeway@example.com', 'votes' => 0],
]);
```

`insertOrIgnore` 方法在將記錄插入資料庫時會忽略錯誤。使用此方法時，您應注意重複記錄的錯誤會被忽略，而視資料庫引擎而定，其他類型的錯誤也可能被忽略。例如，`insertOrIgnore` 會[繞過 MySQL 的嚴格模式](https://dev.mysql.com/doc/refman/en/sql-mode.html#ignore-effect-on-execution)：

```php
DB::table('users')->insertOrIgnore([
    ['id' => 1, 'email' => 'sisko@example.com'],
    ['id' => 2, 'email' => 'archer@example.com'],
]);
```

`insertUsing` 方法會將新記錄插入資料表，同時使用子查詢來決定應插入的資料：

```php
DB::table('pruned_users')->insertUsing([
    'id', 'name', 'email', 'email_verified_at'
], DB::table('users')->select(
    'id', 'name', 'email', 'email_verified_at'
)->where('updated_at', '<=', now()->minus(months: 1)));
```

<a name="auto-incrementing-ids"></a>
#### 自動遞增 ID

如果資料表有自動遞增的 id，請使用 `insertGetId` 方法插入記錄，然後擷取該 ID：

```php
$id = DB::table('users')->insertGetId(
    ['email' => 'john@example.com', 'votes' => 0]
);
```

> [!WARNING]
> 使用 PostgreSQL 時，`insertGetId` 方法預期自動遞增欄位的名稱為 `id`。如果您想從不同的「sequence」擷取 ID，可以將欄位名稱作為第二個參數傳遞給 `insertGetId` 方法。

<a name="upserts"></a>
### Upsert

`upsert` 方法會插入不存在的記錄，並以您指定的新值更新已存在的記錄。此方法的第一個引數包含要插入或更新的值，第二個引數列出相關資料表中可唯一識別記錄的欄位。此方法的第三個（也是最後一個）引數，是當資料庫中已存在相符記錄時應更新的欄位陣列：

```php
DB::table('flights')->upsert(
    [
        ['departure' => 'Oakland', 'destination' => 'San Diego', 'price' => 99],
        ['departure' => 'Chicago', 'destination' => 'New York', 'price' => 150]
    ],
    ['departure', 'destination'],
    ['price']
);
```

在上述範例中，Laravel 會嘗試插入兩筆記錄。如果已有記錄具有相同的 `departure` 與 `destination` 欄位值，Laravel 會更新該記錄的 `price` 欄位。

> [!WARNING]
> 除 SQL Server 外的所有資料庫都要求 `upsert` 方法第二個引數中的欄位具有「primary」或「unique」索引。此外，MariaDB 與 MySQL 資料庫驅動程式會忽略 `upsert` 方法的第二個引數，並一律使用資料表的「primary」與「unique」索引來偵測現有記錄。

<a name="update-statements"></a>
## 更新陳述式

除了將記錄插入資料庫之外，查詢建構器也可以使用 `update` 方法更新現有記錄。`update` 方法與 `insert` 方法一樣，接受包含欄位與值配對的陣列，指出要更新的欄位。`update` 方法會傳回受影響的資料列數。您可以使用 `where` 子句來限制 `update` 查詢：

```php
$affected = DB::table('users')
    ->where('id', 1)
    ->update(['votes' => 1]);
```

<a name="update-or-insert"></a>
#### 更新或插入

有時您可能想要更新資料庫中現有的記錄，或在沒有相符記錄時建立它。在這種情況下，可以使用 `updateOrInsert` 方法。`updateOrInsert` 方法接受兩個引數：用來尋找記錄的條件陣列，以及指出要更新之欄位的欄位與值配對陣列。

`updateOrInsert` 方法會嘗試使用第一個引數的欄位與值配對來找出相符的資料庫記錄。如果記錄存在，會以第二個引數中的值更新它。如果找不到記錄，則會以兩個引數合併後的屬性插入新記錄：

```php
DB::table('users')
    ->updateOrInsert(
        ['email' => 'john@example.com', 'name' => 'John'],
        ['votes' => '2']
    );
```

您可以將閉包提供給 `updateOrInsert` 方法，以根據是否存在相符記錄，自訂要更新或插入資料庫的屬性：

```php
DB::table('users')->updateOrInsert(
    ['user_id' => $user_id],
    fn ($exists) => $exists ? [
        'name' => $data['name'],
        'email' => $data['email'],
    ] : [
        'name' => $data['name'],
        'email' => $data['email'],
        'marketable' => true,
    ],
);
```

<a name="updating-json-columns"></a>
### 更新 JSON 欄位

更新 JSON 欄位時，您應使用 `->` 語法來更新 JSON 物件中適當的鍵。此操作支援 MariaDB 10.3+、MySQL 5.7+ 與 PostgreSQL 9.5+：

```php
$affected = DB::table('users')
    ->where('id', 1)
    ->update(['options->enabled' => true]);
```

<a name="increment-and-decrement"></a>
### 遞增與遞減

查詢建構器也提供便利的方法，用來遞增或遞減指定欄位的值。這兩個方法都至少接受一個引數：要修改的欄位。可以提供第二個引數，指定欄位應遞增或遞減的量：

```php
DB::table('users')->increment('votes');

DB::table('users')->increment('votes', 5);

DB::table('users')->decrement('votes');

DB::table('users')->decrement('votes', 5);
```

如有需要，您也可以在遞增或遞減操作期間指定要更新的其他欄位：

```php
DB::table('users')->increment('votes', 1, ['name' => 'John']);
```

此外，您可以使用 `incrementEach` 與 `decrementEach` 方法，一次遞增或遞減多個欄位：

```php
DB::table('users')->incrementEach([
    'votes' => 5,
    'balance' => 100,
]);
```

<a name="delete-statements"></a>
## 刪除陳述式

查詢建構器的 `delete` 方法可用來從資料表刪除記錄。`delete` 方法會傳回受影響的資料列數。您可以在呼叫 `delete` 方法之前新增「where」子句，以限制 `delete` 陳述式：

```php
$deleted = DB::table('users')->delete();

$deleted = DB::table('users')->where('votes', '>', 100)->delete();
```

<a name="pessimistic-locking"></a>
## 悲觀鎖定

查詢建構器也包含一些函式，協助您在執行 `select` 陳述式時達成「悲觀鎖定」。若要執行帶有「共享鎖定」的陳述式，您可以呼叫 `sharedLock` 方法。共享鎖定會防止選取的資料列在您的交易提交前被修改：

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->sharedLock()
    ->get();
```

或者，您可以使用 `lockForUpdate` 方法。「for update」鎖定會防止選取的記錄被修改，或防止被另一個共享鎖定選取：

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->lockForUpdate()
    ->get();
```

使用 PostgreSQL 時，您可以使用 `lockForNoKeyUpdate` 方法取得較弱的「for no key update」鎖定。此鎖定仍會防止選取的記錄被修改，但它不會阻擋其他資料表中以外部鍵參照這些記錄的插入。在其他資料庫上，此方法的行為與 `lockForUpdate` 相同：

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->lockForNoKeyUpdate()
    ->get();
```

雖然不是強制性的，但建議將悲觀鎖定包裝在[交易](/docs/{{version}}/database#database-transactions)中。這可確保擷取到的資料在整個操作完成之前，在資料庫中維持不變。若發生失敗，交易會回溯任何變更並自動釋放鎖定：

```php
DB::transaction(function () {
    $sender = DB::table('users')
        ->lockForUpdate()
        ->find(1);

    $receiver = DB::table('users')
        ->lockForUpdate()
        ->find(2);

    if ($sender->balance < 100) {
        throw new RuntimeException('Balance too low.');
    }

    DB::table('users')
        ->where('id', $sender->id)
        ->update([
            'balance' => $sender->balance - 100
        ]);

    DB::table('users')
        ->where('id', $receiver->id)
        ->update([
            'balance' => $receiver->balance + 100
        ]);
});
```

<a name="reusable-query-components"></a>
## 可重複使用的查詢元件

如果您的應用程式中重複出現查詢邏輯，您可以使用查詢建構器的 `tap` 與 `pipe` 方法，將邏輯擷取成可重複使用的物件。假設您的應用程式中有以下兩個不同的查詢：

```php
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\DB;

$destination = $request->query('destination');

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) {
        $query->where('destination', $destination);
    })
    ->orderByDesc('price')
    ->get();

// ...

$destination = $request->query('destination');

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) {
        $query->where('destination', $destination);
    })
    ->where('user', $request->user()->id)
    ->orderBy('destination')
    ->get();
```

您可能會想將兩個查詢之間共通的目的地篩選邏輯擷取成可重複使用的物件：

```php
<?php

namespace App\Scopes;

use Illuminate\Database\Query\Builder;

class DestinationFilter
{
    public function __construct(
        private ?string $destination,
    ) {
        //
    }

    public function __invoke(Builder $query): void
    {
        $query->when($this->destination, function (Builder $query) {
            $query->where('destination', $this->destination);
        });
    }
}
```

然後，您可以使用查詢建構器的 `tap` 方法，將該物件的邏輯套用至查詢：

```php
use App\Scopes\DestinationFilter;
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\DB;

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) { // [tl! remove]
        $query->where('destination', $destination); // [tl! remove]
    }) // [tl! remove]
    ->tap(new DestinationFilter($destination)) // [tl! add]
    ->orderByDesc('price')
    ->get();

// ...

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) { // [tl! remove]
        $query->where('destination', $destination); // [tl! remove]
    }) // [tl! remove]
    ->tap(new DestinationFilter($destination)) // [tl! add]
    ->where('user', $request->user()->id)
    ->orderBy('destination')
    ->get();
```

<a name="query-pipes"></a>
#### 查詢管線

`tap` 方法一律會傳回查詢建構器。如果您想擷取一個會執行查詢並傳回另一個值的物件，可以改用 `pipe` 方法。

請考慮下列包含整個應用程式共用的[分頁](/docs/{{version}}/pagination)邏輯的查詢物件。與將查詢條件套用至查詢的 `DestinationFilter` 不同，`Paginate` 物件會執行查詢並傳回分頁器執行個體：

```php
<?php

namespace App\Scopes;

use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Database\Query\Builder;

class Paginate
{
    public function __construct(
        private string $sortBy = 'timestamp',
        private string $sortDirection = 'desc',
        private int $perPage = 25,
    ) {
        //
    }

    public function __invoke(Builder $query): LengthAwarePaginator
    {
        return $query->orderBy($this->sortBy, $this->sortDirection)
            ->paginate($this->perPage, pageName: 'p');
    }
}
```

使用查詢建構器的 `pipe` 方法，我們可以利用此物件來套用共用的分頁邏輯：

```php
$flights = DB::table('flights')
    ->tap(new DestinationFilter($destination))
    ->pipe(new Paginate);
```

<a name="debugging"></a>
## 除錯

您可以在建構查詢時使用 `dd` 與 `dump` 方法，傾印目前的查詢繫結與 SQL。`dd` 方法會顯示除錯資訊，然後停止執行請求。`dump` 方法會顯示除錯資訊，但允許請求繼續執行：

```php
DB::table('users')->where('votes', '>', 100)->dd();

DB::table('users')->where('votes', '>', 100)->dump();
```

可以在查詢上呼叫 `dumpRawSql` 與 `ddRawSql` 方法，以傾印已正確替換所有參數繫結的查詢 SQL：

```php
DB::table('users')->where('votes', '>', 100)->dumpRawSql();

DB::table('users')->where('votes', '>', 100)->ddRawSql();
```
