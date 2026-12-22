# Eloquent：變更器與轉型

- [簡介](#introduction)
- [存取器與變更器](#accessors-and-mutators)
    - [定義存取器](#defining-an-accessor)
    - [定義變更器](#defining-a-mutator)
- [屬性轉型](#attribute-casting)
    - [陣列與 JSON 轉型](#array-and-json-casting)
    - [向量轉型](#vector-casting)
    - [二進位轉型](#binary-casting)
    - [日期轉型](#date-casting)
    - [列舉轉型](#enum-casting)
    - [加密轉型](#encrypted-casting)
    - [查詢時轉型](#query-time-casting)
- [自訂轉型](#custom-casts)
    - [值物件轉型](#value-object-casting)
    - [陣列 / JSON 序列化](#array-json-serialization)
    - [傳入轉型](#inbound-casting)
    - [轉型參數](#cast-parameters)
    - [比較轉型值](#comparing-cast-values)
    - [Castables](#castables)

<a name="introduction"></a>
## 簡介

存取器、變更器與屬性轉型可讓您在擷取或設定模型執行個體上的 Eloquent 屬性值時轉換這些值。例如，您可能希望使用 [Laravel 加密器](/docs/{{version}}/encryption)在值儲存於資料庫時將其加密，並在透過 Eloquent 模型存取該屬性時自動解密。或者，您可能希望將儲存在資料庫中的 JSON 字串，在透過 Eloquent 模型存取時轉換為陣列。

<a name="accessors-and-mutators"></a>
## 存取器與變更器

<a name="defining-an-accessor"></a>
### 定義存取器

存取器會在存取 Eloquent 屬性值時轉換該值。若要定義存取器，請在模型上建立一個受保護的方法來代表可存取的屬性。此方法名稱應對應於底層模型屬性／資料庫欄位的「camel case」表示法（若適用）。

在此範例中，我們將為 `first_name` 屬性定義存取器。當 Eloquent 嘗試擷取 `first_name` 屬性的值時，會自動呼叫此存取器。所有屬性存取器／變更器方法都必須宣告 `Illuminate\Database\Eloquent\Casts\Attribute` 的傳回型別提示：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Get the user's first name.
     */
    protected function firstName(): Attribute
    {
        return Attribute::make(
            get: fn (string $value) => ucfirst($value),
        );
    }
}
```

所有存取器方法都會傳回 `Attribute` 執行個體，該執行個體定義屬性將如何被存取，以及（選擇性地）如何被變更。在此範例中，我們只定義屬性將如何被存取。為此，我們將 `get` 引數提供給 `Attribute` 類別的建構函式。

如您所見，欄位的原始值會傳遞給存取器，讓您可以操作並傳回該值。若要存取存取器的值，您只需存取模型執行個體上的 `first_name` 屬性：

```php
use App\Models\User;

$user = User::find(1);

$firstName = $user->first_name;
```

> [!NOTE]
> 如果您希望將這些計算出的值新增至模型的陣列 / JSON 表示法，[您必須將其附加](/docs/{{version}}/eloquent-serialization#appending-values-to-json)。

<a name="building-value-objects-from-multiple-attributes"></a>
#### 從多個屬性建構值物件

有時您的存取器可能需要將多個模型屬性轉換成單一的「值物件」。為此，您的 `get` 閉包可以接受第二個引數 `$attributes`，它會自動提供給閉包，並包含模型目前所有屬性的陣列：

```php
use App\Support\Address;
use Illuminate\Database\Eloquent\Casts\Attribute;

/**
 * Interact with the user's address.
 */
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
    );
}
```

<a name="accessor-caching"></a>
#### 存取器快取

當存取器傳回值物件時，對值物件所做的任何變更都會在儲存模型之前自動同步回模型。這是因為 Eloquent 會保留存取器傳回的執行個體，以便每次呼叫存取器時都能傳回相同的執行個體：

```php
use App\Models\User;

$user = User::find(1);

$user->address->lineOne = 'Updated Address Line 1 Value';
$user->address->lineTwo = 'Updated Address Line 2 Value';

$user->save();
```

不過，您有時可能希望為字串與布林值這類基本型別的值啟用快取，特別是當它們的運算相當耗費資源時。為此，您可以在定義存取器時呼叫 `shouldCache` 方法：

```php
protected function hash(): Attribute
{
    return Attribute::make(
        get: fn (string $value) => bcrypt(gzuncompress($value)),
    )->shouldCache();
}
```

如果您希望停用屬性的物件快取行為，可以在定義屬性時呼叫 `withoutObjectCaching` 方法：

```php
/**
 * Interact with the user's address.
 */
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
    )->withoutObjectCaching();
}
```

<a name="defining-a-mutator"></a>
### 定義變更器

變更器會在設定 Eloquent 屬性值時轉換該值。若要定義變更器，您可以在定義屬性時提供 `set` 引數。讓我們為 `first_name` 屬性定義一個變更器。當我們嘗試設定模型上 `first_name` 屬性的值時，會自動呼叫此變更器：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Interact with the user's first name.
     */
    protected function firstName(): Attribute
    {
        return Attribute::make(
            get: fn (string $value) => ucfirst($value),
            set: fn (string $value) => strtolower($value),
        );
    }
}
```

變更器閉包會收到即將設定至屬性的值，讓您可以操作該值並傳回操作後的值。若要使用我們的變更器，我們只需在 Eloquent 模型上設定 `first_name` 屬性：

```php
use App\Models\User;

$user = User::find(1);

$user->first_name = 'Sally';
```

在此範例中，會以值 `Sally` 呼叫 `set` 回呼。然後，變更器會對名稱套用 `strtolower` 函式，並將其結果值設定到模型的內部 `$attributes` 陣列中。

<a name="mutating-multiple-attributes"></a>
#### 變更多個屬性

有時您的變更器可能需要在底層模型上設定多個屬性。為此，您可以從 `set` 閉包傳回陣列。陣列中的每個鍵都應對應於與模型相關聯的底層屬性／資料庫欄位：

```php
use App\Support\Address;
use Illuminate\Database\Eloquent\Casts\Attribute;

/**
 * Interact with the user's address.
 */
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
        set: fn (Address $value) => [
            'address_line_one' => $value->lineOne,
            'address_line_two' => $value->lineTwo,
        ],
    );
}
```

<a name="attribute-casting"></a>
## 屬性轉型

屬性轉型提供的功能類似於存取器與變更器，但不需要在模型上定義任何額外的方法。取而代之的是，模型的 `casts` 方法提供了一種便利的方式，可將屬性轉換為常見的資料型別。

`casts` 方法應傳回一個陣列，其中鍵是要轉型的屬性名稱，值則是您希望將欄位轉型成的型別。支援的轉型型別如下：

<div class="content-list" markdown="1">

- `array`
- `AsFluent::class`
- `AsStringable::class`
- `AsUri::class`
- `AsVector::class`
- `boolean`
- `collection`
- `date`
- `datetime`
- `immutable_date`
- `immutable_datetime`
- <code>decimal:&lt;precision&gt;</code>
- `double`
- `encrypted`
- `encrypted:array`
- `encrypted:collection`
- `encrypted:object`
- `float`
- `hashed`
- `integer`
- `object`
- `real`
- `string`
- `timestamp`

</div>

為了示範屬性轉型，讓我們將資料庫中儲存為整數（`0` 或 `1`）的 `is_admin` 屬性轉型為布林值：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Get the attributes that should be cast.
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'is_admin' => 'boolean',
        ];
    }
}
```

定義轉型之後，當您存取 `is_admin` 屬性時，它一律會被轉型為布林值，即使底層值在資料庫中是儲存為整數也一樣：

```php
$user = App\Models\User::find(1);

if ($user->is_admin) {
    // ...
}
```

如果您需要在執行階段新增暫存的轉型，可以使用 `mergeCasts` 方法。這些轉型定義會新增到模型上已定義的任何轉型中：

```php
$user->mergeCasts([
    'is_admin' => 'integer',
    'options' => 'object',
]);
```

> [!WARNING]
> 值為 `null` 的屬性不會被轉型。此外，您絕不應定義與關聯同名的轉型（或屬性），也不應將轉型指派給模型的主鍵。

<a name="stringable-casting"></a>
#### Stringable 轉型

您可以使用 `Illuminate\Database\Eloquent\Casts\AsStringable` 轉型類別，將模型屬性轉型為[流暢的 Illuminate\Support\Stringable 物件](/docs/{{version}}/strings#fluent-strings-method-list)：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\AsStringable;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Get the attributes that should be cast.
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'directory' => AsStringable::class,
        ];
    }
}
```

<a name="array-and-json-casting"></a>
### 陣列與 JSON 轉型

當處理以序列化 JSON 儲存的欄位時，`array` 轉型特別有用。例如，如果您的資料庫有一個包含序列化 JSON 的 `JSON` 或 `TEXT` 欄位類型，為該屬性新增 `array` 轉型後，當您在 Eloquent 模型上存取它時，就會自動將該屬性反序列化為 PHP 陣列：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Get the attributes that should be cast.
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'options' => 'array',
        ];
    }
}
```

定義轉型之後，您可以存取 `options` 屬性，它會自動從 JSON 反序列化為 PHP 陣列。當您設定 `options` 屬性的值時，指定的陣列會自動序列化回 JSON 以便儲存：

```php
use App\Models\User;

$user = User::find(1);

$options = $user->options;

$options['key'] = 'value';

$user->options = $options;

$user->save();
```

若要以更精簡的語法更新 JSON 屬性的單一欄位，您可以[將該屬性設為可大量指派](/docs/{{version}}/eloquent#mass-assignment-json-columns)，並在呼叫 `update` 方法時使用 `->` 運算子：

```php
$user = User::find(1);

$user->update(['options->key' => 'value']);
```

<a name="json-and-unicode"></a>
#### JSON 與 Unicode

如果您希望將陣列屬性儲存為包含未逸出 Unicode 字元的 JSON，可以使用 `json:unicode` 轉型：

```php
/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => 'json:unicode',
    ];
}
```

<a name="array-object-and-collection-casting"></a>
#### 陣列物件與集合轉型

雖然標準的 `array` 轉型對許多應用程式來說已經足夠，但它確實有一些缺點。由於 `array` 轉型傳回的是基本型別，因此無法直接修改陣列中的個別項目。例如，以下程式碼會觸發 PHP 錯誤：

```php
$user = User::find(1);

$user->options['key'] = $value;
```

為了解決這個問題，Laravel 提供了 `AsArrayObject` 轉型，可將您的 JSON 屬性轉型為 [ArrayObject](https://www.php.net/manual/en/class.arrayobject.php) 類別。此功能採用了 Laravel 的[自訂轉型](#custom-casts)機制來實作，讓 Laravel 能聰明地快取並轉換被修改的物件，使個別項目可以被修改而不會觸發 PHP 錯誤。若要使用 `AsArrayObject` 轉型，只需將其指派給屬性：

```php
use Illuminate\Database\Eloquent\Casts\AsArrayObject;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsArrayObject::class,
    ];
}
```

同樣地，Laravel 提供了 `AsCollection` 轉型，可將您的 JSON 屬性轉型為 Laravel [Collection](/docs/{{version}}/collections) 執行個體：

```php
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::class,
    ];
}
```

預設情況下，將 `null` 指派給使用 `AsArrayObject` 或 `AsCollection` 轉型的屬性時，會在資料庫中儲存 JSON 的 `null` 值。如果您希望將 `null` 值改為儲存為原生 SQL 的 `NULL` 值，可以在定義轉型時呼叫 `nullable` 方法：

```php
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::nullable(),
    ];
}
```

`nullable` 方法也可以與自訂集合類別結合使用：

```php
'options' => AsCollection::nullable(OptionCollection::class),
```

`AsArrayObject` 轉型也提供了具有相同行為的 `nullable` 方法。

如果您希望 `AsCollection` 轉型具現化自訂集合類別，而不是 Laravel 的基底集合類別，可以將集合類別名稱作為轉型引數提供：

```php
use App\Collections\OptionCollection;
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::using(OptionCollection::class),
    ];
}
```

`of` 方法可用來表示集合項目應透過集合的 [mapInto 方法](/docs/{{version}}/collections#method-mapinto)對應至指定的類別：

```php
use App\ValueObjects\Option;
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::of(Option::class)
    ];
}
```

將集合對應至物件時，該物件應實作 `Illuminate\Contracts\Support\Arrayable` 與 `JsonSerializable` 介面，以定義其執行個體應如何序列化為 JSON 存入資料庫：

```php
<?php

