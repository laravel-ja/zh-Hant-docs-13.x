# 資料庫測試

- [簡介](#introduction)
    - [在每個測試後重設資料庫](#resetting-the-database-after-each-test)
- [模型工廠](#model-factories)
- [執行種子資料填充器](#running-seeders)
- [可用的斷言](#available-assertions)

<a name="introduction"></a>
## 簡介

Laravel 提供各種實用的工具與斷言，讓您更輕鬆地測試資料庫驅動的應用程式。此外，Laravel 的模型工廠與種子資料填充器，讓您能使用應用程式的 Eloquent 模型與關聯，輕鬆建立測試用的資料庫記錄。我們將在下列說明文件中討論所有這些強大的功能。

<a name="resetting-the-database-after-each-test"></a>
### 在每個測試後重設資料庫

在繼續深入之前，讓我們討論如何在每個測試之後重設您的資料庫，以免前一個測試的資料干擾後續的測試。Laravel 內建的 `Illuminate\Foundation\Testing\RefreshDatabase` trait 會為您處理這件事。只要在您的測試類別上使用該 trait 即可：

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('basic example', function () {
    $response = $this->get('/');

    // ...
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    use RefreshDatabase;

    /**
     * A basic functional test example.
     */
    public function test_basic_example(): void
    {
        $response = $this->get('/');

        // ...
    }
}
```

如果您的結構描述是最新的，`Illuminate\Foundation\Testing\RefreshDatabase` trait 並不會遷移您的資料庫。它反而只會在資料庫交易內執行測試。因此，未使用此 trait 的測試案例新增到資料庫的任何記錄，仍可能存在於資料庫中。

如果您想要完全重設資料庫，可以改用 `Illuminate\Foundation\Testing\DatabaseMigrations` 或 `Illuminate\Foundation\Testing\DatabaseTruncation` trait。不過，這兩個選項都比 `RefreshDatabase` trait 慢上許多。

<a name="model-factories"></a>
## 模型工廠

測試時，您可能需要在執行測試之前將幾筆記錄插入資料庫。Laravel 讓您可以使用[模型工廠](/docs/{{version}}/eloquent-factories)，為每個 [Eloquent 模型](/docs/{{version}}/eloquent)定義一組預設屬性，而不需要在建立測試資料時手動指定每個欄位的值。

若要進一步瞭解如何建立與運用模型工廠來建立模型，請參閱完整的[模型工廠說明文件](/docs/{{version}}/eloquent-factories)。定義模型工廠之後，您就可以在測試中使用該工廠來建立模型：

```php tab=Pest
use App\Models\User;

test('models can be instantiated', function () {
    $user = User::factory()->create();

    // ...
});
```

```php tab=PHPUnit
use App\Models\User;

public function test_models_can_be_instantiated(): void
{
    $user = User::factory()->create();

    // ...
}
```

<a name="running-seeders"></a>
## 執行種子資料填充器

如果您想在功能測試期間使用[資料庫種子資料填充器](/docs/{{version}}/seeding)來為資料庫填入資料，可以叫用 `seed` 方法。根據預設，`seed` 方法會執行 `DatabaseSeeder`，它應該會執行您所有其他的種子資料填充器。或者，您可以將特定的種子資料填充器類別名稱傳遞給 `seed` 方法：

```php tab=Pest
<?php

use Database\Seeders\OrderStatusSeeder;
use Database\Seeders\TransactionStatusSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('orders can be created', function () {
    // Run the DatabaseSeeder...
    $this->seed();

    // Run a specific seeder...
    $this->seed(OrderStatusSeeder::class);

    // ...

    // Run an array of specific seeders...
    $this->seed([
        OrderStatusSeeder::class,
        TransactionStatusSeeder::class,
        // ...
    ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Database\Seeders\OrderStatusSeeder;
use Database\Seeders\TransactionStatusSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    use RefreshDatabase;

    /**
     * Test creating a new order.
     */
    public function test_orders_can_be_created(): void
    {
        // Run the DatabaseSeeder...
        $this->seed();

        // Run a specific seeder...
        $this->seed(OrderStatusSeeder::class);

        // ...

        // Run an array of specific seeders...
        $this->seed([
            OrderStatusSeeder::class,
            TransactionStatusSeeder::class,
            // ...
        ]);
    }
}
```

或者，您也可以指示 Laravel 在使用 `RefreshDatabase` trait 的每個測試之前，自動為資料庫填入種子資料。您可以將 `Seed` 屬性新增至基底測試類別來達成：

```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\Attributes\Seed;
use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

#[Seed]
abstract class TestCase extends BaseTestCase
{
}
```

當 `Seed` 屬性存在時，測試會在使用 `RefreshDatabase` trait 的每個測試之前，執行 `Database\Seeders\DatabaseSeeder` 類別。不過，您可以使用測試類別上的 `Seeder` 屬性，指定要執行的特定種子資料填充器：

```php
<?php

namespace Tests\Feature;

use Database\Seeders\OrderStatusSeeder;
use Illuminate\Foundation\Testing\Attributes\Seeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

#[Seeder(OrderStatusSeeder::class)]
class OrderTest extends TestCase
{
    use RefreshDatabase;

    // ...
}
```

<a name="available-assertions"></a>
## 可用的斷言

Laravel 為您的 [Pest](https://pestphp.com) 或 [PHPUnit](https://phpunit.de) 功能測試提供數種資料庫斷言。我們將在下面討論這些斷言。

<a name="assert-database-count"></a>
#### assertDatabaseCount

斷言資料庫中的資料表包含指定數量的記錄：

```php
$this->assertDatabaseCount('users', 5);
```

您也可以傳遞資料表及其預期記錄數量的陣列，一次斷言多個資料表的數量。可以使用模型類別名稱來取代資料表名稱：

```php
$this->assertDatabaseCount([
    'users' => 5,
    Post::class => 10,
]);
```

<a name="assert-database-empty"></a>
#### assertDatabaseEmpty

斷言資料庫中的資料表不含任何記錄：

```php
$this->assertDatabaseEmpty('users');
```

<a name="assert-database-has"></a>
#### assertDatabaseHas

斷言資料庫中的資料表包含符合指定索引鍵／值查詢條件約束的記錄：

```php
$this->assertDatabaseHas('users', [
    'email' => 'sally@example.com',
]);
```

<a name="assert-database-missing"></a>
#### assertDatabaseMissing

斷言資料庫中的資料表不含符合指定索引鍵／值查詢條件約束的記錄：

```php
$this->assertDatabaseMissing('users', [
    'email' => 'sally@example.com',
]);
```

<a name="assert-deleted"></a>
#### assertSoftDeleted

`assertSoftDeleted` 方法可用來斷言指定的 Eloquent 模型已被「軟刪除」：

```php
$this->assertSoftDeleted($user);
```

<a name="assert-not-deleted"></a>
#### assertNotSoftDeleted

`assertNotSoftDeleted` 方法可用來斷言指定的 Eloquent 模型尚未被「軟刪除」：

```php
$this->assertNotSoftDeleted($user);
```

<a name="assert-model-exists"></a>
#### assertModelExists

斷言指定的模型或模型集合存在於資料庫中：

```php
use App\Models\User;

$user = User::factory()->create();

$this->assertModelExists($user);
```

<a name="assert-model-missing"></a>
#### assertModelMissing

斷言指定的模型或模型集合不存在於資料庫中：

```php
use App\Models\User;

$user = User::factory()->create();

$user->delete();

$this->assertModelMissing($user);
```

<a name="expects-database-query-count"></a>
#### expectsDatabaseQueryCount

`expectsDatabaseQueryCount` 方法可以在測試開始時叫用，以指定您預期測試期間執行的資料庫查詢總數。如果實際執行的查詢數量與這項預期不完全相符，測試就會失敗：

```php
$this->expectsDatabaseQueryCount(5);

// Test...
```
