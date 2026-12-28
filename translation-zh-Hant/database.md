# 資料庫：入門

- [簡介](#introduction)
    - [設定](#configuration)
    - [讀取與寫入連線](#read-and-write-connections)
    - [集區式 PostgreSQL 連線](#pooled-postgresql-connections)
- [執行 SQL 查詢](#running-queries)
    - [使用多個資料庫連線](#using-multiple-database-connections)
    - [在 Vitess 上執行分析查詢](#running-analytical-queries-on-vitess)
    - [監聽查詢事件](#listening-for-query-events)
    - [監控累計查詢時間](#monitoring-cumulative-query-time)
- [資料庫交易](#database-transactions)
- [連線至資料庫 CLI](#connecting-to-the-database-cli)
- [檢查資料庫](#inspecting-your-databases)
- [監控資料庫](#monitoring-your-databases)

<a name="introduction"></a>
## 簡介

幾乎每個現代網頁應用程式都會與資料庫互動。Laravel 讓您使用原始 SQL、[流暢的查詢建構器](/docs/{{version}}/queries)和 [Eloquent ORM](/docs/{{version}}/eloquent)，輕鬆地與各種支援的資料庫互動。目前，Laravel 為五種資料庫提供第一方支援：

<div class="content-list" markdown="1">

- MariaDB 10.3+ ([版本政策](https://mariadb.org/about/#maintenance-policy))
- MySQL 5.7+ ([版本政策](https://en.wikipedia.org/wiki/MySQL#Release_history))
- PostgreSQL 10.0+ ([版本政策](https://www.postgresql.org/support/versioning/))
- SQLite 3.26.0+
- SQL Server 2017+ ([版本政策](https://docs.microsoft.com/en-us/lifecycle/products/?products=sql-server))

</div>

此外，Laravel 也透過由 MongoDB 官方維護的 `mongodb/laravel-mongodb` 套件來支援 MongoDB。如需更多資訊，請查看 [Laravel MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/) 說明文件。

<a name="configuration"></a>
### 設定

Laravel 資料庫服務的設定位於應用程式的 `config/database.php` 設定檔中。在此檔案中，您可以定義所有資料庫連線，並指定預設應使用哪個連線。此檔案中的大多數設定選項都取決於應用程式的環境變數值。本檔案也提供 Laravel 所支援之大多數資料庫系統的範例。

依照預設，Laravel 的範例[環境設定](/docs/{{version}}/configuration#environment-configuration)已可與 [Laravel Sail](/docs/{{version}}/sail) 搭配使用；Sail 是用來在本機開發 Laravel 應用程式的 Docker 設定。不過，您可以自由修改資料庫設定，以符合本機資料庫的需求。

<a name="sqlite-configuration"></a>
#### SQLite 設定

SQLite 資料庫包含在檔案系統上的單一檔案中。您可以在終端機中使用 `touch` 指令建立新的 SQLite 資料庫：`touch database/database.sqlite`。建立資料庫之後，只要將資料庫的絕對路徑放入 `DB_DATABASE` 環境變數，就能輕鬆設定環境變數指向此資料庫：

```ini
DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/to/database.sqlite
```

依照預設，SQLite 連線會啟用外部鍵條件約束。如果您想停用它們，應將 `DB_FOREIGN_KEYS` 環境變數設為 `false`：

```ini
DB_FOREIGN_KEYS=false
```

> [!NOTE]
> 如果您使用 [Laravel 安裝程式](/docs/{{version}}/installation#creating-a-laravel-project)建立 Laravel 應用程式，並選擇 SQLite 作為資料庫，Laravel 會自動為您建立 `database/database.sqlite` 檔案，並執行預設的[資料庫遷移](/docs/{{version}}/migrations)。

<a name="mssql-configuration"></a>
#### Microsoft SQL Server 設定

若要使用 Microsoft SQL Server 資料庫，您應確保已安裝 `sqlsrv` 與 `pdo_sqlsrv` PHP 擴充功能，以及它們可能需要的一切相依套件，例如 Microsoft SQL ODBC 驅動程式。

<a name="configuration-using-urls"></a>
#### 使用 URL 設定

通常，資料庫連線會使用多重設定值來設定，例如 `host`、`database`、`username`、`password` 等。這些設定值各有其對應的環境變數。這表示，當您在正式伺服器上設定資料庫連線資訊時，需要管理數個環境變數。

某些託管資料庫供應商（例如 AWS 與 Heroku）會提供單一資料庫「URL」，以單一字串包含資料庫的所有連線資訊。資料庫 URL 的範例可能如下所示：

```html
mysql://root:password@127.0.0.1/forge?charset=UTF-8
```

這些 URL 通常遵循標準的結構描述慣例：

```html
driver://username:password@host:port/database?options
```

為了方便起見，Laravel 支援這些 URL，作為以多個設定選項設定資料庫的替代方式。如果存在 `url`（或對應的 `DB_URL` 環境變數）設定選項，就會用它來擷取資料庫連線與認證資料。

<a name="read-and-write-connections"></a>
### 讀取與寫入連線

有時您可能希望使用一個資料庫連線處理 SELECT 陳述式，另一個連線處理 INSERT、UPDATE 和 DELETE 陳述式。Laravel 讓這變得輕而易舉，而且無論您使用的是原始查詢、查詢建構器或 Eloquent ORM，一律都會使用正確的連線。

若要了解讀取／寫入連線應如何設定，請看以下範例：

```php
'mysql' => [
    'driver' => 'mysql',
    
    'read' => [
        'host' => [
            '192.168.1.1',
            '196.168.1.2',
        ],
    ],
    'write' => [
        'host' => [
            '192.168.1.3',
        ],
    ],
    'sticky' => true,
    
    'port' => env('DB_PORT', '3306'),
    'database' => env('DB_DATABASE', 'laravel'),
    'username' => env('DB_USERNAME', 'root'),
    'password' => env('DB_PASSWORD', ''),
    'unix_socket' => env('DB_SOCKET', ''),
    'charset' => env('DB_CHARSET', 'utf8mb4'),
    'collation' => env('DB_COLLATION', 'utf8mb4_unicode_ci'),
    'prefix' => '',
    'prefix_indexes' => true,
    'strict' => true,
    'engine' => null,
    'options' => extension_loaded('pdo_mysql') ? array_filter([
        (PHP_VERSION_ID >= 80500 ? \Pdo\Mysql::ATTR_SSL_CA : \PDO::MYSQL_ATTR_SSL_CA) => env('MYSQL_ATTR_SSL_CA'),
    ]) : [],
],
```

請注意，設定陣列中已加入三個索引鍵：`read`、`write` 和 `sticky`。`read` 和 `write` 索引鍵的陣列值各自包含單一索引鍵：`host`。`read` 和 `write` 連線的其餘資料庫選項，會從主要的 `mysql` 設定陣列合併。

只有在您想覆寫主要 `mysql` 陣列中的值時，才需要將項目放入 `read` 和 `write` 陣列。因此，在此情況下，`192.168.1.1` 將作為「讀取」連線的主機，而 `192.168.1.3` 將作為「寫入」連線的主機。主要的 `mysql` 陣列中的資料庫認證資料、前置詞、字元集和所有其他選項，都會由這兩個連線共用。當 `host` 設定陣列中有多個值時，每次請求都會隨機選擇一個資料庫主機。

<a name="the-sticky-option"></a>
#### `sticky` 選項

`sticky` 選項是*選用*值，可用來讓目前請求週期內寫入資料庫的記錄立即可被讀取。如果啟用 `sticky` 選項，且在目前請求週期內已對資料庫執行「寫入」操作，則後續任何「讀取」操作都會使用「寫入」連線。這可確保在請求週期內寫入的任何資料，都能在同一個請求期間立即從資料庫讀回。這是否為您應用程式想要的行為，由您自行決定。

如果您需要執行寫入操作，但不希望觸發後續讀取的黏著效果（例如更新任務進度或記錄稽核時間戳記），可以在 `withoutAffectingStickiness` 方法中執行這些操作：

```php
use Illuminate\Support\Facades\DB;

DB::withoutAffectingStickiness(function () {
    DB::table('jobs')->where('id', $jobId)->update(['started_at' => now()]);
});

// Subsequent reads will continue using the read connection...
```

<a name="preventing-stale-database-reads"></a>
#### 避免讀取到過期的資料庫資料

雖然 `sticky` 選項只影響目前的請求，但 `Illuminate\Foundation\Http\Middleware\PreventStaleDatabaseReads` 中介層可讓同一工作階段中的後續請求，從寫入連線讀取最近寫入的資料。這有助於避免使用者在讀取複本趕上寫入資料庫之前，看到過期的資料。

若要啟用此行為，請將此中介層附加到應用程式 `bootstrap/app.php` 檔案的 `web` 中介層群組：

```php
use Illuminate\Foundation\Configuration\Middleware;
use Illuminate\Foundation\Http\Middleware\PreventStaleDatabaseReads;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        PreventStaleDatabaseReads::class,
    ]);
})
```

此中介層會在使用者工作階段中追蹤對預設資料庫連線的寫入。依照預設，在寫入後兩秒內的請求，於該連線上進行讀取時會使用寫入連線。您可以使用中介層的 `for` 方法自訂此持續時間：

```php
$middleware->web(append: [
    PreventStaleDatabaseReads::for(5),
]);
```

由於此中介層依賴工作階段，因此必須在 `Illuminate\Session\Middleware\StartSession` 中介層之後執行。它不會影響其他工作階段或其他資料庫連線所做的讀取。

<a name="using-the-write-connection-for-reads"></a>
#### 使用寫入連線進行讀取

如果您需要確保在執行回呼期間，某個連線上的所有讀取都使用寫入資料庫，可以使用該連線的 `usingWritePdo` 方法：

```php
use Illuminate\Support\Facades\DB;

$users = DB::connection()->usingWritePdo(fn ($connection) => $connection->table('users')->get());
```

這也適用於在回呼中使用同一連線執行的 Eloquent 查詢與關聯查詢。此方法會傳回回呼的結果，並在回呼完成時還原連線先前偏好的讀取設定，即使擲出例外也一樣。

<a name="pooled-postgresql-connections"></a>
### 集區式 PostgreSQL 連線

許多託管 PostgreSQL 供應商會透過 PgBouncer 或連線代理等服務，提供交易模式的連線集區。這些集區非常適合應用程式查詢，但某些結構描述操作、遷移和維護指令需要直接的資料庫連線。

若要在 PostgreSQL 中使用交易集區，請照常設定集區式連線，並透過 `direct` 設定選項提供直接連線的詳細資料：

```php
'pgsql' => [
    'driver' => 'pgsql',
    // ...
    'pooled' => env('DB_POOLED', false),
    'direct' => array_filter([
        'host' => env('DB_DIRECT_HOST'),
        'port' => env('DB_DIRECT_PORT'),
        'username' => env('DB_DIRECT_USERNAME'),
        'password' => env('DB_DIRECT_PASSWORD'),
        'sslmode' => env('DB_DIRECT_SSLMODE'),
    ]),
],
```

當 PostgreSQL 連線設定為集區模式時，Laravel 會自動為集區式連線啟用模擬的預備陳述式。直接連線會繼承 `direct` 設定中未明確指定的任何選項，且預設使用原生預備陳述式。

Laravel 會自動使用直接連線來執行遷移、結構描述傾印與還原、`db:wipe`、`db:show` 和 `db:table`。當啟用集區模式且已設定直接連線時，`db` 指令預設也會使用直接連線；您可以改為傳遞 `--pooled` 選項來連線至集區式連線：

```shell
php artisan db --pooled
```

如果您需要在應用程式中明確使用直接連線，請在連線名稱後附加 `::direct` 尾碼：

```php
DB::connection('pgsql::direct')->statement('create extension if not exists "uuid-ossp"');
```

<a name="running-queries"></a>
## 執行 SQL 查詢

設定好資料庫連線之後，您可以使用 `DB` 門面執行查詢。`DB` 門面為每種查詢類型提供方法：`select`、`update`、`insert`、`delete` 和 `statement`。

<a name="running-a-select-query"></a>
#### 執行 SELECT 查詢

若要執行基本的 SELECT 查詢，您可以使用 `DB` 門面上的 `select` 方法：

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
        $users = DB::select('select * from users where active = ?', [1]);

        return view('user.index', ['users' => $users]);
    }
}
```

傳遞給 `select` 方法的第一個引數是 SQL 查詢，第二個引數則是任何需要繫結至查詢的參數繫結。通常這些是 `where` 子句條件約束的值。參數繫結可提供防範 SQL 插入攻擊的保護。

`select` 方法一律會傳回 `array` 型別的結果。陣列中的每個結果都會是代表資料庫記錄的 PHP `stdClass` 物件：

```php
use Illuminate\Support\Facades\DB;

$users = DB::select('select * from users');

foreach ($users as $user) {
    echo $user->name;
}
```

<a name="selecting-scalar-values"></a>
#### 選取純量值

有時您的資料庫查詢可能只會產生單一的純量值。Laravel 讓您不必從記錄物件擷取查詢的純量結果，而是可以直接使用 `scalar` 方法擷取此值：

```php
$burgers = DB::scalar(
    "select count(case when food = 'burger' then 1 end) as burgers from menu"
);
```

<a name="selecting-multiple-result-sets"></a>
#### 選取多個結果集

如果您的應用程式呼叫會傳回多個結果集的預存程序，您可以使用 `selectResultSets` 方法擷取預存程序傳回的所有結果集：

```php
[$options, $notifications] = DB::selectResultSets(
    "CALL get_user_options_and_notifications(?)", [$request->user()->id]
);
```

<a name="using-named-bindings"></a>
#### 使用具名繫結

您可以改為使用具名繫結來執行查詢，而不必使用 `?` 來表示參數繫結：

```php
$results = DB::select('select * from users where id = :id', ['id' => 1]);
```

<a name="running-an-insert-statement"></a>
#### 執行插入陳述式

若要執行 `insert` 陳述式，您可以使用 `DB` 門面上的 `insert` 方法。與 `select` 相同，此方法接受 SQL 查詢作為第一個引數，並接受繫結作為第二個引數：

```php
use Illuminate\Support\Facades\DB;

DB::insert('insert into users (id, name) values (?, ?)', [1, 'Marc']);
```

<a name="running-an-update-statement"></a>
#### 執行更新陳述式

`update` 方法應使用於更新資料庫中現有的記錄。此方法會傳回受影響的資料列數：

```php
use Illuminate\Support\Facades\DB;

$affected = DB::update(
    'update users set votes = 100 where name = ?',
    ['Anita']
);
```

<a name="running-a-delete-statement"></a>
#### 執行刪除陳述式

`delete` 方法應使用於從資料庫刪除記錄。與 `update` 相同，此方法會傳回受影響的資料列數：

```php
use Illuminate\Support\Facades\DB;

$deleted = DB::delete('delete from users');
```

<a name="running-a-general-statement"></a>
#### 執行一般陳述式

某些資料庫陳述式不會傳回任何值。對於這類操作，您可以使用 `DB` 門面上的 `statement` 方法：

```php
DB::statement('drop table users');
```

<a name="running-an-unprepared-statement"></a>
#### 執行未預備的陳述式

有時您可能想要執行 SQL 陳述式而不繫結任何值。您可以使用 `DB` 門面的 `unprepared` 方法來完成：

```php
DB::unprepared('update users set votes = 100 where name = "Dries"');
```

> [!WARNING]
> 由於未預備的陳述式不會繫結參數，因此可能容易受到 SQL 插入攻擊。您絕不應在未預備的陳述式中允許使用者控制的任何值。

<a name="implicit-commits-in-transactions"></a>
#### 隱式提交

在交易中使用 `DB` 門面的 `statement` 與 `unprepared` 方法時，您必須小心避免會造成[隱式提交](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)的陳述式。這些陳述式會導致資料庫引擎間接提交整個交易，讓 Laravel 無法得知資料庫目前的交易層級。建立資料庫資料表就是這類陳述式的例子：

```php
DB::unprepared('create table a (col varchar(1) null)');
```

如需會觸發隱式提交的[所有陳述式清單](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html)，請參閱 MySQL 手冊。

<a name="using-multiple-database-connections"></a>
### 使用多個資料庫連線

如果您的應用程式在 `config/database.php` 設定檔中定義了多個連線，您可以透過 `DB` 門面提供的 `connection` 方法存取每個連線。傳遞給 `connection` 方法的連線名稱，應對應到 `config/database.php` 設定檔中列出的其中一個連線，或是在執行階段使用 `config` 輔助函式設定的連線：

```php
use Illuminate\Support\Facades\DB;

$users = DB::connection('sqlite')->select(/* ... */);
```

您可以使用連線執行個體上的 `getPdo` 方法，存取連線原始且底層的 PDO 執行個體：

```php
$pdo = DB::connection()->getPdo();
```

<a name="running-analytical-queries-on-vitess"></a>
### 在 Vitess 上執行分析查詢

使用 Vitess 資料庫（例如 PlanetScale）時，您可以使用 `olap` 方法，透過 OLAP 工作負載執行分析查詢：

```php
use Illuminate\Support\Facades\DB;

$totals = DB::connection('mysql')->olap(fn ($connection) => $connection->table('orders')
    ->selectRaw('customer_id, sum(total) as total')
    ->groupBy('customer_id')
    ->get()
);
```

Laravel 會在讀取與寫入連線上設定工作負載，並在回呼完成時將其重設為 OLTP，即使擲出例外也一樣。`olap` 方法會傳回回呼的結果。在未使用 Vitess 的 MySQL 連線上，會在不變更工作負載的情況下執行回呼。

您可以透過 `isVitess` 方法判斷 MySQL 連線是否使用 Vitess：

```php
$isVitess = DB::connection('mysql')->isVitess();
```

<a name="listening-for-query-events"></a>
### 監聽查詢事件

如果您想指定一個閉包，讓應用程式每執行一個 SQL 查詢時就呼叫它，可以使用 `DB` 門面的 `listen` 方法。此方法可用於記錄查詢或除錯。您可以在[服務提供者](/docs/{{version}}/providers)的 `boot` 方法中註冊查詢事件的閉包監聽器：

```php
<?php

namespace App\Providers;

use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        DB::listen(function (QueryExecuted $query) {
            // $query->sql;
            // $query->bindings;
            // $query->time;
            // $query->toRawSql();
        });
    }
}
```

<a name="monitoring-cumulative-query-time"></a>
### 監控累計查詢時間

現代網頁應用程式常見的效能瓶頸之一，是花費在查詢資料庫的時間。所幸，當應用程式在單一請求期間花費過多時間查詢資料庫時，Laravel 可以叫用您選擇的閉包或回呼。若要開始使用，請將查詢時間臨界值（以毫秒為單位）與閉包提供給 `whenQueryingForLongerThan` 方法。您可以在[服務提供者](/docs/{{version}}/providers)的 `boot` 方法中叫用此方法：

```php
<?php

namespace App\Providers;

use Illuminate\Database\Connection;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\ServiceProvider;
use Illuminate\Database\Events\QueryExecuted;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        DB::whenQueryingForLongerThan(500, function (Connection $connection, QueryExecuted $event) {
            // Notify development team...
        });
    }
}
```

<a name="database-transactions"></a>
## 資料庫交易

您可以使用 `DB` 門面提供的 `transaction` 方法，在資料庫交易中執行一組操作。如果在交易閉包內擲出例外，交易會自動回溯，並重新擲出該例外。如果閉包成功執行，交易會自動提交。使用 `transaction` 方法時，您不必擔心手動回溯或提交：

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function () {
    DB::update('update users set votes = 1');

    DB::delete('delete from posts');
});
```

<a name="handling-deadlocks"></a>
#### 處理死結

`transaction` 方法接受一個選用的第二引數，用來定義發生死結時應重試交易的次數。這些嘗試用盡之後，就會擲出例外：

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function () {
    DB::update('update users set votes = 1');

    DB::delete('delete from posts');
}, attempts: 5);
```

<a name="manually-using-transactions"></a>
#### 手動使用交易

如果您想手動開始交易，並完全控制回溯與提交，可以使用 `DB` 門面提供的 `beginTransaction` 方法：

```php
use Illuminate\Support\Facades\DB;

DB::beginTransaction();
```

您可以透過 `rollBack` 方法回溯交易：

```php
DB::rollBack();
```

最後，您可以透過 `commit` 方法提交交易：

```php
DB::commit();
```

> [!NOTE]
> `DB` 門面的交易方法會同時控制[查詢建構器](/docs/{{version}}/queries)與 [Eloquent ORM](/docs/{{version}}/eloquent) 的交易。

<a name="connecting-to-the-database-cli"></a>
## 連線至資料庫 CLI

如果您想連線至資料庫的 CLI，可以使用 `db` Artisan 指令：

```shell
php artisan db
```

如有需要，您可以指定資料庫連線名稱，以連線至非預設的資料庫連線：

```shell
php artisan db mysql
```

<a name="inspecting-your-databases"></a>
## 檢查資料庫

使用 `db:show` 和 `db:table` Artisan 指令，您可以深入瞭解資料庫及其相關資料表。若要查看資料庫的概覽，包括其大小、類型、開啟的連線數，以及資料表摘要，可以使用 `db:show` 指令：

```shell
php artisan db:show
```

您可以透過 `--database` 選項將資料庫連線名稱提供給指令，以指定要檢查哪個資料庫連線：

```shell
php artisan db:show --database=pgsql
```

如果您想在指令的輸出中包含資料表的資料列計數與資料庫視圖的詳細資料，可以分別提供 `--counts` 與 `--views` 選項。在大型資料庫上，擷取資料列計數與視圖詳細資料可能會很慢：

```shell
php artisan db:show --counts --views
```

此外，您可以使用下列 `Schema` 方法來檢查資料庫：

```php
use Illuminate\Support\Facades\Schema;

$tables = Schema::getTables();
$views = Schema::getViews();
$columns = Schema::getColumns('users');
$indexes = Schema::getIndexes('users');
$foreignKeys = Schema::getForeignKeys('users');
```

如果您想檢查非應用程式預設連線的資料庫連線，可以使用 `connection` 方法：

```php
$columns = Schema::connection('sqlite')->getColumns('users');
```

<a name="table-overview"></a>
#### 資料表概覽

如果您想取得資料庫中個別資料表的概覽，可以執行 `db:table` Artisan 指令。此指令會提供資料表的一般概覽，包括其欄位、類型、屬性、索引鍵和索引：

```shell
php artisan db:table users
```

<a name="monitoring-your-databases"></a>
## 監控資料庫

使用 `db:monitor` Artisan 指令，您可以指示 Laravel 在資料庫目前管理的開啟連線數超過指定數量時，派送 `Illuminate\Database\Events\DatabaseBusy` 事件。

若要開始使用，您應將 `db:monitor` 指令排程為[每分鐘執行](/docs/{{version}}/scheduling)。此指令接受您想監控的資料庫連線設定名稱，以及派送事件前可容忍的最大開啟連線數：

```shell
php artisan db:monitor --databases=mysql,pgsql --max=100
```

僅排程此指令，還不足以觸發通知來提醒您開啟連線的數量。當指令遇到開啟連線數超過臨界值的資料庫時，會派送 `DatabaseBusy` 事件。您應在應用程式的 `AppServiceProvider` 中監聽此事件，以便向您或您的開發團隊傳送通知：

```php
use App\Notifications\DatabaseApproachingMaxConnections;
use Illuminate\Database\Events\DatabaseBusy;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(function (DatabaseBusy $event) {
        Notification::route('mail', 'dev@example.com')
            ->notify(new DatabaseApproachingMaxConnections(
                $event->connectionName,
                $event->connections
            ));
    });
}
```
