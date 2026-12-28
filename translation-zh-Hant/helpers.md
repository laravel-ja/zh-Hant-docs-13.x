# 輔助函式

- [簡介](#introduction)
- [可用方法](#available-methods)
- [其他公用程式](#other-utilities)
    - [效能基準測試](#benchmarking)
    - [日期與時間](#dates)
    - [延後函式](#deferred-functions)
    - [樂透](#lottery)
    - [管線](#pipeline)
    - [Sleep](#sleep)
    - [Timebox](#timebox)
    - [URI](#uri)

<a name="introduction"></a>
## 簡介

Laravel 內含各式各樣的 PHP 全域「輔助」函式。這些函式中有許多是由框架本身所使用；不過，如果您覺得方便，也可以在自己的應用程式中自由使用它們。

<a name="available-methods"></a>
## 可用方法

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
</style>

<a name="arrays-and-objects-method-list"></a>
### 陣列與物件

<div class="collection-method-list" markdown="1">

[Arr::accessible](#method-array-accessible)
[Arr::add](#method-array-add)
[Arr::array](#method-array-array)
[Arr::boolean](#method-array-boolean)
[Arr::collapse](#method-array-collapse)
[Arr::crossJoin](#method-array-crossjoin)
[Arr::divide](#method-array-divide)
[Arr::dot](#method-array-dot)
[Arr::every](#method-array-every)
[Arr::except](#method-array-except)
[Arr::exceptValues](#method-array-except-values)
[Arr::exists](#method-array-exists)
[Arr::first](#method-array-first)
[Arr::flatten](#method-array-flatten)
[Arr::float](#method-array-float)
[Arr::forget](#method-array-forget)
[Arr::from](#method-array-from)
[Arr::get](#method-array-get)
[Arr::has](#method-array-has)
[Arr::hasAll](#method-array-hasall)
[Arr::hasAny](#method-array-hasany)
[Arr::integer](#method-array-integer)
[Arr::isAssoc](#method-array-isassoc)
[Arr::isList](#method-array-islist)
[Arr::join](#method-array-join)
[Arr::keyBy](#method-array-keyby)
[Arr::last](#method-array-last)
[Arr::map](#method-array-map)
[Arr::mapSpread](#method-array-map-spread)
[Arr::mapWithKeys](#method-array-map-with-keys)
[Arr::only](#method-array-only)
[Arr::onlyValues](#method-array-only-values)
[Arr::partition](#method-array-partition)
[Arr::pluck](#method-array-pluck)
[Arr::prepend](#method-array-prepend)
[Arr::prependKeysWith](#method-array-prependkeyswith)
[Arr::pull](#method-array-pull)
[Arr::push](#method-array-push)
[Arr::query](#method-array-query)
[Arr::random](#method-array-random)
[Arr::reject](#method-array-reject)
[Arr::select](#method-array-select)
[Arr::set](#method-array-set)
[Arr::shuffle](#method-array-shuffle)
[Arr::sole](#method-array-sole)
[Arr::some](#method-array-some)
[Arr::sort](#method-array-sort)
[Arr::sortDesc](#method-array-sort-desc)
[Arr::sortRecursive](#method-array-sort-recursive)
[Arr::string](#method-array-string)
[Arr::take](#method-array-take)
[Arr::toCssClasses](#method-array-to-css-classes)
[Arr::toCssStyles](#method-array-to-css-styles)
[Arr::undot](#method-array-undot)
[Arr::where](#method-array-where)
[Arr::whereNotNull](#method-array-where-not-null)
[Arr::wrap](#method-array-wrap)
[data_fill](#method-data-fill)
[data_get](#method-data-get)
[data_set](#method-data-set)
[data_forget](#method-data-forget)
[head](#method-head)
[last](#method-last)
</div>

<a name="numbers-method-list"></a>
### 數字

<div class="collection-method-list" markdown="1">

[Number::abbreviate](#method-number-abbreviate)
[Number::clamp](#method-number-clamp)
[Number::currency](#method-number-currency)
[Number::defaultCurrency](#method-default-currency)
[Number::defaultLocale](#method-default-locale)
[Number::fileSize](#method-number-file-size)
[Number::forHumans](#method-number-for-humans)
[Number::format](#method-number-format)
[Number::ordinal](#method-number-ordinal)
[Number::pairs](#method-number-pairs)
[Number::parse](#method-number-parse)
[Number::parseInt](#method-number-parse-int)
[Number::parseFloat](#method-number-parse-float)
[Number::percentage](#method-number-percentage)
[Number::spell](#method-number-spell)
[Number::spellOrdinal](#method-number-spell-ordinal)
[Number::trim](#method-number-trim)
[Number::useLocale](#method-number-use-locale)
[Number::withLocale](#method-number-with-locale)
[Number::useCurrency](#method-number-use-currency)
[Number::withCurrency](#method-number-with-currency)

</div>

<a name="paths-method-list"></a>
### 路徑

<div class="collection-method-list" markdown="1">

[app_path](#method-app-path)
[base_path](#method-base-path)
[config_path](#method-config-path)
[database_path](#method-database-path)
[lang_path](#method-lang-path)
[public_path](#method-public-path)
[resource_path](#method-resource-path)
[storage_path](#method-storage-path)

</div>

<a name="urls-method-list"></a>
### URL

<div class="collection-method-list" markdown="1">

[action](#method-action)
[asset](#method-asset)
[route](#method-route)
[secure_asset](#method-secure-asset)
[secure_url](#method-secure-url)
[to_action](#method-to-action)
[to_route](#method-to-route)
[uri](#method-uri)
[url](#method-url)

</div>

<a name="miscellaneous-method-list"></a>
### 雜項

<div class="collection-method-list" markdown="1">

[abort](#method-abort)
[abort_if](#method-abort-if)
[abort_unless](#method-abort-unless)
[app](#method-app)
[auth](#method-auth)
[back](#method-back)
[bcrypt](#method-bcrypt)
[blank](#method-blank)
[broadcast](#method-broadcast)
[broadcast_if](#method-broadcast-if)
[broadcast_unless](#method-broadcast-unless)
[cache](#method-cache)
[class_uses_recursive](#method-class-uses-recursive)
[collect](#method-collect)
[config](#method-config)
[context](#method-context)
[cookie](#method-cookie)
[csrf_field](#method-csrf-field)
[csrf_token](#method-csrf-token)
[decrypt](#method-decrypt)
[dd](#method-dd)
[dispatch](#method-dispatch)
[dispatch_sync](#method-dispatch-sync)
[dump](#method-dump)
[encrypt](#method-encrypt)
[env](#method-env)
[event](#method-event)
[fake](#method-fake)
[filled](#method-filled)
[info](#method-info)
[literal](#method-literal)
[logger](#method-logger)
[method_field](#method-method-field)
[now](#method-now)
[old](#method-old)
[once](#method-once)
[optional](#method-optional)
[policy](#method-policy)
[redirect](#method-redirect)
[report](#method-report)
[report_if](#method-report-if)
[report_unless](#method-report-unless)
[request](#method-request)
[rescue](#method-rescue)
[resolve](#method-resolve)
[response](#method-response)
[retry](#method-retry)
[session](#method-session)
[tap](#method-tap)
[throw_if](#method-throw-if)
[throw_unless](#method-throw-unless)
[today](#method-today)
[trait_uses_recursive](#method-trait-uses-recursive)
[transform](#method-transform)
[validator](#method-validator)
[value](#method-value)
[view](#method-view)
[with](#method-with)
[when](#method-when)

</div>

<a name="arrays"></a>
## 陣列與物件

<a name="method-array-accessible"></a>
#### `Arr::accessible()` {.collection-method .first-collection-method}

`Arr::accessible` 方法會判斷指定的值是否可透過陣列方式存取：

```php
use Illuminate\Support\Arr;
use Illuminate\Support\Collection;

$isAccessible = Arr::accessible(['a' => 1, 'b' => 2]);

// true

$isAccessible = Arr::accessible(new Collection);

// true

$isAccessible = Arr::accessible('abc');

// false

$isAccessible = Arr::accessible(new stdClass);

// false
```

<a name="method-array-add"></a>
#### `Arr::add()` {.collection-method}

`Arr::add` 方法會將指定的鍵 / 值配對新增至陣列，前提是該鍵尚未存在於陣列中，或該鍵的值為 `null`：

```php
use Illuminate\Support\Arr;

$array = Arr::add(['name' => 'Desk'], 'price', 100);

// ['name' => 'Desk', 'price' => 100]

$array = Arr::add(['name' => 'Desk', 'price' => null], 'price', 100);

// ['name' => 'Desk', 'price' => 100]
```

<a name="method-array-array"></a>
#### `Arr::array()` {.collection-method}

`Arr::array` 方法使用「點記法」從深層巢狀陣列中擷取值（就如同 [Arr::get()](#method-array-get) 所做的一樣），但如果請求的值不是 `array`，就會擲出 `InvalidArgumentException`：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'Joe', 'languages' => ['PHP', 'Ruby']];

$value = Arr::array($array, 'languages');

// ['PHP', 'Ruby']

$value = Arr::array($array, 'name');

// throws InvalidArgumentException
```

<a name="method-array-boolean"></a>
#### `Arr::boolean()` {.collection-method}

`Arr::boolean` 方法使用「點記法」從深層巢狀陣列中擷取值（就如同 [Arr::get()](#method-array-get) 所做的一樣），但如果請求的值不是 `boolean`，就會擲出 `InvalidArgumentException`：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'Joe', 'available' => true];

$value = Arr::boolean($array, 'available');

// true

$value = Arr::boolean($array, 'name');

// throws InvalidArgumentException
```


<a name="method-array-collapse"></a>
#### `Arr::collapse()` {.collection-method}

`Arr::collapse` 方法會將由多個陣列或集合構成的陣列摺疊成單一陣列：

```php
use Illuminate\Support\Arr;

$array = Arr::collapse([[1, 2, 3], [4, 5, 6], [7, 8, 9]]);

// [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

<a name="method-array-crossjoin"></a>
#### `Arr::crossJoin()` {.collection-method}

`Arr::crossJoin` 方法會對指定的陣列執行交叉聯結，傳回包含所有可能排列組合的笛卡兒積：

```php
use Illuminate\Support\Arr;

$matrix = Arr::crossJoin([1, 2], ['a', 'b']);

/*
    [
        [1, 'a'],
        [1, 'b'],
        [2, 'a'],
        [2, 'b'],
    ]
*/

$matrix = Arr::crossJoin([1, 2], ['a', 'b'], ['I', 'II']);

/*
    [
        [1, 'a', 'I'],
        [1, 'a', 'II'],
        [1, 'b', 'I'],
        [1, 'b', 'II'],
        [2, 'a', 'I'],
        [2, 'a', 'II'],
        [2, 'b', 'I'],
        [2, 'b', 'II'],
    ]
*/
```

<a name="method-array-divide"></a>
#### `Arr::divide()` {.collection-method}

`Arr::divide` 方法會傳回兩個陣列：一個包含指定陣列的鍵，另一個包含指定陣列的值：

```php
use Illuminate\Support\Arr;

[$keys, $values] = Arr::divide(['name' => 'Desk']);

// $keys: ['name']

// $values: ['Desk']
```

<a name="method-array-dot"></a>
#### `Arr::dot()` {.collection-method}

`Arr::dot` 方法會將多維陣列攤平為單層陣列，並使用「點記法」來表示深度：

```php
use Illuminate\Support\Arr;

$array = ['products' => ['desk' => ['price' => 100]]];

$flattened = Arr::dot($array);

// ['products.desk.price' => 100]
```

<a name="method-array-every"></a>
#### `Arr::every()` {.collection-method}

`Arr::every` 方法會確保陣列中的所有值都通過指定的真值測試：

```php
use Illuminate\Support\Arr;

$array = [1, 2, 3];

Arr::every($array, fn ($i) => $i > 0);

// true

Arr::every($array, fn ($i) => $i > 2);

// false
```

<a name="method-array-except"></a>
#### `Arr::except()` {.collection-method}

`Arr::except` 方法會從陣列中移除指定的鍵 / 值配對：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'Desk', 'price' => 100];

$filtered = Arr::except($array, ['price']);

// ['name' => 'Desk']
```

<a name="method-array-except-values"></a>
#### `Arr::exceptValues()` {.collection-method}

`Arr::exceptValues` 方法會從陣列中移除指定的值：

```php
use Illuminate\Support\Arr;

$array = ['foo', 'bar', 'baz', 'qux'];

$filtered = Arr::exceptValues($array, ['foo', 'baz']);

// ['bar', 'qux']
```

您也可以將 `true` 傳給 `strict` 引數，以便在篩選時使用嚴格的型別比較：

```php
use Illuminate\Support\Arr;

$array = [1, '1', 2, '2'];

$filtered = Arr::exceptValues($array, [1, 2], strict: true);

// ['1', '2']
```

<a name="method-array-exists"></a>
#### `Arr::exists()` {.collection-method}

`Arr::exists` 方法會檢查指定的鍵是否存在於提供的陣列中：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'John Doe', 'age' => 17];

$exists = Arr::exists($array, 'name');

// true

$exists = Arr::exists($array, 'salary');

// false
```

<a name="method-array-first"></a>
#### `Arr::first()` {.collection-method}

`Arr::first` 方法會傳回陣列中第一個通過指定真值測試的元素：

```php
use Illuminate\Support\Arr;

$array = [100, 200, 300];

$first = Arr::first($array, function (int $value, int $key) {
    return $value >= 150;
});

// 200
```

您也可以將預設值作為第三個參數傳入此方法。如果沒有任何值通過真值測試，就會傳回這個值：

```php
use Illuminate\Support\Arr;

$first = Arr::first($array, $callback, $default);
```

<a name="method-array-flatten"></a>
#### `Arr::flatten()` {.collection-method}

`Arr::flatten` 方法會將多維陣列攤平為單層陣列：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'Joe', 'languages' => ['PHP', 'Ruby']];

$flattened = Arr::flatten($array);

// ['Joe', 'PHP', 'Ruby']
```

<a name="method-array-float"></a>
#### `Arr::float()` {.collection-method}

`Arr::float` 方法使用「點記法」從深層巢狀陣列中擷取值（就如同 [Arr::get()](#method-array-get) 所做的一樣），但如果請求的值不是 `float`，就會擲出 `InvalidArgumentException`：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'Joe', 'balance' => 123.45];

$value = Arr::float($array, 'balance');

// 123.45

$value = Arr::float($array, 'name');

// throws InvalidArgumentException
```

<a name="method-array-forget"></a>
#### `Arr::forget()` {.collection-method}

`Arr::forget` 方法使用「點記法」，從深層巢狀陣列中移除指定的鍵 / 值配對：

```php
use Illuminate\Support\Arr;

$array = ['products' => ['desk' => ['price' => 100]]];

Arr::forget($array, 'products.desk');

// ['products' => []]
```

<a name="method-array-from"></a>
#### `Arr::from()` {.collection-method}

`Arr::from` 方法會將各種輸入型別轉換成純 PHP 陣列。它支援一系列輸入型別，包括陣列、物件，以及數種常見的 Laravel 介面，例如 `Arrayable`、`Enumerable`、`Jsonable` 與 `JsonSerializable`。此外，它也能處理 `Traversable` 與 `WeakMap` 執行個體：

```php
use Illuminate\Support\Arr;

Arr::from((object) ['foo' => 'bar']); // ['foo' => 'bar']

class TestJsonableObject implements Jsonable
{
    public function toJson($options = 0)
    {
        return json_encode(['foo' => 'bar']);
    }
}

Arr::from(new TestJsonableObject); // ['foo' => 'bar']
```

<a name="method-array-get"></a>
#### `Arr::get()` {.collection-method}

`Arr::get` 方法使用「點記法」從深層巢狀陣列中擷取值：

```php
use Illuminate\Support\Arr;

$array = ['products' => ['desk' => ['price' => 100]]];

$price = Arr::get($array, 'products.desk.price');

// 100
```

`Arr::get` 方法也接受預設值，如果指定的鍵不存在於陣列中，就會傳回這個預設值：

```php
use Illuminate\Support\Arr;

$discount = Arr::get($array, 'products.desk.discount', 0);

// 0
```

<a name="method-array-has"></a>
#### `Arr::has()` {.collection-method}

`Arr::has` 方法使用「點記法」檢查指定的項目是否存在於陣列中：

```php
use Illuminate\Support\Arr;

$array = ['product' => ['name' => 'Desk', 'price' => 100]];

$contains = Arr::has($array, 'product.name');

// true

$contains = Arr::has($array, ['product.price', 'product.discount']);

// false
```

<a name="method-array-hasall"></a>
#### `Arr::hasAll()` {.collection-method}

`Arr::hasAll` 方法使用「點記法」判斷指定的所有鍵是否都存在於給定的陣列中：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'Taylor', 'language' => 'PHP'];

Arr::hasAll($array, ['name']); // true
Arr::hasAll($array, ['name', 'language']); // true
Arr::hasAll($array, ['name', 'IDE']); // false
```

<a name="method-array-hasany"></a>
#### `Arr::hasAny()` {.collection-method}

`Arr::hasAny` 方法使用「點記法」檢查指定集合中的任一個項目是否存在於陣列中：

```php
use Illuminate\Support\Arr;

$array = ['product' => ['name' => 'Desk', 'price' => 100]];

$contains = Arr::hasAny($array, 'product.name');

// true

$contains = Arr::hasAny($array, ['product.name', 'product.discount']);

// true

$contains = Arr::hasAny($array, ['category', 'product.discount']);

// false
```

<a name="method-array-integer"></a>
#### `Arr::integer()` {.collection-method}

`Arr::integer` 方法使用「點記法」從深層巢狀陣列中擷取值（就如同 [Arr::get()](#method-array-get) 所做的一樣），但如果請求的值不是 `int`，就會擲出 `InvalidArgumentException`：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'Joe', 'age' => 42];

$value = Arr::integer($array, 'age');

// 42

$value = Arr::integer($array, 'name');

// throws InvalidArgumentException
```

<a name="method-array-isassoc"></a>
#### `Arr::isAssoc()` {.collection-method}

如果指定的陣列是關聯式陣列，`Arr::isAssoc` 方法會傳回 `true`。若陣列不具備從零開始的連續數字鍵，就會被視為「關聯式」：

```php
use Illuminate\Support\Arr;

$isAssoc = Arr::isAssoc(['product' => ['name' => 'Desk', 'price' => 100]]);

// true

$isAssoc = Arr::isAssoc([1, 2, 3]);

// false
```

<a name="method-array-islist"></a>
#### `Arr::isList()` {.collection-method}

如果指定陣列的鍵是從零開始的連續整數，`Arr::isList` 方法會傳回 `true`：

```php
use Illuminate\Support\Arr;

$isList = Arr::isList(['foo', 'bar', 'baz']);

// true

$isList = Arr::isList(['product' => ['name' => 'Desk', 'price' => 100]]);

// false
```

<a name="method-array-join"></a>
#### `Arr::join()` {.collection-method}

`Arr::join` 方法會以字串串接陣列元素。您還可以使用此方法的第三個引數，指定用於陣列最後一個元素的串接字串：

```php
use Illuminate\Support\Arr;

$array = ['Tailwind', 'Alpine', 'Laravel', 'Livewire'];

$joined = Arr::join($array, ', ');

// Tailwind, Alpine, Laravel, Livewire

$joined = Arr::join($array, ', ', ', and ');

// Tailwind, Alpine, Laravel, and Livewire
```

<a name="method-array-keyby"></a>
#### `Arr::keyBy()` {.collection-method}

`Arr::keyBy` 方法會以指定的鍵作為陣列的索引鍵。如果多個項目具有相同的鍵，則只有最後一個項目會出現在新陣列中：

```php
use Illuminate\Support\Arr;

$array = [
    ['product_id' => 'prod-100', 'name' => 'Desk'],
    ['product_id' => 'prod-200', 'name' => 'Chair'],
];

$keyed = Arr::keyBy($array, 'product_id');

/*
    [
        'prod-100' => ['product_id' => 'prod-100', 'name' => 'Desk'],
        'prod-200' => ['product_id' => 'prod-200', 'name' => 'Chair'],
    ]
*/
```

<a name="method-array-last"></a>
#### `Arr::last()` {.collection-method}

`Arr::last` 方法會傳回陣列中最後一個通過指定真值測試的元素：

```php
use Illuminate\Support\Arr;

$array = [100, 200, 300, 110];

$last = Arr::last($array, function (int $value, int $key) {
    return $value >= 150;
});

// 300
```

您可以將預設值作為第三個引數傳入此方法。如果沒有任何值通過真值測試，就會傳回這個值：

```php
use Illuminate\Support\Arr;

$last = Arr::last($array, $callback, $default);
```

<a name="method-array-map"></a>
#### `Arr::map()` {.collection-method}

`Arr::map` 方法會逐一走訪陣列，並將每個值和鍵傳遞給指定的回呼。陣列中的值會被回呼所傳回的值取代：

```php
use Illuminate\Support\Arr;

$array = ['first' => 'james', 'last' => 'kirk'];

$mapped = Arr::map($array, function (string $value, string $key) {
    return ucfirst($value);
});

// ['first' => 'James', 'last' => 'Kirk']
```

<a name="method-array-map-spread"></a>
#### `Arr::mapSpread()` {.collection-method}

`Arr::mapSpread` 方法會逐一走訪陣列，將每個巢狀項目的值傳入指定的閉包。閉包可以自由修改該項目並加以傳回，進而形成一個由修改後項目組成的新陣列：

```php
use Illuminate\Support\Arr;

$array = [
    [0, 1],
    [2, 3],
    [4, 5],
    [6, 7],
    [8, 9],
];

$mapped = Arr::mapSpread($array, function (int $even, int $odd) {
    return $even + $odd;
});

/*
    [1, 5, 9, 13, 17]
*/
```

<a name="method-array-map-with-keys"></a>
#### `Arr::mapWithKeys()` {.collection-method}

`Arr::mapWithKeys` 方法會逐一走訪陣列，並將每個值傳遞給指定的回呼。該回呼應傳回一個包含單一鍵 / 值配對的關聯式陣列：

```php
use Illuminate\Support\Arr;

$array = [
    [
        'name' => 'John',
        'department' => 'Sales',
        'email' => 'john@example.com',
    ],
    [
        'name' => 'Jane',
        'department' => 'Marketing',
        'email' => 'jane@example.com',
    ]
];

$mapped = Arr::mapWithKeys($array, function (array $item, int $key) {
    return [$item['email'] => $item['name']];
});

/*
    [
        'john@example.com' => 'John',
        'jane@example.com' => 'Jane',
    ]
*/
```

<a name="method-array-only"></a>
#### `Arr::only()` {.collection-method}

`Arr::only` 方法只會從指定的陣列中傳回指定的鍵 / 值配對：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'Desk', 'price' => 100, 'orders' => 10];

$slice = Arr::only($array, ['name', 'price']);

// ['name' => 'Desk', 'price' => 100]
```

<a name="method-array-only-values"></a>
#### `Arr::onlyValues()` {.collection-method}

`Arr::onlyValues` 方法只會傳回陣列中指定的值：

```php
use Illuminate\Support\Arr;

$array = ['foo', 'bar', 'baz', 'qux'];

$filtered = Arr::onlyValues($array, ['foo', 'baz']);

// ['foo', 'baz']
```

您也可以將 `true` 傳給 `strict` 引數，以便在篩選時使用嚴格的型別比較：

```php
use Illuminate\Support\Arr;

$array = [1, '1', 2, '2'];

$filtered = Arr::onlyValues($array, [1, 2], strict: true);

// [1, 2]
```

<a name="method-array-partition"></a>
#### `Arr::partition()` {.collection-method}

`Arr::partition` 方法可與 PHP 的陣列解構搭配使用，將通過指定真值測試的元素與未通過的元素分開：

```php
<?php

use Illuminate\Support\Arr;

$numbers = [1, 2, 3, 4, 5, 6];

[$underThree, $equalOrAboveThree] = Arr::partition($numbers, function (int $i) {
    return $i < 3;
});

dump($underThree);

// [1, 2]

dump($equalOrAboveThree);

// [3, 4, 5, 6]
```

<a name="method-array-pluck"></a>
#### `Arr::pluck()` {.collection-method}

`Arr::pluck` 方法會從陣列中擷取指定鍵的所有值：

```php
use Illuminate\Support\Arr;

$array = [
    ['developer' => ['id' => 1, 'name' => 'Taylor']],
    ['developer' => ['id' => 2, 'name' => 'Abigail']],
];

$names = Arr::pluck($array, 'developer.name');

// ['Taylor', 'Abigail']
```

您也可以指定希望產生的清單使用哪些值作為鍵：

```php
use Illuminate\Support\Arr;

$names = Arr::pluck($array, 'developer.name', 'developer.id');

// [1 => 'Taylor', 2 => 'Abigail']
```

<a name="method-array-prepend"></a>
#### `Arr::prepend()` {.collection-method}

`Arr::prepend` 方法會將項目推入陣列的開頭：

```php
use Illuminate\Support\Arr;

$array = ['one', 'two', 'three', 'four'];

$array = Arr::prepend($array, 'zero');

// ['zero', 'one', 'two', 'three', 'four']
```

如有需要，您可以指定該值應使用的鍵：

```php
use Illuminate\Support\Arr;

$array = ['price' => 100];

$array = Arr::prepend($array, 'Desk', 'name');

// ['name' => 'Desk', 'price' => 100]
```

<a name="method-array-prependkeyswith"></a>
#### `Arr::prependKeysWith()` {.collection-method}

`Arr::prependKeysWith` 會為關聯式陣列的所有鍵名加上指定的前置詞：

```php
use Illuminate\Support\Arr;

$array = [
    'name' => 'Desk',
    'price' => 100,
];

$keyed = Arr::prependKeysWith($array, 'product.');

/*
    [
        'product.name' => 'Desk',
        'product.price' => 100,
    ]
*/
```

<a name="method-array-pull"></a>
#### `Arr::pull()` {.collection-method}

`Arr::pull` 方法會從陣列中傳回並移除一組鍵 / 值配對：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'Desk', 'price' => 100];

$name = Arr::pull($array, 'name');

// $name: Desk

// $array: ['price' => 100]
```

您可以將預設值作為第三個引數傳入此方法。如果鍵不存在，就會傳回這個值：

```php
use Illuminate\Support\Arr;

$value = Arr::pull($array, $key, $default);
```

<a name="method-array-push"></a>
#### `Arr::push()` {.collection-method}

`Arr::push` 方法使用「點記法」將項目推入陣列中。如果指定的鍵處不存在陣列，就會自動建立該陣列：

```php
use Illuminate\Support\Arr;

$array = [];

Arr::push($array, 'office.furniture', 'Desk');

// $array: ['office' => ['furniture' => ['Desk']]]
```

<a name="method-array-query"></a>
#### `Arr::query()` {.collection-method}

`Arr::query` 方法會將陣列轉換成查詢字串：

```php
use Illuminate\Support\Arr;

$array = [
    'name' => 'Taylor',
    'order' => [
        'column' => 'created_at',
        'direction' => 'desc'
    ]
];

Arr::query($array);

// name=Taylor&order%5Bcolumn%5D=created_at&order%5Bdirection%5D=desc
```

<a name="method-array-random"></a>
#### `Arr::random()` {.collection-method}

`Arr::random` 方法會從陣列中傳回隨機的值：

```php
use Illuminate\Support\Arr;

$array = [1, 2, 3, 4, 5];

$random = Arr::random($array);

// 4 - (retrieved randomly)
```

您也可以將要傳回的項目數量作為選用的第二個引數傳入。請注意，一旦提供這個引數，即使只想要一個項目，也會傳回陣列：

```php
use Illuminate\Support\Arr;

$items = Arr::random($array, 2);

// [2, 5] - (retrieved randomly)
```

<a name="method-array-reject"></a>
#### `Arr::reject()` {.collection-method}

`Arr::reject` 方法會使用指定的閉包從陣列中移除項目：

```php
use Illuminate\Support\Arr;

$array = [100, '200', 300, '400', 500];

$filtered = Arr::reject($array, function (string|int $value, int $key) {
    return is_string($value);
});

// [0 => 100, 2 => 300, 4 => 500]
```

<a name="method-array-select"></a>
#### `Arr::select()` {.collection-method}

`Arr::select` 方法會從陣列中選取一組值組成陣列：

```php
use Illuminate\Support\Arr;

$array = [
    ['id' => 1, 'name' => 'Desk', 'price' => 200],
    ['id' => 2, 'name' => 'Table', 'price' => 150],
    ['id' => 3, 'name' => 'Chair', 'price' => 300],
];

Arr::select($array, ['name', 'price']);

// [['name' => 'Desk', 'price' => 200], ['name' => 'Table', 'price' => 150], ['name' => 'Chair', 'price' => 300]]
```

<a name="method-array-set"></a>
#### `Arr::set()` {.collection-method}

`Arr::set` 方法使用「點記法」在深層巢狀陣列中設定值：

```php
use Illuminate\Support\Arr;

$array = ['products' => ['desk' => ['price' => 100]]];

Arr::set($array, 'products.desk.price', 200);

// ['products' => ['desk' => ['price' => 200]]]
```

<a name="method-array-shuffle"></a>
#### `Arr::shuffle()` {.collection-method}

`Arr::shuffle` 方法會隨機重新排列陣列中的項目：

```php
use Illuminate\Support\Arr;

$array = Arr::shuffle([1, 2, 3, 4, 5]);

// [3, 2, 5, 1, 4] - (generated randomly)
```

<a name="method-array-sole"></a>
#### `Arr::sole()` {.collection-method}

`Arr::sole` 方法會使用指定的閉包從陣列中擷取單一值。如果陣列中有多個值符合指定的真值測試，就會擲回 `Illuminate\Support\MultipleItemsFoundException` 例外。如果沒有任何值符合真值測試，則會擲回 `Illuminate\Support\ItemNotFoundException` 例外：

```php
use Illuminate\Support\Arr;

$array = ['Desk', 'Table', 'Chair'];

$value = Arr::sole($array, fn (string $value) => $value === 'Desk');

// 'Desk'
```

<a name="method-array-some"></a>
#### `Arr::some()` {.collection-method}

`Arr::some` 方法會確保陣列中至少有一個值通過指定的真值測試：

```php
use Illuminate\Support\Arr;

$array = [1, 2, 3];

Arr::some($array, fn ($i) => $i > 2);

// true
```

<a name="method-array-sort"></a>
#### `Arr::sort()` {.collection-method}

`Arr::sort` 方法會依陣列的值進行排序：

```php
use Illuminate\Support\Arr;

$array = ['Desk', 'Table', 'Chair'];

$sorted = Arr::sort($array);

// ['Chair', 'Desk', 'Table']
```

您也可以依指定閉包的執行結果來排序陣列：

```php
use Illuminate\Support\Arr;

$array = [
    ['name' => 'Desk'],
    ['name' => 'Table'],
    ['name' => 'Chair'],
];

$sorted = array_values(Arr::sort($array, function (array $value) {
    return $value['name'];
}));

/*
    [
        ['name' => 'Chair'],
        ['name' => 'Desk'],
        ['name' => 'Table'],
    ]
*/
```

<a name="method-array-sort-desc"></a>
#### `Arr::sortDesc()` {.collection-method}

`Arr::sortDesc` 方法會依陣列的值以遞減順序排序：

```php
use Illuminate\Support\Arr;

$array = ['Desk', 'Table', 'Chair'];

$sorted = Arr::sortDesc($array);

// ['Table', 'Desk', 'Chair']
```

您也可以依指定閉包的執行結果來排序陣列：

```php
use Illuminate\Support\Arr;

$array = [
    ['name' => 'Desk'],
    ['name' => 'Table'],
    ['name' => 'Chair'],
];

$sorted = array_values(Arr::sortDesc($array, function (array $value) {
    return $value['name'];
}));

/*
    [
        ['name' => 'Table'],
        ['name' => 'Desk'],
        ['name' => 'Chair'],
    ]
*/
```

<a name="method-array-sort-recursive"></a>
#### `Arr::sortRecursive()` {.collection-method}

`Arr::sortRecursive` 方法會遞迴地排序陣列：對以數字索引的子陣列使用 `sort` 函式，對關聯式子陣列使用 `ksort` 函式：

```php
use Illuminate\Support\Arr;

$array = [
    ['Roman', 'Taylor', 'Li'],
    ['PHP', 'Ruby', 'JavaScript'],
    ['one' => 1, 'two' => 2, 'three' => 3],
];

$sorted = Arr::sortRecursive($array);

/*
    [
        ['JavaScript', 'PHP', 'Ruby'],
        ['one' => 1, 'three' => 3, 'two' => 2],
        ['Li', 'Roman', 'Taylor'],
    ]
*/
```

如果您希望結果以遞減順序排序，可以使用 `Arr::sortRecursiveDesc` 方法。

```php
$sorted = Arr::sortRecursiveDesc($array);
```

<a name="method-array-string"></a>
#### `Arr::string()` {.collection-method}

`Arr::string` 方法使用「點記法」從深層巢狀陣列中擷取值（就如同 [Arr::get()](#method-array-get) 所做的一樣），但如果所要求的值不是 `string`，就會擲回 `InvalidArgumentException`：

```php
use Illuminate\Support\Arr;

$array = ['name' => 'Joe', 'languages' => ['PHP', 'Ruby']];

$value = Arr::string($array, 'name');

// Joe

$value = Arr::string($array, 'languages');

// throws InvalidArgumentException
```

<a name="method-array-take"></a>
#### `Arr::take()` {.collection-method}

`Arr::take` 方法會傳回包含指定數量項目的新陣列：

```php
use Illuminate\Support\Arr;

$array = [0, 1, 2, 3, 4, 5];

$chunk = Arr::take($array, 3);

// [0, 1, 2]
```

您也可以傳入負整數，從陣列的尾端取出指定數量的項目：

```php
$array = [0, 1, 2, 3, 4, 5];

$chunk = Arr::take($array, -2);

// [4, 5]
```

<a name="method-array-to-css-classes"></a>
#### `Arr::toCssClasses()` {.collection-method}

`Arr::toCssClasses` 方法會依條件編譯 CSS 類別字串。此方法接受一個類別陣列，其中陣列的鍵包含您想加入的類別（可為多個），而值則是布林運算式。如果陣列元素具有數字鍵，該類別一律會包含在產生的類別清單中：

```php
use Illuminate\Support\Arr;

$isActive = false;
$hasError = true;

$array = ['p-4', 'font-bold' => $isActive, 'bg-red' => $hasError];

$classes = Arr::toCssClasses($array);

/*
    'p-4 bg-red'
*/
```

<a name="method-array-to-css-styles"></a>
#### `Arr::toCssStyles()` {.collection-method}

`Arr::toCssStyles` 方法會依條件編譯 CSS 樣式字串。此方法接受一個 CSS 宣告陣列，其中陣列的鍵包含您想加入的 CSS 宣告，而值則是布林運算式。如果陣列元素具有數字鍵，該宣告一律會包含在編譯後的 CSS 樣式字串中：

```php
use Illuminate\Support\Arr;

$hasColor = true;

$array = ['background-color: blue', 'color: blue' => $hasColor];

$classes = Arr::toCssStyles($array);

/*
    'background-color: blue; color: blue;'
*/
```

此方法為 Laravel 的下列功能提供支援：允許[將類別合併至 Blade 元件的屬性袋](/docs/{{version}}/blade#conditionally-merge-classes)，以及使用 `@class` [Blade 指令](/docs/{{version}}/blade#conditional-classes)。

<a name="method-array-undot"></a>
#### `Arr::undot()` {.collection-method}

`Arr::undot` 方法會將使用「點記法」的一維陣列展開為多維陣列：

```php
use Illuminate\Support\Arr;

$array = [
    'user.name' => 'Kevin Malone',
    'user.occupation' => 'Accountant',
];

$array = Arr::undot($array);

// ['user' => ['name' => 'Kevin Malone', 'occupation' => 'Accountant']]
```

<a name="method-array-where"></a>
#### `Arr::where()` {.collection-method}

`Arr::where` 方法會使用指定的閉包篩選陣列：

```php
use Illuminate\Support\Arr;

$array = [100, '200', 300, '400', 500];

$filtered = Arr::where($array, function (string|int $value, int $key) {
    return is_string($value);
});

// [1 => '200', 3 => '400']
```

<a name="method-array-where-not-null"></a>
#### `Arr::whereNotNull()` {.collection-method}

`Arr::whereNotNull` 方法會從指定的陣列中移除所有 `null` 值：

```php
use Illuminate\Support\Arr;

$array = [0, null];

$filtered = Arr::whereNotNull($array);

// [0 => 0]
```

<a name="method-array-wrap"></a>
#### `Arr::wrap()` {.collection-method}

`Arr::wrap` 方法會將指定的值包裝在陣列中。如果指定的值已經是陣列，則會原樣傳回而不做修改：

```php
use Illuminate\Support\Arr;

$string = 'Laravel';

$array = Arr::wrap($string);

// ['Laravel']
```

如果指定的值是 `null`，則會傳回空陣列：

```php
use Illuminate\Support\Arr;

$array = Arr::wrap(null);

// []
```

<a name="method-data-fill"></a>
#### `data_fill()` {.collection-method}

`data_fill` 函式使用「點記法」在巢狀陣列或物件中設定缺少的值：

```php
$data = ['products' => ['desk' => ['price' => 100]]];

data_fill($data, 'products.desk.price', 200);

// ['products' => ['desk' => ['price' => 100]]]

data_fill($data, 'products.desk.discount', 10);

// ['products' => ['desk' => ['price' => 100, 'discount' => 10]]]
```

此函式也接受星號作為萬用字元，並會據此填入目標：

```php
$data = [
    'products' => [
        ['name' => 'Desk 1', 'price' => 100],
        ['name' => 'Desk 2'],
    ],
];

data_fill($data, 'products.*.price', 200);

/*
    [
        'products' => [
            ['name' => 'Desk 1', 'price' => 100],
            ['name' => 'Desk 2', 'price' => 200],
        ],
    ]
*/
```

<a name="method-data-get"></a>
#### `data_get()` {.collection-method}

`data_get` 函式使用「點記法」從巢狀陣列或物件中擷取值：

```php
$data = ['products' => ['desk' => ['price' => 100]]];

$price = data_get($data, 'products.desk.price');

// 100
```

`data_get` 函式也接受預設值，如果找不到指定的鍵，就會傳回這個預設值：

```php
$discount = data_get($data, 'products.desk.discount', 0);

// 0
```

此函式也接受以星號表示的萬用字元，可指向陣列或物件中的任何鍵：

```php
$data = [
    'product-one' => ['name' => 'Desk 1', 'price' => 100],
    'product-two' => ['name' => 'Desk 2', 'price' => 150],
];

data_get($data, '*.name');

// ['Desk 1', 'Desk 2'];
```

您可以使用 `{first}` 與 `{last}` 預留位置來擷取陣列中的第一個或最後一個項目：

```php
$flight = [
    'segments' => [
        ['from' => 'LHR', 'departure' => '9:00', 'to' => 'IST', 'arrival' => '15:00'],
        ['from' => 'IST', 'departure' => '16:00', 'to' => 'PKX', 'arrival' => '20:00'],
    ],
];

data_get($flight, 'segments.{first}.arrival');

// 15:00
```

<a name="method-data-set"></a>
#### `data_set()` {.collection-method}

`data_set` 函式使用「點記法」在巢狀陣列或物件中設定值：

```php
$data = ['products' => ['desk' => ['price' => 100]]];

data_set($data, 'products.desk.price', 200);

// ['products' => ['desk' => ['price' => 200]]]
```

此函式也接受以星號表示的萬用字元，並會據此在目標上設定值：

```php
$data = [
    'products' => [
        ['name' => 'Desk 1', 'price' => 100],
        ['name' => 'Desk 2', 'price' => 150],
    ],
];

data_set($data, 'products.*.price', 200);

/*
    [
        'products' => [
            ['name' => 'Desk 1', 'price' => 200],
            ['name' => 'Desk 2', 'price' => 200],
        ],
    ]
*/
```

依預設，任何已存在的值都會被覆寫。如果您只想在值不存在時才設定，可以將 `false` 作為第四個引數傳入此函式：

```php
$data = ['products' => ['desk' => ['price' => 100]]];

data_set($data, 'products.desk.price', 200, overwrite: false);

// ['products' => ['desk' => ['price' => 100]]]
```

<a name="method-data-forget"></a>
#### `data_forget()` {.collection-method}

`data_forget` 函式使用「點記法」移除巢狀陣列或物件中的值：

```php
$data = ['products' => ['desk' => ['price' => 100]]];

data_forget($data, 'products.desk.price');

// ['products' => ['desk' => []]]
```

此函式也接受以星號表示的萬用字元，並會據此移除目標上的值：

```php
$data = [
    'products' => [
        ['name' => 'Desk 1', 'price' => 100],
        ['name' => 'Desk 2', 'price' => 150],
    ],
];

data_forget($data, 'products.*.price');

/*
    [
        'products' => [
            ['name' => 'Desk 1'],
            ['name' => 'Desk 2'],
        ],
    ]
*/
```

<a name="method-head"></a>
#### `head()` {.collection-method}

`head` 函式會傳回指定陣列中的第一個元素。如果陣列是空的，則會傳回 `false`：

```php
$array = [100, 200, 300];

$first = head($array);

// 100
```

<a name="method-last"></a>
#### `last()` {.collection-method}

`last` 函式會傳回指定陣列中的最後一個元素。如果陣列是空的，則會傳回 `false`：

```php
$array = [100, 200, 300];

$last = last($array);

// 300
```

<a name="numbers"></a>
## 數字

<a name="method-number-abbreviate"></a>
#### `Number::abbreviate()` {.collection-method}

`Number::abbreviate` 方法會傳回所提供數值的易讀格式，並以縮寫表示單位：

```php
use Illuminate\Support\Number;

$number = Number::abbreviate(1000);

// 1K

$number = Number::abbreviate(489939);

// 490K

$number = Number::abbreviate(1230000, precision: 2);

// 1.23M
```

<a name="method-number-clamp"></a>
#### `Number::clamp()` {.collection-method}

`Number::clamp` 方法會確保指定的數字維持在指定範圍內。如果數字低於最小值，則傳回最小值。如果數字高於最大值，則傳回最大值：

```php
use Illuminate\Support\Number;

$number = Number::clamp(105, min: 10, max: 100);

// 100

$number = Number::clamp(5, min: 10, max: 100);

// 10

$number = Number::clamp(10, min: 10, max: 100);

// 10

$number = Number::clamp(20, min: 10, max: 100);

// 20
```

<a name="method-number-currency"></a>
#### `Number::currency()` {.collection-method}

`Number::currency` 方法會以字串形式傳回指定值的貨幣表示法：

```php
use Illuminate\Support\Number;

$currency = Number::currency(1000);

// $1,000.00

$currency = Number::currency(1000, in: 'EUR');

// €1,000.00

$currency = Number::currency(1000, in: 'EUR', locale: 'de');

// 1.000,00 €

$currency = Number::currency(1000, in: 'EUR', locale: 'de', precision: 0);

// 1.000 €
```

<a name="method-default-currency"></a>
#### `Number::defaultCurrency()` {.collection-method}

`Number::defaultCurrency` 方法會傳回 `Number` 類別目前使用的預設貨幣：

```php
use Illuminate\Support\Number;

$currency = Number::defaultCurrency();

// USD
```

<a name="method-default-locale"></a>
#### `Number::defaultLocale()` {.collection-method}

`Number::defaultLocale` 方法會傳回 `Number` 類別目前使用的預設地區設定：

```php
use Illuminate\Support\Number;

$locale = Number::defaultLocale();

// en
```

<a name="method-number-file-size"></a>
#### `Number::fileSize()` {.collection-method}

`Number::fileSize` 方法會以字串形式傳回指定位元組值的檔案大小表示法：

```php
use Illuminate\Support\Number;

$size = Number::fileSize(1024);

// 1 KB

$size = Number::fileSize(1024 * 1024);

// 1 MB

$size = Number::fileSize(1024, precision: 2);

// 1.00 KB
```

<a name="method-number-for-humans"></a>
#### `Number::forHumans()` {.collection-method}

`Number::forHumans` 方法會傳回所提供數值的易讀格式：

```php
use Illuminate\Support\Number;

$number = Number::forHumans(1000);

// 1 thousand

$number = Number::forHumans(489939);

// 490 thousand

$number = Number::forHumans(1230000, precision: 2);

// 1.23 million
```

<a name="method-number-format"></a>
#### `Number::format()` {.collection-method}

`Number::format` 方法會將指定的數字格式化為符合地區設定的字串：

```php
use Illuminate\Support\Number;

$number = Number::format(100000);

// 100,000

$number = Number::format(100000, precision: 2);

// 100,000.00

$number = Number::format(100000.123, maxPrecision: 2);

// 100,000.12

$number = Number::format(100000, locale: 'de');

// 100.000
```

<a name="method-number-ordinal"></a>
#### `Number::ordinal()` {.collection-method}

`Number::ordinal` 方法會傳回數字的序數表示法：

```php
use Illuminate\Support\Number;

$number = Number::ordinal(1);

// 1st

$number = Number::ordinal(2);

// 2nd

$number = Number::ordinal(21);

// 21st
```

<a name="method-number-pairs"></a>
#### `Number::pairs()` {.collection-method}

`Number::pairs` 方法會根據指定的範圍與步進值，產生數字配對（子範圍）的陣列。此方法很適合用來將較大的數字範圍分割成較小、易於處理的子範圍，例如分頁或批次處理等工作。`pairs` 方法會傳回由陣列組成的陣列，其中每個內部陣列都代表一組數字配對（子範圍）：

```php
use Illuminate\Support\Number;

$result = Number::pairs(25, 10);

// [[0, 9], [10, 19], [20, 25]]

$result = Number::pairs(25, 10, offset: 0);

// [[0, 10], [10, 20], [20, 25]]
```

<a name="method-number-parse"></a>
#### `Number::parse()` {.collection-method}

`Number::parse` 方法會使用 PHP 的 `NumberFormatter` 解析本地化的數字字串：

```php
use Illuminate\Support\Number;

$result = Number::parse('10,123', locale: 'en');

// 10123.0

$result = Number::parse('10,123', locale: 'fr');

// 10.123
```

<a name="method-number-parse-int"></a>
#### `Number::parseInt()` {.collection-method}

`Number::parseInt` 方法會依據指定的地區設定，將字串解析為整數：

```php
use Illuminate\Support\Number;

$result = Number::parseInt('10.123');

// (int) 10

$result = Number::parseInt('10,123', locale: 'fr');

// (int) 10
```

<a name="method-number-parse-float"></a>
#### `Number::parseFloat()` {.collection-method}

`Number::parseFloat` 方法會依據指定的地區設定，將字串解析為浮點數：

```php
use Illuminate\Support\Number;

$result = Number::parseFloat('10');

// (float) 10.0

$result = Number::parseFloat('10', locale: 'fr');

// (float) 10.0
```

<a name="method-number-percentage"></a>
#### `Number::percentage()` {.collection-method}

`Number::percentage` 方法會以字串形式傳回指定值的百分比表示法：

```php
use Illuminate\Support\Number;

$percentage = Number::percentage(10);

// 10%

$percentage = Number::percentage(10, precision: 2);

// 10.00%

$percentage = Number::percentage(10.123, maxPrecision: 2);

// 10.12%

$percentage = Number::percentage(10, precision: 2, locale: 'de');

// 10,00%
```

<a name="method-number-spell"></a>
#### `Number::spell()` {.collection-method}

`Number::spell` 方法會將指定的數字轉換為以單字組成的字串：

```php
use Illuminate\Support\Number;

$number = Number::spell(102);

// one hundred and two

$number = Number::spell(88, locale: 'fr');

// quatre-vingt-huit
```

`after` 引數讓您指定一個值，在此值之後的所有數字都會以文字拼出：

```php
$number = Number::spell(10, after: 10);

// 10

$number = Number::spell(11, after: 10);

// eleven
```

`until` 引數讓您指定一個值，在此值之前的所有數字都會以文字拼出：

```php
$number = Number::spell(5, until: 10);

// five

$number = Number::spell(10, until: 10);

// 10
```

<a name="method-number-spell-ordinal"></a>
#### `Number::spellOrdinal()` {.collection-method}

`Number::spellOrdinal` 方法會以單字組成的字串傳回數字的序數表示法：

```php
use Illuminate\Support\Number;

$number = Number::spellOrdinal(1);

// first

$number = Number::spellOrdinal(2);

// second

$number = Number::spellOrdinal(21);

// twenty-first
```

<a name="method-number-trim"></a>
#### `Number::trim()` {.collection-method}

`Number::trim` 方法會移除指定數字小數點後末尾的所有零：

```php
use Illuminate\Support\Number;

$number = Number::trim(12.0);

// 12

$number = Number::trim(12.30);

// 12.3
```

<a name="method-number-use-locale"></a>
#### `Number::useLocale()` {.collection-method}

`Number::useLocale` 方法會全域設定數字的預設地區設定，這會影響後續呼叫 `Number` 類別方法時數字與貨幣的格式：

```php
use Illuminate\Support\Number;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Number::useLocale('de');
}
```

<a name="method-number-with-locale"></a>
#### `Number::withLocale()` {.collection-method}

`Number::withLocale` 方法會使用指定的地區設定執行指定的閉包，並在回呼執行完畢後還原原始的地區設定：

```php
use Illuminate\Support\Number;

$number = Number::withLocale('de', function () {
    return Number::format(1500);
});
```

<a name="method-number-use-currency"></a>
#### `Number::useCurrency()` {.collection-method}

`Number::useCurrency` 方法會全域設定數字的預設貨幣，這會影響後續呼叫 `Number` 類別方法時貨幣的格式：

```php
use Illuminate\Support\Number;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Number::useCurrency('GBP');
}
```

<a name="method-number-with-currency"></a>
#### `Number::withCurrency()` {.collection-method}

`Number::withCurrency` 方法會使用指定的貨幣執行指定的閉包，並在回呼執行完畢後還原原始的貨幣：

```php
use Illuminate\Support\Number;

$number = Number::withCurrency('GBP', function () {
    // ...
});
```

<a name="paths"></a>
## 路徑

<a name="method-app-path"></a>
#### `app_path()` {.collection-method}

`app_path` 函式會傳回您應用程式 `app` 目錄的完整路徑。您也可以使用 `app_path` 函式，產生相對於應用程式目錄之檔案的完整路徑：

```php
$path = app_path();

$path = app_path('Http/Controllers/Controller.php');
```

<a name="method-base-path"></a>
#### `base_path()` {.collection-method}

`base_path` 函式會傳回您應用程式根目錄的完整路徑。您也可以使用 `base_path` 函式，產生相對於專案根目錄之指定檔案的完整路徑：

```php
$path = base_path();

$path = base_path('vendor/bin');
```

<a name="method-config-path"></a>
#### `config_path()` {.collection-method}

`config_path` 函式會傳回您應用程式 `config` 目錄的完整路徑。您也可以使用 `config_path` 函式，產生應用程式設定目錄中指定檔案的完整路徑：

```php
$path = config_path();

$path = config_path('app.php');
```

<a name="method-database-path"></a>
#### `database_path()` {.collection-method}

`database_path` 函式會傳回您應用程式 `database` 目錄的完整路徑。您也可以使用 `database_path` 函式，產生資料庫目錄中指定檔案的完整路徑：

```php
$path = database_path();

$path = database_path('factories/UserFactory.php');
```

<a name="method-lang-path"></a>
#### `lang_path()` {.collection-method}

`lang_path` 函式會傳回您應用程式 `lang` 目錄的完整路徑。您也可以使用 `lang_path` 函式，產生該目錄中指定檔案的完整路徑：

```php
$path = lang_path();

$path = lang_path('en/messages.php');
```

> [!NOTE]
> 依預設，Laravel 應用程式骨架不包含 `lang` 目錄。如果您想自訂 Laravel 的語言檔案，可以透過 `lang:publish` Artisan 指令發佈它們。

<a name="method-public-path"></a>
#### `public_path()` {.collection-method}

`public_path` 函式會傳回您應用程式 `public` 目錄的完整路徑。您也可以使用 `public_path` 函式，產生 public 目錄中指定檔案的完整路徑：

```php
$path = public_path();

$path = public_path('css/app.css');
```

<a name="method-resource-path"></a>
#### `resource_path()` {.collection-method}

`resource_path` 函式會傳回您應用程式 `resources` 目錄的完整路徑。您也可以使用 `resource_path` 函式，產生 resources 目錄中指定檔案的完整路徑：

```php
$path = resource_path();

$path = resource_path('sass/app.scss');
```

<a name="method-storage-path"></a>
#### `storage_path()` {.collection-method}

`storage_path` 函式會傳回您應用程式 `storage` 目錄的完整路徑。您也可以使用 `storage_path` 函式，產生 storage 目錄中指定檔案的完整路徑：

```php
$path = storage_path();

$path = storage_path('app/file.txt');
```

<a name="urls"></a>
## URL

<a name="method-action"></a>
#### `action()` {.collection-method}

`action` 函式會為指定的控制器動作產生 URL：

```php
use App\Http\Controllers\HomeController;

$url = action([HomeController::class, 'index']);
```

如果該方法接受路由參數，您可以將它們作為第二個引數傳入該方法：

```php
$url = action([UserController::class, 'profile'], ['id' => 1]);
```

<a name="method-asset"></a>
#### `asset()` {.collection-method}

`asset` 函式會使用目前請求的配置（HTTP 或 HTTPS），為資源產生 URL：

```php
$url = asset('img/photo.jpg');
```

您可以透過在 `.env` 檔案中設定 `ASSET_URL` 變數來設定資源 URL 的主機。如果您將資源託管在 Amazon S3 或其他 CDN 等外部服務上，這會很有用：

```php
// ASSET_URL=http://example.com/assets

$url = asset('img/photo.jpg'); // http://example.com/assets/img/photo.jpg
```

<a name="method-route"></a>
#### `route()` {.collection-method}

`route` 函式會為指定的[具名路由](/docs/{{version}}/routing#named-routes)產生 URL：

```php
$url = route('route.name');
```

如果路由接受參數，您可以將它們作為第二個引數傳入該函式：

```php
$url = route('route.name', ['id' => 1]);
```

依預設，`route` 函式會產生絕對 URL。如果您想產生相對 URL，可以將 `false` 作為第三個引數傳入該函式：

```php
$url = route('route.name', ['id' => 1], false);
```

<a name="method-secure-asset"></a>
#### `secure_asset()` {.collection-method}

`secure_asset` 函式會使用 HTTPS 為資源產生 URL：

```php
$url = secure_asset('img/photo.jpg');
```

<a name="method-secure-url"></a>
#### `secure_url()` {.collection-method}

`secure_url` 函式會為指定的路徑產生完整的 HTTPS URL。您可以在該函式的第二個引數中傳入額外的 URL 區段：

```php
$url = secure_url('user/profile');

$url = secure_url('user/profile', [1]);
```

<a name="method-to-action"></a>
#### `to_action()` {.collection-method}

`to_action` 函式會為指定的控制器動作產生[重新導向的 HTTP 回應](/docs/{{version}}/responses#redirects)：

```php
use App\Http\Controllers\UserController;

return to_action([UserController::class, 'show'], ['user' => 1]);
```

如有需要，您可以將應指派給該重新導向的 HTTP 狀態碼，以及任何額外的回應標頭，分別作為第三與第四個引數傳入 `to_action` 方法：

```php
return to_action(
    [UserController::class, 'show'],
    ['user' => 1],
    302,
    ['X-Framework' => 'Laravel']
);
```

<a name="method-to-route"></a>
#### `to_route()` {.collection-method}

`to_route` 函式會為指定的[具名路由](/docs/{{version}}/routing#named-routes)產生[重新導向的 HTTP 回應](/docs/{{version}}/responses#redirects)：

```php
return to_route('users.show', ['user' => 1]);
```

如有需要，您可以將應指派給該重新導向的 HTTP 狀態碼，以及任何額外的回應標頭，分別作為第三與第四個引數傳入 `to_route` 方法：

```php
return to_route('users.show', ['user' => 1], 302, ['X-Framework' => 'Laravel']);
```

<a name="method-uri"></a>
#### `uri()` {.collection-method}

`uri` 函式會為指定的 URI 產生[流暢的 URI 執行個體](#uri)：

```php
$uri = uri('https://example.com')
    ->withPath('/users')
    ->withQuery(['page' => 1]);
```

如果傳給 `uri` 函式的是包含可叫用的控制器與方法配對的陣列，該函式會為該控制器方法的路由路徑建立 `Uri` 執行個體：

```php
use App\Http\Controllers\UserController;

$uri = uri([UserController::class, 'show'], ['user' => $user]);
```

如果控制器是可叫用的，您只需提供控制器類別名稱即可：

```php
use App\Http\Controllers\UserIndexController;

$uri = uri(UserIndexController::class);
```

如果傳給 `uri` 函式的值符合某個[具名路由](/docs/{{version}}/routing#named-routes)的名稱，就會為該路由的路徑產生 `Uri` 執行個體：

```php
$uri = uri('users.show', ['user' => $user]);
```

<a name="method-url"></a>
#### `url()` {.collection-method}

`url` 函式會為指定的路徑產生完整的 URL：

```php
$url = url('user/profile');

$url = url('user/profile', [1]);
```

如果沒有提供路徑，則會傳回 `Illuminate\Routing\UrlGenerator` 執行個體：

```php
$current = url()->current();

$full = url()->full();

$previous = url()->previous();
```

如需更多有關使用 `url` 函式的資訊，請參閱[URL 產生相關文件](/docs/{{version}}/urls#generating-urls)。

<a name="miscellaneous"></a>
## 雜項

<a name="method-abort"></a>
#### `abort()` {.collection-method}

`abort` 函式會擲出[HTTP 例外](/docs/{{version}}/errors#http-exceptions)，該例外會由[例外處理常式](/docs/{{version}}/errors#handling-exceptions)渲染：

```php
abort(403);
```

您也可以提供要傳送給瀏覽器的例外訊息以及自訂的 HTTP 回應標頭：

```php
abort(403, 'Unauthorized.', $headers);
```

<a name="method-abort-if"></a>
#### `abort_if()` {.collection-method}

如果指定的布林運算式評估為 `true`，`abort_if` 函式就會擲出 HTTP 例外：

```php
abort_if(! Auth::user()->isAdmin(), 403);
```

與 `abort` 方法相同，您也可以將該例外的回應文字作為第三個引數，以及自訂回應標頭的陣列作為第四個引數，傳入此函式。

<a name="method-abort-unless"></a>
#### `abort_unless()` {.collection-method}

如果指定的布林運算式評估為 `false`，`abort_unless` 函式就會擲出 HTTP 例外：

```php
abort_unless(Auth::user()->isAdmin(), 403);
```

與 `abort` 方法相同，您也可以將該例外的回應文字作為第三個引數，以及自訂回應標頭的陣列作為第四個引數，傳入此函式。

<a name="method-app"></a>
#### `app()` {.collection-method}

`app` 函式會傳回[服務容器](/docs/{{version}}/container)執行個體：

```php
$container = app();
```

您可以傳入類別或介面名稱，將它從容器中解析出來：

```php
$api = app('HelpSpot\API');
```

<a name="method-auth"></a>
#### `auth()` {.collection-method}

`auth` 函式會傳回[驗證器](/docs/{{version}}/authentication)執行個體。您可以將它用作 `Auth` 門面的替代方案：

```php
$user = auth()->user();
```

如有需要，您可以指定想存取哪個守衛執行個體：

```php
$user = auth('admin')->user();
```

<a name="method-back"></a>
#### `back()` {.collection-method}

`back` 函式會產生[重新導向的 HTTP 回應](/docs/{{version}}/responses#redirects)，將使用者帶回前一個位置：

```php
return back($status = 302, $headers = [], $fallback = '/');

return back();
```

<a name="method-bcrypt"></a>
#### `bcrypt()` {.collection-method}

`bcrypt` 函式會使用 Bcrypt 對指定的值進行[雜湊](/docs/{{version}}/hashing)。您可以將此函式用作 `Hash` 門面的替代方案：

```php
$password = bcrypt('my-secret-password');
```

<a name="method-blank"></a>
#### `blank()` {.collection-method}

`blank` 函式會判斷指定的值是否為「空白」：

```php
blank('');
blank('   ');
blank(null);
blank(collect());

// true

blank(0);
blank(true);
blank(false);

// false
```

如需 `blank` 的反向操作，請參閱 [filled](#method-filled) 函式。

<a name="method-broadcast"></a>
#### `broadcast()` {.collection-method}

`broadcast` 函式會將指定的[事件](/docs/{{version}}/events)[廣播](/docs/{{version}}/broadcasting)給它的監聽器：

```php
broadcast(new UserRegistered($user));

broadcast(new UserRegistered($user))->toOthers();
```

<a name="method-broadcast-if"></a>
#### `broadcast_if()` {.collection-method}

如果指定的布林運算式評估為 `true`，`broadcast_if` 函式就會將指定的[事件](/docs/{{version}}/events)[廣播](/docs/{{version}}/broadcasting)給它的監聽器：

```php
broadcast_if($user->isActive(), new UserRegistered($user));

broadcast_if($user->isActive(), new UserRegistered($user))->toOthers();
```

<a name="method-broadcast-unless"></a>
#### `broadcast_unless()` {.collection-method}

如果指定的布林運算式評估為 `false`，`broadcast_unless` 函式就會將指定的[事件](/docs/{{version}}/events)[廣播](/docs/{{version}}/broadcasting)給它的監聽器：

```php
broadcast_unless($user->isBanned(), new UserRegistered($user));

broadcast_unless($user->isBanned(), new UserRegistered($user))->toOthers();
```

<a name="method-cache"></a>
#### `cache()` {.collection-method}

`cache` 函式可用來從[快取](/docs/{{version}}/cache)取得值。如果指定的鍵不存在於快取中，則會傳回選用的預設值：

```php
$value = cache('key');

$value = cache('key', 'default');
```

您可以將鍵 / 值配對的陣列傳入該函式，以將項目加入快取。您也應傳入快取值應被視為有效的秒數或持續時間：

```php
cache(['key' => 'value'], 300);

cache(['key' => 'value'], now()->plus(seconds: 10));
```

<a name="method-class-uses-recursive"></a>
#### `class_uses_recursive()` {.collection-method}

`class_uses_recursive` 函式會傳回類別所使用的所有 trait，包括其所有父類別所使用的 trait：

```php
$traits = class_uses_recursive(App\Models\User::class);
```

<a name="method-collect"></a>
#### `collect()` {.collection-method}

`collect` 函式會從指定的值建立[集合](/docs/{{version}}/collections)執行個體：

```php
$collection = collect(['Taylor', 'Abigail']);
```

<a name="method-config"></a>
#### `config()` {.collection-method}

`config` 函式會取得[設定](/docs/{{version}}/configuration)變數的值。您可以使用「點」語法存取設定值，該語法包含檔案名稱以及您想存取的選項。您也可以提供預設值，如果該設定選項不存在，就會傳回這個預設值：

```php
$value = config('app.timezone');

$value = config('app.timezone', $default);
```

您可以透過傳入鍵 / 值配對的陣列，在執行階段變更設定變數。但請注意，此函式只會影響目前請求的設定值，並不會更新您實際的設定值：

```php
config(['app.debug' => true]);
```

<a name="method-context"></a>
#### `context()` {.collection-method}

`context` 函式會從目前的[情境](/docs/{{version}}/context)取得值。您也可以提供預設值，如果該情境鍵不存在，就會傳回這個預設值：

```php
$value = context('trace_id');

$value = context('trace_id', $default);
```

您可以透過傳入鍵 / 值配對的陣列來設定情境值：

```php
use Illuminate\Support\Str;

context(['trace_id' => Str::uuid()->toString()]);
```

<a name="method-cookie"></a>
#### `cookie()` {.collection-method}

`cookie` 函式會建立新的 [cookie](/docs/{{version}}/requests#cookies)執行個體：

```php
$cookie = cookie('name', 'value', $minutes);
```

<a name="method-csrf-field"></a>
#### `csrf_field()` {.collection-method}

`csrf_field` 函式會產生一個包含 CSRF 權杖值的 HTML `hidden` 輸入欄位。例如，使用 [Blade 語法](/docs/{{version}}/blade)：

```blade
{{ csrf_field() }}
```

<a name="method-csrf-token"></a>
#### `csrf_token()` {.collection-method}

`csrf_token` 函式會擷取目前 CSRF 權杖的值：

```php
$token = csrf_token();
```

<a name="method-decrypt"></a>
#### `decrypt()` {.collection-method}

`decrypt` 函式會[解密](/docs/{{version}}/encryption)指定的值。您可以將此函式用作 `Crypt` 門面的替代方案：

```php
$password = decrypt($value);
```

如需 `decrypt` 的反向操作，請參閱 [encrypt](#method-encrypt) 函式。

<a name="method-dd"></a>
#### `dd()` {.collection-method}

`dd` 函式會傾印指定的變數並結束指令碼的執行：

```php
dd($value);

dd($value1, $value2, $value3, ...);
```

如果您不想中止指令碼的執行，請改用 [dump](#method-dump) 函式。

<a name="method-dispatch"></a>
#### `dispatch()` {.collection-method}

`dispatch` 函式會將指定的[任務](/docs/{{version}}/queues#creating-jobs)推入 Laravel 的[任務佇列](/docs/{{version}}/queues)：

```php
dispatch(new App\Jobs\SendEmails);
```

<a name="method-dispatch-sync"></a>
#### `dispatch_sync()` {.collection-method}

`dispatch_sync` 函式會將指定的任務推入[同步](/docs/{{version}}/queues#synchronous-dispatching)佇列，使其立即被處理：

```php
dispatch_sync(new App\Jobs\SendEmails);
```

<a name="method-dump"></a>
#### `dump()` {.collection-method}

`dump` 函式會傾印指定的變數：

```php
dump($value);

dump($value1, $value2, $value3, ...);
```

如果您想在傾印變數之後停止執行指令碼，請改用 [dd](#method-dd) 函式。

<a name="method-encrypt"></a>
#### `encrypt()` {.collection-method}

`encrypt` 函式會[加密](/docs/{{version}}/encryption)指定的值。您可以將此函式用作 `Crypt` 門面的替代方案：

```php
$secret = encrypt('my-secret-value');
```

如需 `encrypt` 的反向操作，請參閱 [decrypt](#method-decrypt) 函式。

<a name="method-env"></a>
#### `env()` {.collection-method}

`env` 函式會擷取[環境變數](/docs/{{version}}/configuration#environment-configuration)的值，或傳回預設值：

```php
$env = env('APP_ENV');

$env = env('APP_ENV', 'production');
```

> [!WARNING]
> 如果您在部署過程中執行 `config:cache` 指令，請確保只從設定檔內部呼叫 `env` 函式。一旦設定被快取，`.env` 檔案就不會被載入，而所有對 `env` 函式的呼叫都會傳回外部環境變數（例如伺服器層級或系統層級的環境變數）或 `null`。

<a name="method-event"></a>
#### `event()` {.collection-method}

`event` 函式會將指定的[事件](/docs/{{version}}/events)派送給它的監聽器：

```php
event(new UserRegistered($user));
```

<a name="method-fake"></a>
#### `fake()` {.collection-method}

`fake` 函式會從容器解析 [Faker](https://github.com/FakerPHP/Faker) 單例，對於在模型工廠、資料庫種子資料、測試以及視圖原型製作中建立假資料很有用：

```blade
@for ($i = 0; $i < 10; $i++)
    <dl>
        <dt>Name</dt>
        <dd>{{ fake()->name() }}</dd>

        <dt>Email</dt>
        <dd>{{ fake()->unique()->safeEmail() }}</dd>
    </dl>
@endfor
```

依預設，`fake` 函式會使用 `config/app.php` 設定中的 `app.faker_locale` 設定選項。通常，此設定選項是透過 `APP_FAKER_LOCALE` 環境變數來設定。您也可以將地區設定傳給 `fake` 函式來指定它。每個地區設定都會解析出各自獨立的單例：

```php
fake('nl_NL')->name();
```

<a name="method-filled"></a>
#### `filled()` {.collection-method}

`filled` 函式會判斷指定的值是否「非空白」：

```php
filled(0);
filled(true);
filled(false);

// true

filled('');
filled('   ');
filled(null);
filled(collect());

// false
```

如需 `filled` 的反向操作，請參閱 [blank](#method-blank) 函式。

<a name="method-info"></a>
#### `info()` {.collection-method}

`info` 函式會將資訊寫入您應用程式的[日誌](/docs/{{version}}/logging)：

```php
info('Some helpful information!');
```

您也可以將情境資料的陣列傳入此函式：

```php
info('User login attempt failed.', ['id' => $user->id]);
```

<a name="method-literal"></a>
#### `literal()` {.collection-method}

`literal` 函式會建立新的 [stdClass](https://www.php.net/manual/en/class.stdclass.php) 執行個體，並將指定的具名引數作為其屬性：

```php
$obj = literal(
    name: 'Joe',
    languages: ['PHP', 'Ruby'],
);

$obj->name; // 'Joe'
$obj->languages; // ['PHP', 'Ruby']
```

<a name="method-logger"></a>
#### `logger()` {.collection-method}

`logger` 函式可用來將 `debug` 層級的訊息寫入[日誌](/docs/{{version}}/logging)：

```php
logger('Debug message');
```

您也可以將情境資料的陣列傳入此函式：

```php
logger('User has logged in.', ['id' => $user->id]);
```

如果沒有傳任何值給此函式，則會傳回 [logger](/docs/{{version}}/logging) 執行個體：

```php
logger()->error('You are not allowed here.');
```

<a name="method-method-field"></a>
#### `method_field()` {.collection-method}

`method_field` 函式會產生一個包含表單 HTTP 動詞偽造值的 HTML `hidden` 輸入欄位。例如，使用 [Blade 語法](/docs/{{version}}/blade)：

```blade
<form method="POST">
    {{ method_field('DELETE') }}
</form>
```

<a name="method-now"></a>
#### `now()` {.collection-method}

`now` 函式會為目前時間建立新的 `Illuminate\Support\Carbon` 執行個體：

```php
$now = now();
```

<a name="method-old"></a>
#### `old()` {.collection-method}

`old` 函式會[擷取](/docs/{{version}}/requests#retrieving-input)閃存至工作階段的[舊輸入](/docs/{{version}}/requests#old-input)值：

```php
$value = old('value');

$value = old('value', 'default');
```

由於提供給 `old` 函式作為第二個引數的「預設值」通常是 Eloquent 模型的屬性，Laravel 允許您直接將整個 Eloquent 模型作為第二個引數傳入 `old` 函式。這樣做時，Laravel 會假設提供給 `old` 函式的第一個引數是應被視為「預設值」的 Eloquent 屬性名稱：

```blade
{{ old('name', $user->name) }}

// Is equivalent to...

{{ old('name', $user) }}
```

<a name="method-once"></a>
#### `once()` {.collection-method}

`once` 函式會執行指定的回呼，並在請求期間將結果快取在記憶體中。之後任何以相同回呼呼叫 `once` 函式的動作，都會傳回先前快取的結果：

```php
function random(): int
{
    return once(function () {
        return random_int(1, 1000);
    });
}

random(); // 123
random(); // 123 (cached result)
random(); // 123 (cached result)
```

當 `once` 函式是從某個物件執行個體內部執行時，快取的結果會專屬於該物件執行個體：

```php
<?php

class NumberService
{
    public function all(): array
    {
        return once(fn () => [1, 2, 3]);
    }
}

$service = new NumberService;

$service->all();
$service->all(); // (cached result)

$secondService = new NumberService;

$secondService->all();
$secondService->all(); // (cached result)
```
<a name="method-optional"></a>
#### `optional()` {.collection-method}

`optional` 函式接受任何引數，並允許您存取該物件的屬性或是呼叫它的方法。如果指定的物件是 `null`，屬性和方法會傳回 `null`，而不會造成錯誤：

```php
return optional($user->address)->street;

{!! old('name', optional($user)->name) !!}
```

`optional` 函式也接受閉包作為第二個引數。如果作為第一個引數提供的值不是 null，就會叫用該閉包：

```php
return optional(User::find($id), function (User $user) {
    return $user->name;
});
```

<a name="method-policy"></a>
#### `policy()` {.collection-method}

`policy` 方法會為指定的類別擷取[原則](/docs/{{version}}/authorization#creating-policies)執行個體：

```php
$policy = policy(App\Models\User::class);
```

<a name="method-redirect"></a>
#### `redirect()` {.collection-method}

`redirect` 函式會傳回[重新導向的 HTTP 回應](/docs/{{version}}/responses#redirects)，或者，如果在沒有引數的情況下呼叫，則傳回重新導向器執行個體：

```php
return redirect($to = null, $status = 302, $headers = [], $secure = null);

return redirect('/home');

return redirect()->route('route.name');
```

<a name="method-report"></a>
#### `report()` {.collection-method}

`report` 函式會使用您的[例外處理常式](/docs/{{version}}/errors#handling-exceptions)來報告例外：

```php
report($e);
```

`report` 函式也接受字串作為引數。當傳入字串時，該函式會建立一個以該字串作為訊息的例外：

```php
report('Something went wrong.');
```

<a name="method-report-if"></a>
#### `report_if()` {.collection-method}

如果有指定的布林運算式評估為 `true`，`report_if` 函式就會使用您的[例外處理常式](/docs/{{version}}/errors#handling-exceptions)來報告例外：

```php
report_if($shouldReport, $e);

report_if($shouldReport, 'Something went wrong.');
```

<a name="method-report-unless"></a>
#### `report_unless()` {.collection-method}

如果有指定的布林運算式評估為 `false`，`report_unless` 函式就會使用您的[例外處理常式](/docs/{{version}}/errors#handling-exceptions)來報告例外：

```php
report_unless($reportingDisabled, $e);

report_unless($reportingDisabled, 'Something went wrong.');
```

<a name="method-request"></a>
#### `request()` {.collection-method}

`request` 函式會傳回目前的[請求](/docs/{{version}}/requests)執行個體，或從目前的請求取得輸入欄位的值：

```php
$request = request();

$value = request('key', $default);
```

<a name="method-rescue"></a>
#### `rescue()` {.collection-method}

`rescue` 函式會執行指定的閉包，並捕捉執行期間發生的任何例外。所有被捕捉到的例外都會送到您的[例外處理常式](/docs/{{version}}/errors#handling-exceptions)；不過，請求會繼續處理：

```php
return rescue(function () {
    return $this->method();
});
```

您也可以將第二個引數傳入 `rescue` 函式。如果在執行閉包時發生例外，就會傳回此引數作為「預設」值：

```php
return rescue(function () {
    return $this->method();
}, false);

return rescue(function () {
    return $this->method();
}, function () {
    return $this->failure();
});
```

您可以提供 `report` 引數給 `rescue` 函式，以決定是否應透過 `report` 函式來報告該例外：

```php
return rescue(function () {
    return $this->method();
}, report: function (Throwable $throwable) {
    return $throwable instanceof InvalidArgumentException;
});
```

<a name="method-resolve"></a>
#### `resolve()` {.collection-method}

`resolve` 函式會使用[服務容器](/docs/{{version}}/container)將指定的類別或介面名稱解析為執行個體：

```php
$api = resolve('HelpSpot\API');
```

<a name="method-response"></a>
#### `response()` {.collection-method}

`response` 函式會建立[回應](/docs/{{version}}/responses)執行個體，或取得回應工廠的執行個體：

```php
return response('Hello World', 200, $headers);

return response()->json(['foo' => 'bar'], 200, $headers);
```

<a name="method-retry"></a>
#### `retry()` {.collection-method}

`retry` 函式會嘗試執行指定的回呼，直到達到指定的最大嘗試次數為止。如果回呼沒有擲出例外，就會傳回它的傳回值。如果回呼擲出例外，就會自動重試。如果超過最大嘗試次數，就會擲出該例外：

```php
return retry(5, function () {
    // Attempt 5 times while resting 100ms between attempts...
}, 100);
```

睡眠期間也接受 `CarbonInterval` 執行個體：

```php
use function Illuminate\Support\seconds;

return retry(5, function () {
    // Attempt 5 times while resting 5 seconds between attempts...
}, seconds(5));
```

如果您想手動計算每次嘗試之間要睡眠的毫秒數，可以將閉包作為第三個引數傳入 `retry` 函式：

```php
use Exception;

return retry(5, function () {
    // ...
}, function (int $attempt, Exception $exception) {
    return $attempt * 100;
});
```

為了方便，您可以提供陣列作為 `retry` 函式的第一個引數。此陣列會用來決定後續每次嘗試之間要睡眠多少毫秒：

```php
return retry([100, 200], function () {
    // Sleep for 100ms on first retry, 200ms on second retry...
});
```

若只想在特定條件下重試，您可以將閉包作為第四個引數傳入 `retry` 函式：

```php
use App\Exceptions\TemporaryException;
use Exception;

return retry(5, function () {
    // ...
}, 100, function (Exception $exception) {
    return $exception instanceof TemporaryException;
});
```

<a name="method-session"></a>
#### `session()` {.collection-method}

`session` 函式可用來取得或設定[工作階段](/docs/{{version}}/session)值：

```php
$value = session('key');
```

您可以透過將鍵 / 值配對的陣列傳入該函式來設定值：

```php
session(['chairs' => 7, 'instruments' => 3]);
```

如果沒有傳任何值給此函式，則會傳回工作階段存放區：

```php
$value = session()->get('key');

session()->put('key', $value);
```

<a name="method-tap"></a>
#### `tap()` {.collection-method}

`tap` 函式接受兩個引數：任意的 `$value` 與一個閉包。`$value` 會被傳入該閉包，然後由 `tap` 函式傳回。閉包的傳回值並不重要：

```php
$user = tap(User::first(), function (User $user) {
    $user->name = 'Taylor';

    $user->save();
});
```

如果沒有傳入閉包給 `tap` 函式，您可以對指定的 `$value` 呼叫任何方法。您所呼叫方法的傳回值一律是 `$value`，無論該方法在其定義中實際傳回什麼。例如，Eloquent 的 `update` 方法通常會傳回整數。不過，我們可以透過 `tap` 函式串接 `update` 方法的呼叫，強制該方法傳回模型本身：

```php
$user = tap($user)->update([
    'name' => $name,
    'email' => $email,
]);
```

若要為類別加入 `tap` 方法，您可以將 `Illuminate\Support\Traits\Tappable` trait 加到該類別。此 trait 的 `tap` 方法接受一個 Closure 作為唯一引數。物件執行個體本身會被傳入該 Closure，然後由 `tap` 方法傳回：

```php
return $user->tap(function (User $user) {
    // ...
});
```

<a name="method-throw-if"></a>
#### `throw_if()` {.collection-method}

如果有指定的布林運算式評估為 `true`，`throw_if` 函式就會擲出指定的例外：

```php
throw_if(! Auth::user()->isAdmin(), AuthorizationException::class);

throw_if(
    ! Auth::user()->isAdmin(),
    AuthorizationException::class,
    'You are not allowed to access this page.'
);
```

<a name="method-throw-unless"></a>
#### `throw_unless()` {.collection-method}

如果有指定的布林運算式評估為 `false`，`throw_unless` 函式就會擲出指定的例外：

```php
throw_unless(Auth::user()->isAdmin(), AuthorizationException::class);

throw_unless(
    Auth::user()->isAdmin(),
    AuthorizationException::class,
    'You are not allowed to access this page.'
);
```

<a name="method-today"></a>
#### `today()` {.collection-method}

`today` 函式會為目前日期建立新的 `Illuminate\Support\Carbon` 執行個體：

```php
$today = today();
```

<a name="method-trait-uses-recursive"></a>
#### `trait_uses_recursive()` {.collection-method}

`trait_uses_recursive` 函式會傳回某個 trait 所使用的所有 trait：

```php
$traits = trait_uses_recursive(\Illuminate\Notifications\Notifiable::class);
```

<a name="method-transform"></a>
#### `transform()` {.collection-method}

如果指定的值不是[空白](#method-blank)，`transform` 函式就會對該值執行閉包，然後傳回該閉包的傳回值：

```php
$callback = function (int $value) {
    return $value * 2;
};

$result = transform(5, $callback);

// 10
```

您可以將預設值或閉包作為第三個引數傳入此函式。如果指定的值是空白，就會傳回這個值：

```php
$result = transform(null, $callback, 'The value is blank');

// The value is blank
```

<a name="method-validator"></a>
#### `validator()` {.collection-method}

`validator` 函式會以指定的引數建立新的[驗證器](/docs/{{version}}/validation)執行個體。您可以將它用作 `Validator` 門面的替代方案：

```php
$validator = validator($data, $rules, $messages);
```

<a name="method-value"></a>
#### `value()` {.collection-method}

`value` 函式會傳回傳給它的值。不過，如果您傳入閉包給該函式，就會執行該閉包並傳回它的傳回值：

```php
$result = value(true);

// true

$result = value(function () {
    return false;
});

// false
```

您可以將額外的引數傳入 `value` 函式。如果第一個引數是閉包，則額外的參數會作為引數傳入該閉包，否則它們會被忽略：

```php
$result = value(function (string $name) {
    return $name;
}, 'Taylor');

// 'Taylor'
```

<a name="method-view"></a>
#### `view()` {.collection-method}

`view` 函式會擷取[視圖](/docs/{{version}}/views)執行個體：

```php
return view('auth.login');
```

<a name="method-with"></a>
#### `with()` {.collection-method}

`with` 函式會傳回傳給它的值。如果將閉包作為第二個引數傳入該函式，就會執行該閉包並傳回它的傳回值：

```php
$callback = function (mixed $value) {
    return is_numeric($value) ? $value * 2 : 0;
};

$result = with(5, $callback);

// 10

$result = with(null, $callback);

// 0

$result = with(5, null);

// 5
```

<a name="method-when"></a>
#### `when()` {.collection-method}

如果有指定的條件評估為 `true`，`when` 函式就會傳回傳給它的值。否則，會傳回 `null`。如果將閉包作為第二個引數傳入該函式，就會執行該閉包並傳回它的傳回值：

```php
$value = when(true, 'Hello World');

$value = when(true, fn () => 'Hello World');
```

`when` 函式主要用於依條件呈現 HTML 屬性：

```blade
<div {!! when($condition, 'wire:poll="calculate"') !!}>
    ...
</div>
```

<a name="other-utilities"></a>
## 其他工具

<a name="benchmarking"></a>
### 效能基準測試

有時您可能會想快速測試應用程式某些部分的效能。在這種情況下，您可以使用 `Benchmark` 支援類別來測量指定回呼完成所需的毫秒數：

```php
<?php

use App\Models\User;
use Illuminate\Support\Benchmark;

Benchmark::dd(fn () => User::find(1)); // 0.1 ms

Benchmark::dd([
    'Scenario 1' => fn () => User::count(), // 0.5 ms
    'Scenario 2' => fn () => User::all()->count(), // 20.0 ms
]);
```

依預設，指定的回呼會執行一次（一次迭代），其持續時間會顯示在瀏覽器 / 主控台中。

若要叫用回呼超過一次，您可以將回呼應叫用的迭代次數作為第二個引數傳入該方法。當回呼執行超過一次時，`Benchmark` 類別會傳回所有迭代中執行該回呼所需的平均毫秒數：

```php
Benchmark::dd(fn () => User::count(), iterations: 10); // 0.5 ms
```

有時，您可能想對回呼的執行進行基準測試，同時仍取得該回呼的傳回值。`value` 方法會傳回一個元組，其中包含該回呼的傳回值以及執行該回呼所需的毫秒數：

```php
[$count, $duration] = Benchmark::value(fn () => User::count());
```

<a name="dates"></a>
### 日期與時間

Laravel 內含 [Carbon](https://carbon.nesbot.com/guide/getting-started/introduction.html)，這是一個功能強大的日期與時間操作函式庫。若要建立新的 `Carbon` 執行個體，您可以叫用 `now` 函式。此函式在您的 Laravel 應用程式中是全域可用的：

```php
$now = now();
```

或者，您也可以使用 `Illuminate\Support\Carbon` 類別建立新的 `Carbon` 執行個體：

```php
use Illuminate\Support\Carbon;

$now = Carbon::now();
```

Laravel 還為 `Carbon` 執行個體加入了 `plus` 與 `minus` 方法，讓您能輕鬆操作執行個體的日期與時間：

```php
return now()->plus(minutes: 5);
return now()->plus(hours: 8);
return now()->plus(weeks: 4);

return now()->minus(minutes: 5);
return now()->minus(hours: 8);
return now()->minus(weeks: 4);
```

如需 Carbon 及其功能的詳盡討論，請參閱 [Carbon 官方文件](https://carbon.nesbot.com/guide/getting-started/introduction.html)。

<a name="interval-functions"></a>
#### 間隔函式

Laravel 也提供 `milliseconds`、`seconds`、`minutes`、`hours`、`days`、`weeks`、`months` 與 `years` 函式，這些函式會傳回繼承自 PHP [DateInterval](https://www.php.net/manual/en/class.dateinterval.php) 類別的 `CarbonInterval` 執行個體。凡是 Laravel 接受 `DateInterval` 執行個體的地方，都可以使用這些函式：

```php
use Illuminate\Support\Facades\Cache;

use function Illuminate\Support\{minutes};

Cache::put('metrics', $metrics, minutes(10));
```

<a name="deferred-functions"></a>
### 延遲函式

雖然 Laravel 的[佇列任務](/docs/{{version}}/queues)可讓您將工作排入佇列以在背景處理，但有時您可能有一些簡單的工作想延遲執行，而不想設定或維護長時間執行的佇列工作者。

延遲函式讓您可以將閉包的執行延後到 HTTP 回應傳送給使用者之後，使您的應用程式感覺快速且靈敏。若要延遲閉包的執行，只需將閉包傳給 `Illuminate\Support\defer` 函式：

```php
use App\Services\Metrics;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use function Illuminate\Support\defer;

Route::post('/orders', function (Request $request) {
    // Create order...

    defer(fn () => Metrics::reportOrder($order));

    return $order;
});
```

依預設，只有當叫用 `Illuminate\Support\defer` 的 HTTP 回應、Artisan 指令或佇列任務成功完成時，延遲函式才會執行。這表示如果請求產生 `4xx` 或 `5xx` 的 HTTP 回應，延遲函式就不會執行。如果您希望延遲函式一律執行，可以將 `always` 方法串接到您的延遲函式上：

```php
defer(fn () => Metrics::reportOrder($order))->always();
```

> [!WARNING]
> 如果您安裝了 [Swoole PHP 擴充功能](https://www.php.net/manual/en/book.swoole.php)，Laravel 的 `defer` 函式可能會與 Swoole 自己的全域 `defer` 函式衝突，導致網頁伺服器錯誤。請務必透過明確指定命名空間的方式呼叫 Laravel 的 `defer` 輔助函式：`use function Illuminate\Support\defer;`

<a name="cancelling-deferred-functions"></a>
#### 取消延遲函式

如果您需要在延遲函式執行前取消它，可以使用 `forget` 方法依名稱取消該函式。若要為延遲函式命名，請提供第二個引數給 `Illuminate\Support\defer` 函式：

```php
defer(fn () => Metrics::report(), 'reportMetrics');

defer()->forget('reportMetrics');
```

<a name="disabling-deferred-functions-in-tests"></a>
#### 在測試中停用延遲函式

撰寫測試時，停用延遲函式可能會很有用。您可以在測試中呼叫 `withoutDefer`，指示 Laravel 立即叫用所有延遲函式：

```php tab=Pest
test('without defer', function () {
    $this->withoutDefer();

    // ...
});
```

```php tab=PHPUnit
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_without_defer(): void
    {
        $this->withoutDefer();

        // ...
    }
}
```

如果您想為某個測試案例中的所有測試停用延遲函式，可以在基底 `TestCase` 類別的 `setUp` 方法中呼叫 `withoutDefer` 方法：

```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

abstract class TestCase extends BaseTestCase
{
    protected function setUp(): void// [tl! add:start]
    {
        parent::setUp();

        $this->withoutDefer();
    }// [tl! add:end]
}
```

<a name="lottery"></a>
### 樂透

Laravel 的樂透類別可用來依指定的機率集合執行回呼。當您只想對一定比例的傳入請求執行程式碼時，這特別有用：

```php
use Illuminate\Support\Lottery;

Lottery::odds(1, 20)
    ->winner(fn () => $user->won())
    ->loser(fn () => $user->lost())
    ->choose();
```

您可以將 Laravel 的樂透類別與其他 Laravel 功能結合使用。例如，您可能希望只將少部分慢查詢報告給您的例外處理常式。而且，由於樂透類別是可呼叫的，我們可以將該類別的執行個體傳入任何接受可呼叫物件的方法：

```php
use Carbon\CarbonInterval;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Lottery;

DB::whenQueryingForLongerThan(
    CarbonInterval::seconds(2),
    Lottery::odds(1, 100)->winner(fn () => report('Querying > 2 seconds.')),
);
```

<a name="testing-lotteries"></a>
#### 測試樂透

Laravel 提供了一些簡單的方法，讓您能輕鬆測試應用程式的樂透叫用：

```php
// Lottery will always win...
Lottery::alwaysWin();

// Lottery will always lose...
Lottery::alwaysLose();

// Lottery will win then lose, and finally return to normal behavior...
Lottery::fix([true, false]);

// Lottery will return to normal behavior...
Lottery::determineResultsNormally();
```

<a name="pipeline"></a>
### 管線

Laravel 的 `Pipeline` 門面提供了一種方便的方式，可將指定的輸入「管線化」通過一系列可叫用的類別、閉包或可呼叫物件，讓每個類別都有機會檢視或修改輸入，並叫用管線中的下一個可呼叫物件：

```php
use Closure;
use App\Models\User;
use Illuminate\Support\Facades\Pipeline;

$user = Pipeline::send($user)
    ->through([
        function (User $user, Closure $next) {
            // ...

            return $next($user);
        },
        function (User $user, Closure $next) {
            // ...

            return $next($user);
        },
    ])
    ->then(fn (User $user) => $user);
```

如您所見，管線中的每個可叫用類別或閉包都會收到輸入以及一個 `$next` 閉包。叫用 `$next` 閉包會叫用管線中的下一個可呼叫物件。您可能已經注意到，這與[中介層](/docs/{{version}}/middleware)非常相似。

當管線中的最後一個可呼叫物件叫用 `$next` 閉包時，提供給 `then` 方法的可呼叫物件就會被叫用。通常，這個可呼叫物件只會傳回指定的輸入。為了方便，如果您只想在輸入處理完畢後將它傳回，可以使用 `thenReturn` 方法。

當然，如前所述，您並不限於只能將閉包提供給管線。您也可以提供可叫用的類別。如果提供的是類別名稱，該類別會透過 Laravel 的[服務容器](/docs/{{version}}/container)執行個體化，讓相依性可以被注入到該可叫用類別中：

```php
$user = Pipeline::send($user)
    ->through([
        GenerateProfilePhoto::class,
        ActivateSubscription::class,
        SendWelcomeEmail::class,
    ])
    ->thenReturn();
```

可以在管線上叫用 `withinTransaction` 方法，自動將管線的所有步驟包裝在單一的資料庫交易中：

```php
$user = Pipeline::send($user)
    ->withinTransaction()
    ->through([
        ProcessOrder::class,
        TransferFunds::class,
        UpdateInventory::class,
    ])
    ->thenReturn();
```

<a name="sleep"></a>
### 睡眠

Laravel 的 `Sleep` 類別是 PHP 原生 `sleep` 與 `usleep` 函式的輕量包裝，除了提供更好的可測試性，也提供了對開發者友善的時間操作 API：

```php
use Illuminate\Support\Sleep;

$waiting = true;

while ($waiting) {
    Sleep::for(1)->second();

    $waiting = /* ... */;
}
```

`Sleep` 類別提供多種方法，讓您能使用不同的時間單位：

```php
// Return a value after sleeping...
$result = Sleep::for(1)->second()->then(fn () => 1 + 1);

// Sleep while a given value is true...
Sleep::for(1)->second()->while(fn () => shouldKeepSleeping());

// Pause execution for 90 seconds...
Sleep::for(1.5)->minutes();

// Pause execution for 2 seconds...
Sleep::for(2)->seconds();

// Pause execution for 500 milliseconds...
Sleep::for(500)->milliseconds();

// Pause execution for 5,000 microseconds...
Sleep::for(5000)->microseconds();

// Pause execution until a given time...
Sleep::until(now()->plus(minutes: 1));

// Alias of PHP's native "sleep" function...
Sleep::sleep(2);

// Alias of PHP's native "usleep" function...
Sleep::usleep(5000);
```

若要輕鬆組合時間單位，您可以使用 `and` 方法：

```php
Sleep::for(1)->second()->and(10)->milliseconds();
```

<a name="testing-sleep"></a>
#### 測試睡眠

當測試使用 `Sleep` 類別或 PHP 原生睡眠函式的程式碼時，您的測試會暫停執行。如您所預期，這會使您的測試套件明顯變慢。例如，假設您正在測試以下程式碼：

```php
$waiting = /* ... */;

$seconds = 1;

while ($waiting) {
    Sleep::for($seconds++)->seconds();

    $waiting = /* ... */;
}
```

通常，測試這段程式碼會花費*至少*一秒。幸運的是，`Sleep` 類別讓我們可以「模擬」睡眠，讓測試套件保持快速：

```php tab=Pest
it('waits until ready', function () {
    Sleep::fake();

    // ...
});
```

```php tab=PHPUnit
public function test_it_waits_until_ready()
{
    Sleep::fake();

    // ...
}
```

當模擬 `Sleep` 類別時，實際的執行暫停會被略過，因此測試會快上許多。

`Sleep` 類別一旦被模擬，就能針對預期應發生的「睡眠」進行斷言。為了說明這點，假設我們正在測試一段會暫停執行三次的程式碼，且每次暫停都增加一秒。使用 `assertSequence` 方法，我們可以斷言程式碼「睡了」正確的時間，同時讓測試保持快速：

```php tab=Pest
it('checks if ready three times', function () {
    Sleep::fake();

    // ...

    Sleep::assertSequence([
        Sleep::for(1)->second(),
        Sleep::for(2)->seconds(),
        Sleep::for(3)->seconds(),
    ]);
});
```

```php tab=PHPUnit
public function test_it_checks_if_ready_three_times()
{
    Sleep::fake();

    // ...

    Sleep::assertSequence([
        Sleep::for(1)->second(),
        Sleep::for(2)->seconds(),
        Sleep::for(3)->seconds(),
    ]);
}
```

當然，`Sleep` 類別還提供各種其他斷言，供您在測試時使用：

```php
use Carbon\CarbonInterval as Duration;
use Illuminate\Support\Sleep;

// Assert that sleep was called 3 times...
Sleep::assertSleptTimes(3);

// Assert against the duration of sleep...
Sleep::assertSlept(function (Duration $duration): bool {
    return /* ... */;
}, times: 1);

// Assert that the Sleep class was never invoked...
Sleep::assertNeverSlept();

// Assert that, even if Sleep was called, no execution paused occurred...
Sleep::assertInsomniac();
```

有時，每當發生模擬睡眠時執行某個動作可能會很有用。為了達成這一點，您可以提供回呼給 `whenFakingSleep` 方法。在下列範例中，我們使用 Laravel 的[時間操作輔助函式](/docs/{{version}}/mocking#interacting-with-time)來依每次睡眠的持續時間立即推進時間：

```php
use Carbon\CarbonInterval as Duration;

$this->freezeTime();

Sleep::fake();

Sleep::whenFakingSleep(function (Duration $duration) {
    // Progress time when faking sleep...
    $this->travel($duration->totalMilliseconds)->milliseconds();
});
```

由於推進時間是常見的需求，`fake` 方法接受 `syncWithCarbon` 引數，以便在測試中睡眠時讓 Carbon 保持同步：

```php
Sleep::fake(syncWithCarbon: true);

$start = now();

Sleep::for(1)->second();

$start->diffForHumans(); // 1 second ago
```

每當 Laravel 暫停執行時，內部都會使用 `Sleep` 類別。例如，[retry](#method-retry) 輔助函式在睡眠時會使用 `Sleep` 類別，讓使用該輔助函式時能有更好的可測試性。

<a name="timebox"></a>
### 時間盒

Laravel 的 `Timebox` 類別會確保指定的回呼一律花費固定的時間執行，即使其實際執行較早完成也一樣。這對密碼學運算和使用者身分驗證檢查特別有用，因為攻擊者可能會利用執行時間的差異來推斷敏感資訊。

如果執行超過固定期間，`Timebox` 就沒有效果。開發人員應自行選擇足夠長的時間作為固定期間，以因應最壞的情況。

call 方法接受一個閉包與以微秒為單位的時間限制，然後執行該閉包並等待直到達到時間限制：

```php
use Illuminate\Support\Timebox;

(new Timebox)->call(function ($timebox) {
    // ...
}, microseconds: 10000);
```

如果在閉包內擲出例外，此類別會遵守已定義的延遲，並在延遲之後重新擲出該例外。

<a name="uri"></a>
### URI

Laravel 的 `Uri` 類別提供了方便且流暢的介面，用來建立與操作 URI。此類別包裝了底層 League URI 套件所提供的功能，並與 Laravel 的路由系統無縫整合。

您可以輕鬆地使用靜態方法建立 `Uri` 執行個體：

```php
use App\Http\Controllers\UserController;
use App\Http\Controllers\InvokableController;
use Illuminate\Support\Uri;

// Generate a URI instance from the given string...
$uri = Uri::of('https://example.com/path');

// Generate URI instances to paths, named routes, or controller actions...
$uri = Uri::to('/dashboard');
$uri = Uri::route('users.show', ['user' => 1]);
$uri = Uri::signedRoute('users.show', ['user' => 1]);
$uri = Uri::temporarySignedRoute('user.index', now()->plus(minutes: 5));
$uri = Uri::action([UserController::class, 'index']);
$uri = Uri::action(InvokableController::class);

// Generate a URI instance from the current request URL...
$uri = $request->uri();
```

一旦取得 URI 執行個體，您就可以流暢地修改它：

```php
$uri = Uri::of('https://example.com')
    ->withScheme('http')
    ->withHost('test.com')
    ->withPort(8000)
    ->withPath('/users')
    ->withQuery(['page' => 2])
    ->withFragment('section-1');
```

<a name="inspecting-uris"></a>
#### 檢視 URI

`Uri` 類別也讓您能輕鬆檢視底層 URI 的各個組成部分：

```php
$origin = $uri->origin();
$scheme = $uri->scheme();
$authority = $uri->authority();
$host = $uri->host();
$port = $uri->port();
$path = $uri->path();
$segments = $uri->pathSegments();
$query = $uri->query();
$fragment = $uri->fragment();
```

<a name="manipulating-query-strings"></a>
#### 操作查詢字串

`Uri` 類別提供數個方法，可用來操作 URI 的查詢字串。`withQuery` 方法可用來將額外的查詢字串參數合併到現有的查詢字串中：

```php
$uri = $uri->withQuery(['sort' => 'name']);
```

`withQueryIfMissing` 方法可用來在指定的鍵尚未存在於查詢字串中時，將額外的查詢字串參數合併到現有的查詢字串中：

```php
$uri = $uri->withQueryIfMissing(['page' => 1]);
```

`replaceQuery` 方法可用來完全以新的查詢字串取代現有的查詢字串：

```php
$uri = $uri->replaceQuery(['page' => 1]);
```

`pushOntoQuery` 方法可用來將額外的參數推入值為陣列的查詢字串參數中：

```php
$uri = $uri->pushOntoQuery('filter', ['active', 'pending']);
```

`withoutQuery` 方法可用來從查詢字串中移除參數：

```php
$uri = $uri->withoutQuery(['page']);
```

<a name="generating-responses-from-uris"></a>
#### 從 URI 產生回應

`redirect` 方法可用來產生指向指定 URI 的 `RedirectResponse` 執行個體：

```php
$uri = Uri::of('https://example.com');

return $uri->redirect();
```

或者，您也可以直接從路由或控制器動作傳回 `Uri` 執行個體，它會自動產生重新導向至所傳回 URI 的回應：

```php
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Uri;

Route::get('/redirect', function () {
    return Uri::to('/index')
        ->withQuery(['sort' => 'name']);
});
```
