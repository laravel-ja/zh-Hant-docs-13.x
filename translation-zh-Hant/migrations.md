# 資料庫：遷移

- [簡介](#introduction)
- [產生遷移](#generating-migrations)
    - [壓縮遷移](#squashing-migrations)
- [遷移結構](#migration-structure)
- [執行遷移](#running-migrations)
    - [回溯遷移](#rolling-back-migrations)
- [資料表](#tables)
    - [建立資料表](#creating-tables)
    - [更新資料表](#updating-tables)
    - [重新命名 / 卸除資料表](#renaming-and-dropping-tables)
- [欄位](#columns)
    - [建立欄](#creating-columns)
    - [可用的欄類型](#available-column-types)
    - [欄修飾詞](#column-modifiers)
    - [修改欄](#modifying-columns)
    - [重新命名欄](#renaming-columns)
    - [卸除欄](#dropping-columns)
- [索引](#indexes)
    - [建立索引](#creating-indexes)
    - [重新命名索引](#renaming-indexes)
    - [卸除索引](#dropping-indexes)
    - [外部鍵條件約束](#foreign-key-constraints)
- [事件](#events)

<a name="introduction"></a>
## 簡介

遷移就像是資料庫的版本控制，讓您的團隊能夠定義並分享應用程式的資料庫結構描述。如果您曾經在從版本控制拉取變更之後，不得不請團隊成員手動將欄位加入其本機資料庫結構描述，那麼您就遇到了資料庫遷移所解決的問題。

Laravel 的 `Schema` [門面](/docs/{{version}}/facades)提供與資料庫無關的支援，可在 Laravel 支援的所有資料庫系統中建立與操作資料表。通常，遷移會使用此門面來建立與修改資料庫資料表與欄。

<a name="generating-migrations"></a>
## 產生遷移

您可以使用 `make:migration` [Artisan 指令](/docs/{{version}}/artisan)來產生資料庫遷移。新的遷移會放在您的 `database/migrations` 目錄中。每個遷移檔案名稱都包含一個時間戳記，讓 Laravel 能夠判斷遷移的順序：

```shell
php artisan make:migration create_flights_table
```

Laravel 會使用遷移的名稱來嘗試猜測資料表的名稱，以及此遷移是否會建立新資料表。如果 Laravel 能夠從遷移名稱判斷資料表名稱，Laravel 會在產生的遷移檔案中預先填入指定的資料表。否則，您只需在遷移檔案中手動指定資料表即可。

如果您想要為產生的遷移指定自訂路徑，可以在執行 `make:migration` 指令時使用 `--path` 選項。指定的路徑應相對於應用程式的基底路徑。

> [!NOTE]
> 遷移存根可以透過[存根發佈](/docs/{{version}}/artisan#stub-customization)來自訂。

<a name="squashing-migrations"></a>
### 壓縮遷移

隨著您建構應用程式，您可能會隨著時間累積越來越多的遷移。這可能導致您的 `database/migrations` 目錄變得臃腫，其中可能包含數百個遷移。如果您願意，可以將遷移「壓縮」成單一的 SQL 檔案。若要開始使用，請執行 `schema:dump` 指令：

```shell
php artisan schema:dump

# Dump the current database schema and prune all existing migrations...
php artisan schema:dump --prune
```

當您執行此指令時，Laravel 會將「結構描述」檔案寫入應用程式的 `database/schema` 目錄。結構描述檔案的名稱會對應到資料庫連線。現在，當您嘗試遷移資料庫且尚未執行任何其他遷移時，Laravel 會先執行您所使用之資料庫連線的結構描述檔案中的 SQL 陳述式。執行結構描述檔案的 SQL 陳述式之後，Laravel 會執行任何不屬於結構描述傾印的其餘遷移。

如果應用程式的測試所使用的資料庫連線與您在本地開發期間通常使用的連線不同，您應該確保已使用該資料庫連線傾印結構描述檔案，以便測試能夠建構資料庫。您可能希望在傾印您於本地開發期間通常使用的資料庫連線之後，再執行這項操作：

```shell
php artisan schema:dump
php artisan schema:dump --database=testing --prune
```

您應該將資料庫結構描述檔案提交到版本控制，以便團隊中的其他新開發人員能夠快速建立應用程式的初始資料庫結構。

> [!WARNING]
> 遷移壓縮僅適用於 MariaDB、MySQL、PostgreSQL 與 SQLite 資料庫，並使用資料庫的命令列用戶端。

<a name="migration-structure"></a>
## 遷移結構

遷移類別包含兩個方法：`up` 與 `down`。`up` 方法用於將新的資料表、欄或索引加入資料庫，而 `down` 方法則應反轉 `up` 方法所執行的操作。

在這兩個方法中，您可以使用 Laravel 結構描述建構器來以具表達性的方式建立與修改資料表。若要了解 `Schema` 建構器上所有可用的方法，[請參閱其說明文件](#creating-tables)。例如，下列遷移會建立一個 `flights` 資料表：

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('flights', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('airline');
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::drop('flights');
    }
};
```

<a name="setting-the-migration-connection"></a>
#### 設定遷移連線

如果您的遷移要與應用程式預設資料庫連線以外的資料庫連線互動，您應該設定遷移的 `$connection` 屬性：

```php
/**
 * The database connection that should be used by the migration.
 *
 * @var string
 */
protected $connection = 'pgsql';

/**
 * Run the migrations.
 */
public function up(): void
{
    // ...
}
```

<a name="skipping-migrations"></a>
#### 略過遷移

有時遷移可能旨在支援尚未啟用的功能，而您還不希望它執行。在這種情況下，您可以在遷移上定義 `shouldRun` 方法。如果 `shouldRun` 方法傳回 `false`，該遷移就會被略過：

```php
use App\Models\Flight;
use Laravel\Pennant\Feature;

/**
 * Determine if this migration should run.
 */
public function shouldRun(): bool
{
    return Feature::active(Flight::class);
}
```

<a name="running-migrations"></a>
## 執行遷移

若要執行所有尚未執行的遷移，請執行 `migrate` Artisan 指令：

```shell
php artisan migrate
```

如果您想要查看哪些遷移已經執行、哪些仍在擱置中，可以使用 `migrate:status` Artisan 指令：

```shell
php artisan migrate:status
```

如果您為 `migrate` 指令提供 `--step` 選項，指令會將每個遷移作為自己的批次執行，讓您稍後可以使用 `migrate:rollback` 指令回溯個別的遷移：

```shell
php artisan migrate --step
```

如果您想要查看遷移將執行的 SQL 陳述式而不實際執行它們，可以為 `migrate` 指令提供 `--pretend` 旗標：

```shell
php artisan migrate --pretend
```

<a name="isolating-migration-execution"></a>
#### 隔離遷移執行

如果您要將應用程式部署到多部伺服器，並在部署過程中執行遷移，您可能不希望兩部伺服器同時嘗試遷移資料庫。為避免這種情況，您可以在呼叫 `migrate` 指令時使用 `isolated` 選項。

當提供 `isolated` 選項時，Laravel 會在嘗試執行遷移之前，使用應用程式的快取驅動程式取得原子鎖。在持有該鎖的期間，所有其他執行 `migrate` 指令的嘗試都不會執行；不過，該指令仍會以成功的結束狀態碼結束：

```shell
php artisan migrate --isolated
```

> [!WARNING]
> 若要使用此功能，您的應用程式必須使用 `memcached`、`redis`、`dynamodb`、`database`、`file` 或 `array` 快取驅動程式作為應用程式的預設快取驅動程式。此外，所有伺服器都必須與同一個中央快取伺服器通訊。

<a name="forcing-migrations-to-run-in-production"></a>
#### 強制在正式環境中執行遷移

有些遷移操作具有破壞性，這表示它們可能會導致您遺失資料。為了避免您對正式環境資料庫執行這些指令，系統會在指令執行前提示您確認。若要強制指令在沒有提示的情況下執行，請使用 `--force` 旗標：

```shell
php artisan migrate --force
```

<a name="rolling-back-migrations"></a>
### 回溯遷移

若要回溯最近一次的遷移操作，您可以使用 `rollback` Artisan 指令。此指令會回溯最後一個「批次」的遷移，其中可能包含多個遷移檔案：

```shell
php artisan migrate:rollback
```

您可以透過為 `rollback` 指令提供 `step` 選項，回溯有限數量的遷移。例如，下列指令會回溯最後五個遷移：

```shell
php artisan migrate:rollback --step=5
```

您可以透過為 `rollback` 指令提供 `batch` 選項，回溯特定「批次」的遷移，其中 `batch` 選項對應到應用程式 `migrations` 資料表中的批次值。例如，下列指令會回溯批次三中的所有遷移：

```shell
php artisan migrate:rollback --batch=3
```

如果您想要查看遷移將執行的 SQL 陳述式而不實際執行它們，可以為 `migrate:rollback` 指令提供 `--pretend` 旗標：

```shell
php artisan migrate:rollback --pretend
```

`migrate:reset` 指令會回溯應用程式的所有遷移：

```shell
php artisan migrate:reset
```

<a name="roll-back-migrate-using-a-single-command"></a>
#### 使用單一指令回溯並遷移

`migrate:refresh` 指令會回溯您的所有遷移，然後執行 `migrate` 指令。此指令實際上會重新建立您的整個資料庫：

```shell
php artisan migrate:refresh

# Refresh the database and run all database seeds...
php artisan migrate:refresh --seed
```

您可以透過為 `refresh` 指令提供 `step` 選項，回溯並重新遷移有限數量的遷移。例如，下列指令會回溯並重新遷移最後五個遷移：

```shell
php artisan migrate:refresh --step=5
```

<a name="drop-all-tables-migrate"></a>
#### 卸除所有資料表並遷移

`migrate:fresh` 指令會從資料庫卸除所有資料表，然後執行 `migrate` 指令：

```shell
php artisan migrate:fresh

php artisan migrate:fresh --seed
```

預設情況下，`migrate:fresh` 指令只會從預設資料庫連線卸除資料表。不過，您可以使用 `--database` 選項來指定應該遷移的資料庫連線。資料庫連線名稱應對應到應用程式 `database` [設定檔](/docs/{{version}}/configuration)中所定義的連線：

```shell
php artisan migrate:fresh --database=admin
```

> [!WARNING]
> `migrate:fresh` 指令會卸除所有資料庫資料表，不論其前置字元為何。在與其他應用程式共用的資料庫上開發時，應謹慎使用此指令。

<a name="tables"></a>
## 資料表

<a name="creating-tables"></a>
### 建立資料表

若要建立新的資料庫資料表，請使用 `Schema` 門面上的 `create` 方法。`create` 方法接受兩個引數：第一個是資料表的名稱，第二個是接收 `Blueprint` 物件的閉包，可用於定義新資料表：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email');
    $table->timestamps();
});
```

建立資料表時，您可以使用結構描述建構器的任何[欄方法](#creating-columns)來定義資料表的欄。

<a name="determining-table-column-existence"></a>
#### 判斷資料表 / 欄是否存在

您可以使用 `hasTable`、`hasColumn` 與 `hasIndex` 方法來判斷資料表、欄或索引是否存在：

```php
if (Schema::hasTable('users')) {
    // The "users" table exists...
}

if (Schema::hasColumn('users', 'email')) {
    // The "users" table exists and has an "email" column...
}

if (Schema::hasIndex('users', ['email'], 'unique')) {
    // The "users" table exists and has a unique index on the "email" column...
}
```

<a name="database-connection-table-options"></a>
#### 資料庫連線與資料表選項

如果您想要在非應用程式預設連線的資料庫連線上執行結構描述操作，請使用 `connection` 方法：

```php
Schema::connection('sqlite')->create('users', function (Blueprint $table) {
    $table->id();
});
```

此外，還可以使用其他幾個屬性與方法來定義資料表建立的其他方面。使用 MariaDB 或 MySQL 時，`engine` 屬性可用於指定資料表的儲存引擎：

```php
Schema::create('users', function (Blueprint $table) {
    $table->engine('InnoDB');

    // ...
});
```

使用 MariaDB 或 MySQL 時，`charset` 與 `collation` 屬性可用於指定所建立資料表的字元集與定序：

```php
Schema::create('users', function (Blueprint $table) {
    $table->charset('utf8mb4');
    $table->collation('utf8mb4_unicode_ci');

    // ...
});
```

`temporary` 方法可用於表示資料表應為「暫存」。暫存資料表只對目前連線的資料庫工作階段可見，並會在連線關閉時自動卸除：

```php
Schema::create('calculations', function (Blueprint $table) {
    $table->temporary();

    // ...
});
```

如果您想要為資料庫資料表新增「註解」，可以在資料表執行個體上呼叫 `comment` 方法。目前只有 MariaDB、MySQL 與 PostgreSQL 支援資料表註解：

```php
Schema::create('calculations', function (Blueprint $table) {
    $table->comment('Business calculations');

    // ...
});
```

<a name="updating-tables"></a>
### 更新資料表

`Schema` 門面上的 `table` 方法可用於更新現有的資料表。與 `create` 方法相同，`table` 方法接受兩個引數：資料表的名稱，以及接收 `Blueprint` 執行個體的閉包，您可以用它將欄或索引加入資料表：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->integer('votes');
});
```

<a name="renaming-and-dropping-tables"></a>
### 重新命名 / 卸除資料表

若要重新命名現有的資料庫資料表，請使用 `rename` 方法：

```php
use Illuminate\Support\Facades\Schema;

Schema::rename($from, $to);
```

若要卸除現有的資料表，您可以使用 `drop` 或 `dropIfExists` 方法：

```php
Schema::drop('users');

Schema::dropIfExists('users');
```

<a name="renaming-tables-with-foreign-keys"></a>
#### 重新命名具有外部鍵的資料表

在重新命名資料表之前，您應該確認資料表上的任何外部鍵條件約束在遷移檔案中都有明確的名稱，而不是讓 Laravel 指派基於慣例的名稱。否則，外部鍵條件約束名稱將會參照舊的資料表名稱。

<a name="columns"></a>
## 欄

<a name="creating-columns"></a>
### 建立欄

`Schema` 門面上的 `table` 方法可用於更新現有的資料表。與 `create` 方法相同，`table` 方法接受兩個引數：資料表的名稱，以及接收 `Illuminate\Database\Schema\Blueprint` 執行個體的閉包，您可以用它將欄加入資料表：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->integer('votes');
});
```

<a name="available-column-types"></a>
### 可用的欄類型

結構描述建構器 Blueprint 提供各種方法，對應到您可以加入資料庫資料表的不同欄類型。每個可用的方法都列在下表中：

<style>
    .collection-method-list > p {
        columns: 10.8em 3; -moz-columns: 10.8em 3; -webkit-columns: 10.8em 3;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

    .collection-method code {
        font-size: 14px;
    }

    .collection-method:not(.first-collection-method) {
        margin-top: 50px;
    }
</style>

<a name="booleans-method-list"></a>
#### 布林類型

<div class="collection-method-list" markdown="1">

[boolean](#column-method-boolean)

</div>

<a name="strings-and-texts-method-list"></a>
#### 字串與文字類型

<div class="collection-method-list" markdown="1">

[char](#column-method-char)
[longText](#column-method-longText)
[mediumText](#column-method-mediumText)
[string](#column-method-string)
[text](#column-method-text)
[tinyText](#column-method-tinyText)

</div>

<a name="numbers--method-list"></a>
#### 數值類型

<div class="collection-method-list" markdown="1">

[bigIncrements](#column-method-bigIncrements)
[bigInteger](#column-method-bigInteger)
[decimal](#column-method-decimal)
[double](#column-method-double)
[float](#column-method-float)
[id](#column-method-id)
[increments](#column-method-increments)
[integer](#column-method-integer)
[mediumIncrements](#column-method-mediumIncrements)
[mediumInteger](#column-method-mediumInteger)
[smallIncrements](#column-method-smallIncrements)
[smallInteger](#column-method-smallInteger)
[tinyIncrements](#column-method-tinyIncrements)
[tinyInteger](#column-method-tinyInteger)
[unsignedBigInteger](#column-method-unsignedBigInteger)
[unsignedInteger](#column-method-unsignedInteger)
[unsignedMediumInteger](#column-method-unsignedMediumInteger)
[unsignedSmallInteger](#column-method-unsignedSmallInteger)
[unsignedTinyInteger](#column-method-unsignedTinyInteger)

</div>

<a name="dates-and-times-method-list"></a>
#### 日期與時間類型

<div class="collection-method-list" markdown="1">

[dateTime](#column-method-dateTime)
[dateTimeTz](#column-method-dateTimeTz)
[date](#column-method-date)
[time](#column-method-time)
[timeTz](#column-method-timeTz)
[timestamp](#column-method-timestamp)
[timestamps](#column-method-timestamps)
[timestampsTz](#column-method-timestampsTz)
[softDeletes](#column-method-softDeletes)
[softDeletesTz](#column-method-softDeletesTz)
[year](#column-method-year)

</div>

<a name="binaries-method-list"></a>
#### 二進位類型

<div class="collection-method-list" markdown="1">

[binary](#column-method-binary)

</div>

<a name="object-and-jsons-method-list"></a>
#### 物件與 JSON 類型

<div class="collection-method-list" markdown="1">

[json](#column-method-json)
[jsonb](#column-method-jsonb)

</div>

<a name="uuids-and-ulids-method-list"></a>
#### UUID 與 ULID 類型

<div class="collection-method-list" markdown="1">

[ulid](#column-method-ulid)
[ulidMorphs](#column-method-ulidMorphs)
[uuid](#column-method-uuid)
[uuidMorphs](#column-method-uuidMorphs)
[nullableUlidMorphs](#column-method-nullableUlidMorphs)
[nullableUuidMorphs](#column-method-nullableUuidMorphs)

</div>

<a name="spatials-method-list"></a>
#### 空間類型

<div class="collection-method-list" markdown="1">

[geography](#column-method-geography)
[geometry](#column-method-geometry)

</div>

<a name="relationship-method-list"></a>
#### 關聯類型

<div class="collection-method-list" markdown="1">

[foreignId](#column-method-foreignId)
[foreignIdFor](#column-method-foreignIdFor)
[foreignUlid](#column-method-foreignUlid)
[foreignUuid](#column-method-foreignUuid)
[foreignUuidFor](#column-method-foreignUuidFor)
[morphs](#column-method-morphs)
[nullableMorphs](#column-method-nullableMorphs)

</div>

<a name="specifics-method-list"></a>
#### 特殊類型

<div class="collection-method-list" markdown="1">

[enum](#column-method-enum)
[set](#column-method-set)
[macAddress](#column-method-macAddress)
[ipAddress](#column-method-ipAddress)
[rememberToken](#column-method-rememberToken)
[vector](#column-method-vector)

</div>

<a name="column-method-bigIncrements"></a>
#### `bigIncrements()` {.collection-method .first-collection-method}

`bigIncrements` 方法會建立對應於 `UNSIGNED BIGINT`（主鍵）的自動遞增欄：

```php
$table->bigIncrements('id');
```

<a name="column-method-bigInteger"></a>
#### `bigInteger()` {.collection-method}

`bigInteger` 方法會建立對應於 `BIGINT` 的欄：

```php
$table->bigInteger('votes');
```

<a name="column-method-binary"></a>
#### `binary()` {.collection-method}

`binary` 方法會建立對應於 `BLOB` 的欄：

```php
$table->binary('photo');
```

使用 MySQL、MariaDB 或 SQL Server 時，您可以傳遞 `length` 與 `fixed` 引數來建立對應於 `VARBINARY` 或 `BINARY` 的欄：

```php
$table->binary('data', length: 16); // VARBINARY(16)

$table->binary('data', length: 16, fixed: true); // BINARY(16)
```

<a name="column-method-boolean"></a>
#### `boolean()` {.collection-method}

`boolean` 方法會建立對應於 `BOOLEAN` 的欄：

```php
$table->boolean('confirmed');
```

<a name="column-method-char"></a>
#### `char()` {.collection-method}

`char` 方法會建立具有指定長度、對應於 `CHAR` 的欄：

```php
$table->char('name', length: 100);
```

<a name="column-method-dateTimeTz"></a>
#### `dateTimeTz()` {.collection-method}

`dateTimeTz` 方法會建立對應於 `DATETIME`（包含時區）的欄，並可選擇性地指定小數秒精確度：

```php
$table->dateTimeTz('created_at', precision: 0);
```

<a name="column-method-dateTime"></a>
#### `dateTime()` {.collection-method}

`dateTime` 方法會建立對應於 `DATETIME` 的欄，並可選擇性地指定小數秒精確度：

```php
$table->dateTime('created_at', precision: 0);
```

<a name="column-method-date"></a>
#### `date()` {.collection-method}

`date` 方法會建立對應於 `DATE` 的欄：

```php
$table->date('created_at');
```

<a name="column-method-decimal"></a>
#### `decimal()` {.collection-method}

`decimal` 方法會建立對應於 `DECIMAL` 的欄，並使用指定的精確度（總位數）與小數位數：

```php
$table->decimal('amount', total: 8, places: 2);
```

<a name="column-method-double"></a>
#### `double()` {.collection-method}

`double` 方法會建立對應於 `DOUBLE` 的欄：

```php
$table->double('amount');
```

<a name="column-method-enum"></a>
#### `enum()` {.collection-method}

`enum` 方法會建立對應於 `ENUM` 的欄，並使用指定的有效值：

```php
$table->enum('difficulty', ['easy', 'hard']);
```

當然，您可以使用 `Enum::cases()` 方法，而不必手動定義允許值的陣列：

```php
use App\Enums\Difficulty;

$table->enum('difficulty', Difficulty::cases());
```

<a name="column-method-float"></a>
#### `float()` {.collection-method}

`float` 方法會建立對應於 `FLOAT` 的欄，並使用指定的精確度：

```php
$table->float('amount', precision: 53);
```

<a name="column-method-foreignId"></a>
#### `foreignId()` {.collection-method}

`foreignId` 方法會建立對應於 `UNSIGNED BIGINT` 的欄：

```php
$table->foreignId('user_id');
```

<a name="column-method-foreignIdFor"></a>
#### `foreignIdFor()` {.collection-method}

`foreignIdFor` 方法會為指定的模型類別新增對應於 `{column}_id` 的欄。欄類型會是 `UNSIGNED BIGINT`、`CHAR(36)` 或 `CHAR(26)`，取決於模型的索引鍵類型：

```php
$table->foreignIdFor(User::class);
```

<a name="column-method-foreignUlid"></a>
#### `foreignUlid()` {.collection-method}

`foreignUlid` 方法會建立對應於 `ULID` 的欄：

```php
$table->foreignUlid('user_id');
```

<a name="column-method-foreignUuid"></a>
#### `foreignUuid()` {.collection-method}

`foreignUuid` 方法會建立對應於 `UUID` 的欄：

```php
$table->foreignUuid('user_id');
```

<a name="column-method-foreignUuidFor"></a>
#### `foreignUuidFor()` {.collection-method}

`foreignUuidFor` 方法會為指定的模型類別新增對應於 `{column}_id` 的 UUID 欄：

```php
$table->foreignUuidFor(User::class);
```

<a name="column-method-geography"></a>
#### `geography()` {.collection-method}

`geography` 方法會建立對應於 `GEOGRAPHY` 的欄，並使用指定的空間類型與 SRID（空間參考系統識別碼）：

```php
$table->geography('coordinates', subtype: 'point', srid: 4326);
```

> [!NOTE]
> 空間類型的支援取決於您的資料庫驅動程式。請參閱您資料庫的說明文件。如果您的應用程式使用 PostgreSQL 資料庫，則必須先安裝 [PostGIS](https://postgis.net) 擴充功能，才能使用 `geography` 方法。

<a name="column-method-geometry"></a>
#### `geometry()` {.collection-method}

`geometry` 方法會建立對應於 `GEOMETRY` 的欄，並使用指定的空間類型與 SRID（空間參考系統識別碼）：

```php
$table->geometry('positions', subtype: 'point', srid: 0);
```

> [!NOTE]
> 空間類型的支援取決於您的資料庫驅動程式。請參閱您資料庫的說明文件。如果您的應用程式使用 PostgreSQL 資料庫，則必須先安裝 [PostGIS](https://postgis.net) 擴充功能，才能使用 `geometry` 方法。

<a name="column-method-id"></a>
#### `id()` {.collection-method}

`id` 方法是 `bigIncrements` 方法的別名。預設情況下，該方法會建立 `id` 欄；不過，如果您想要為欄指派不同的名稱，可以傳入欄名稱：

```php
$table->id();
```

<a name="column-method-increments"></a>
#### `increments()` {.collection-method}

`increments` 方法會建立對應於 `UNSIGNED INTEGER` 的自動遞增欄，作為主鍵：

```php
$table->increments('id');
```

<a name="column-method-integer"></a>
#### `integer()` {.collection-method}

`integer` 方法會建立對應於 `INTEGER` 的欄：

```php
$table->integer('votes');
```

<a name="column-method-ipAddress"></a>
#### `ipAddress()` {.collection-method}

`ipAddress` 方法會建立對應於 `VARCHAR` 的欄：

```php
$table->ipAddress('visitor');
```

使用 PostgreSQL 時，將會建立 `INET` 欄。

<a name="column-method-json"></a>
#### `json()` {.collection-method}

`json` 方法會建立對應於 `JSON` 的欄：

```php
$table->json('options');
```

使用 SQLite 時，將會建立 `TEXT` 欄。

<a name="column-method-jsonb"></a>
#### `jsonb()` {.collection-method}

`jsonb` 方法會建立對應於 `JSONB` 的欄位：

```php
$table->jsonb('options');
```

使用 SQLite 時，將會建立 `TEXT` 欄。

<a name="column-method-longText"></a>
#### `longText()` {.collection-method}

`longText` 方法會建立對應於 `LONGTEXT` 的欄：

```php
$table->longText('description');
```

使用 MySQL 或 MariaDB 時，您可以為欄套用 `binary` 字元集，以建立對應於 `LONGBLOB` 的欄：

```php
$table->longText('data')->charset('binary'); // LONGBLOB
```

<a name="column-method-macAddress"></a>
#### `macAddress()` {.collection-method}

`macAddress` 方法會建立用來存放 MAC 位址的欄。某些資料庫系統（例如 PostgreSQL）為這類資料提供了專用的欄類型。其他資料庫系統則會使用對應於字串的欄：

```php
$table->macAddress('device');
```

<a name="column-method-mediumIncrements"></a>
#### `mediumIncrements()` {.collection-method}

`mediumIncrements` 方法會建立對應於 `UNSIGNED MEDIUMINT` 的自動遞增欄，作為主鍵：

```php
$table->mediumIncrements('id');
```

<a name="column-method-mediumInteger"></a>
#### `mediumInteger()` {.collection-method}

`mediumInteger` 方法會建立對應於 `MEDIUMINT` 的欄：

```php
$table->mediumInteger('votes');
```

<a name="column-method-mediumText"></a>
#### `mediumText()` {.collection-method}

`mediumText` 方法會建立對應於 `MEDIUMTEXT` 的欄：

```php
$table->mediumText('description');
```

使用 MySQL 或 MariaDB 時，您可以為欄套用 `binary` 字元集，以建立對應於 `MEDIUMBLOB` 的欄：

```php
$table->mediumText('data')->charset('binary'); // MEDIUMBLOB
```

<a name="column-method-morphs"></a>
#### `morphs()` {.collection-method}

`morphs` 方法是一個便利方法，會新增對應於 `{column}_type` 的 `VARCHAR` 欄，以及對應於 `{column}_id` 的欄。`{column}_id` 的欄類型會是 `UNSIGNED BIGINT`、`CHAR(36)` 或 `CHAR(26)`，取決於模型的索引鍵類型。

此方法適用於定義多型 [Eloquent 關聯](/docs/{{version}}/eloquent-relationships)所需的欄。在下列範例中，將會建立 `taggable_type` 與 `taggable_id` 欄：

```php
$table->morphs('taggable');
```

<a name="column-method-nullableMorphs"></a>
#### `nullableMorphs()` {.collection-method}

此方法與 [morphs](#column-method-morphs) 方法類似；不過，建立的欄會是「可為空」：

```php
$table->nullableMorphs('taggable');
```

<a name="column-method-nullableUlidMorphs"></a>
#### `nullableUlidMorphs()` {.collection-method}

此方法與 [ulidMorphs](#column-method-ulidMorphs) 方法類似；不過，建立的欄會是「可為空」：

```php
$table->nullableUlidMorphs('taggable');
```

<a name="column-method-nullableUuidMorphs"></a>
#### `nullableUuidMorphs()` {.collection-method}

此方法與 [uuidMorphs](#column-method-uuidMorphs) 方法類似；不過，建立的欄會是「可為空」：

```php
$table->nullableUuidMorphs('taggable');
```

<a name="column-method-rememberToken"></a>
#### `rememberToken()` {.collection-method}

`rememberToken` 方法會建立可為空、對應於 `VARCHAR(100)` 的欄，用來儲存目前的「記住我」[身分驗證權杖](/docs/{{version}}/authentication#remembering-users)：

```php
$table->rememberToken();
```

<a name="column-method-set"></a>
#### `set()` {.collection-method}

`set` 方法會建立對應於 `SET` 的欄，並使用指定的有效值清單：

```php
$table->set('flavors', ['strawberry', 'vanilla']);
```

<a name="column-method-smallIncrements"></a>
#### `smallIncrements()` {.collection-method}

`smallIncrements` 方法會建立對應於 `UNSIGNED SMALLINT` 的自動遞增欄，作為主鍵：

```php
$table->smallIncrements('id');
```

<a name="column-method-smallInteger"></a>
#### `smallInteger()` {.collection-method}

`smallInteger` 方法會建立對應於 `SMALLINT` 的欄：

```php
$table->smallInteger('votes');
```

<a name="column-method-softDeletesTz"></a>
#### `softDeletesTz()` {.collection-method}

`softDeletesTz` 方法會新增可為空、對應於 `deleted_at` `TIMESTAMP`（包含時區）的欄，並可選擇性地指定小數秒精確度。此欄用於儲存 Eloquent「軟刪除」功能所需的 `deleted_at` 時間戳記：

```php
$table->softDeletesTz('deleted_at', precision: 0);
```

<a name="column-method-softDeletes"></a>
#### `softDeletes()` {.collection-method}

`softDeletes` 方法會新增可為空、對應於 `deleted_at` `TIMESTAMP` 的欄，並可選擇性地指定小數秒精確度。此欄用於儲存 Eloquent「軟刪除」功能所需的 `deleted_at` 時間戳記：

```php
$table->softDeletes('deleted_at', precision: 0);
```

<a name="column-method-string"></a>
#### `string()` {.collection-method}

`string` 方法會建立對應於 `VARCHAR` 的欄，並具有指定的長度：

```php
$table->string('name', length: 100);
```

<a name="column-method-text"></a>
#### `text()` {.collection-method}

`text` 方法會建立對應於 `TEXT` 的欄：

```php
$table->text('description');
```

使用 MySQL 或 MariaDB 時，您可以為欄套用 `binary` 字元集，以建立對應於 `BLOB` 的欄：

```php
$table->text('data')->charset('binary'); // BLOB
```

<a name="column-method-timeTz"></a>
#### `timeTz()` {.collection-method}

`timeTz` 方法會建立對應於 `TIME`（包含時區）的欄，並可選擇性地指定小數秒精確度：

```php
$table->timeTz('sunrise', precision: 0);
```

<a name="column-method-time"></a>
#### `time()` {.collection-method}

`time` 方法會建立對應於 `TIME` 的欄，並可選擇性地指定小數秒精確度：

```php
$table->time('sunrise', precision: 0);
```

<a name="column-method-timestampTz"></a>
#### `timestampTz()` {.collection-method}

`timestampTz` 方法會建立對應於 `TIMESTAMP`（包含時區）的欄，並可選擇性地指定小數秒精確度：

```php
$table->timestampTz('added_at', precision: 0);
```

<a name="column-method-timestamp"></a>
#### `timestamp()` {.collection-method}

`timestamp` 方法會建立對應於 `TIMESTAMP` 的欄，並可選擇性地指定小數秒精確度：

```php
$table->timestamp('added_at', precision: 0);
```

<a name="column-method-timestampsTz"></a>
#### `timestampsTz()` {.collection-method}

`timestampsTz` 方法會建立對應於 `created_at` 與 `updated_at` `TIMESTAMP`（包含時區）的欄，並可選擇性地指定小數秒精確度：

```php
$table->timestampsTz(precision: 0);
```

<a name="column-method-timestamps"></a>
#### `timestamps()` {.collection-method}

`timestamps` 方法會建立對應於 `created_at` 與 `updated_at` `TIMESTAMP` 的欄，並可選擇性地指定小數秒精確度：

```php
$table->timestamps(precision: 0);
```

<a name="column-method-tinyIncrements"></a>
#### `tinyIncrements()` {.collection-method}

`tinyIncrements` 方法會建立對應於 `UNSIGNED TINYINT` 的自動遞增欄，作為主鍵：

```php
$table->tinyIncrements('id');
```

<a name="column-method-tinyInteger"></a>
#### `tinyInteger()` {.collection-method}

`tinyInteger` 方法會建立對應於 `TINYINT` 的欄：

```php
$table->tinyInteger('votes');
```

<a name="column-method-tinyText"></a>
#### `tinyText()` {.collection-method}

`tinyText` 方法會建立對應於 `TINYTEXT` 的欄：

```php
$table->tinyText('notes');
```

使用 MySQL 或 MariaDB 時，您可以為欄套用 `binary` 字元集，以建立對應於 `TINYBLOB` 的欄：

```php
$table->tinyText('data')->charset('binary'); // TINYBLOB
```

<a name="column-method-unsignedBigInteger"></a>
#### `unsignedBigInteger()` {.collection-method}

`unsignedBigInteger` 方法會建立對應於 `UNSIGNED BIGINT` 的欄：

```php
$table->unsignedBigInteger('votes');
```

<a name="column-method-unsignedInteger"></a>
#### `unsignedInteger()` {.collection-method}

`unsignedInteger` 方法會建立對應於 `UNSIGNED INTEGER` 的欄：

```php
$table->unsignedInteger('votes');
```

<a name="column-method-unsignedMediumInteger"></a>
#### `unsignedMediumInteger()` {.collection-method}

`unsignedMediumInteger` 方法會建立對應於 `UNSIGNED MEDIUMINT` 的欄：

```php
$table->unsignedMediumInteger('votes');
```

<a name="column-method-unsignedSmallInteger"></a>
#### `unsignedSmallInteger()` {.collection-method}

`unsignedSmallInteger` 方法會建立對應於 `UNSIGNED SMALLINT` 的欄：

```php
$table->unsignedSmallInteger('votes');
```

<a name="column-method-unsignedTinyInteger"></a>
#### `unsignedTinyInteger()` {.collection-method}

`unsignedTinyInteger` 方法會建立對應於 `UNSIGNED TINYINT` 的欄：

```php
$table->unsignedTinyInteger('votes');
```

<a name="column-method-ulidMorphs"></a>
#### `ulidMorphs()` {.collection-method}

`ulidMorphs` 方法是一個便利方法，會新增對應於 `{column}_type` 的 `VARCHAR` 欄，以及對應於 `{column}_id` 的 `CHAR(26)` 欄。

此方法適用於定義使用 ULID 識別碼的多型 [Eloquent 關聯](/docs/{{version}}/eloquent-relationships)所需的欄。在下列範例中，將會建立 `taggable_type` 與 `taggable_id` 欄：

```php
$table->ulidMorphs('taggable');
```

<a name="column-method-uuidMorphs"></a>
#### `uuidMorphs()` {.collection-method}

`uuidMorphs` 方法是一個便利方法，會新增對應於 `{column}_type` 的 `VARCHAR` 欄，以及對應於 `{column}_id` 的 `CHAR(36)` 欄。

此方法適用於定義使用 UUID 識別碼的[多型 Eloquent 關聯](/docs/{{version}}/eloquent-relationships#polymorphic-relationships)所需的欄。在下列範例中，將會建立 `taggable_type` 與 `taggable_id` 欄：

```php
$table->uuidMorphs('taggable');
```

<a name="column-method-ulid"></a>
#### `ulid()` {.collection-method}

`ulid` 方法會建立對應於 `ULID` 的欄：

```php
$table->ulid('id');
```

<a name="column-method-uuid"></a>
#### `uuid()` {.collection-method}

`uuid` 方法會建立對應於 `UUID` 的欄：

```php
$table->uuid('id');
```

<a name="column-method-vector"></a>
#### `vector()` {.collection-method}

`vector` 方法會建立對應於 `vector` 的欄：

```php
$table->vector('embedding', dimensions: 1536);
```

向量欄適用於使用 `pgvector` 擴充功能的 PostgreSQL 連線以及 MariaDB 11.7 或更新版本。使用 PostgreSQL 時，必須先載入 `pgvector`，才能建立 `vector` 欄：

```php
Schema::ensureVectorExtensionExists();
```

為了加速[向量相似度查詢](/docs/{{version}}/queries#vector-similarity-clauses)，您可以為欄新增向量索引。在 `vector` 欄上呼叫 `index` 方法會使用餘弦距離建立向量索引：

```php
$table->vector('embedding', dimensions: 1536)->index();
```

<a name="column-method-year"></a>
#### `year()` {.collection-method}

`year` 方法會建立對應於 `YEAR` 的欄：

```php
$table->year('birth_year');
```

<a name="column-modifiers"></a>
### 欄位修飾詞

除了上述的欄類型之外，在將欄加入資料庫資料表時，您還可以使用幾種欄「修飾詞」。例如，若要讓欄「可為空」，您可以使用 `nullable` 方法：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->string('email')->nullable();
});
```

下表包含所有可用的欄位修飾詞。此清單不包含[索引修飾詞](#creating-indexes)：

<div class="overflow-auto">

| 修飾詞                              | 說明                                                                                           |
| ----------------------------------- | ---------------------------------------------------------------------------------------------- |
| `->after('column')`                 | 將欄放置在另一個欄「之後」（MariaDB / MySQL）。                                                |
| `->autoIncrement()`                 | 將 `INTEGER` 欄設為自動遞增（主鍵）。                                                          |
| `->charset('utf8mb4')`              | 指定欄的字元集（MariaDB / MySQL）。                                                             |
| `->collation('utf8mb4_unicode_ci')` | 指定欄的定序。                                                                                 |
| `->comment('my comment')`           | 為欄新增註解（MariaDB / MySQL / PostgreSQL）。                                                 |
| `->default($value)`                 | 指定欄的「預設」值。                                                                           |
| `->first()`                         | 將欄放置在資料表中的「最前面」（MariaDB / MySQL）。                                             |
| `->from($integer)`                  | 設定自動遞增欄位的起始值（MariaDB / MySQL / PostgreSQL）。                                      |
| `->instant()`                       | 使用立即操作新增或修改欄（MySQL）。                                                             |
| `->invisible()`                     | 讓欄對 `SELECT *` 查詢「不可見」（MariaDB / MySQL）。                                          |
| `->lock($mode)`                     | 指定欄操作的鎖定模式（MySQL）。                                                                 |
| `->nullable($value = true)`         | 允許將 `NULL` 值插入欄。                                                                       |
| `->storedAs($expression)`           | 建立儲存的產生欄（MariaDB / MySQL / PostgreSQL / SQLite）。                                     |
| `->unsigned()`                      | 將 `INTEGER` 欄設為 `UNSIGNED`（MariaDB / MySQL）。                                           |
| `->using($expression)`              | 變更欄類型時指定轉型運算式（PostgreSQL）。                                                      |
| `->useCurrent()`                    | 將 `TIMESTAMP` 欄設為使用 `CURRENT_TIMESTAMP` 作為預設值。                                     |
| `->useCurrentOnUpdate()`            | 設定 `TIMESTAMP` 欄在記錄更新時使用 `CURRENT_TIMESTAMP`（MariaDB / MySQL）。                   |
| `->virtualAs($expression)`          | 建立虛擬產生欄（MariaDB / MySQL / SQLite）。                                                    |
| `->generatedAs($expression)`        | 建立具有指定序列選項的識別欄（PostgreSQL）。                                                    |
| `->always()`                        | 定義識別欄中序列值優先於輸入值的優先順序（PostgreSQL）。                                          |

</div>

<a name="default-expressions"></a>
#### 預設運算式

`default` 修飾詞接受一個值或 `Illuminate\Database\Query\Expression` 執行個體。使用 `Expression` 執行個體會防止 Laravel 將值包在引號中，並允許您使用資料庫特定的函式。特別有用的情況之一是當您需要為 JSON 欄指派預設值時：

```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Query\Expression;
use Illuminate\Database\Migrations\Migration;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('flights', function (Blueprint $table) {
            $table->id();
            $table->json('movies')->default(new Expression('(JSON_ARRAY())'));
            $table->timestamps();
        });
    }
};
```

> [!NOTE]
> 預設運算式的支援取決於您的資料庫驅動程式、資料庫版本與欄位類型。請參閱您資料庫的說明文件。

<a name="column-order"></a>
#### 欄位順序

使用 MariaDB 或 MySQL 資料庫時，`after` 方法可用於在結構描述中的現有欄之後新增欄：

```php
$table->after('password', function (Blueprint $table) {
    $table->string('address_line1');
    $table->string('address_line2');
    $table->string('city');
});
```

<a name="instant-column-operations"></a>
#### 立即欄位操作

使用 MySQL 時，您可以將 `instant` 修飾詞串接到欄定義上，表示該欄應使用 MySQL 的「instant」演算法來新增或修改。此演算法允許在不需要完整重建資料表的情況下執行某些結構描述變更，無論資料表大小為何，都能幾乎立即完成：

```php
$table->string('name')->nullable()->instant();
```

立即新增欄只能將欄附加到資料表的尾端，因此 `instant` 修飾詞無法與 `after` 或 `first` 修飾詞組合使用。此外，此演算法不支援所有欄類型或操作。如果要求的操作不相容，MySQL 將會引發錯誤。

請參閱 [MySQL 的說明文件](https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html)，以判斷哪些操作與立即修改欄相容。

<a name="ddl-locking"></a>
#### DDL 鎖定

使用 MySQL 時，您可以將 `lock` 修飾詞串接到欄、索引或外部鍵定義上，以控制結構描述操作期間的資料表鎖定。MySQL 支援幾種鎖定模式：`none` 允許並行讀取與寫入，`shared` 允許並行讀取但封鎖寫入，`exclusive` 封鎖所有並行存取，而 `default` 讓 MySQL 選擇最適當的模式：

```php
$table->string('name')->lock('none');

$table->index('email')->lock('shared');
```

如果要求的鎖定模式與操作不相容，MySQL 將會引發錯誤。`lock` 修飾詞可以與 `instant` 修飾詞組合使用，以進一步最佳化結構描述變更：

```php
$table->string('name')->instant()->lock('none');
```

<a name="modifying-columns"></a>
### 修改欄位

`change` 方法可讓您修改現有欄的類型與屬性。例如，您可能希望增加 `string` 欄的大小。為了實際了解 `change` 方法的用法，讓我們將 `name` 欄的大小從 25 增加到 50。為達成此目的，我們只需定義欄的新狀態，然後呼叫 `change` 方法：

```php
Schema::table('users', function (Blueprint $table) {
    $table->string('name', 50)->change();
});
```

修改欄時，您必須在欄定義中明確包含所有想要保留的修飾詞 - 任何遺漏的屬性都會被卸除。例如，若要保留 `unsigned`、`default` 與 `comment` 屬性，您在變更欄時必須明確呼叫每個修飾詞：

```php
Schema::table('users', function (Blueprint $table) {
    $table->integer('votes')->unsigned()->default(1)->comment('my comment')->change();
});
```

`change` 方法不會變更欄的索引。因此，您可以在修改欄時使用索引修飾詞，明確新增或卸除索引：

```php
// Add an index...
$table->bigIncrements('id')->primary()->change();

// Drop an index...
$table->char('postal_code', 10)->unique(false)->change();
```

<a name="postgresql-column-modifications"></a>
#### PostgreSQL 欄位修改

在 PostgreSQL 上變更欄的類型時，可以使用 `using` 修飾詞來指定用於轉型現有值的運算式：

```php
Schema::table('users', function (Blueprint $table) {
    $table->date('birthday')->using('birthday::date')->change();
});
```

<a name="renaming-columns"></a>
### 重新命名欄位

若要重新命名欄，您可以使用結構描述建構器提供的 `renameColumn` 方法：

```php
Schema::table('users', function (Blueprint $table) {
    $table->renameColumn('from', 'to');
});
```

<a name="dropping-columns"></a>
### 卸除欄位

若要卸除欄，您可以使用結構描述建構器上的 `dropColumn` 方法：

```php
Schema::table('users', function (Blueprint $table) {
    $table->dropColumn('votes');
});
```

您可以將欄名稱的陣列傳遞給 `dropColumn` 方法，從資料表卸除多個欄：

```php
Schema::table('users', function (Blueprint $table) {
    $table->dropColumn(['votes', 'avatar', 'location']);
});
```

<a name="available-command-aliases"></a>
#### 可用的指令別名

Laravel 提供了幾個與卸除常見欄類型相關的便利方法。這些方法都描述在下表中：

<div class="overflow-auto">

| 指令                                | 說明                                                  |
| ----------------------------------- | ----------------------------------------------------- |
| `$table->dropMorphs('morphable');`  | 卸除 `morphable_type` 與 `morphable_id` 欄。         |
| `$table->dropRememberToken();`      | 卸除 `remember_token` 欄。                            |
| `$table->dropSoftDeletes();`        | 卸除 `deleted_at` 欄。                                |
| `$table->dropSoftDeletesTz();`      | `dropSoftDeletes()` 方法的別名。                      |
| `$table->dropTimestamps();`         | 卸除 `created_at` 與 `updated_at` 欄。                |
| `$table->dropTimestampsTz();`       | `dropTimestamps()` 方法的別名。                        |

</div>

<a name="indexes"></a>
## 索引

<a name="creating-indexes"></a>
### 建立索引

Laravel 結構描述建構器支援幾種類型的索引。下列範例會建立新的 `email` 欄，並指定其值應為唯一。若要建立索引，我們可以將 `unique` 方法串接到欄定義上：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->string('email')->unique();
});
```

或者，您可以在定義欄之後建立索引。若要這麼做，您應該在結構描述建構器 Blueprint 上呼叫 `unique` 方法。此方法接受應接收唯一索引的欄名稱：

```php
$table->unique('email');
```

您甚至可以將欄陣列傳遞給索引方法，以建立複合索引：

```php
$table->index(['account_id', 'created_at']);
```

建立索引時，Laravel 會自動根據資料表、欄名稱與索引類型產生索引名稱，但您可以傳遞第二個引數給方法，自行指定索引名稱：

```php
$table->unique('email', 'unique_email');
```

<a name="available-index-types"></a>
#### 可用的索引類型

Laravel 的結構描述建構器 Blueprint 類別提供了建立 Laravel 所支援之每種索引類型的方法。每個索引方法都接受一個選擇性的第二引數，用於指定索引的名稱。如果省略，名稱將會從用於索引的資料表與欄的名稱以及索引類型推導而來。每個可用的索引方法都描述在下表中：

<div class="overflow-auto">

| 指令                                             | 說明                                                           |
| ------------------------------------------------ | -------------------------------------------------------------- |
| `$table->primary('id');`                         | 新增主鍵。                                                     |
| `$table->primary(['id', 'parent_id']);`          | 新增複合鍵。                                                   |
| `$table->unique('email');`                       | 新增唯一索引。                                                 |
| `$table->index('state');`                        | 新增索引。                                                     |
| `$table->fullText('body');`                      | 新增全文索引（MariaDB / MySQL / PostgreSQL）。                 |
| `$table->fullText('body')->language('english');` | 新增指定語言的全文索引（PostgreSQL）。                         |
| `$table->spatialIndex('location');`              | 新增空間索引（SQLite 除外）。                                   |
| `$table->vectorIndex('embedding');`              | 新增向量索引（MariaDB / PostgreSQL）。                          |

</div>

<a name="online-index-creation"></a>
#### 線上索引建立

預設情況下，在大型資料表上建立索引可能會鎖定資料表，並在建立索引時封鎖讀取或寫入。使用 PostgreSQL 或 SQL Server 時，您可以將 `online` 方法串接到索引定義上，以便在不鎖定資料表的情況下建立索引，讓應用程式在建立索引期間繼續讀取與寫入資料：

```php
$table->unique('email')->online();
```

使用 PostgreSQL 時，這會在建立索引的陳述式中加入 `CONCURRENTLY` 選項。使用 SQL Server 時，這會加入 `WITH (online = on)` 選項。

使用 MySQL 時，您可以將 `inplace` 修飾詞串接到索引或外部鍵定義上，指定操作應使用 `INPLACE` 演算法：

```php
$table->index('email')->inplace();

$table->foreign('user_id')->references('id')->on('users')->inplace();
```

`inplace` 修飾詞可以與 `lock` 修飾詞組合使用，以控制操作期間的資料表鎖定：

```php
$table->index('email')->inplace()->lock('none');
```

對外部鍵操作使用 `inplace` 修飾詞時，必須停用外部鍵檢查。

請參閱 [MySQL 的說明文件](https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html)，以判斷哪些操作支援 `INPLACE` 演算法與鎖定模式。

<a name="renaming-indexes"></a>
### 重新命名索引

若要重新命名索引，您可以使用結構描述建構器 Blueprint 提供的 `renameIndex` 方法。此方法接受目前的索引名稱作為第一個引數，並接受想要的名稱作為第二個引數：

```php
$table->renameIndex('from', 'to');
```

<a name="dropping-indexes"></a>
### 卸除索引

若要卸除索引，您必須指定索引的名稱。預設情況下，Laravel 會自動根據資料表名稱、已建立索引的欄名稱與索引類型指派索引名稱。以下是一些範例：

<div class="overflow-auto">

| 指令                                                          | 說明                                                        |
| ------------------------------------------------------------- | ----------------------------------------------------------- |
| `$table->dropPrimary('users_id_primary');`                    | 從「users」資料表卸除主鍵。                                  |
| `$table->dropUnique('users_email_unique');`                   | 從「users」資料表卸除唯一索引。                              |
| `$table->dropIndex('geo_state_index');`                       | 從「geo」資料表卸除基本索引。                                |
| `$table->dropFullText('posts_body_fulltext');`                | 從「posts」資料表卸除全文索引。                              |
| `$table->dropSpatialIndex('geo_location_spatialindex');`      | 從「geo」資料表卸除空間索引（SQLite 除外）。                 |
| `$table->dropVectorIndex('documents_embedding_vectorindex');` | 從「documents」資料表卸除向量索引。                          |

</div>

如果您將欄陣列傳遞給卸除索引的方法，慣例索引名稱將會根據資料表名稱、欄與索引類型產生：

```php
Schema::table('geo', function (Blueprint $table) {
    $table->dropIndex(['state']); // Drops index 'geo_state_index'
});
```

<a name="foreign-key-constraints"></a>
### 外部鍵條件約束

Laravel 也提供建立外部鍵條件約束的支援，用於在資料庫層級強制參照完整性。例如，讓我們在 `posts` 資料表上定義一個 `user_id` 欄，參照 `users` 資料表上的 `id` 欄：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('posts', function (Blueprint $table) {
    $table->unsignedBigInteger('user_id');

    $table->foreign('user_id')->references('id')->on('users');
});
```

由於此語法相當冗長，Laravel 提供了其他更精簡的方法，使用慣例來提供更好的開發體驗。當您使用 `foreignId` 方法建立欄時，上述範例可以改寫如下：

```php
Schema::table('posts', function (Blueprint $table) {
    $table->foreignId('user_id')->constrained();
});
```

`foreignId` 方法會建立對應於 `UNSIGNED BIGINT` 的欄，而 `constrained` 方法會使用慣例來判斷所參照的資料表與欄。如果您的資料表名稱不符合 Laravel 的慣例，可以手動將它提供給 `constrained` 方法。此外，也可以指定應指派給所產生索引的名稱：

```php
Schema::table('posts', function (Blueprint $table) {
    $table->foreignId('user_id')->constrained(
        table: 'users', indexName: 'posts_user_id'
    );
});
```

您也可以為條件約束的「on delete」與「on update」屬性指定想要的操作：

```php
$table->foreignId('user_id')
    ->constrained()
    ->onUpdate('cascade')
    ->onDelete('cascade');
```

這些操作也提供了另一種具表達性的語法：

<div class="overflow-auto">

| 方法                           | 說明                                              |
| ----------------------------- | ------------------------------------------------- |
| `$table->cascadeOnUpdate();`  | 更新時應串聯。                                     |
| `$table->restrictOnUpdate();` | 更新時應限制。                                     |
| `$table->nullOnUpdate();`     | 更新時應將外部鍵值設為 null。                      |
| `$table->noActionOnUpdate();` | 更新時不採取動作。                                 |
| `$table->cascadeOnDelete();`  | 刪除時應串聯。                                     |
| `$table->restrictOnDelete();` | 刪除時應限制。                                     |
| `$table->nullOnDelete();`     | 刪除時應將外部鍵值設為 null。                      |
| `$table->noActionOnDelete();` | 若存在子記錄則防止刪除。                           |

</div>

任何額外的[欄修飾詞](#column-modifiers)都必須在 `constrained` 方法之前呼叫：

```php
$table->foreignId('user_id')
    ->nullable()
    ->constrained();
```

<a name="dropping-foreign-keys"></a>
#### 卸除外部鍵

若要卸除外部鍵，您可以使用 `dropForeign` 方法，並將要刪除的外部鍵條件約束名稱作為引數傳入。外部鍵條件約束使用與索引相同的命名慣例。換句話說，外部鍵條件約束名稱是以資料表名稱與條件約束中的欄為基礎，後面加上「\_foreign」尾碼：

```php
$table->dropForeign('posts_user_id_foreign');
```

或者，您可以將包含外部鍵所在欄名稱的陣列傳遞給 `dropForeign` 方法。該陣列會使用 Laravel 的條件約束命名慣例轉換為外部鍵條件約束名稱：

```php
$table->dropForeign(['user_id']);
```

<a name="toggling-foreign-key-constraints"></a>
#### 切換外部鍵條件約束

您可以在遷移中使用下列方法來啟用或停用外部鍵條件約束：

```php
Schema::enableForeignKeyConstraints();

Schema::disableForeignKeyConstraints();

Schema::withoutForeignKeyConstraints(function () {
    // Constraints disabled within this closure...
});
```

> [!WARNING]
> SQLite 預設會停用外部鍵條件約束。使用 SQLite 時，請務必先在資料庫設定中[啟用外部鍵支援](/docs/{{version}}/database#configuration)，然後再嘗試在遷移中建立它們。

<a name="events"></a>
## 事件

為了方便，每個遷移操作都會派送一個[事件](/docs/{{version}}/events)。除了 `SchemaDumped` 與 `SchemaLoaded` 之外，下列所有事件都實作 `Illuminate\Contracts\Database\Events\MigrationEvent` 介面：

<div class="overflow-auto">

| 類別                                             | 說明                                             |
| ------------------------------------------------ | ------------------------------------------------ |
| `Illuminate\Database\Events\DatabaseRefreshed`   | `migrate:fresh` 或 `migrate:refresh` 指令已完成。               |
| `Illuminate\Database\Events\MigrationsStarted`   | 一批遷移即將執行。                               |
| `Illuminate\Database\Events\MigrationsEnded`     | 一批遷移已完成。                                 |
| `Illuminate\Database\Events\MigrationStarted`    | 單一遷移即將執行。                               |
| `Illuminate\Database\Events\MigrationEnded`      | 單一遷移已完成。                                 |
| `Illuminate\Database\Events\MigrationFailed`     | 單一遷移已失敗。                                 |
| `Illuminate\Database\Events\NoPendingMigrations` | 遷移指令找不到擱置中的遷移。                     |
| `Illuminate\Database\Events\SchemaDumped`        | 資料庫結構描述傾印已完成。                       |
| `Illuminate\Database\Events\SchemaLoaded`        | 現有的資料庫結構描述傾印已載入。                 |

</div>