namespace App\ValueObjects;

use Illuminate\Contracts\Support\Arrayable;
use JsonSerializable;

class Option implements Arrayable, JsonSerializable
{
    public string $name;
    public mixed $value;
    public bool $isLocked;

    /**
     * Create a new Option instance.
     */
    public function __construct(array $data)
    {
        $this->name = $data['name'];
        $this->value = $data['value'];
        $this->isLocked = $data['is_locked'];
    }

    /**
     * Get the instance as an array.
     *
     * @return array{name: string, data: string, is_locked: bool}
     */
    public function toArray(): array
    {
        return [
            'name' => $this->name,
            'value' => $this->value,
            'is_locked' => $this->isLocked,
        ];
    }

    /**
     * Specify the data which should be serialized to JSON.
     *
     * @return array{name: string, data: string, is_locked: bool}
     */
    public function jsonSerialize(): array
    {
        return $this->toArray();
    }
}
```

<a name="vector-casting"></a>
### 向量轉型

您可以使用 `Illuminate\Database\Eloquent\Casts\AsVector` 轉型類別，將資料庫的向量欄位與 PHP 陣列互相轉型：

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

設定屬性時，此轉型接受 PHP 陣列或 `Arrayable` 執行個體（例如 Laravel 集合）。擷取屬性時，此轉型會傳回浮點數陣列。

<a name="binary-casting"></a>
### 二進位轉型

如果您的 Eloquent 模型除了自動遞增的 ID 欄位之外，還有[二進位類型](/docs/{{version}}/migrations#column-method-binary)的 `uuid` 或 `ulid` 欄位，您可以使用 `AsBinary` 轉型，自動在其二進位表示法之間轉型該值：

```php
use Illuminate\Database\Eloquent\Casts\AsBinary;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'uuid' => AsBinary::uuid(),
        'ulid' => AsBinary::ulid(),
    ];
}
```

在模型上定義轉型之後，您可以將 UUID / ULID 屬性值設定為物件執行個體或字串。Eloquent 會自動將該值轉型為其二進位表示法。擷取屬性值時，您一律會收到純文字字串值：

```php
use Illuminate\Support\Str;

