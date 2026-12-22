# Eloquent：工廠

- [簡介](#introduction)
- [定義模型工廠](#defining-model-factories)
    - [產生工廠](#generating-factories)
    - [工廠狀態](#factory-states)
    - [工廠回呼](#factory-callbacks)
- [使用工廠建立模型](#creating-models-using-factories)
    - [具現化模型](#instantiating-models)
    - [保存模型](#persisting-models)
    - [序列](#sequences)
- [工廠關聯](#factory-relationships)
    - [一對多關聯](#has-many-relationships)
    - [屬於關聯](#belongs-to-relationships)
    - [多對多關聯](#many-to-many-relationships)
    - [多型關聯](#polymorphic-relationships)
    - [在工廠內定義關聯](#defining-relationships-within-factories)
    - [為關聯回收現有模型](#recycling-an-existing-model-for-relationships)

<a name="introduction"></a>
## 簡介

當您測試應用程式或為資料庫填入種子資料時，您可能需要將幾筆記錄插入資料庫。Laravel 允許您使用模型工廠，為每個 [Eloquent 模型](/docs/{{version}}/eloquent)定義一組預設屬性，而不需要手動指定每個欄位的值。

若要查看如何撰寫工廠的範例，請查看應用程式中的 `database/factories/UserFactory.php` 檔案。這個工廠隨附於所有新的 Laravel 應用程式中，並包含以下工廠定義：

```php
namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;

/**
 * @extends \Illuminate\Database\Eloquent\Factories\Factory<\App\Models\User>
 */
class UserFactory extends Factory
{
    /**
     * The current password being used by the factory.
     */
    protected static ?string $password;

    /**
     * Define the model's default state.
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'name' => fake()->name(),
            'email' => fake()->unique()->safeEmail(),
            'email_verified_at' => now(),
            'password' => static::$password ??= Hash::make('password'),
            'remember_token' => Str::random(10),
        ];
    }

    /**
     * Indicate that the model's email address should be unverified.
     */
    public function unverified(): static
    {
        return $this->state(fn (array $attributes) => [
            'email_verified_at' => null,
        ]);
    }
}
```

如您所見，工廠最基本的形式是延伸 Laravel 基底工廠類別並定義 `definition` 方法的類別。`definition` 方法會傳回使用工廠建立模型時應套用的預設屬性值集合。

透過 `fake` 輔助函式，工廠可以使用 [Faker](https://github.com/FakerPHP/Faker) PHP 程式庫，讓您能輕鬆產生各種隨機資料，用於測試與填入種子資料。

> [!NOTE]
> 您可以更新 `config/app.php` 設定檔中的 `faker_locale` 選項，來變更應用程式的 Faker 地區設定。

<a name="defining-model-factories"></a>
## 定義模型工廠

<a name="generating-factories"></a>
### 產生工廠

若要建立工廠，請執行 `make:factory` [Artisan 指令](/docs/{{version}}/artisan)：

```shell
php artisan make:factory PostFactory
```

新的工廠類別會放在您的 `database/factories` 目錄中。

<a name="factory-and-model-discovery-conventions"></a>
#### 模型與工廠探索慣例

定義工廠之後，您可以使用 `Illuminate\Database\Eloquent\Factories\HasFactory` trait 提供給模型的靜態 `factory` 方法，為該模型具現化工廠執行個體。

`HasFactory` trait 的 `factory` 方法會依慣例判斷指派該 trait 的模型所使用的適當工廠。具體來說，此方法會在 `Database\Factories` 命名空間中尋找類別名稱與模型名稱相符且以 `Factory` 為字尾的工廠。如果這些慣例不適用於您的應用程式或工廠，您可以將 `UseFactory` 屬性新增至模型，以手動指定模型的工廠：

```php
use Illuminate\Database\Eloquent\Attributes\UseFactory;
use Database\Factories\Administration\FlightFactory;

#[UseFactory(FlightFactory::class)]
class Flight extends Model
{
    // ...
}
```

或者，您可以覆寫模型上的 `newFactory` 方法，直接傳回該模型對應工廠的執行個體：

```php
use Database\Factories\Administration\FlightFactory;

/**
 * Create a new factory instance for the model.
 */
protected static function newFactory()
{
    return FlightFactory::new();
}
```

接著，在對應的工廠上使用 `UseModel` 屬性來指定模型：

```php
use App\Administration\Flight;
use Illuminate\Database\Eloquent\Factories\Attributes\UseModel;
use Illuminate\Database\Eloquent\Factories\Factory;

#[UseModel(Flight::class)]
class FlightFactory extends Factory
{
    // ...
}
```

<a name="factory-states"></a>
### 工廠狀態

狀態操作方法可讓您定義可套用至模型工廠的獨立修改，並以任意組合套用。例如，您的 `Database\Factories\UserFactory` 工廠可能包含 `suspended` 狀態方法，用來修改其中一個預設屬性值。

狀態轉換方法通常會呼叫 Laravel 基底工廠類別提供的 `state` 方法。`state` 方法接受閉包，該閉包會收到為工廠定義的原始屬性陣列，並應傳回要修改的屬性陣列：

```php
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * Indicate that the user is suspended.
 */
public function suspended(): Factory
{
    return $this->state(function (array $attributes) {
        return [
            'account_status' => 'suspended',
        ];
    });
}
```

<a name="trashed-state"></a>
#### 「已丟進垃圾桶」狀態

如果您的 Eloquent 模型可以[軟刪除](/docs/{{version}}/eloquent#soft-deleting)，您可以呼叫內建的 `trashed` 狀態方法，表示建立的模型應該已經「軟刪除」。您不需要手動定義 `trashed` 狀態，因為所有工廠都會自動提供此狀態：

```php
use App\Models\User;

$user = User::factory()->trashed()->create();
```

<a name="factory-callbacks"></a>
### 工廠回呼

工廠回呼是透過 `afterMaking` 與 `afterCreating` 方法註冊，讓您能在製作或建立模型之後執行其他工作。您應該在工廠類別上定義 `configure` 方法來註冊這些回呼。當工廠具現化時，Laravel 會自動呼叫此方法：

```php
namespace Database\Factories;

use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

class UserFactory extends Factory
{
    /**
     * Configure the model factory.
     */
    public function configure(): static
    {
        return $this->afterMaking(function (User $user) {
            // ...
        })->afterCreating(function (User $user) {
            // ...
        });
    }

    // ...
}
```

您也可以在狀態方法內註冊工廠回呼，以執行特定於給定狀態的其他工作：

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * Indicate that the user is suspended.
 */
public function suspended(): Factory
{
    return $this->state(function (array $attributes) {
        return [
            'account_status' => 'suspended',
        ];
    })->afterMaking(function (User $user) {
        // ...
    })->afterCreating(function (User $user) {
        // ...
    });
}
```

<a name="creating-models-using-factories"></a>
## 使用工廠建立模型

<a name="instantiating-models"></a>
### 具現化模型

定義工廠之後，您可以使用 `Illuminate\Database\Eloquent\Factories\HasFactory` trait 提供給模型的靜態 `factory` 方法，為該模型具現化工廠執行個體。讓我們來看幾個建立模型的範例。首先，我們會使用 `make` 方法建立模型，而不將它們保存至資料庫：

```php
use App\Models\User;

$user = User::factory()->make();
```

您可以使用 `count` 方法建立包含多個模型的集合：

```php
$users = User::factory()->count(3)->make();
```

<a name="applying-states"></a>
#### 套用狀態

您也可以將任何[狀態](#factory-states)套用至模型。如果您想要對模型套用多個狀態轉換，可以直接呼叫狀態轉換方法：

```php
$users = User::factory()->count(5)->suspended()->make();
```

<a name="overriding-attributes"></a>
#### 覆寫屬性

如果您想覆寫模型的部分預設值，可以將值陣列傳遞給 `make` 方法。只有指定的屬性會被取代，其餘屬性則保持工廠指定的預設值：

```php
$user = User::factory()->make([
    'name' => 'Abigail Otwell',
]);
```

或者，可以直接在工廠執行個體上呼叫 `state` 方法，執行內嵌的狀態轉換：

```php
$user = User::factory()->state([
    'name' => 'Abigail Otwell',
])->make();
```

> [!NOTE]
> 使用工廠建立模型時，[大量指派保護](/docs/{{version}}/eloquent#mass-assignment)會自動停用。

<a name="persisting-models"></a>
### 保存模型

`create` 方法會具現化模型執行個體，並使用 Eloquent 的 `save` 方法將它們保存至資料庫：

```php
use App\Models\User;

// Create a single App\Models\User instance...
$user = User::factory()->create();

// Create three App\Models\User instances...
$users = User::factory()->count(3)->create();
```

您可以將屬性陣列傳遞給 `create` 方法，以覆寫工廠的預設模型屬性：

```php
$user = User::factory()->create([
    'name' => 'Abigail',
]);
```

<a name="sequences"></a>
### 序列

有時您可能希望為每個建立的模型交替設定特定模型屬性的值。您可以將狀態轉換定義為序列來達成此目的。例如，您可能希望為每個建立的使用者，將 `admin` 欄位的值在 `Y` 與 `N` 之間交替：

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Sequence;

$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        ['admin' => 'Y'],
        ['admin' => 'N'],
    ))
    ->create();
```

在此範例中，將會建立五位 `admin` 值為 `Y` 的使用者，以及五位 `admin` 值為 `N` 的使用者。

如有必要，您可以將閉包包含為序列值。每次序列需要新值時，就會叫用該閉包：

```php
use Illuminate\Database\Eloquent\Factories\Sequence;

$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        fn (Sequence $sequence) => ['role' => UserRoles::all()->random()],
    ))
    ->create();
```

在序列閉包內，您可以存取注入至閉包的序列執行個體上的 `$index` 屬性。`$index` 屬性包含迄今為止序列已完成的迭代次數：

```php
$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        fn (Sequence $sequence) => ['name' => 'Name '.$sequence->index],
    ))
    ->create();
```

為方便起見，也可以使用 `sequence` 方法套用序列，此方法內部只是呼叫 `state` 方法。`sequence` 方法接受閉包或依序排列的屬性陣列：

```php
$users = User::factory()
    ->count(2)
    ->sequence(
        ['name' => 'First User'],
        ['name' => 'Second User'],
    )
    ->create();
```

<a name="factory-relationships"></a>
## 工廠關聯

<a name="has-many-relationships"></a>
### 一對多關聯

接下來，讓我們探索如何使用 Laravel 流暢的工廠方法來建立 Eloquent 模型關聯。首先，假設我們的應用程式有 `App\Models\User` 模型與 `App\Models\Post` 模型。同時，假設 `User` 模型定義了與 `Post` 的 `hasMany` 關聯。我們可以使用 Laravel 工廠提供的 `has` 方法，建立擁有三篇文章的使用者。`has` 方法接受工廠執行個體：

```php
use App\Models\Post;
use App\Models\User;

$user = User::factory()
    ->has(Post::factory()->count(3))
    ->create();
```

依照慣例，當將 `Post` 模型傳遞給 `has` 方法時，Laravel 會假設 `User` 模型必須有一個定義該關聯的 `posts` 方法。如有必要，您可以明確指定想要操作的關聯名稱：

```php
$user = User::factory()
    ->has(Post::factory()->count(3), 'posts')
    ->create();
```

當然，您可以對相關模型執行狀態操作。此外，如果您的狀態變更需要存取父模型，您可以傳遞以閉包為基礎的狀態轉換：

```php
$user = User::factory()
    ->has(
        Post::factory()
            ->count(3)
            ->state(function (array $attributes, User $user) {
                return ['user_type' => $user->type];
            })
    )
    ->create();
```

<a name="has-many-relationships-using-magic-methods"></a>
#### 使用魔術方法

為方便起見，您可以使用 Laravel 的魔術工廠關聯方法來建立關聯。例如，以下範例會依慣例判斷相關模型應透過 `User` 模型上的 `posts` 關聯方法建立：

```php
$user = User::factory()
    ->hasPosts(3)
    ->create();
```

使用魔術方法建立工廠關聯時，您可以傳遞屬性陣列來覆寫相關模型上的屬性：

```php
$user = User::factory()
    ->hasPosts(3, [
        'published' => false,
    ])
    ->create();
```

您也可以傳遞多個屬性陣列，以建立具有個別模型狀態的相關模型。Laravel 會依序套用每個陣列：

```php
$user = User::factory()
    ->hasPosts(
        ['title' => 'First Post'],
        ['title' => 'Second Post'],
        ['title' => 'Third Post'],
    )
    ->create();
```

如果您的狀態變更需要存取父模型，您可以提供以閉包為基礎的狀態轉換：

```php
$user = User::factory()
    ->hasPosts(3, function (array $attributes, User $user) {
        return ['user_type' => $user->type];
    })
    ->create();
```

<a name="belongs-to-relationships"></a>
### 屬於關聯

現在我們已經探索如何使用工廠建立「一對多」關聯，讓我們來探索此關聯的反向。`for` 方法可用來定義工廠建立的模型所屬的父模型。例如，我們可以建立三個屬於單一使用者的 `App\Models\Post` 模型執行個體：

```php
use App\Models\Post;
use App\Models\User;

$posts = Post::factory()
    ->count(3)
    ->for(User::factory()->state([
        'name' => 'Jessica Archer',
    ]))
    ->create();
```

如果您已經有應與正在建立的模型相關聯的父模型執行個體，可以將該模型執行個體傳遞給 `for` 方法：

```php
$user = User::factory()->create();

$posts = Post::factory()
    ->count(3)
    ->for($user)
    ->create();
```

<a name="belongs-to-relationships-using-magic-methods"></a>
#### 使用魔術方法

為方便起見，您可以使用 Laravel 的魔術工廠關聯方法來定義「屬於」關聯。例如，以下範例會依慣例判斷這三篇文章應屬於 `Post` 模型上的 `user` 關聯：

```php
$posts = Post::factory()
    ->count(3)
    ->forUser([
        'name' => 'Jessica Archer',
    ])
    ->create();
```

<a name="many-to-many-relationships"></a>
### 多對多關聯

就像[一對多關聯](#has-many-relationships)一樣，「多對多」關聯可以使用 `has` 方法建立：

```php
use App\Models\Role;
use App\Models\User;

$user = User::factory()
    ->has(Role::factory()->count(3))
    ->create();
```

<a name="pivot-table-attributes"></a>
#### 中介表屬性

如果您需要定義應設定在連結模型的中介表上的屬性，可以使用 `hasAttached` 方法。此方法接受中介表屬性名稱與值的陣列作為第二個引數：

```php
use App\Models\Role;
use App\Models\User;

$user = User::factory()
    ->hasAttached(
        Role::factory()->count(3),
        ['active' => true]
    )
    ->create();
```

如果您的狀態變更需要存取相關模型，您可以提供以閉包為基礎的狀態轉換：

```php
$user = User::factory()
    ->hasAttached(
        Role::factory()
            ->count(3)
            ->state(function (array $attributes, User $user) {
                return ['name' => $user->name.' Role'];
            }),
        ['active' => true]
    )
    ->create();
```

您也可以傳遞由中介表陣列組成的陣列，為每個相關模型提供各自獨立的中介表資料：

```php
$user = User::factory()
    ->hasAttached(
        Role::factory(),
        [
            ['active' => true],
            ['active' => false],
        ]
    )
    ->create();
```

如果您已經有想要附加至正在建立模型的模型執行個體，可以將這些模型執行個體傳遞給 `hasAttached` 方法。在此範例中，相同的三個角色會附加至全部三位使用者：

```php
$roles = Role::factory()->count(3)->create();

$users = User::factory()
    ->count(3)
    ->hasAttached($roles, ['active' => true])
    ->create();
```

<a name="many-to-many-relationships-using-magic-methods"></a>
#### 使用魔術方法

為方便起見，您可以使用 Laravel 的魔術工廠關聯方法來定義多對多關聯。例如，以下範例會依慣例判斷相關模型應透過 `User` 模型上的 `roles` 關聯方法建立：

```php
$user = User::factory()
    ->hasRoles(1, [
        'name' => 'Editor'
    ])
    ->create();
```

<a name="polymorphic-relationships"></a>
### 多型關聯

[多型關聯](/docs/{{version}}/eloquent-relationships#polymorphic-relationships)也可以使用工廠建立。多型的「morph many」關聯的建立方式與典型的「一對多」關聯相同。例如，如果 `App\Models\Post` 模型與 `App\Models\Comment` 模型之間有 `morphMany` 關聯：

```php
use App\Models\Post;

$post = Post::factory()->hasComments(3)->create();
```

<a name="morph-to-relationships"></a>
#### morphTo 關聯

魔術方法無法用來建立 `morphTo` 關聯。相反地，必須直接使用 `for` 方法，且必須明確提供關聯的名稱。例如，假設 `Comment` 模型有一個定義 `morphTo` 關聯的 `commentable` 方法。在這種情況下，我們可以透過直接使用 `for` 方法，建立三則屬於單一文章的留言：

```php
$comments = Comment::factory()->count(3)->for(
    Post::factory(), 'commentable'
)->create();
```

<a name="polymorphic-many-to-many-relationships"></a>
#### 多型多對多關聯

多型的「多對多」（`morphToMany` / `morphedByMany`）關聯可以像非多型的「多對多」關聯一樣建立：

```php
use App\Models\Tag;
use App\Models\Video;

$video = Video::factory()
    ->hasAttached(
        Tag::factory()->count(3),
        ['public' => true]
    )
    ->create();
```

當然，魔術 `has` 方法也可以用來建立多型的「多對多」關聯：

```php
$video = Video::factory()
    ->hasTags(3, ['public' => true])
    ->create();
```

<a name="defining-relationships-within-factories"></a>
### 在工廠內定義關聯

若要在模型工廠內定義關聯，您通常會將新的工廠執行個體指派給該關聯的外部鍵。這通常用於「反向」關聯，例如 `belongsTo` 與 `morphTo` 關聯。例如，如果您想在建立文章時建立新使用者，可以執行以下操作：

```php
use App\Models\User;

/**
 * Define the model's default state.
 *
 * @return array<string, mixed>
 */
public function definition(): array
{
    return [
        'user_id' => User::factory(),
        'title' => fake()->title(),
        'content' => fake()->paragraph(),
    ];
}
```

如果關聯的欄位取決於定義該關聯的工廠，您可以將閉包指派給屬性。閉包會收到工廠評估後的屬性陣列：

```php
/**
 * Define the model's default state.
 *
 * @return array<string, mixed>
 */
public function definition(): array
{
    return [
        'user_id' => User::factory(),
        'user_type' => function (array $attributes) {
            return User::find($attributes['user_id'])->type;
        },
        'title' => fake()->title(),
        'content' => fake()->paragraph(),
    ];
}
```

<a name="recycling-an-existing-model-for-relationships"></a>
### 為關聯回收現有模型

如果您有多個模型與另一個模型共用相同的關聯，可以使用 `recycle` 方法，確保工廠建立的所有關聯都會重複使用相關模型的單一執行個體。

例如，假設您有 `Airline`、`Flight` 與 `Ticket` 模型，其中機票屬於一家航空公司與一個航班，而航班也屬於一家航空公司。建立機票時，您可能會希望機票與航班使用相同的航空公司，因此可以將航空公司執行個體傳遞給 `recycle` 方法：

```php
Ticket::factory()
    ->recycle(Airline::factory()->create())
    ->create();
```

如果您有屬於共同使用者或團隊的模型，您可能會發現 `recycle` 方法特別有用。

`recycle` 方法也接受現有模型的集合。當集合提供給 `recycle` 方法時，工廠需要該類型的模型時，就會從集合中隨機選擇一個模型：

```php
Ticket::factory()
    ->recycle($airlines)
    ->create();
```
