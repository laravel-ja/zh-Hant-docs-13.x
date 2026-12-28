# Eloquent：集合

- [簡介](#introduction)
- [可用方法](#available-methods)
- [自訂集合](#custom-collections)

<a name="introduction"></a>
## 簡介

所有傳回多個模型結果的 Eloquent 方法，都會傳回 `Illuminate\Database\Eloquent\Collection` 類別的執行個體，包括透過 `get` 方法擷取的結果，或透過關聯存取的結果。Eloquent 集合物件延伸 Laravel 的[基礎集合](/docs/{{version}}/collections)，因此自然繼承了數十個用於流暢地操作 Eloquent 模型底層陣列的方法。請務必參閱 Laravel 集合說明文件，以瞭解所有這些實用方法！

所有集合也可作為迭代器使用，讓您可以像操作簡單的 PHP 陣列一樣，對它們進行迭代：

```php
use App\Models\User;

$users = User::where('active', 1)->get();

foreach ($users as $user) {
    echo $user->name;
}
```

不過，如前所述，集合比陣列強大得多，並提供各種 map / reduce 操作，可以使用直覺的介面加以串接。例如，我們可以移除所有未啟用的模型，然後收集每位剩餘使用者的名字：

```php
$names = User::all()->reject(function (User $user) {
    return $user->active === false;
})->map(function (User $user) {
    return $user->name;
});
```

<a name="eloquent-collection-conversion"></a>
#### Eloquent 集合轉換

雖然大部分的 Eloquent 集合方法會傳回新的 Eloquent 集合執行個體，但 `collapse`、`flatten`、`flip`、`keys`、`pluck` 與 `zip` 方法會傳回[基礎集合](/docs/{{version}}/collections)執行個體。同樣地，如果 `map` 操作傳回的集合不包含任何 Eloquent 模型，它會被轉換為基礎集合執行個體。

<a name="available-methods"></a>
## 可用方法

所有 Eloquent 集合都延伸基礎的 [Laravel 集合](/docs/{{version}}/collections#available-methods)物件；因此，它們會繼承基礎集合類別提供的所有強大方法。

此外，`Illuminate\Database\Eloquent\Collection` 類別提供了一組更完整的方法，協助您管理模型集合。大部分方法會傳回 `Illuminate\Database\Eloquent\Collection` 執行個體；不過，某些方法（例如 `pluck`）會傳回 `Illuminate\Support\Collection` 執行個體。

<style>
    .collection-method-list > p {
        columns: 14.4em 1; -moz-columns: 14.4em 1; -webkit-columns: 14.4em 1;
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

<div class="collection-method-list" markdown="1">

[append](#method-append)
[contains](#method-contains)
[diff](#method-diff)
[except](#method-except)
[find](#method-find)
[findOrFail](#method-find-or-fail)
[fresh](#method-fresh)
[intersect](#method-intersect)
[load](#method-load)
[loadMissing](#method-loadMissing)
[modelKeys](#method-modelKeys)
[makeVisible](#method-makeVisible)
[makeHidden](#method-makeHidden)
[mergeVisible](#method-mergeVisible)
[mergeHidden](#method-mergeHidden)
[only](#method-only)
[partition](#method-partition)
[setAppends](#method-setAppends)
[setVisible](#method-setVisible)
[setHidden](#method-setHidden)
[toQuery](#method-toquery)
[unique](#method-unique)
[withoutAppends](#method-withoutAppends)

</div>

<a name="method-append"></a>
#### `append($attributes)` {.collection-method .first-collection-method}

`append` 方法可用來指出應為集合中的每個模型[附加](/docs/{{version}}/eloquent-serialization#appending-values-to-json)某個屬性。此方法接受屬性陣列或單一屬性：

```php
$users->append('team');

$users->append(['team', 'is_admin']);
```

<a name="method-contains"></a>
#### `contains($key, $operator = null, $value = null)` {.collection-method}

`contains` 方法可用來判斷集合是否包含指定的模型執行個體。此方法接受主鍵或模型執行個體：

```php
$users->contains(1);

$users->contains(User::find(1));
```

<a name="method-diff"></a>
#### `diff($items)` {.collection-method}

`diff` 方法會傳回所有未出現在指定集合中的模型：

```php
use App\Models\User;

$users = $users->diff(User::whereIn('id', [1, 2, 3])->get());
```

<a name="method-except"></a>
#### `except($keys)` {.collection-method}

`except` 方法會傳回所有不具有指定主鍵的模型：

```php
$users = $users->except([1, 2, 3]);
```

<a name="method-find"></a>
#### `find($key)` {.collection-method}

`find` 方法會傳回主鍵與指定索引鍵相符的模型。如果 `$key` 是模型執行個體，`find` 會嘗試傳回主鍵相符的模型。如果 `$key` 是索引鍵陣列，`find` 會傳回所有主鍵位於指定陣列中的模型：

```php
$users = User::all();

$user = $users->find(1);
```

<a name="method-find-or-fail"></a>
#### `findOrFail($key)` {.collection-method}

`findOrFail` 方法會傳回主鍵與指定索引鍵相符的模型，或在集合中找不到相符的模型時擲出 `Illuminate\Database\Eloquent\ModelNotFoundException` 例外：

```php
$users = User::all();

$user = $users->findOrFail(1);
```

<a name="method-fresh"></a>
#### `fresh($with = [])` {.collection-method}

`fresh` 方法會從資料庫重新擷取集合中每個模型的全新執行個體。此外，任何指定的關聯都會被預先載入：

```php
$users = $users->fresh();

$users = $users->fresh('comments');
```

<a name="method-intersect"></a>
#### `intersect($items)` {.collection-method}

`intersect` 方法會傳回所有同時存在於指定集合中的模型：

```php
use App\Models\User;

$users = $users->intersect(User::whereIn('id', [1, 2, 3])->get());
```

<a name="method-load"></a>
#### `load($relations)` {.collection-method}

`load` 方法會為集合中的所有模型預先載入指定的關聯：

```php
$users->load(['comments', 'posts']);

$users->load('comments.author');

$users->load(['comments', 'posts' => fn ($query) => $query->where('active', 1)]);
```

<a name="method-loadMissing"></a>
#### `loadMissing($relations)` {.collection-method}

如果指定的關聯尚未載入，`loadMissing` 方法會為集合中的所有模型預先載入這些關聯：

```php
$users->loadMissing(['comments', 'posts']);

$users->loadMissing('comments.author');

$users->loadMissing(['comments', 'posts' => fn ($query) => $query->where('active', 1)]);
```

<a name="method-modelKeys"></a>
#### `modelKeys()` {.collection-method}

`modelKeys` 方法會傳回集合中所有模型的主鍵：

```php
$users->modelKeys();

// [1, 2, 3, 4, 5]
```

<a name="method-makeVisible"></a>
#### `makeVisible($attributes)` {.collection-method}

`makeVisible` 方法會[讓屬性變為可見](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json)，這些屬性在集合中的每個模型上通常是「隱藏」的：

```php
$users = $users->makeVisible(['address', 'phone_number']);
```

<a name="method-makeHidden"></a>
#### `makeHidden($attributes)` {.collection-method}

`makeHidden` 方法會[隱藏屬性](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json)，這些屬性在集合中的每個模型上通常是「可見」的：

```php
$users = $users->makeHidden(['address', 'phone_number']);
```

<a name="method-mergeVisible"></a>
#### `mergeVisible($attributes)` {.collection-method}

`mergeVisible` 方法會[讓其他屬性變為可見](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json)，同時保留現有的可見屬性：

```php
$users = $users->mergeVisible(['middle_name']);
```

<a name="method-mergeHidden"></a>
#### `mergeHidden($attributes)` {.collection-method}

`mergeHidden` 方法會[隱藏其他屬性](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json)，同時保留現有的隱藏屬性：

```php
$users = $users->mergeHidden(['last_login_at']);
```

<a name="method-only"></a>
#### `only($keys)` {.collection-method}

`only` 方法會傳回所有具有指定主鍵的模型：

```php
$users = $users->only([1, 2, 3]);
```

<a name="method-partition"></a>
#### `partition` {.collection-method}

`partition` 方法會傳回一個 `Illuminate\Support\Collection` 執行個體，其中包含 `Illuminate\Database\Eloquent\Collection` 集合執行個體：

```php
$partition = $users->partition(fn ($user) => $user->age > 18);

dump($partition::class);    // Illuminate\Support\Collection
dump($partition[0]::class); // Illuminate\Database\Eloquent\Collection
dump($partition[1]::class); // Illuminate\Database\Eloquent\Collection
```

<a name="method-setAppends"></a>
#### `setAppends($attributes)` {.collection-method}

`setAppends` 方法會暫時覆寫集合中每個模型上所有[附加的屬性](/docs/{{version}}/eloquent-serialization#appending-values-to-json)：

```php
$users = $users->setAppends(['is_admin']);
```

<a name="method-setVisible"></a>
#### `setVisible($attributes)` {.collection-method}

`setVisible` 方法會[暫時覆寫](/docs/{{version}}/eloquent-serialization#temporarily-modifying-attribute-visibility)集合中每個模型上所有的可見屬性：

```php
$users = $users->setVisible(['id', 'name']);
```

<a name="method-setHidden"></a>
#### `setHidden($attributes)` {.collection-method}

`setHidden` 方法會[暫時覆寫](/docs/{{version}}/eloquent-serialization#temporarily-modifying-attribute-visibility)集合中每個模型上所有的隱藏屬性：

```php
$users = $users->setHidden(['email', 'password', 'remember_token']);
```

<a name="method-toquery"></a>
#### `toQuery()` {.collection-method}

`toQuery` 方法會傳回一個 Eloquent 查詢建構器執行個體，其中包含針對集合中各模型主鍵的 `whereIn` 條件約束：

```php
use App\Models\User;

$users = User::where('status', 'VIP')->get();

$users->toQuery()->update([
    'status' => 'Administrator',
]);
```

<a name="method-unique"></a>
#### `unique($key = null, $strict = false)` {.collection-method}

`unique` 方法會傳回集合中所有不重複的模型。任何與集合中另一個模型具有相同主鍵的模型都會被移除：

```php
$users = $users->unique();
```

<a name="method-withoutAppends"></a>
#### `withoutAppends()` {.collection-method}

`withoutAppends` 方法會暫時移除集合中每個模型上所有[附加的屬性](/docs/{{version}}/eloquent-serialization#appending-values-to-json)：

```php
$users = $users->withoutAppends();
```

<a name="custom-collections"></a>
## 自訂集合

如果您想要在與指定模型互動時使用自訂的 `Collection` 物件，可以將 `CollectedBy` 屬性加入您的模型：

```php
<?php

namespace App\Models;

use App\Support\UserCollection;
use Illuminate\Database\Eloquent\Attributes\CollectedBy;
use Illuminate\Database\Eloquent\Model;

#[CollectedBy(UserCollection::class)]
class User extends Model
{
    // ...
}
```

或者，您也可以在模型上定義 `newCollection` 方法：

```php
<?php

namespace App\Models;

use App\Support\UserCollection;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Create a new Eloquent Collection instance.
     *
     * @param  array<int, \Illuminate\Database\Eloquent\Model>  $models
     * @return \Illuminate\Database\Eloquent\Collection<int, \Illuminate\Database\Eloquent\Model>
     */
    public function newCollection(array $models = []): Collection
    {
        $collection = new UserCollection($models);

        if (Model::isAutomaticallyEagerLoadingRelationships()) {
            $collection->withRelationshipAutoloading();
        }

        return $collection;
    }
}
```

一旦您在模型上定義了 `newCollection` 方法或加入了 `CollectedBy` 屬性，每當 Eloquent 通常會傳回 `Illuminate\Database\Eloquent\Collection` 執行個體時，您就會收到自訂集合的執行個體。

如果您想要為應用程式中的每個模型使用自訂集合，您應該在所有應用程式模型所延伸的基底模型類別上定義 `newCollection` 方法。