$user->uuid = Str::uuid();

return $user->uuid;

// "6e8cdeed-2f32-40bd-b109-1e4405be2140"
```

<a name="date-casting"></a>
### 日期轉型

預設情況下，Eloquent 會將 `created_at` 與 `updated_at` 欄位轉型為 [Carbon](https://github.com/briannesbitt/Carbon) 執行個體，它延伸了 PHP 的 `DateTime` 類別，並提供各式各樣實用的方法。您可以透過在模型的 `casts` 方法中定義額外的日期轉型，來轉型其他日期屬性。通常，日期應使用 `datetime` 或 `immutable_datetime` 轉型型別來轉型。

定義 `date` 或 `datetime` 轉型時，您也可以指定日期的格式。當[模型序列化為陣列或 JSON](/docs/{{version}}/eloquent-serialization)時，將使用此格式：

```php
/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'created_at' => 'datetime:Y-m-d',
    ];
}
```

當欄位被轉型為日期時，您可以將對應的模型屬性值設定為 UNIX 時間戳記、日期字串（`Y-m-d`）、日期時間字串，或 `DateTime` / `Carbon` 執行個體。日期的值會被正確轉換並儲存在您的資料庫中。

您可以透過在模型上定義 `serializeDate` 方法，自訂模型所有日期的預設序列化格式。此方法不會影響日期在資料庫中儲存時的格式：

```php
/**
 * Prepare a date for array / JSON serialization.
 */
