# Eloquent：序列化

- [簡介](#introduction)
- [序列化模型與集合](#serializing-models-and-collections)
    - [序列化為陣列](#serializing-to-arrays)
    - [序列化為 JSON](#serializing-to-json)
- [從 JSON 中隱藏屬性](#hiding-attributes-from-json)
- [將值附加至 JSON](#appending-values-to-json)
- [日期序列化](#date-serialization)

<a name="introduction"></a>
## 簡介

當您使用 Laravel 建構 API 時，經常需要將模型與關聯轉換為陣列或 JSON。Eloquent 包含了方便的方法來執行這些轉換，並可控制哪些屬性會包含在模型的序列化表示中。

> [!NOTE]
> 如需更穩健的方式來處理 Eloquent 模型與集合的 JSON 序列化，請參閱 [Eloquent API 資源](/docs/{{version}}/eloquent-resources) 的說明文件。

<a name="serializing-models-and-collections"></a>
## 序列化模型與集合

<a name="serializing-to-arrays"></a>
### 序列化為陣列

若要將模型及其已載入的[關聯](/docs/{{version}}/eloquent-relationships)轉換為陣列，您應該使用 `toArray` 方法。此方法具遞迴性，因此所有屬性及所有關聯（包括關聯的關聯）都會轉換為陣列：

```php
use App\Models\User;

$user = User::with('roles')->first();

return $user->toArray();
```

`attributesToArray` 方法可用來將模型的屬性轉換為陣列，但不會轉換其關聯：

```php
$user = User::first();

return $user->attributesToArray();
```

您也可以對模型[集合](/docs/{{version}}/eloquent-collections)的執行個體呼叫 `toArray` 方法，將整個集合轉換為陣列：

```php
$users = User::all();

return $users->toArray();
```

<a name="serializing-to-json"></a>
### 序列化為 JSON

若要將模型轉換為 JSON，您應該使用 `toJson` 方法。與 `toArray` 一樣，`toJson` 方法具遞迴性，因此所有屬性與關聯都會轉換為 JSON。您也可以指定任何 [由 PHP 支援的](https://secure.php.net/manual/en/function.json-encode.php) JSON 編碼選項：

```php
use App\Models\User;

$user = User::find(1);

return $user->toJson();

return $user->toJson(JSON_PRETTY_PRINT);
```

或者，您可以將模型或集合轉型為字串，這會自動在模型或集合上呼叫 `toJson` 方法：

```php
return (string) User::find(1);
```

由於模型與集合在轉型為字串時會轉換為 JSON，因此您可以直接從應用程式的路由或控制器回傳 Eloquent 物件。當 Eloquent 模型與集合從路由或控制器回傳時，Laravel 會自動將其序列化為 JSON：

```php
Route::get('/users', function () {
    return User::all();
});
```

<a name="relationships"></a>
#### 關聯

當 Eloquent 模型轉換為 JSON 時，其已載入的關聯會自動作為屬性包含在 JSON 物件中。此外，雖然 Eloquent 關聯方法是以「camel case」方法名稱定義，但關聯的 JSON 屬性會是「蛇形命名法（snake case）」。

<a name="hiding-attributes-from-json"></a>
## 從 JSON 中隱藏屬性

有時您可能希望限制包含在模型的陣列或 JSON 表示中的屬性，例如密碼。若要這麼做，您可以在模型上使用 `Hidden` 屬性。列在 `Hidden` 屬性中的屬性將不會包含在模型的序列化表示中：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Hidden;
use Illuminate\Database\Eloquent\Model;

#[Hidden(['password'])]
class User extends Model
{
    // ...
}
```


> [!NOTE]
> 若要隱藏關聯，請將關聯的方法名稱加入 Eloquent 模型的 `Hidden` 屬性。

或者，您可以使用 `Visible` 屬性來定義「允許清單」，列出應包含在模型的陣列與 JSON 表示中的屬性。當模型轉換為陣列或 JSON 時，不在 `Visible` 屬性中的所有屬性都會被隱藏：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Visible;
use Illuminate\Database\Eloquent\Model;

#[Visible(['first_name', 'last_name'])]
class User extends Model
{
    // ...
}
```

<a name="temporarily-modifying-attribute-visibility"></a>
#### 暫時修改屬性的可見性

如果您想讓某些通常為隱藏的屬性在特定模型執行個體上變為可見，您可以使用 `makeVisible` 或 `mergeVisible` 方法。`makeVisible` 方法會傳回模型執行個體：

```php
return $user->makeVisible('attribute')->toArray();

return $user->mergeVisible(['name', 'email'])->toArray();
```

同樣地，如果您想隱藏某些通常為可見的屬性，您可以使用 `makeHidden` 或 `mergeHidden` 方法：

```php
return $user->makeHidden('attribute')->toArray();

return $user->mergeHidden(['name', 'email'])->toArray();
```

如果您希望暫時覆寫所有可見或隱藏的屬性，您可以分別使用 `setVisible` 與 `setHidden` 方法：

```php
return $user->setVisible(['id', 'name'])->toArray();

return $user->setHidden(['email', 'password', 'remember_token'])->toArray();
```

<a name="appending-values-to-json"></a>
## 將值附加至 JSON

有時，在將模型轉換為陣列或 JSON 時，您可能希望加入在資料庫中沒有對應欄位的屬性。若要這麼做，首先為該值定義一個[存取器](/docs/{{version}}/eloquent-mutators)：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Determine if the user is an administrator.
     */
    protected function isAdmin(): Attribute
    {
        return new Attribute(
            get: fn () => 'yes',
        );
    }
}
```

如果您希望存取器一律附加到模型的陣列與 JSON 表示中，您可以在模型上使用 `Appends` 屬性。請注意，屬性名稱通常會以其「蛇形命名法（snake case）」序列化表示來引用，即使存取器的 PHP 方法是以「camel case」定義：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Appends;
use Illuminate\Database\Eloquent\Model;

#[Appends(['is_admin'])]
class User extends Model
{
    // ...
}
```

一旦屬性加入 `appends` 清單，它就會同時包含在模型的陣列與 JSON 表示中。`appends` 陣列中的屬性也會遵循模型上設定的 `visible` 與 `hidden` 設定。

<a name="appending-at-run-time"></a>
#### 在執行階段附加

在執行階段，您可以使用 `append` 或 `mergeAppends` 方法，指示模型執行個體附加其他屬性。或者，您可以使用 `setAppends` 方法，覆寫特定模型執行個體上整個附加屬性的陣列：

```php
return $user->append('is_admin')->toArray();

return $user->mergeAppends(['is_admin', 'status'])->toArray();

return $user->setAppends(['is_admin'])->toArray();
```

同樣地，如果您想從模型移除所有附加的屬性，您可以使用 `withoutAppends` 方法：

```php
return $user->withoutAppends()->toArray();
```

<a name="date-serialization"></a>
## 日期序列化

<a name="customizing-the-default-date-format"></a>
#### 自訂預設日期格式

您可以透過覆寫 `serializeDate` 方法來自訂預設的序列化格式。此方法不會影響日期在資料庫中儲存時的格式化方式：

```php
/**
 * Prepare a date for array / JSON serialization.
 */
protected function serializeDate(DateTimeInterface $date): string
{
    return $date->format('Y-m-d');
}
```

<a name="customizing-the-date-format-per-attribute"></a>
#### 依屬性自訂日期格式

您可以在模型的[屬性轉型宣告](/docs/{{version}}/eloquent-mutators#attribute-casting)中指定日期格式，來自訂個別 Eloquent 日期屬性的序列化格式：

```php
protected function casts(): array
{
    return [
        'birthday' => 'date:Y-m-d',
        'joined_at' => 'datetime:Y-m-d H:00',
    ];
}
```
