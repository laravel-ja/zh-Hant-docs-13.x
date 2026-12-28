# Eloquent：入門

- [簡介](#introduction)
- [產生模型類別](#generating-model-classes)
- [Eloquent 模型慣例](#eloquent-model-conventions)
    - [資料表名稱](#table-names)
    - [主鍵](#primary-keys)
    - [UUID 與 ULID 鍵](#uuid-and-ulid-keys)
    - [時間戳記](#timestamps)
    - [資料庫連線](#database-connections)
    - [預設屬性值](#default-attribute-values)
    - [寫入後重新整理屬性](#refreshing-attributes-after-writes)
    - [設定 Eloquent 嚴格性](#configuring-eloquent-strictness)
- [擷取模型](#retrieving-models)
    - [集合](#collections)
    - [將結果分塊處理](#chunking-results)
    - [使用延遲集合分塊處理](#chunking-using-lazy-collections)
    - [游標](#cursors)
    - [進階子查詢](#advanced-subqueries)
- [擷取單一模型 / 彙總](#retrieving-single-models)
    - [擷取或建立模型](#retrieving-or-creating-models)
    - [擷取彙總](#retrieving-aggregates)
- [插入與更新模型](#inserting-and-updating-models)
    - [插入](#inserts)
    - [更新](#updates)
    - [大量指派](#mass-assignment)
    - [Upsert（更新或插入）](#upserts)
- [刪除模型](#deleting-models)
    - [軟刪除](#soft-deleting)
    - [查詢軟刪除的模型](#querying-soft-deleted-models)
- [修剪模型](#pruning-models)
- [複製模型](#replicating-models)
- [查詢範圍](#query-scopes)
    - [全域範圍](#global-scopes)
    - [本地範圍](#local-scopes)
    - [待定屬性](#pending-attributes)
    - [查詢後回呼](#after-query-callbacks)
- [比較模型](#comparing-models)
- [事件](#events)
    - [使用閉包](#events-using-closures)
    - [觀察器](#observers)
    - [靜音事件](#muting-events)

<a name="introduction"></a>
## 簡介

Laravel 包含 Eloquent，這是一個物件關聯對應器（ORM），讓您能愉快地與資料庫互動。使用 Eloquent 時，每個資料表都有對應的「模型」，用來與該資料表互動。除了從資料表擷取記錄之外，Eloquent 模型還可讓您插入、更新與刪除資料表中的記錄。

> [!NOTE]
> 開始之前，請務必在應用程式的 `config/database.php` 設定檔中設定資料庫連線。如需設定資料庫的詳細資訊，請參閱[資料庫設定說明文件](/docs/{{version}}/database#configuration)。

<a name="generating-model-classes"></a>
## 產生模型類別

首先，讓我們建立一個 Eloquent 模型。模型通常位於 `app\Models` 目錄，並繼承 `Illuminate\Database\Eloquent\Model` 類別。您可以使用 `make:model` [Artisan 指令](/docs/{{version}}/artisan)產生新模型：

```shell
php artisan make:model Flight
```

如果您希望在產生模型時一併產生[資料庫遷移](/docs/{{version}}/migrations)，可以使用 `--migration` 或 `-m` 選項：

```shell
php artisan make:model Flight --migration
```

產生模型時，您也可以產生其他類型的類別，例如工廠、種子資料填充器、原則、控制器與表單請求。此外，這些選項可以組合起來一次建立多個類別：

```shell
# Generate a model and a FlightFactory class...
php artisan make:model Flight --factory
php artisan make:model Flight -f

# Generate a model and a FlightSeeder class...
php artisan make:model Flight --seed
php artisan make:model Flight -s

# Generate a model and a FlightController class...
php artisan make:model Flight --controller
php artisan make:model Flight -c

# Generate a model, FlightController resource class, and form request classes...
php artisan make:model Flight --controller --resource --requests
php artisan make:model Flight -crR

# Generate a model and a FlightPolicy class...
php artisan make:model Flight --policy

# Generate a model and a migration, factory, seeder, and controller...
php artisan make:model Flight -mfsc

# Shortcut to generate a model, migration, factory, seeder, policy, controller, and form requests...
php artisan make:model Flight --all
php artisan make:model Flight -a

# Generate a pivot model...
php artisan make:model Member --pivot
php artisan make:model Member -p
```

<a name="inspecting-models"></a>
#### 檢視模型

有時僅快速瀏覽模型的程式碼，很難判斷模型有哪些可用的屬性與關聯。此時可以試試 `model:show` Artisan 指令，它能方便地總覽模型的所有屬性與關聯：

```shell
php artisan model:show Flight
```

<a name="eloquent-model-conventions"></a>
## Eloquent 模型慣例

`make:model` 指令產生的模型會放在 `app/Models` 目錄中。讓我們來看一個基本的模型類別，並討論 Eloquent 的一些主要慣例：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Flight extends Model
{
    // ...
}
```

<a name="table-names"></a>
### 資料表名稱

看過上面的範例後，您可能注意到我們沒有告訴 Eloquent 哪個資料表對應我們的 `Flight` 模型。依照慣例，類別的「蛇形命名法」（"snake case"）複數名稱會作為資料表名稱，除非明確指定其他名稱。因此在此情況下，Eloquent 會假設 `Flight` 模型將記錄儲存在 `flights` 資料表中，而 `AirTrafficController` 模型會將記錄儲存在 `air_traffic_controllers` 資料表中。

如果您的模型所對應的資料表不符合此慣例，您可以使用 `Table` 屬性手動指定模型的資料表名稱：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table('my_flights')]
class Flight extends Model
{
    // ...
}
```


<a name="primary-keys"></a>
### 主鍵

Eloquent 也會假設每個模型所對應的資料表有一個名為 `id` 的主鍵欄位。如有需要，您可以使用 `Table` 屬性上的 `key` 引數指定其他欄位作為模型的主鍵：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(key: 'flight_id')]
class Flight extends Model
{
    // ...
}
```

此外，Eloquent 假設主鍵是遞增的整數值，這表示 Eloquent 會自動將主鍵轉型為整數。如果您希望使用非遞增或非數值的主鍵，您應該在 `Table` 屬性上指定 `keyType` 與 `incrementing` 引數：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(key: 'uuid', keyType: 'string', incrementing: false)]
class Flight extends Model
{
    // ...
}
```

如果您只需要停用自動遞增的 ID，可以使用 `WithoutIncrementing` 屬性：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\WithoutIncrementing;
use Illuminate\Database\Eloquent\Model;

#[WithoutIncrementing]
class Flight extends Model
{
    // ...
}
```

<a name="composite-primary-keys"></a>
#### 「複合」主鍵

Eloquent 要求每個模型至少有一個可作為主鍵的唯一識別「ID」。Eloquent 模型不支援「複合」主鍵。不過，您可以在資料表中，除了用來唯一識別資料表的主鍵之外，自由新增其他多欄位的唯一索引。

<a name="uuid-and-ulid-keys"></a>
### UUID 與 ULID 鍵

您也可以選擇使用 UUID 作為 Eloquent 模型的主鍵，而不使用自動遞增的整數。UUID 是長度 36 個字元的通用唯一英數字識別碼。

如果您希望模型使用 UUID 鍵而非自動遞增整數鍵，可以在模型上使用 `Illuminate\Database\Eloquent\Concerns\HasUuids` trait。當然，您應確保模型具有[對應 UUID 的主鍵欄位](/docs/{{version}}/migrations#column-method-uuid)：

```php
use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Model;

class Article extends Model
{
    use HasUuids;

    // ...
}

$article = Article::create(['title' => 'Traveling to Europe']);

$article->id; // "018f2b5c-6a7f-7b12-9d6f-2f8a4e0c9c11"
```

依照預設，`HasUuids` trait 會為您的模型產生 [UUIDv7](/docs/{{version}}/strings#method-str-uuid7) 識別碼。這些 UUID 對於索引式資料庫儲存更有效率，因為它們可以依字典順序排序。

您可以透過在模型上定義 `newUniqueId` 方法，覆寫指定模型的 UUID 產生程序。此外，您也可以在模型上定義 `uniqueIds` 方法，指定哪些欄位應接收 UUID：

```php
use Ramsey\Uuid\Uuid;

/**
 * Generate a new UUID for the model.
 */
public function newUniqueId(): string
{
    return (string) Uuid::uuid4();
}

/**
 * Get the columns that should receive a unique identifier.
 *
 * @return array<int, string>
 */
public function uniqueIds(): array
{
    return ['id', 'discount_code'];
}
```

如果您願意，可以選擇使用「ULID」而非 UUID。ULID 與 UUID 相似，但長度只有 26 個字元。與有序 UUID 一樣，ULID 可以依字典順序排序，以便有效率地建立資料庫索引。若要使用 ULID，您應在模型上使用 `Illuminate\Database\Eloquent\Concerns\HasUlids` trait。您也應確保模型具有[對應 ULID 的主鍵欄位](/docs/{{version}}/migrations#column-method-ulid)：

```php
use Illuminate\Database\Eloquent\Concerns\HasUlids;
use Illuminate\Database\Eloquent\Model;

class Article extends Model
{
    use HasUlids;

    // ...
}

$article = Article::create(['title' => 'Traveling to Asia']);

$article->id; // "01gd4d3tgrrfqeda94gdbtdk5c"
```

<a name="timestamps"></a>
### 時間戳記

依照預設，Eloquent 期望模型所對應的資料表具有 `created_at` 與 `updated_at` 欄位。當模型建立或更新時，Eloquent 會自動設定這些欄位的值。如果您不希望這些欄位由 Eloquent 自動管理，可以在模型的 `Table` 屬性上將 `timestamps` 設為 `false`：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(timestamps: false)]
class Flight extends Model
{
    // ...
}
```

如果您只需要停用時間戳記，可以使用 `WithoutTimestamps` 屬性：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\WithoutTimestamps;
use Illuminate\Database\Eloquent\Model;

#[WithoutTimestamps]
class Flight extends Model
{
    // ...
}
```

如果您需要自訂模型時間戳記的格式，可以使用 `Table` 屬性上的 `dateFormat` 引數。這會決定日期屬性在資料庫中的儲存方式：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(dateFormat: 'U')]
class Flight extends Model
{
    // ...
}
```

如果您只需要定義日期格式，可以使用 `DateFormat` 屬性：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\DateFormat;
use Illuminate\Database\Eloquent\Model;

#[DateFormat('U')]
class Flight extends Model
{
    // ...
}
```

如果您需要自訂儲存時間戳記所用欄位的名稱，可以在模型上定義 `CREATED_AT` 與 `UPDATED_AT` 常數：

```php
<?php

class Flight extends Model
{
    /**
     * The name of the "created at" column.
     *
     * @var string|null
     */
    public const CREATED_AT = 'creation_date';

    /**
     * The name of the "updated at" column.
     *
     * @var string|null
     */
    public const UPDATED_AT = 'updated_date';
}
```

如果您希望執行模型操作時不要修改模型的 `updated_at` 時間戳記，可以在傳遞給 `withoutTimestamps` 方法的閉包內操作模型：

```php
Model::withoutTimestamps(fn () => $post->increment('reads'));
```

<a name="database-connections"></a>
### 資料庫連線

依照預設，所有 Eloquent 模型都會使用應用程式設定的預設資料庫連線。如果您想指定與特定模型互動時應使用的不同連線，可以使用 `Connection` 屬性：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Connection;
use Illuminate\Database\Eloquent\Model;

#[Connection('mysql')]
class Flight extends Model
{
    // ...
}
```

<a name="default-attribute-values"></a>
### 預設屬性值

依照預設，新實例化的模型實例不會包含任何屬性值。如果您想為模型的某些屬性定義預設值，可以在模型上定義 `$attributes` 屬性。放在 `$attributes` 陣列中的屬性值應為原始、「可儲存」的格式，就像剛從資料庫讀取一樣：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Flight extends Model
{
    /**
     * The model's default values for attributes.
     *
     * @var array<string, mixed>
     */
    protected $attributes = [
        'options' => '[]',
        'delayed' => false,
    ];
}
```

<a name="refreshing-attributes-after-writes"></a>
### 寫入後重新整理屬性

如果您的資料庫包含產生的欄位，您可以設定 Eloquent 在模型插入或更新後重新整理特定屬性。若要這麼做，請在模型上定義 `Refreshes` 屬性：

```php
use Illuminate\Database\Eloquent\Attributes\Refreshes;

#[Refreshes('name')]
class User extends Model
{
    // ...
}
```

您可以將多個屬性指定為陣列：

```php
#[Refreshes(['name', 'slug'])]
```

模型寫入後，設定的屬性將從資料庫重新整理。

<a name="configuring-eloquent-strictness"></a>
### 設定 Eloquent 嚴格性

Laravel 提供數種方法，讓您在各種情況下設定 Eloquent 的行為與「嚴格性」。

首先，`preventLazyLoading` 方法接受一個選用的布林引數，表示是否應防止延遲載入。例如，您可能希望只在非正式環境中停用延遲載入，這樣正式環境即使意外出現延遲載入的關聯，也能繼續正常運作。通常，此方法應在應用程式 `AppServiceProvider` 的 `boot` 方法中呼叫：

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Model::preventLazyLoading(! $this->app->isProduction());
}
```

此外，您可以呼叫 `preventSilentlyDiscardingAttributes` 方法，指示 Laravel 在嘗試填入不可填入的屬性時擲出例外。這有助於避免本機開發期間，在嘗試設定尚未加入模型 `fillable` 陣列的屬性時發生意外錯誤：

```php
Model::preventSilentlyDiscardingAttributes(! $this->app->isProduction());
```

<a name="retrieving-models"></a>
## 擷取模型

建立模型及其[關聯的資料表](/docs/{{version}}/migrations#generating-migrations)後，您就可以開始從資料庫擷取資料。您可以將每個 Eloquent 模型視為強大的[查詢建構器](/docs/{{version}}/queries)，讓您流暢地查詢與模型關聯的資料表。模型的 `all` 方法會擷取模型關聯資料表中的所有記錄：

```php
use App\Models\Flight;

foreach (Flight::all() as $flight) {
    echo $flight->name;
}
```

<a name="building-queries"></a>
#### 建構查詢

Eloquent 的 `all` 方法會傳回模型資料表中的所有結果。不過，由於每個 Eloquent 模型都可作為[查詢建構器](/docs/{{version}}/queries)，您可以為查詢新增額外條件，然後呼叫 `get` 方法來擷取結果：

```php
$flights = Flight::where('active', 1)
    ->orderBy('name')
    ->limit(10)
    ->get();
```

> [!NOTE]
> 由於 Eloquent 模型是查詢建構器，您應檢閱 Laravel [查詢建構器](/docs/{{version}}/queries)提供的所有方法。撰寫 Eloquent 查詢時，您可以使用其中任何方法。

<a name="refreshing-models"></a>
#### 重新整理模型

如果您已有從資料庫擷取的 Eloquent 模型實例，可以使用 `fresh` 與 `refresh` 方法「重新整理」模型。`fresh` 方法會從資料庫重新擷取模型。現有的模型實例不會受到影響：

```php
$flight = Flight::where('number', 'FR 900')->first();

$freshFlight = $flight->fresh();
```

`refresh` 方法會使用資料庫中的最新資料重新填入現有模型。此外，所有已載入的關聯也會一併重新整理：

```php
$flight = Flight::where('number', 'FR 900')->first();

$flight->number = 'FR 456';

$flight->refresh();

$flight->number; // "FR 900"
```

如果您需要在交易中重新整理模型並取得悲觀鎖定，可以使用 `refreshForUpdate` 方法。此方法會使用 `FOR UPDATE` 鎖定重新載入模型：

```php
DB::transaction(function () use ($flight) {
    $flight->refreshForUpdate();

    // Update the locked model...
});
```

<a name="collections"></a>
### 集合

如我們所見，`all` 與 `get` 等 Eloquent 方法會從資料庫擷取多筆記錄。然而，這些方法不會傳回純 PHP 陣列，而是傳回 `Illuminate\Database\Eloquent\Collection` 的實例。

Eloquent 的 `Collection` 類別繼承 Laravel 基礎的 `Illuminate\Support\Collection` 類別，後者提供[各種實用方法](/docs/{{version}}/collections#available-methods)來操作資料集合。例如，`reject` 方法可根據所呼叫閉包的結果，從集合中移除模型：

```php
$flights = Flight::where('destination', 'Paris')->get();

$flights = $flights->reject(function (Flight $flight) {
    return $flight->cancelled;
});
```

除了 Laravel 基礎集合類別提供的方法之外，Eloquent 集合類別還提供[一些額外方法](/docs/{{version}}/eloquent-collections#available-methods)，專門用於操作 Eloquent 模型的集合。

由於 Laravel 的所有集合都實作 PHP 的可迭代介面，您可以像陣列一樣迴圈遍歷集合：

```php
foreach ($flights as $flight) {
    echo $flight->name;
}
```

<a name="chunking-results"></a>
### 將結果分塊處理

如果您嘗試透過 `all` 或 `get` 方法載入數萬筆 Eloquent 記錄，應用程式可能會耗盡記憶體。您可以改用 `chunk` 方法來更有效率地處理大量模型。

`chunk` 方法會擷取一部分 Eloquent 模型，將它們傳遞給閉包進行處理。由於一次只擷取目前的區塊，當處理大量模型時，`chunk` 方法能大幅降低記憶體用量：

```php
use App\Models\Flight;
use Illuminate\Database\Eloquent\Collection;

Flight::chunk(200, function (Collection $flights) {
    foreach ($flights as $flight) {
        // ...
    }
});
```

傳遞給 `chunk` 方法的第一個引數是您希望每「區塊」接收的記錄數。作為第二個引數傳遞的閉包，會針對從資料庫擷取的每個區塊呼叫。每次擷取傳遞給閉包的記錄區塊時，都會執行一次資料庫查詢。

如果您依據某個欄位篩選 `chunk` 方法的結果，而您在迭代結果時也會更新該欄位，則應使用 `chunkById` 方法。在這些情況下使用 `chunk` 方法，可能導致非預期且不一致的結果。在內部，`chunkById` 方法一律會擷取 `id` 欄位大於前一個區塊中最後一個模型的模型：

```php
Flight::where('departed', true)
    ->chunkById(200, function (Collection $flights) {
        $flights->each->update(['departed' => false]);
    }, column: 'id');
```

由於 `chunkById` 與 `lazyById` 方法會為執行中的查詢新增自己的「where」條件，您通常應在閉包內將自己的條件[邏輯分組](/docs/{{version}}/queries#logical-grouping)：

```php
Flight::where(function ($query) {
    $query->where('delayed', true)->orWhere('cancelled', true);
})->chunkById(200, function (Collection $flights) {
    $flights->each->update([
        'departed' => false,
        'cancelled' => true
    ]);
}, column: 'id');
```

<a name="chunking-using-lazy-collections"></a>
### 使用延遲集合分塊處理

`lazy` 方法的運作方式類似[`chunk` 方法](#chunking-results)，因為它在幕後會分塊執行查詢。然而，`lazy` 方法不是直接將每個區塊傳入回呼，而是傳回 Eloquent 模型的扁平 [LazyCollection](/docs/{{version}}/collections#lazy-collections)，讓您以單一資料流的方式操作結果：

```php
use App\Models\Flight;

foreach (Flight::lazy() as $flight) {
    // ...
}
```

如果您依據某個欄位篩選 `lazy` 方法的結果，而您在迭代結果時也會更新該欄位，則應使用 `lazyById` 方法。在內部，`lazyById` 方法一律會擷取 `id` 欄位大於前一個區塊中最後一個模型的模型：

```php
Flight::where('departed', true)
    ->lazyById(200, column: 'id')
    ->each->update(['departed' => false]);
```

您可以使用 `lazyByIdDesc` 方法，依 `id` 的遞減順序篩選結果。

<a name="cursors"></a>
### 游標

與 `lazy` 方法類似，`cursor` 方法可在迭代數萬筆 Eloquent 模型記錄時，大幅減少應用程式的記憶體消耗。

`cursor` 方法只會執行一次資料庫查詢；然而，個別 Eloquent 模型直到實際迭代時才會被填入。因此，迭代游標時記憶體中一次只會保留一個 Eloquent 模型。

> [!WARNING]
> 由於 `cursor` 方法一次只在記憶體中保留一個 Eloquent 模型，因此無法預先載入關聯。如果您需要預先載入關聯，請考慮改用 [`lazy` 方法](#chunking-using-lazy-collections)。

在內部，`cursor` 方法使用 PHP [產生器](https://www.php.net/manual/en/language.generators.overview.php) 來實作此功能：

```php
use App\Models\Flight;

foreach (Flight::where('destination', 'Zurich')->cursor() as $flight) {
    // ...
}
```

`cursor` 會傳回 `Illuminate\Support\LazyCollection` 實例。[延遲集合](/docs/{{version}}/collections#lazy-collections)可讓您使用一般 Laravel 集合中可用的許多方法，同時一次只在記憶體中載入一個模型：

```php
use App\Models\User;

$users = User::cursor()->filter(function (User $user) {
    return $user->id > 500;
});

foreach ($users as $user) {
    echo $user->id;
}
```

雖然 `cursor` 方法比一般查詢使用少得多的記憶體（因為一次只在記憶體中保留一個 Eloquent 模型），但它最終仍會耗盡記憶體。這是[因為 PHP 的 PDO 驅動程式會在內部緩衝區中快取所有原始查詢結果](https://www.php.net/manual/en/mysqlinfo.concepts.buffering.php)。如果您要處理非常大量的 Eloquent 記錄，請考慮改用 [`lazy` 方法](#chunking-using-lazy-collections)。

<a name="advanced-subqueries"></a>
### 進階子查詢

<a name="subquery-selects"></a>
#### 子查詢選取

Eloquent 也提供進階子查詢支援，可讓您在單一查詢中從相關資料表提取資訊。例如，假設我們有一個航班 `destinations` 資料表，以及一個存有前往各目的地航班的 `flights` 資料表。`flights` 資料表包含 `arrived_at` 欄位，表示航班抵達目的地的時間。

使用查詢建構器的 `select` 與 `addSelect` 方法提供的子查詢功能，我們可以用單一查詢選取所有 `destinations`，以及最近抵達該目的地的航班名稱：

```php
use App\Models\Destination;
use App\Models\Flight;

return Destination::addSelect(['last_flight' => Flight::select('name')
    ->whereColumn('destination_id', 'destinations.id')
    ->orderByDesc('arrived_at')
    ->limit(1)
])->get();
```

<a name="subquery-ordering"></a>
#### 子查詢排序

此外，查詢建構器的 `orderBy` 函式支援子查詢。延續我們的航班範例，我們可以使用此功能，依據最後一班航班抵達各目的地的時間來排序所有目的地。同樣地，這可以在執行單一資料庫查詢時完成：

```php
return Destination::orderByDesc(
    Flight::select('arrived_at')
        ->whereColumn('destination_id', 'destinations.id')
        ->orderByDesc('arrived_at')
        ->limit(1)
)->get();
```

<a name="retrieving-single-models"></a>
## 擷取單一模型 / 彙總

除了擷取符合給定查詢的所有記錄外，您還可以使用 `find`、`first` 或 `firstWhere` 方法擷取單一記錄。這些方法不會傳回模型集合，而是傳回單一模型執行個體：

```php
use App\Models\Flight;

// Retrieve a model by its primary key...
$flight = Flight::find(1);

// Retrieve the first model matching the query constraints...
$flight = Flight::where('active', 1)->first();

// Alternative to retrieving the first model matching the query constraints...
$flight = Flight::firstWhere('active', 1);
```

有時您可能希望在找不到結果時執行其他動作。`findOr` 與 `firstOr` 方法會傳回單一模型實例，或者若找不到結果，則執行給定的閉包。閉包傳回的值將被視為該方法的結果：

```php
$flight = Flight::findOr(1, function () {
    // ...
});

$flight = Flight::where('legs', '>', 3)->firstOr(function () {
    // ...
});
```

<a name="retrieving-single-column-values"></a>
#### 擷取單一欄位值

如果您不需要整個模型，可以使用 `value` 方法，從符合查詢的第一個模型中擷取單一欄位的值。如果找不到符合的模型，則傳回 `null`：

```php
$name = Flight::where('active', 1)->value('name');
```

`valueOrFail` 方法的行為與 `value` 類似；然而，若找不到結果，將會擲出 `Illuminate\Database\Eloquent\ModelNotFoundException`：

```php
$name = Flight::where('active', 1)->valueOrFail('name');
```

`soleValue` 方法只在恰好有一個模型符合查詢時擷取該欄位的值。如果找不到結果，將會擲出 `Illuminate\Database\Eloquent\ModelNotFoundException`。如果有多個模型符合，則會擲出 `Illuminate\Database\MultipleRecordsFoundException`：

```php
$name = Flight::where('number', 'FR 900')->soleValue('name');
```

<a name="not-found-exceptions"></a>
#### 找不到例外

有時您可能希望在找不到模型時擲出例外。這在路由或控制器中特別有用。`findOrFail` 與 `firstOrFail` 方法會擷取查詢的第一個結果；然而，若找不到結果，將會擲出 `Illuminate\Database\Eloquent\ModelNotFoundException`：

```php
$flight = Flight::findOrFail(1);

$flight = Flight::where('legs', '>', 3)->firstOrFail();
```

如果未攔截 `ModelNotFoundException`，系統會自動傳回 404 HTTP 回應給用戶端：

```php
use App\Models\Flight;

Route::get('/api/flights/{id}', function (string $id) {
    return Flight::findOrFail($id);
});
```

<a name="retrieving-or-creating-models"></a>
### 擷取或建立模型

`firstOrCreate` 方法會嘗試使用給定的欄位 / 值配對尋找資料庫記錄。如果資料庫中找不到該模型，將會插入一筆記錄，其屬性為第一個陣列引數與選用的第二個陣列引數合併的結果。

`firstOrNew` 方法與 `firstOrCreate` 類似，會嘗試在資料庫中尋找符合給定屬性的記錄。然而，若找不到模型，則會傳回新的模型實例。請注意，`firstOrNew` 傳回的模型尚未保存到資料庫。您需要手動呼叫 `save` 方法來保存它：

```php
use App\Models\Flight;

// Retrieve flight by name or create it if it doesn't exist...
$flight = Flight::firstOrCreate([
    'name' => 'London to Paris'
]);

// Retrieve flight by name or create it with the name, delayed, and arrival_time attributes...
$flight = Flight::firstOrCreate(
    ['name' => 'London to Paris'],
    ['delayed' => 1, 'arrival_time' => '11:30']
);

// Retrieve flight by name or instantiate a new Flight instance...
$flight = Flight::firstOrNew([
    'name' => 'London to Paris'
]);

// Retrieve flight by name or instantiate with the name, delayed, and arrival_time attributes...
$flight = Flight::firstOrNew(
    ['name' => 'Tokyo to Sydney'],
    ['delayed' => 1, 'arrival_time' => '11:30']
);
```

<a name="retrieving-aggregates"></a>
### 擷取彙總

與 Eloquent 模型互動時，您還可以使用 Laravel [查詢建構器](/docs/{{version}}/queries)提供的 `count`、`sum`、`max` 與其他[彙總方法](/docs/{{version}}/queries#aggregates)。如您所預期，這些方法會傳回純量值，而不是 Eloquent 模型實例：

```php
$count = Flight::where('active', 1)->count();

$max = Flight::where('active', 1)->max('price');
```

<a name="inserting-and-updating-models"></a>
## 插入與更新模型

<a name="inserts"></a>
### 插入

當然，使用 Eloquent 時，我們不只需要從資料庫擷取模型，還需要插入新記錄。幸運的是，Eloquent 讓這件事變得很簡單。若要將新記錄插入資料庫，您應建立新的模型執行個體並在模型上設定屬性。然後，呼叫模型執行個體上的 `save` 方法：

```php
<?php

namespace App\Http\Controllers;

use App\Models\Flight;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class FlightController extends Controller
{
    /**
     * Store a new flight in the database.
     */
    public function store(Request $request): RedirectResponse
    {
        // Validate the request...

        $flight = new Flight;

        $flight->name = $request->name;

        $flight->save();

        return redirect('/flights');
    }
}
```

在此範例中，我們將傳入 HTTP 請求中的 `name` 欄位指派給 `App\Models\Flight` 模型實例的 `name` 屬性。當我們呼叫 `save` 方法時，將會在資料庫中插入一筆記錄。呼叫 `save` 方法時，模型的 `created_at` 與 `updated_at` 時間戳記會自動設定，因此不需要手動設定它們。

如果您希望在資料庫交易中儲存模型，可以使用 `saveOrFail` 方法。如果在儲存期間擲出例外，交易將會自動回溯：

```php
$flight->saveOrFail();
```

或者，您可以使用 `create` 方法，以單一 PHP 陳述式「儲存」新模型。`create` 方法會將插入的模型實例傳回給您：

```php
use App\Models\Flight;

$flight = Flight::create([
    'name' => 'London to Paris',
]);
```

然而，在使用 `create` 方法之前，您需要在模型類別上指定 `Fillable` 或 `Guarded` 屬性。這些屬性是必要的，因為所有 Eloquent 模型預設都會受到保護，以防範大量指派漏洞。如要進一步瞭解大量指派，請參閱[大量指派文件](#mass-assignment)。

<a name="updates"></a>
### 更新

`save` 方法也可用於更新資料庫中已存在的模型。若要更新模型，您應擷取它並設定任何想更新的屬性。然後，您應呼叫模型的 `save` 方法。同樣地，`updated_at` 時間戳記會自動更新，因此不需要手動設定其值：

```php
use App\Models\Flight;

$flight = Flight::find(1);

$flight->name = 'Paris to London';

$flight->save();
```

如果您希望在資料庫交易中更新模型，可以使用 `updateOrFail` 方法。如果在更新期間擲出例外，交易將會自動回溯：

```php
$flight->updateOrFail(['name' => 'Paris to London']);
```

有時您可能需要更新現有模型，或者若找不到符合的模型則建立新模型。與 `firstOrCreate` 方法一樣，`updateOrCreate` 方法會保存模型，因此不需要手動呼叫 `save` 方法。

在下列範例中，如果有一筆航班的 `departure` 地點為 `Oakland`，且 `destination` 地點為 `San Diego`，則其 `price` 與 `discounted` 欄位將會被更新。如果沒有這樣的航班，則會建立一筆新航班，其屬性為第一個引數陣列與第二個引數陣列合併的結果：

```php
$flight = Flight::updateOrCreate(
    ['departure' => 'Oakland', 'destination' => 'San Diego'],
    ['price' => 99, 'discounted' => 1]
);
```

使用 `firstOrCreate` 或 `updateOrCreate` 等方法時，您可能不知道是建立了新模型，還是更新了現有模型。`wasRecentlyCreated` 屬性會指出模型是否在其目前生命週期中建立：

```php
$flight = Flight::updateOrCreate(
    // ...
);

if ($flight->wasRecentlyCreated) {
    // New flight record was inserted...
}
```

<a name="mass-updates"></a>
#### 大量更新

更新也可以針對符合給定查詢的模型執行。在此範例中，所有 `active` 且 `destination` 為 `San Diego` 的航班將被標記為延誤：

```php
Flight::where('active', 1)
    ->where('destination', 'San Diego')
    ->update(['delayed' => 1]);
```

`update` 方法期望一個由欄位與值配對組成的陣列，代表應更新的欄位。`update` 方法會傳回受影響的資料列數。

> [!WARNING]
> 透過 Eloquent 發出大量更新時，不會為被更新的模型觸發 `saving`、`saved`、`updating` 與 `updated` 模型事件。這是因為發出大量更新時，模型從未被實際擷取。

<a name="examining-attribute-changes"></a>
#### 檢查屬性變更

Eloquent 提供 `isDirty`、`isClean` 與 `wasChanged` 方法，用來檢查模型的內部狀態，並判斷其屬性自模型最初擷取以來有何變更。

`isDirty` 方法會判斷模型的任何屬性自擷取以來是否已變更。您可以將特定屬性名稱或屬性陣列傳遞給 `isDirty` 方法，以判斷是否有任何屬性「已變更」。`isClean` 方法會判斷屬性自模型擷取以來是否維持不變。此方法也接受選用的屬性引數：

```php
use App\Models\User;

$user = User::create([
    'first_name' => 'Taylor',
    'last_name' => 'Otwell',
    'title' => 'Developer',
]);

$user->title = 'Painter';

$user->isDirty(); // true
$user->isDirty('title'); // true
$user->isDirty('first_name'); // false
$user->isDirty(['first_name', 'title']); // true

$user->isClean(); // false
$user->isClean('title'); // false
$user->isClean('first_name'); // true
$user->isClean(['first_name', 'title']); // false

$user->save();

$user->isDirty(); // false
$user->isClean(); // true
```

`wasChanged` 方法會判斷在目前請求週期內最後一次儲存模型時，是否有任何屬性被變更。如有需要，您可以傳遞屬性名稱，查看特定屬性是否被變更：

```php
$user = User::create([
    'first_name' => 'Taylor',
    'last_name' => 'Otwell',
    'title' => 'Developer',
]);

$user->title = 'Painter';

$user->save();

$user->wasChanged(); // true
$user->wasChanged('title'); // true
$user->wasChanged(['title', 'slug']); // true
$user->wasChanged('first_name'); // false
$user->wasChanged(['first_name', 'title']); // true
```

`getOriginal` 方法會傳回一個包含模型原始屬性的陣列，不受模型擷取以來任何變更的影響。如有需要，您可以傳遞特定屬性名稱，以取得特定屬性的原始值：

```php
$user = User::find(1);

$user->name; // John
$user->email; // john@example.com

$user->name = 'Jack';
$user->name; // Jack

$user->getOriginal('name'); // John
$user->getOriginal(); // Array of original attributes...
```

`getChanges` 方法會傳回一個包含最後一次儲存模型時所變更屬性的陣列，而 `getPrevious` 方法則會傳回一個包含模型最後一次儲存前原始屬性值的陣列：

```php
$user = User::find(1);

$user->name; // John
$user->email; // john@example.com

$user->update([
    'name' => 'Jack',
    'email' => 'jack@example.com',
]);

$user->getChanges();

/*
    [
        'name' => 'Jack',
        'email' => 'jack@example.com',
    ]
*/

$user->getPrevious();

/*
    [
        'name' => 'John',
        'email' => 'john@example.com',
    ]
*/
```

<a name="mass-assignment"></a>
### 大量指派

您可以使用 `create` 方法，以單一 PHP 陳述式「儲存」新模型。此方法會將插入的模型實例傳回給您：

```php
use App\Models\Flight;

$flight = Flight::create([
    'name' => 'London to Paris',
]);
```

然而，在使用 `create` 方法之前，您需要在模型類別上指定 `Fillable` 或 `Guarded` 屬性。這些屬性是必要的，因為所有 Eloquent 模型預設都會受到保護，以防範大量指派漏洞。

當使用者傳入非預期的 HTTP 請求欄位，而該欄位變更了您資料庫中未預期的欄位時，就會發生大量指派漏洞。例如，惡意使用者可能透過 HTTP 請求傳送 `is_admin` 參數，該參數接著被傳遞到模型的 `create` 方法，讓使用者得以將自己升級為管理員。

因此，首先您應該定義哪些模型屬性要設為可大量指派。您可以使用模型上的 `Fillable` 屬性來完成。例如，讓我們將 `Flight` 模型的 `name` 屬性設為可大量指派：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Model;

#[Fillable(['name'])]
class Flight extends Model
{
    // ...
}
```

指定哪些屬性可大量指派後，您可以使用 `create` 方法在資料庫中插入新記錄。`create` 方法會傳回新建立的模型實例：

```php
$flight = Flight::create(['name' => 'London to Paris']);
```

如果您已經有模型實例，可以使用 `fill` 方法，以屬性陣列填入它：

```php
$flight->fill(['name' => 'Amsterdam to Frankfurt']);
```

<a name="mass-assignment-json-columns"></a>
#### 大量指派與 JSON 欄位

指派 JSON 欄位時，每個欄位可大量指派的鍵必須在模型的 `Fillable` 屬性中指定。基於安全考量，Laravel 不支援在使用 `Guarded` 屬性時更新巢狀 JSON 屬性：

```php
use Illuminate\Database\Eloquent\Attributes\Fillable;

#[Fillable(['options->enabled'])]
class Flight extends Model
{
    // ...
}
```

<a name="allowing-mass-assignment"></a>
#### 允許大量指派

如果您想讓所有屬性都可大量指派，可以在模型上使用 `Unguarded` 屬性。如果您選擇不保護模型，應特別小心，務必手動精心建構傳遞給 Eloquent 的 `fill`、`create` 與 `update` 方法的陣列：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Unguarded;
use Illuminate\Database\Eloquent\Model;

#[Unguarded]
class Flight extends Model
{
    // ...
}
```

<a name="mass-assignment-exceptions"></a>
#### 大量指派例外

依照預設，執行大量指派操作時，未包含在 `Fillable` 屬性中的屬性會被靜默捨棄。在正式環境中，這是預期的行為；然而，在本機開發期間，這可能會讓您感到困惑，不清楚為何模型變更沒有生效。

如果您願意，可以呼叫 `preventSilentlyDiscardingAttributes` 方法，指示 Laravel 在嘗試填入不可填入的屬性時擲出例外。通常，此方法應在應用程式 `AppServiceProvider` 類別的 `boot` 方法中呼叫：

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Model::preventSilentlyDiscardingAttributes($this->app->isLocal());
}
```

<a name="upserts"></a>
### Upsert（更新或插入）

Eloquent 的 `upsert` 方法可用於以單一原子操作更新或建立記錄。此方法的第一個引數包含要插入或更新的值，而第二個引數列出在關聯資料表中唯一識別記錄的欄位。此方法的第三個引數也是最後一個引數，是如果資料庫中已有符合的記錄時應更新的欄位陣列。如果模型啟用了時間戳記，`upsert` 方法會自動設定 `created_at` 與 `updated_at` 時間戳記：

```php
Flight::upsert([
    ['departure' => 'Oakland', 'destination' => 'San Diego', 'price' => 99],
    ['departure' => 'Chicago', 'destination' => 'New York', 'price' => 150]
], uniqueBy: ['departure', 'destination'], update: ['price']);
```

> [!WARNING]
> 除了 SQL Server 之外，所有資料庫都要求 `upsert` 方法第二個引數中的欄位具有「primary」或「unique」索引。此外，MariaDB 與 MySQL 資料庫驅動程式會忽略 `upsert` 方法的第二個引數，並一律使用資料表的「primary」與「unique」索引來偵測現有記錄。

<a name="deleting-models"></a>
## 刪除模型

若要刪除模型，您可以呼叫模型實例上的 `delete` 方法：

```php
use App\Models\Flight;

$flight = Flight::find(1);

$flight->delete();
```

如果您希望在資料庫交易中刪除模型，可以使用 `deleteOrFail` 方法。如果在刪除期間擲出例外，交易將會自動回溯：

```php
$flight->deleteOrFail();
```

<a name="deleting-an-existing-model-by-its-primary-key"></a>
#### 依主鍵刪除現有模型

在上述範例中，我們在呼叫 `delete` 方法之前先從資料庫擷取模型。然而，如果您知道模型的主鍵，可以呼叫 `destroy` 方法直接刪除模型，而不必明確擷取它。除了接受單一主鍵之外，`destroy` 方法也接受多個主鍵、主鍵陣列或主鍵的[集合](/docs/{{version}}/collections)：

```php
Flight::destroy(1);

Flight::destroy(1, 2, 3);

Flight::destroy([1, 2, 3]);

Flight::destroy(collect([1, 2, 3]));
```

如果您使用[軟刪除模型](#soft-deleting)，可以透過 `forceDestroy` 方法永久刪除模型：

```php
Flight::forceDestroy(1);
```

> [!NOTE]
> `destroy` 方法會個別載入每個模型並呼叫 `delete` 方法，以便為每個模型正確派送 `deleting` 與 `deleted` 事件。

<a name="deleting-models-using-queries"></a>
#### 使用查詢刪除模型

當然，您可以建構 Eloquent 查詢來刪除所有符合查詢條件的模型。在此範例中，我們將刪除所有標記為非使用中的航班。與大量更新一樣，大量刪除不會為被刪除的模型派送模型事件：

```php
$deleted = Flight::where('active', 0)->delete();
```

若要刪除資料表中的所有模型，您應執行一個不新增任何條件的查詢：

```php
$deleted = Flight::query()->delete();
```

> [!WARNING]
> 透過 Eloquent 執行大量刪除陳述式時，不會為被刪除的模型派送 `deleting` 與 `deleted` 模型事件。這是因為執行刪除陳述式時，模型從未被實際擷取。

<a name="soft-deleting"></a>
### 軟刪除

除了實際從資料庫移除記錄之外，Eloquent 也可以「軟刪除」模型。當模型被軟刪除時，它們不會真正從資料庫移除。而是會在模型上設定 `deleted_at` 屬性，表示模型被「刪除」的日期與時間。若要為模型啟用軟刪除，請將 `Illuminate\Database\Eloquent\SoftDeletes` trait 新增至模型：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Flight extends Model
{
    use SoftDeletes;
}
```

> [!NOTE]
> `SoftDeletes` trait 會自動為您將 `deleted_at` 屬性轉型為 `DateTime` / `Carbon` 實例。

您也應該將 `deleted_at` 欄位新增至資料表。Laravel [結構描述建構器](/docs/{{version}}/migrations)包含一個輔助方法來建立此欄位：

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('flights', function (Blueprint $table) {
    $table->softDeletes();
});

Schema::table('flights', function (Blueprint $table) {
    $table->dropSoftDeletes();
});
```

現在，當您呼叫模型上的 `delete` 方法時，`deleted_at` 欄位會設定為目前的日期與時間。然而，模型的資料庫記錄會留在資料表中。查詢使用軟刪除的模型時，軟刪除的模型會自動從所有查詢結果中排除。

若要判斷指定模型實例是否已被軟刪除，可以使用 `trashed` 方法：

```php
if ($flight->trashed()) {
    // ...
}
```

<a name="restoring-soft-deleted-models"></a>
#### 還原軟刪除的模型

有時您可能希望「取消刪除」軟刪除的模型。若要還原軟刪除的模型，您可以呼叫模型實例上的 `restore` 方法。`restore` 方法會將模型的 `deleted_at` 欄位設為 `null`：

```php
$flight->restore();
```

您也可以在查詢中使用 `restore` 方法來還原多個模型。同樣地，與其他「大量」操作一樣，這不會為被還原的模型派送任何模型事件：

```php
Flight::withTrashed()
    ->where('airline_id', 1)
    ->restore();
```

在建構[關聯](/docs/{{version}}/eloquent-relationships)查詢時，也可以使用 `restore` 方法：

```php
$flight->history()->restore();
```

<a name="permanently-deleting-models"></a>
#### 永久刪除模型

有時您可能需要真正從資料庫移除模型。您可以使用 `forceDelete` 方法，從資料表中永久移除軟刪除的模型：

```php
$flight->forceDelete();
```

建構 Eloquent 關聯查詢時，也可以使用 `forceDelete` 方法：

```php
$flight->history()->forceDelete();
```

<a name="querying-soft-deleted-models"></a>
### 查詢軟刪除的模型

<a name="including-soft-deleted-models"></a>
#### 包含軟刪除的模型

如前所述，軟刪除的模型會自動從查詢結果中排除。然而，您可以呼叫查詢上的 `withTrashed` 方法，強制將軟刪除的模型包含在查詢結果中：

```php
use App\Models\Flight;

$flights = Flight::withTrashed()
    ->where('account_id', 1)
    ->get();
```

`withTrashed` 方法也可在建構[關聯](/docs/{{version}}/eloquent-relationships)查詢時呼叫：

```php
$flight->history()->withTrashed()->get();
```

<a name="retrieving-only-soft-deleted-models"></a>
#### 只擷取軟刪除的模型

`onlyTrashed` 方法會**只**擷取軟刪除的模型：

```php
$flights = Flight::onlyTrashed()
    ->where('airline_id', 1)
    ->get();
```

<a name="pruning-models"></a>
## 修剪模型

有時您可能希望定期刪除不再需要的模型。若要達成此目的，您可以將 `Illuminate\Database\Eloquent\Prunable` 或 `Illuminate\Database\Eloquent\MassPrunable` trait 新增至想定期修剪的模型。將其中一個 trait 新增至模型後，實作一個 `prunable` 方法，傳回可解析出不再需要模型的 Eloquent 查詢建構器：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Prunable;

class Flight extends Model
{
    use Prunable;

    /**
     * Get the prunable model query.
     */
    public function prunable(): Builder
    {
        return static::where('created_at', '<=', now()->minus(months: 1));
    }
}
```

將模型標記為 `Prunable` 時，您也可以在模型上定義 `pruning` 方法。此方法會在模型被刪除前呼叫。此方法有助於在模型從資料庫永久移除之前，刪除與模型關聯的任何其他資源，例如已儲存的檔案：

```php
/**
 * Prepare the model for pruning.
 */
protected function pruning(): void
{
    // ...
}
```

設定可修剪模型後，您應在應用程式的 `routes/console.php` 檔案中排程 `model:prune` Artisan 指令。您可以自由選擇此指令應執行的適當間隔：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('model:prune')->daily();
```

在幕後，`model:prune` 指令會自動偵測應用程式 `app/Models` 目錄中的「Prunable」模型。如果您的模型位於其他位置，可以使用 `--model` 選項指定模型類別名稱：

```php
Schedule::command('model:prune', [
    '--model' => [Address::class, Flight::class],
])->daily();
```

如果您希望在修剪所有其他偵測到的模型時排除某些模型，可以使用 `--except` 選項：

```php
Schedule::command('model:prune', [
    '--except' => [Address::class, Flight::class],
])->daily();
```

您可以執行帶有 `--pretend` 選項的 `model:prune` 指令來測試您的 `prunable` 查詢。模擬執行時，`model:prune` 指令只會報告如果指令實際執行會修剪多少筆記錄：

```shell
php artisan model:prune --pretend
```

> [!WARNING]
> 軟刪除的模型若符合可修剪查詢，將會被永久刪除（`forceDelete`）。

<a name="mass-pruning"></a>
#### 大量修剪

當模型標記了 `Illuminate\Database\Eloquent\MassPrunable` trait 時，會使用大量刪除查詢從資料庫刪除模型。因此，不會呼叫 `pruning` 方法，也不會派送 `deleting` 與 `deleted` 模型事件。這是因為模型在刪除前從未被實際擷取，因此讓修剪程序更有效率：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\MassPrunable;

class Flight extends Model
{
    use MassPrunable;

    /**
     * Get the prunable model query.
     */
    public function prunable(): Builder
    {
        return static::where('created_at', '<=', now()->minus(months: 1));
    }
}
```

<a name="replicating-models"></a>
## 複製模型

您可以使用 `replicate` 方法，建立現有模型執行個體的未儲存副本。當您的模型執行個體共用許多相同屬性時，此方法特別有用：

```php
use App\Models\Address;

$shipping = Address::create([
    'type' => 'shipping',
    'line_1' => '123 Example Street',
    'city' => 'Victorville',
    'state' => 'CA',
    'postcode' => '90001',
]);

$billing = $shipping->replicate()->fill([
    'type' => 'billing'
]);

$billing->save();
```

若要排除一個或多個屬性被複製到新模型，您可以將陣列傳遞給 `replicate` 方法：

```php
$flight = Flight::create([
    'destination' => 'LAX',
    'origin' => 'LHR',
    'last_flown' => '2020-03-04 11:00:00',
    'last_pilot_id' => 747,
]);

$flight = $flight->replicate([
    'last_flown',
    'last_pilot_id'
]);
```

<a name="query-scopes"></a>
## 查詢範圍

<a name="global-scopes"></a>
### 全域範圍

全域範圍可讓您為指定模型的所有查詢新增條件。Laravel 本身的[軟刪除](#soft-deleting)功能就是利用全域範圍，只從資料庫擷取「未刪除」的模型。撰寫自己的全域範圍，可以提供方便、簡單的方式，確保指定模型的每個查詢都會套用特定條件。

<a name="generating-scopes"></a>
#### 產生範圍

若要產生新的全域範圍，您可以呼叫 `make:scope` Artisan 指令，它會將產生的範圍放在應用程式的 `app/Models/Scopes` 目錄中：

```shell
php artisan make:scope AncientScope
```

<a name="writing-global-scopes"></a>
#### 撰寫全域範圍

撰寫全域範圍很簡單。首先，使用 `make:scope` 指令產生一個實作 `Illuminate\Database\Eloquent\Scope` 介面的類別。`Scope` 介面要求您實作一個方法：`apply`。`apply` 方法可視需要為查詢新增 `where` 條件或其他類型的子句：

```php
<?php

namespace App\Models\Scopes;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Scope;

class AncientScope implements Scope
{
    /**
     * Apply the scope to a given Eloquent query builder.
     */
    public function apply(Builder $builder, Model $model): void
    {
        $builder->where('created_at', '<', now()->minus(years: 2000));
    }
}
```

> [!NOTE]
> 如果您的全域範圍要將欄位新增至查詢的 select 子句，您應使用 `addSelect` 方法而非 `select`。這可以避免意外取代查詢現有的 select 子句。

<a name="applying-global-scopes"></a>
#### 套用全域範圍

若要為模型指派全域範圍，您只需在模型上放置 `ScopedBy` 屬性：

```php
<?php

namespace App\Models;

use App\Models\Scopes\AncientScope;
use Illuminate\Database\Eloquent\Attributes\ScopedBy;

#[ScopedBy([AncientScope::class])]
class User extends Model
{
    //
}
```

或者，您可以覆寫模型的 `booted` 方法並呼叫模型的 `addGlobalScope` 方法，手動註冊全域範圍。`addGlobalScope` 方法接受您的範圍執行個體作為其唯一引數：

```php
<?php

namespace App\Models;

use App\Models\Scopes\AncientScope;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * The "booted" method of the model.
     */
    protected static function booted(): void
    {
        static::addGlobalScope(new AncientScope);
    }
}
```

將上述範例中的範圍新增至 `App\Models\User` 模型後，呼叫 `User::all()` 方法將會執行下列 SQL 查詢：

```sql
select * from `users` where `created_at` < 0021-02-18 00:00:00
```

<a name="anonymous-global-scopes"></a>
#### 匿名全域範圍

Eloquent 也允許您使用閉包定義全域範圍，這對於不需要專屬類別的簡單範圍特別有用。使用閉包定義全域範圍時，您應在 `addGlobalScope` 方法的第一個引數提供您自行選擇的範圍名稱：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * The "booted" method of the model.
     */
    protected static function booted(): void
    {
        static::addGlobalScope('ancient', function (Builder $builder) {
            $builder->where('created_at', '<', now()->minus(years: 2000));
        });
    }
}
```

<a name="removing-global-scopes"></a>
#### 移除全域範圍

如果您想移除給定查詢的全域範圍，可以使用 `withoutGlobalScope` 方法。此方法接受全域範圍的類別名稱作為其唯一引數：

```php
User::withoutGlobalScope(AncientScope::class)->get();
```

或者，如果您使用閉包定義全域範圍，則應傳遞您指派給該全域範圍的字串名稱：

```php
User::withoutGlobalScope('ancient')->get();
```

如果您想移除查詢的多個甚至全部全域範圍，可以使用 `withoutGlobalScopes` 與 `withoutGlobalScopesExcept` 方法：

```php
// Remove all of the global scopes...
User::withoutGlobalScopes()->get();

// Remove some of the global scopes...
User::withoutGlobalScopes([
    FirstScope::class, SecondScope::class
])->get();

// Remove all global scopes except the given ones...
User::withoutGlobalScopesExcept([
    SecondScope::class,
])->get();
```

<a name="local-scopes"></a>
### 本地範圍

本地範圍可讓您定義常見的查詢條件集合，方便在整個應用程式中重複使用。例如，您可能需要經常擷取所有被視為「熱門」的使用者。若要定義範圍，請在 Eloquent 方法上新增 `Scope` 屬性。

範圍應一律傳回相同的查詢建構器執行個體或 `void`：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Scope a query to only include popular users.
     */
    #[Scope]
    protected function popular(Builder $query): void
    {
        $query->where('votes', '>', 100);
    }

    /**
     * Scope a query to only include active users.
     */
    #[Scope]
    protected function active(Builder $query): void
    {
        $query->where('active', 1);
    }
}
```

<a name="utilizing-a-local-scope"></a>
#### 使用本地範圍

定義範圍後，您可以在查詢模型時呼叫範圍方法。您甚至可以將對各種範圍的呼叫串接起來：

```php
use App\Models\User;

$users = User::popular()->active()->orderBy('created_at')->get();
```

透過 `or` 查詢運算子合併多個 Eloquent 模型範圍時，可能需要使用閉包才能達成正確的[邏輯分組](/docs/{{version}}/queries#logical-grouping)：

```php
$users = User::popular()->orWhere(function (Builder $query) {
    $query->active();
})->get();
```

然而，由於這可能很繁瑣，Laravel 提供一個「高階」`orWhere` 方法，讓您能流暢地串接範圍，而無需使用閉包：

```php
$users = User::popular()->orWhere->active()->get();
```

<a name="dynamic-scopes"></a>
#### 動態範圍

有時您可能希望定義接受參數的範圍。首先，只需將額外參數新增至範圍方法的簽章。範圍參數應定義在 `$query` 參數之後：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Scope a query to only include users of a given type.
     */
    #[Scope]
    protected function ofType(Builder $query, string $type): void
    {
        $query->where('type', $type);
    }
}
```

將預期引數新增至範圍方法的簽章後，您可以在呼叫範圍時傳遞這些引數：

```php
$users = User::ofType('admin')->get();
```

帶有屬性的範圍方法應為 `protected`。從模型類別內部呼叫帶有屬性的範圍時，請透過查詢建構器實例呼叫該範圍，例如 `static::query()->ofType('admin')`，以確保呼叫會經過 Eloquent 的範圍處理程序。

<a name="pending-attributes"></a>
### 待定屬性

如果您想使用範圍來建立具有與範圍限制所用屬性相同之屬性的模型，可以在建構範圍查詢時使用 `withAttributes` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    /**
     * Scope the query to only include drafts.
     */
    #[Scope]
    protected function draft(Builder $query): void
    {
        $query->withAttributes([
            'hidden' => true,
        ]);
    }
}
```

`withAttributes` 方法會使用給定屬性為查詢新增 `where` 條件，也會將給定屬性新增至透過該範圍建立的任何模型：

```php
$draft = Post::draft()->create(['title' => 'In Progress']);

$draft->hidden; // true
```

若要指示 `withAttributes` 方法不要為查詢新增 `where` 條件，您可以將 `asConditions` 引數設為 `false`：

```php
$query->withAttributes([
    'hidden' => true,
], asConditions: false);
```

<a name="after-query-callbacks"></a>
### 查詢後回呼

`afterQuery` 方法可讓您註冊一個閉包，該閉包會在查詢執行完成後被呼叫，並接收查詢的結果。這在[本地範圍](#local-scopes)中特別有用，因為它可讓範圍修改其擷取的模型：

```php
#[Scope]
protected function matching(Builder $query, string $term): void
{
    // Add a blog post excerpt property on each Post in the resulting collection...
    $query->whereFullText('body', $term)->afterQuery(function (Collection $posts) use ($term) {
        $posts->each(fn (Post $post) => $post->excerpt = Str::excerpt($post->body, $term));
    });
}
```

<a name="comparing-models"></a>
## 比較模型

有時您可能需要判斷兩個模型是否「相同」。`is` 與 `isNot` 方法可用於快速驗證兩個模型是否具有相同的主鍵、資料表與資料庫連線：

```php
if ($post->is($anotherPost)) {
    // ...
}

if ($post->isNot($anotherPost)) {
    // ...
}
```

使用 `belongsTo`、`hasOne`、`morphTo` 與 `morphOne` [關聯](/docs/{{version}}/eloquent-relationships)時，也可以使用 `is` 與 `isNot` 方法。當您想比較關聯模型而不發出查詢來擷取該模型時，此方法特別有幫助：

```php
if ($post->author()->is($user)) {
    // ...
}
```

<a name="events"></a>
## 事件

> [!NOTE]
> 想將 Eloquent 事件直接廣播到用戶端應用程式嗎？請參閱 Laravel 的[模型事件廣播](/docs/{{version}}/broadcasting#model-broadcasting)。

Eloquent 模型會派送數個事件，讓您可以掛接至模型生命週期中的下列時刻：`retrieved`、`creating`、`created`、`updating`、`updated`、`saving`、`saved`、`deleting`、`deleted`、`trashed`、`forceDeleting`、`forceDeleted`、`restoring`、`restored` 與 `replicating`。

當從資料庫擷取現有模型時，會派送 `retrieved` 事件。當新模型第一次儲存時，會派送 `creating` 與 `created` 事件。當現有模型被修改並呼叫 `save` 方法時，會派送 `updating` / `updated` 事件。當模型被建立或更新時——即使模型的屬性未被變更——會派送 `saving` / `saved` 事件。以 `-ing` 結尾的事件名稱會在模型的任何變更被保存前派送，而以 `-ed` 結尾的事件則會在模型的變更被保存後派送。

若要開始監聽模型事件，請在 Eloquent 模型上定義 `$dispatchesEvents` 屬性。此屬性會將 Eloquent 模型生命週期的各個時點對應到您自己的[事件類別](/docs/{{version}}/events)。每個模型事件類別都應在其建構函式中接收受影響模型的實例：

```php
<?php

namespace App\Models;

use App\Events\UserDeleted;
use App\Events\UserSaved;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * The event map for the model.
     *
     * @var array<string, string>
     */
    protected $dispatchesEvents = [
        'saved' => UserSaved::class,
        'deleted' => UserDeleted::class,
    ];
}
```

定義並對應 Eloquent 事件後，您可以使用[事件監聽器](/docs/{{version}}/events#defining-listeners)來處理這些事件。

> [!WARNING]
> 透過 Eloquent 發出大量更新或刪除查詢時，不會為受影響的模型派送 `saved`、`updated`、`deleting` 與 `deleted` 模型事件。這是因為執行大量更新或刪除時，模型從未被實際擷取。

<a name="events-using-closures"></a>
### 使用閉包

您可以不使用自訂事件類別，改為註冊會在各種模型事件派送時執行的閉包。通常，您應在模型的 `booted` 方法中註冊這些閉包：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * The "booted" method of the model.
     */
    protected static function booted(): void
    {
        static::created(function (User $user) {
            // ...
        });
    }
}
```

如有需要，您可以在註冊模型事件時使用[可排入佇列的匿名事件監聽器](/docs/{{version}}/events#queueable-anonymous-event-listeners)。這會指示 Laravel 使用應用程式的[佇列](/docs/{{version}}/queues)在背景執行模型事件監聽器：

```php
use function Illuminate\Events\queueable;

static::created(queueable(function (User $user) {
    // ...
}));
```

<a name="observers"></a>
### 觀察器

<a name="defining-observers"></a>
#### 定義觀察器

如果您要監聽指定模型的許多事件，可以使用觀察器將所有監聽器群組到單一類別中。觀察器類別具有反映您想監聽之 Eloquent 事件的方法名稱。這些方法各自接收受影響的模型作為其唯一引數。`make:observer` Artisan 指令是建立新觀察器類別最簡單的方式：

```shell
php artisan make:observer UserObserver --model=User
```

此指令會將新觀察器放在您的 `app/Observers` 目錄中。如果此目錄不存在，Artisan 會為您建立它。您的新觀察器會如下所示：

```php
<?php

namespace App\Observers;

use App\Models\User;

class UserObserver
{
    /**
     * Handle the User "created" event.
     */
    public function created(User $user): void
    {
        // ...
    }

    /**
     * Handle the User "updated" event.
     */
    public function updated(User $user): void
    {
        // ...
    }

    /**
     * Handle the User "deleted" event.
     */
    public function deleted(User $user): void
    {
        // ...
    }

    /**
     * Handle the User "restored" event.
     */
    public function restored(User $user): void
    {
        // ...
    }

    /**
     * Handle the User "forceDeleted" event.
     */
    public function forceDeleted(User $user): void
    {
        // ...
    }
}
```

若要註冊觀察器，您可以在對應的模型上放置 `ObservedBy` 屬性：

```php
use App\Observers\UserObserver;
use Illuminate\Database\Eloquent\Attributes\ObservedBy;

#[ObservedBy([UserObserver::class])]
class User extends Authenticatable
{
    //
}
```

或者，您可以呼叫想觀察之模型上的 `observe` 方法，手動註冊觀察器。您可以在應用程式 `AppServiceProvider` 類別的 `boot` 方法中註冊觀察器：

```php
use App\Models\User;
use App\Observers\UserObserver;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    User::observe(UserObserver::class);
}
```

> [!NOTE]
> 觀察器還可以監聽其他事件，例如 `saving` 與 `retrieved`。這些事件在[事件](#events)說明文件中有說明。

<a name="observers-and-database-transactions"></a>
#### 觀察器與資料庫交易

當模型在資料庫交易中建立時，您可能希望指示觀察器只在資料庫交易提交後才執行其事件處理常式。您可以透過在觀察器上實作 `ShouldHandleEventsAfterCommit` 介面來達成此目的。若目前沒有正在進行的資料庫交易，事件處理常式會立即執行：

```php
<?php

namespace App\Observers;

use App\Models\User;
use Illuminate\Contracts\Events\ShouldHandleEventsAfterCommit;

class UserObserver implements ShouldHandleEventsAfterCommit
{
    /**
     * Handle the User "created" event.
     */
    public function created(User $user): void
    {
        // ...
    }
}
```

<a name="muting-events"></a>
### 靜音事件

您有時可能需要暫時「靜音」模型觸發的所有事件。您可以使用 `withoutEvents` 方法來達成。`withoutEvents` 方法接受一個閉包作為其唯一引數。在此閉包內執行的任何程式碼都不會派送模型事件，而閉包傳回的任何值都會由 `withoutEvents` 方法傳回：

```php
use App\Models\User;

$user = User::withoutEvents(function () {
    User::findOrFail(1)->delete();

    return User::find(2);
});
```

<a name="saving-a-single-model-without-events"></a>
#### 儲存單一模型而不觸發事件

有時您可能希望「儲存」指定模型而不派送任何事件。您可以使用 `saveQuietly` 方法來達成：

```php
$user = User::findOrFail(1);

$user->name = 'Victoria Faith';

$user->saveQuietly();
```

您也可以「更新」、「刪除」、「軟刪除」、「還原」與「複製」指定模型而不派送任何事件：

```php
$user->deleteQuietly();
$user->forceDeleteQuietly();
$user->restoreQuietly();
```