protected function serializeDate(DateTimeInterface $date): string
{
    return $date->format('Y-m-d');
}
```

若要指定模型日期實際儲存在資料庫時應使用的格式，您應使用模型 `Table` 屬性上的 `dateFormat` 引數：

```php
use Illuminate\Database\Eloquent\Attributes\Table;

#[Table(dateFormat: 'U')]
class Flight extends Model
{
    // ...
}
```

<a name="date-casting-and-timezones"></a>
#### 日期轉型、序列化與時區

預設情況下，`date` 與 `datetime` 轉型會將日期序列化為 UTC 的 ISO-8601 日期字串（`YYYY-MM-DDTHH:MM:SS.uuuuuuZ`），無論應用程式的 `timezone` 設定選項中指定了什麼時區。我們強烈建議您一律使用此序列化格式，並將應用程式的日期儲存在 UTC 時區，而不要變更應用程式 `timezone` 設定選項的預設值 `UTC`。在整個應用程式中一致使用 UTC 時區，將可與其他以 PHP 與 JavaScript 撰寫的日期操作程式庫達到最高程度的互通性。

如果對 `date` 或 `datetime` 轉型套用自訂格式（例如 `datetime:Y-m-d H:i:s`），日期序列化時將使用 Carbon 執行個體的內部時區。通常，這會是應用程式 `timezone` 設定選項中指定的時區。然而，重要的是，`created_at` 與 `updated_at` 這類 `timestamp` 欄位不在此行為範圍內，無論應用程式的時區設定為何，它們一律以 UTC 格式化。

<a name="enum-casting"></a>
### 列舉轉型

Eloquent 也允許您將屬性值轉型為 PHP [列舉（Enums）](https://www.php.net/manual/en/language.enumerations.backed.php)。為此，您可以在模型的 `casts` 方法中指定要轉型的屬性與列舉：

```php
use App\Enums\ServerStatus;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'status' => ServerStatus::class,
    ];
}
```

在模型上定義轉型之後，當您與指定的屬性互動時，它會自動與列舉之間進行轉型：

```php
if ($server->status == ServerStatus::Provisioned) {
    $server->status = ServerStatus::Ready;

    $server->save();
}
```

<a name="casting-arrays-of-enums"></a>
#### 列舉陣列轉型

有時您可能需要讓模型在單一欄位中儲存列舉值陣列。為此，您可以使用 Laravel 提供的 `AsEnumArrayObject` 或 `AsEnumCollection` 轉型：

```php
use App\Enums\ServerStatus;
use Illuminate\Database\Eloquent\Casts\AsEnumCollection;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'statuses' => AsEnumCollection::of(ServerStatus::class),
    ];
}
```

<a name="encrypted-casting"></a>
### 加密轉型

`encrypted` 轉型會使用 Laravel 內建的[加密](/docs/{{version}}/encryption)功能來加密模型的屬性值。此外，`encrypted:array`、`encrypted:collection`、`encrypted:object`、`AsEncryptedArrayObject` 與 `AsEncryptedCollection` 轉型的運作方式與其未加密的對應項目相同；不過，如您所預期，底層值儲存在資料庫時會經過加密。

由於加密後文字的最終長度無法預測，且比其純文字對應內容更長，請確保相關的資料庫欄位為 `TEXT` 類型或更大。此外，由於這些值在資料庫中已加密，您將無法查詢或搜尋加密的屬性值。

<a name="key-rotation"></a>
#### 金鑰輪替

如您所知，Laravel 會使用應用程式 `app` 設定檔中指定的 `key` 設定值來加密字串。通常，此值對應於 `APP_KEY` 環境變數的值。如果您需要輪替應用程式的加密金鑰，可以[優雅地完成](/docs/{{version}}/encryption#gracefully-rotating-encryption-keys)。

<a name="query-time-casting"></a>
### 查詢時轉型

有時您可能需要在執行查詢時套用轉型，例如從資料表選取原始值時。例如，請考量以下查詢：

```php
use App\Models\Post;
use App\Models\User;

