# 資料庫：種子資料

- [簡介](#introduction)
- [撰寫種子資料填充器](#writing-seeders)
    - [使用模型工廠](#using-model-factories)
    - [呼叫其他種子資料填充器](#calling-additional-seeders)
    - [停用模型事件](#muting-model-events)
- [執行種子資料填充器](#running-seeders)

<a name="introduction"></a>
## 簡介

Laravel 提供使用種子資料填充器類別為資料庫填入資料的能力。所有種子資料填充器類別都存放在 `database/seeders` 目錄中。根據預設，系統會為您定義一個 `DatabaseSeeder` 類別。您可以從此類別使用 `call` 方法來執行其他種子資料填充器類別，讓您能夠控制填入種子資料的順序。

> [!NOTE]
> 在為資料庫填入種子資料期間，[大量指派保護](/docs/{{version}}/eloquent#mass-assignment)會自動停用。

<a name="writing-seeders"></a>
## 撰寫種子資料填充器

若要產生種子資料填充器，請執行 `make:seeder` [Artisan 指令](/docs/{{version}}/artisan)。架構所產生的所有種子資料填充器都會放在 `database/seeders` 目錄中：

```shell
php artisan make:seeder UserSeeder
```

種子資料填充器類別預設只包含一個方法：`run`。當執行 `db:seed` [Artisan 指令](/docs/{{version}}/artisan)時，就會呼叫此方法。在 `run` 方法內，您可以依自己的喜好將資料插入資料庫。您可以使用[查詢建構器](/docs/{{version}}/queries)手動插入資料，或者使用 [Eloquent 模型工廠](/docs/{{version}}/eloquent-factories)。

舉例來說，讓我們修改預設的 `DatabaseSeeder` 類別，並在 `run` 方法中加入一個資料庫插入陳述式：

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;

class DatabaseSeeder extends Seeder
{
    /**
     * Run the database seeders.
     */
    public function run(): void
    {
        DB::table('users')->insert([
            'name' => Str::random(10),
            'email' => Str::random(10).'@example.com',
            'password' => Hash::make('password'),
        ]);
    }
}
```

> [!NOTE]
> 您可以在 `run` 方法的簽章中為所需的任何相依性加上型別提示。它們會透過 Laravel [服務容器](/docs/{{version}}/container)自動解析。

<a name="using-model-factories"></a>
### 使用模型工廠

當然，手動為每個模型指定屬性來填入種子資料相當繁瑣。取而代之的是，您可以使用[模型工廠](/docs/{{version}}/eloquent-factories)來方便地產生大量的資料庫記錄。首先，請參閱[模型工廠說明文件](/docs/{{version}}/eloquent-factories)，瞭解如何定義您的工廠。

例如，讓我們建立 50 個使用者，每個使用者都有一篇相關的文章：

```php
use App\Models\User;

/**
 * Run the database seeders.
 */
public function run(): void
{
    User::factory()
        ->count(50)
        ->hasPosts(1)
        ->create();
}
```

<a name="calling-additional-seeders"></a>
### 呼叫其他種子資料填充器

在 `DatabaseSeeder` 類別內，您可以使用 `call` 方法來執行其他種子資料填充器類別。使用 `call` 方法可以讓您將資料庫的種子資料填入工作拆分到多個檔案中，避免單一種子資料填充器類別變得過於龐大。`call` 方法接受一個陣列，其中包含應執行的種子資料填充器類別：

```php
/**
 * Run the database seeders.
 */
public function run(): void
{
    $this->call([
        UserSeeder::class,
        PostSeeder::class,
        CommentSeeder::class,
    ]);
}
```

<a name="muting-model-events"></a>
### 停用模型事件

在執行種子資料時，您可能想要防止模型派送事件。您可以透過 `WithoutModelEvents` trait 來達成。使用時，`WithoutModelEvents` trait 可確保不會派送任何模型事件，即使透過 `call` 方法執行了其他種子資料填充器類別也一樣：

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Database\Console\Seeds\WithoutModelEvents;

class DatabaseSeeder extends Seeder
{
    use WithoutModelEvents;

    /**
     * Run the database seeders.
     */
    public function run(): void
    {
        $this->call([
            UserSeeder::class,
        ]);
    }
}
```

<a name="running-seeders"></a>
## 執行種子資料填充器

您可以執行 `db:seed` Artisan 指令來為資料庫填入種子資料。根據預設，`db:seed` 指令會執行 `Database\Seeders\DatabaseSeeder` 類別，而該類別可能會依序叫用其他種子資料填充器類別。不過，您可以使用 `--class` 選項來指定要個別執行的特定種子資料填充器類別：

```shell
php artisan db:seed

php artisan db:seed --class=UserSeeder
```

您也可以將 `migrate:fresh` 指令與 `--seed` 選項搭配使用，為資料庫填入種子資料，這會卸除所有資料表並重新執行您的所有遷移。此指令適用於完全重建您的資料庫。`--seeder` 選項可用來指定要執行的特定種子資料填充器：

```shell
php artisan migrate:fresh --seed

php artisan migrate:fresh --seed --seeder=UserSeeder
```

<a name="forcing-seeding-production"></a>
#### 強制在正式環境中執行種子資料填充器

有些填入種子資料的操作可能會導致您變更或遺失資料。為了保護您避免對正式資料庫執行填入種子資料的指令，在 `production` 環境中執行種子資料填充器之前，系統會提示您確認。若要強制執行種子資料填充器而不出現提示，請使用 `--force` 旗標：

```shell
php artisan db:seed --force
```