$users = User::select([
    'users.*',
    'last_posted_at' => Post::selectRaw('MAX(created_at)')
        ->whereColumn('user_id', 'users.id')
])->get();
```

此查詢結果上的 `last_posted_at` 屬性會是單純的字串。如果我們能在執行查詢時為此屬性套用 `datetime` 轉型，那就太好了。幸運的是，我們可以使用 `withCasts` 方法來達成：

```php
$users = User::select([
    'users.*',
    'last_posted_at' => Post::selectRaw('MAX(created_at)')
        ->whereColumn('user_id', 'users.id')
])->withCasts([
    'last_posted_at' => 'datetime'
])->get();
```

<a name="custom-casts"></a>
## 自訂轉型

Laravel 有各式各樣內建且實用的轉型型別；不過，您偶爾可能需要定義自己的轉型型別。若要建立轉型，請執行 `make:cast` Artisan 指令。新的轉型類別會放在您的 `app/Casts` 目錄中：

```shell
php artisan make:cast AsJson
```

所有自訂轉型類別都會實作 `CastsAttributes` 介面。實作此介面的類別必須定義 `get` 與 `set` 方法。`get` 方法負責將來自資料庫的原始值轉換為轉型值，而 `set` 方法應將轉型值轉換為可儲存於資料庫的原始值。作為範例，我們將重新實作內建的 `json` 轉型型別作為自訂轉型型別：

```php
<?php

namespace App\Casts;

use Illuminate\Contracts\Database\Eloquent\CastsAttributes;
use Illuminate\Database\Eloquent\Model;

class AsJson implements CastsAttributes
{
    /**
     * Cast the given value.
     *
     * @param  array<string, mixed>  $attributes
     * @return array<string, mixed>
     */
    public function get(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): array {
        return json_decode($value, true);
    }

    /**
     * Prepare the given value for storage.
     *
     * @param  array<string, mixed>  $attributes
     */
    public function set(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): string {
        return json_encode($value);
    }
}
```

定義自訂轉型型別之後，您可以使用其類別名稱將其附加至模型屬性：

```php
<?php

namespace App\Models;

use App\Casts\AsJson;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Get the attributes that should be cast.
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'options' => AsJson::class,
        ];
    }
}
```

<a name="value-object-casting"></a>
### 值物件轉型

您並非只能將值轉型為基本型別。您也可以將值轉型為物件。定義將值轉型為物件的自訂轉型，與轉型為基本型別非常類似；不過，如果您的值物件包含多個資料庫欄位，`set` 方法必須傳回一組鍵／值配對的陣列，用來設定模型上可儲存的原始值。如果您的值物件只影響單一欄位，則只需傳回可儲存的值即可。

作為範例，我們將定義一個自訂轉型類別，將多個模型值轉型為單一 `Address` 值物件。我們假設 `Address` 值物件有兩個公開屬性：`lineOne` 與 `lineTwo`：

```php
<?php

namespace App\Casts;

use App\ValueObjects\Address;
use Illuminate\Contracts\Database\Eloquent\CastsAttributes;
use Illuminate\Database\Eloquent\Model;
use InvalidArgumentException;

class AsAddress implements CastsAttributes
{
    /**
     * Cast the given value.
     *
     * @param  array<string, mixed>  $attributes
     */
    public function get(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): Address {
        return new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two']
        );
    }

    /**
     * Prepare the given value for storage.
     *
     * @param  array<string, mixed>  $attributes
     * @return array<string, string>
     */
    public function set(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): array {
        if (! $value instanceof Address) {
            throw new InvalidArgumentException('The given value is not an Address instance.');
        }

        return [
            'address_line_one' => $value->lineOne,
            'address_line_two' => $value->lineTwo,
        ];
    }
}
```

轉型為值物件時，對值物件所做的任何變更都會在模型儲存之前自動同步回模型：

```php
use App\Models\User;

$user = User::find(1);

$user->address->lineOne = 'Updated Address Value';

$user->save();
```

> [!NOTE]
> 如果您打算將包含值物件的 Eloquent 模型序列化為 JSON 或陣列，您應該在值物件上實作 `Illuminate\Contracts\Support\Arrayable` 與 `JsonSerializable` 介面。

<a name="value-object-caching"></a>
#### 值物件快取

當轉型為值物件的屬性被解析時，它們會被 Eloquent 快取。因此，如果再次存取該屬性，將會傳回相同的物件執行個體。

如果您希望停用自訂轉型類別的物件快取行為，可以在自訂轉型類別上宣告公開的 `withoutObjectCaching` 屬性：

```php
class AsAddress implements CastsAttributes
{
    public bool $withoutObjectCaching = true;

    // ...
}
```

<a name="array-json-serialization"></a>
### 陣列 / JSON 序列化

當使用 `toArray` 與 `toJson` 方法將 Eloquent 模型轉換為陣列或 JSON 時，只要您的自訂轉型值物件實作 `Illuminate\Contracts\Support\Arrayable` 與 `JsonSerializable` 介面，它們通常也會一起被序列化。然而，當使用第三方程式庫提供的值物件時，您可能無法將這些介面新增至該物件。

因此，您可以指定由自訂轉型類別負責序列化值物件。為此，您的自訂轉型類別應實作 `Illuminate\Contracts\Database\Eloquent\SerializesCastableAttributes` 介面。此介面表示您的類別應包含 `serialize` 方法，該方法應傳回值物件的序列化形式：

```php
/**
 * Get the serialized representation of the value.
 *
 * @param  array<string, mixed>  $attributes
 */
public function serialize(
    Model $model,
    string $key,
    mixed $value,
    array $attributes,
): string {
    return (string) $value;
}
```

<a name="inbound-casting"></a>
### 傳入轉型

偶爾，您可能需要撰寫一個自訂轉型類別，它只會轉換設定到模型上的值，而在從模型擷取屬性時不執行任何操作。

僅處理傳入方向的自訂轉型應實作 `CastsInboundAttributes` 介面，該介面只要求定義 `set` 方法。可以搭配 `--inbound` 選項呼叫 `make:cast` Artisan 指令，以產生僅處理傳入方向的轉型類別：

```shell
php artisan make:cast AsHash --inbound
```

僅處理傳入方向轉型的經典範例是「雜湊」轉型。例如，我們可以定義一個透過指定演算法雜湊傳入值的轉型：

```php
<?php

namespace App\Casts;

use Illuminate\Contracts\Database\Eloquent\CastsInboundAttributes;
use Illuminate\Database\Eloquent\Model;

class AsHash implements CastsInboundAttributes
{
    /**
     * Create a new cast class instance.
     */
    public function __construct(
        protected string|null $algorithm = null,
    ) {}

    /**
     * Prepare the given value for storage.
     *
     * @param  array<string, mixed>  $attributes
     */
    public function set(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): string {
        return is_null($this->algorithm)
            ? bcrypt($value)
            : hash($this->algorithm, $value);
    }
}
```

<a name="cast-parameters"></a>
### 轉型參數

將自訂轉型附加至模型時，可以使用 `:` 字元將轉型參數與類別名稱分隔，並以逗號分隔多個參數。這些參數會傳遞給轉型類別的建構函式：

```php
/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'secret' => AsHash::class.':sha256',
    ];
}
```

<a name="comparing-cast-values"></a>
### 比較轉型值

如果您想定義兩個指定的轉型值應如何比較，以判斷它們是否已變更，您的自訂轉型類別可以實作 `Illuminate\Contracts\Database\Eloquent\ComparesCastableAttributes` 介面。這讓您能精細控制 Eloquent 將哪些值視為已變更，從而在模型更新時儲存至資料庫。

此介面表示您的類別應包含 `compare` 方法，若指定的值被視為相等，該方法應傳回 `true`：

```php
/**
 * Determine if the given values are equal.
 *
 * @param  \Illuminate\Database\Eloquent\Model  $model
 * @param  string  $key
 * @param  mixed  $firstValue
 * @param  mixed  $secondValue
 * @return bool
 */
public function compare(
    Model $model,
    string $key,
    mixed $firstValue,
    mixed $secondValue
): bool {
    return $firstValue === $secondValue;
}
```

<a name="castables"></a>
### Castables

您可能希望允許應用程式的值物件定義自己的自訂轉型類別。您可以改為附加一個實作 `Illuminate\Contracts\Database\Eloquent\Castable` 介面的值物件類別，而不是將自訂轉型類別附加至模型：

```php
use App\ValueObjects\Address;

protected function casts(): array
{
    return [
        'address' => Address::class,
    ];
}
```

實作 `Castable` 介面的物件必須定義 `castUsing` 方法，該方法會傳回負責與 `Castable` 類別之間進行轉型的自訂轉型器類別名稱：

```php
<?php

namespace App\ValueObjects;

use Illuminate\Contracts\Database\Eloquent\Castable;
use App\Casts\AsAddress;

class Address implements Castable
{
    /**
     * Get the name of the caster class to use when casting from / to this cast target.
     *
     * @param  array<string, mixed>  $arguments
     */
    public static function castUsing(array $arguments): string
    {
        return AsAddress::class;
    }
}
```

使用 `Castable` 類別時，您仍然可以在 `casts` 方法定義中提供引數。這些引數會傳遞給 `castUsing` 方法：

```php
use App\ValueObjects\Address;

protected function casts(): array
{
    return [
        'address' => Address::class.':argument',
    ];
}
```

<a name="anonymous-cast-classes"></a>
#### Castables 與匿名轉型類別

透過將「castables」與 PHP 的[匿名類別](https://www.php.net/manual/en/language.oop5.anonymous.php)結合，您可以將值物件及其轉型邏輯定義為單一的 castable 物件。為此，請從值物件的 `castUsing` 方法傳回匿名類別。該匿名類別應實作 `CastsAttributes` 介面：

```php
<?php

namespace App\ValueObjects;

use Illuminate\Contracts\Database\Eloquent\Castable;
use Illuminate\Contracts\Database\Eloquent\CastsAttributes;

class Address implements Castable
{
    // ...

    /**
     * Get the caster class to use when casting from / to this cast target.
     *
     * @param  array<string, mixed>  $arguments
     */
    public static function castUsing(array $arguments): CastsAttributes
    {
        return new class implements CastsAttributes
        {
            public function get(
                Model $model,
                string $key,
                mixed $value,
                array $attributes,
            ): Address {
                return new Address(
                    $attributes['address_line_one'],
                    $attributes['address_line_two']
                );
            }

            public function set(
                Model $model,
                string $key,
                mixed $value,
                array $attributes,
            ): array {
                return [
                    'address_line_one' => $value->lineOne,
                    'address_line_two' => $value->lineTwo,
                ];
            }
        };
    }
}
```
