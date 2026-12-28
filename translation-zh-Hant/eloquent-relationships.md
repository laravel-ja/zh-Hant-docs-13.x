# Eloquent：關聯

- [簡介](#introduction)
- [定義關聯](#defining-relationships)
    - [一對一 / 擁有一個](#one-to-one)
    - [一對多 / 擁有許多](#one-to-many)
    - [一對多（反向）/ 屬於](#one-to-many-inverse)
    - [多個中取一](#has-one-of-many)
    - [透過中介的一對一](#has-one-through)
    - [透過中介的一對多](#has-many-through)
- [限定範圍的關聯](#scoped-relationships)
- [多對多關聯](#many-to-many)
    - [擷取中介表欄位](#retrieving-intermediate-table-columns)
    - [透過中介表欄位篩選查詢](#filtering-queries-via-intermediate-table-columns)
    - [透過中介表欄位排序查詢](#ordering-queries-via-intermediate-table-columns)
    - [定義自訂中介表模型](#defining-custom-intermediate-table-models)
        - [自動填入 pivot 關聯](#automatically-hydrating-pivot-relationships)
- [多型關聯](#polymorphic-relationships)
    - [一對一](#one-to-one-polymorphic-relations)
    - [一對多](#one-to-many-polymorphic-relations)
    - [多個中取一](#one-of-many-polymorphic-relations)
    - [多對多](#many-to-many-polymorphic-relations)
    - [自訂多型類型](#custom-polymorphic-types)
- [動態關聯](#dynamic-relationships)
- [查詢關聯](#querying-relations)
    - [關聯方法與動態屬性](#relationship-methods-vs-dynamic-properties)
    - [查詢關聯是否存在](#querying-relationship-existence)
    - [查詢關聯不存在](#querying-relationship-absence)
    - [查詢 morphTo 關聯](#querying-morph-to-relationships)
- [彙總相關模型](#aggregating-related-models)
    - [計算相關模型數量](#counting-related-models)
    - [其他彙總函式](#other-aggregate-functions)
    - [在 morphTo 關聯上計算相關模型數量](#counting-related-models-on-morph-to-relationships)
- [預先載入](#eager-loading)
    - [限制預先載入](#constraining-eager-loads)
    - [延遲預先載入](#lazy-eager-loading)
    - [自動預先載入](#automatic-eager-loading)
    - [防止延遲載入](#preventing-lazy-loading)
- [插入與更新相關模型](#inserting-and-updating-related-models)
    - [`save` 方法](#the-save-method)
    - [`create` 方法](#the-create-method)
    - [屬於關聯](#updating-belongs-to-relationships)
    - [多對多關聯](#updating-many-to-many-relationships)
- [觸碰父模型的時間戳記](#touching-parent-timestamps)

<a name="introduction"></a>
## 簡介

資料表之間經常彼此相關。例如，一篇部落格文章可能有多則留言，或者一筆訂單可能與下訂單的使用者相關。Eloquent 讓管理與操作這些關聯變得簡單，並支援多種常見的關聯：

<div class="content-list" markdown="1">

- [一對一](#one-to-one)
- [一對多](#one-to-many)
- [多對多](#many-to-many)
- [透過中介的一對一](#has-one-through)
- [透過中介的一對多](#has-many-through)
- [一對一（多型）](#one-to-one-polymorphic-relations)
- [一對多（多型）](#one-to-many-polymorphic-relations)
- [多對多（多型）](#many-to-many-polymorphic-relations)

</div>

<a name="defining-relationships"></a>
## 定義關聯

Eloquent 關聯定義為 Eloquent 模型類別上的方法。由於關聯也可作為強大的[查詢建構器](/docs/{{version}}/queries)使用，將關聯定義為方法能提供強大的方法串接與查詢能力。例如，我們可以在此 `posts` 關聯上串接額外的查詢條件：

```php
$user->posts()->where('active', 1)->get();
```

但在深入使用關聯之前，讓我們先學習如何定義 Eloquent 所支援的每種關聯類型。

<a name="one-to-one"></a>
### 一對一 / 擁有一個

一對一關聯是資料庫關聯中非常基本的一種類型。例如，一個 `User` 模型可能會與一個 `Phone` 模型相關聯。若要定義此關聯，我們會在 `User` 模型上放置一個 `phone` 方法。`phone` 方法應呼叫 `hasOne` 方法並傳回其結果。`hasOne` 方法可透過模型的 `Illuminate\Database\Eloquent\Model` 基底類別提供給您的模型使用：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasOne;

class User extends Model
{
    /**
     * Get the phone associated with the user.
     */
    public function phone(): HasOne
    {
        return $this->hasOne(Phone::class);
    }
}
```

傳遞給 `hasOne` 方法的第一個引數是相關模型類別的名稱。定義關聯之後，我們可以使用 Eloquent 的動態屬性來擷取相關的記錄。動態屬性可讓您像存取模型上定義的屬性一樣存取關聯方法：

```php
$phone = User::find(1)->phone;
```

Eloquent 會根據父模型的名稱來判斷關聯的外鍵。在此情況下，會自動假設 `Phone` 模型具有 `user_id` 外鍵。如果您想覆寫此慣例，可以將第二個引數傳遞給 `hasOne` 方法：

```php
return $this->hasOne(Phone::class, 'foreign_key');
```

此外，Eloquent 假設外鍵的值應與父模型的主鍵欄位相符。換句話說，Eloquent 會在 `Phone` 記錄的 `user_id` 欄位中尋找使用者 `id` 欄位的值。如果您希望關聯使用 `id` 或模型主鍵以外的其他主鍵值，可以將第三個引數傳遞給 `hasOne` 方法：

```php
return $this->hasOne(Phone::class, 'foreign_key', 'local_key');
```

<a name="one-to-one-defining-the-inverse-of-the-relationship"></a>
#### 定義關聯的反向

因此，我們可以從 `User` 模型存取 `Phone` 模型。接下來，讓我們在 `Phone` 模型上定義一個關聯，讓我們可以存取擁有該手機的使用者。我們可以使用 `belongsTo` 方法定義 `hasOne` 關聯的反向：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Phone extends Model
{
    /**
     * Get the user that owns the phone.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

呼叫 `user` 方法時，Eloquent 會嘗試尋找 `id` 與 `Phone` 模型的 `user_id` 欄位相符的 `User` 模型。

Eloquent 透過檢查關聯方法的名稱，並在方法名稱後方加上 `_id` 來判斷外鍵名稱。因此，在此情況下，Eloquent 假設 `Phone` 模型具有 `user_id` 欄位。然而，如果 `Phone` 模型上的外鍵不是 `user_id`，您可以將自訂的鍵名稱作為第二個引數傳遞給 `belongsTo` 方法：

```php
/**
 * Get the user that owns the phone.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class, 'foreign_key');
}
```

如果父模型不使用 `id` 作為主鍵，或者您希望使用不同的欄位來尋找相關聯的模型，您可以將第三個引數傳遞給 `belongsTo` 方法，指定父資料表的自訂鍵：

```php
/**
 * Get the user that owns the phone.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class, 'foreign_key', 'owner_key');
}
```

<a name="one-to-many"></a>
### 一對多 / 擁有許多

一對多關聯用於定義單一模型為一個或多個子模型之父模型的關聯。例如，一篇部落格文章可以有無限多則留言。如同所有其他 Eloquent 關聯，一對多關聯是透過在 Eloquent 模型上定義方法來定義：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Post extends Model
{
    /**
     * Get the comments for the blog post.
     */
    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class);
    }
}
```

請記住，Eloquent 會自動為 `Comment` 模型判斷適當的外鍵欄位。依照慣例，Eloquent 會採用父模型的「snake case」名稱並在後方加上 `_id`。因此，在此範例中，Eloquent 會假設 `Comment` 模型上的外鍵欄位是 `post_id`。

定義關聯方法之後，我們可以透過存取 `comments` 屬性來存取相關留言的[集合](/docs/{{version}}/eloquent-collections)。請記住，由於 Eloquent 提供「動態關聯屬性」，我們可以像存取模型上定義的屬性一樣存取關聯方法：

```php
use App\Models\Post;

$comments = Post::find(1)->comments;

foreach ($comments as $comment) {
    // ...
}
```

由於所有關聯也可作為查詢建構器使用，您可以呼叫 `comments` 方法並繼續在查詢上串接條件，為關聯查詢加入進一步的條件約束：

```php
$comment = Post::find(1)->comments()
    ->where('title', 'foo')
    ->first();
```

如同 `hasOne` 方法，您也可以透過將額外的引數傳遞給 `hasMany` 方法來覆寫外鍵與本機鍵：

```php
return $this->hasMany(Comment::class, 'foreign_key');

return $this->hasMany(Comment::class, 'foreign_key', 'local_key');
```

<a name="automatically-hydrating-parent-models-on-children"></a>
#### 自動在子模型上填入父模型

即使使用 Eloquent 的預先載入，如果您在迴圈走訪子模型時嘗試從子模型存取父模型，仍可能會發生「N + 1」查詢問題：

```php
$posts = Post::with('comments')->get();

foreach ($posts as $post) {
    foreach ($post->comments as $comment) {
        echo $comment->post->title;
    }
}
```

在上述範例中，已經引入了「N + 1」查詢問題，因為即使每個 `Post` 模型都已預先載入留言，Eloquent 仍不會自動將父 `Post` 填入每個子 `Comment` 模型。

如果您希望 Eloquent 自動將父模型填入其子模型，您可以在定義 `hasMany` 關聯時呼叫 `chaperone` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Post extends Model
{
    /**
     * Get the comments for the blog post.
     */
    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class)->chaperone();
    }
}
```

或者，如果您希望在執行階段選擇加入自動填入父模型，您可以在預先載入關聯時呼叫 `chaperone` 方法：

```php
use App\Models\Post;

$posts = Post::with([
    'comments' => fn ($comments) => $comments->chaperone(),
])->get();
```

<a name="one-to-many-inverse"></a>
### 一對多（反向）/ 屬於

現在我們可以存取一篇文章的全部留言，讓我們定義一個關聯，讓留言可以存取其父文章。若要定義 `hasMany` 關聯的反向，請在子模型上定義一個呼叫 `belongsTo` 方法的關聯方法：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Comment extends Model
{
    /**
     * Get the post that owns the comment.
     */
    public function post(): BelongsTo
    {
        return $this->belongsTo(Post::class);
    }
}
```

定義關聯之後，我們可以透過存取 `post`「動態關聯屬性」來擷取留言的父文章：

```php
use App\Models\Comment;

$comment = Comment::find(1);

return $comment->post->title;
```

在上述範例中，Eloquent 會嘗試尋找 `id` 與 `Comment` 模型的 `post_id` 欄位相符的 `Post` 模型。

Eloquent 透過檢查關聯方法的名稱，並在方法名稱後方加上 `_` 及父模型主鍵欄位的名稱，來判斷預設的外鍵名稱。因此，在此範例中，Eloquent 會假設 `comments` 資料表上 `Post` 模型的外鍵是 `post_id`。

然而，如果您的關聯外鍵不符合這些慣例，您可以將自訂的外鍵名稱作為第二個引數傳遞給 `belongsTo` 方法：

```php
/**
 * Get the post that owns the comment.
 */
public function post(): BelongsTo
{
    return $this->belongsTo(Post::class, 'foreign_key');
}
```

如果您的父模型不使用 `id` 作為主鍵，或者您希望使用不同的欄位來尋找相關聯的模型，您可以將第三個引數傳遞給 `belongsTo` 方法，指定父資料表的自訂鍵：

```php
/**
 * Get the post that owns the comment.
 */
public function post(): BelongsTo
{
    return $this->belongsTo(Post::class, 'foreign_key', 'owner_key');
}
```

<a name="default-models"></a>
#### 預設模型

`belongsTo`、`hasOne`、`hasOneThrough` 和 `morphOne` 關聯可讓您定義一個預設模型，當指定的關聯為 `null` 時就會傳回。此模式通常稱為[空物件模式](https://en.wikipedia.org/wiki/Null_Object_pattern)，可協助移除程式碼中的條件檢查。在下列範例中，如果沒有使用者與 `Post` 模型相關聯，`user` 關聯會傳回一個空的 `App\Models\User` 模型：

```php
/**
 * Get the author of the post.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault();
}
```

若要使用屬性填入預設模型，您可以將陣列或閉包傳遞給 `withDefault` 方法：

```php
/**
 * Get the author of the post.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault([
        'name' => 'Guest Author',
    ]);
}

/**
 * Get the author of the post.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault(function (User $user, Post $post) {
        $user->name = 'Guest Author';
    });
}
```

<a name="querying-belongs-to-relationships"></a>
#### 查詢屬於關聯

查詢「屬於」關聯的子模型時，您可以手動建構 `where` 子句來擷取對應的 Eloquent 模型：

```php
use App\Models\Post;

$posts = Post::where('user_id', $user->id)->get();
```

然而，您可能會發現使用 `whereBelongsTo` 方法更方便，該方法會自動為指定的模型判斷適當的關聯與外鍵：

```php
$posts = Post::whereBelongsTo($user)->get();
```

您也可以提供一個[集合](/docs/{{version}}/eloquent-collections)執行個體給 `whereBelongsTo` 方法。這樣做時，Laravel 會擷取屬於集合中任何父模型的模型：

```php
$users = User::where('vip', true)->get();

$posts = Post::whereBelongsTo($users)->get();
```

預設情況下，Laravel 會根據模型的類別名稱判斷與指定模型相關聯的關聯；然而，您可以將其作為 `whereBelongsTo` 方法的第二個引數傳遞，手動指定關聯名稱：

```php
$posts = Post::whereBelongsTo($user, 'author')->get();
```

<a name="has-one-of-many"></a>
### 多個中取一

有時模型可能擁有許多相關模型，但您卻希望能輕鬆擷取該關聯中「最新」或「最舊」的相關模型。例如，一個 `User` 模型可能與許多 `Order` 模型相關聯，但您想定義一個方便的方式來與該使用者所下最近一筆訂單互動。您可以使用 `hasOne` 關聯類型搭配 `ofMany` 方法來達成上述目的：

```php
/**
 * Get the user's most recent order.
 */
public function latestOrder(): HasOne
{
    return $this->hasOne(Order::class)->latestOfMany();
}
```

同樣地，您也可以定義方法來擷取關聯中「最舊」或第一個相關模型：

```php
/**
 * Get the user's oldest order.
 */
public function oldestOrder(): HasOne
{
    return $this->hasOne(Order::class)->oldestOfMany();
}
```

預設情況下，`latestOfMany` 和 `oldestOfMany` 方法會根據模型的主鍵（必須可排序）來擷取最新或最舊的相關模型。然而，有時您可能希望使用不同的排序條件，從較大的關聯中擷取單一模型。

例如，使用 `ofMany` 方法，您可以擷取該使用者最昂貴的訂單。`ofMany` 方法接受可排序的欄位作為第一個引數，以及查詢相關模型時要套用的彙總函式（`min` 或 `max`）：

```php
/**
 * Get the user's largest order.
 */
public function largestOrder(): HasOne
{
    return $this->hasOne(Order::class)->ofMany('price', 'max');
}
```

> [!WARNING]
> 由於 PostgreSQL 不支援對 UUID 欄位執行 `MAX` 函式，目前無法將多個中取一關聯與 PostgreSQL UUID 欄位合併使用。

<a name="converting-many-relationships-to-has-one-relationships"></a>
#### 將「擁有許多」關聯轉換為「擁有一個」關聯

通常，當您使用 `latestOfMany`、`oldestOfMany` 或 `ofMany` 方法擷取單一模型時，您已經為同一個模型定義了「擁有許多」關聯。為方便起見，Laravel 可讓您在關聯上呼叫 `one` 方法，輕鬆將此關聯轉換為「擁有一個」關聯：

```php
/**
 * Get the user's orders.
 */
public function orders(): HasMany
{
    return $this->hasMany(Order::class);
}

/**
 * Get the user's largest order.
 */
public function largestOrder(): HasOne
{
    return $this->orders()->one()->ofMany('price', 'max');
}
```

您也可以使用 `one` 方法將 `HasManyThrough` 關聯轉換為 `HasOneThrough` 關聯：

```php
public function latestDeployment(): HasOneThrough
{
    return $this->deployments()->one()->latestOfMany();
}
```

<a name="advanced-has-one-of-many-relationships"></a>
#### 進階的多個中取一關聯

可以建構更進階的「多個中取一」關聯。例如，一個 `Product` 模型可能有許多相關聯的 `Price` 模型，即使新的定價已發布，這些模型仍會保留在系統中。此外，該產品的新定價資料可以事先發布，透過 `published_at` 欄位在未來的日期生效。

因此，總結來說，我們需要擷取最新已發布的定價，且發布日期不得在未來。此外，如果兩筆價格具有相同的發布日期，我們會偏好具有最大 ID 的價格。為了達成此目的，我們必須傳遞一個包含決定最新價格之可排序欄位的陣列給 `ofMany` 方法。此外，也會將閉包作為第二個引數提供給 `ofMany` 方法。此閉包負責為關聯查詢加入額外的發布日期條件約束：

```php
/**
 * Get the current pricing for the product.
 */
public function currentPricing(): HasOne
{
    return $this->hasOne(Price::class)->ofMany([
        'published_at' => 'max',
        'id' => 'max',
    ], function (Builder $query) {
        $query->where('published_at', '<', now());
    });
}
```

<a name="has-one-through"></a>
### 透過中介的一對一

「has-one-through」關聯定義了與另一個模型的一對一關聯。然而，此關聯表示宣告關聯的模型可以透過第三個模型，與另一個模型的一個執行個體相符。

例如，在車輛維修廠應用程式中，每個 `Mechanic` 模型可能與一個 `Car` 模型相關聯，而每個 `Car` 模型可能與一個 `Owner` 模型相關聯。雖然技師與車主在資料庫中沒有直接關聯，但技師可以透過 `Car` 模型存取車主。讓我們看看定義此關聯所需的資料表：

```text
mechanics
    id - integer
    name - string

cars
    id - integer
    model - string
    mechanic_id - integer

owners
    id - integer
    name - string
    car_id - integer
```

現在我們已檢視過此關聯的資料表結構，讓我們在 `Mechanic` 模型上定義關聯：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasOneThrough;

class Mechanic extends Model
{
    /**
     * Get the car's owner.
     */
    public function carOwner(): HasOneThrough
    {
        return $this->hasOneThrough(Owner::class, Car::class);
    }
}
```

傳遞給 `hasOneThrough` 方法的第一個引數是我們希望存取的最終模型名稱，而第二個引數是中介模型的名稱。

或者，如果相關的關聯已經定義在參與此關聯的所有模型上，您可以呼叫 `through` 方法並提供這些關聯的名稱，流暢地定義「has-one-through」關聯。例如，如果 `Mechanic` 模型具有 `cars` 關聯，且 `Car` 模型具有 `owner` 關聯，您可以像這樣定義連接技師與車主的「has-one-through」關聯：

```php
// String based syntax...
return $this->through('cars')->has('owner');

// Dynamic syntax...
return $this->throughCars()->hasOwner();
```

<a name="has-one-through-key-conventions"></a>
#### 鍵值慣例

執行關聯查詢時，會使用 Eloquent 典型的鍵值慣例。如果您想自訂關聯的鍵值，可以將它們作為第三個與第四個引數傳遞給 `hasOneThrough` 方法。第三個引數是中介模型上外鍵的名稱。第四個引數是最終模型上外鍵的名稱。第五個引數是本機鍵，而第六個引數是中介模型的本機鍵：

```php
class Mechanic extends Model
{
    /**
     * Get the car's owner.
     */
    public function carOwner(): HasOneThrough
    {
        return $this->hasOneThrough(
            Owner::class,
            Car::class,
            'mechanic_id', // Foreign key on the cars table...
            'car_id', // Foreign key on the owners table...
            'id', // Local key on the mechanics table...
            'id' // Local key on the cars table...
        );
    }
}
```

或者，如前所述，如果相關的關聯已經定義在參與此關聯的所有模型上，您可以呼叫 `through` 方法並提供這些關聯的名稱，流暢地定義「has-one-through」關聯。此做法的優點是可以重複使用現有關聯上已定義的鍵值慣例：

```php
// String based syntax...
return $this->through('cars')->has('owner');

// Dynamic syntax...
return $this->throughCars()->hasOwner();
```

<a name="has-many-through"></a>
### 透過中介的一對多

「has-many-through」關聯提供了一種便利的方式，透過中介關聯來存取遠層關聯。例如，假設我們正在建構一個類似 [Laravel Cloud](https://cloud.laravel.com) 的部署平台。一個 `Application` 模型可能會透過中介的 `Environment` 模型存取許多 `Deployment` 模型。使用此範例，您可以輕鬆收集指定應用程式的所有部署。讓我們看看定義此關聯所需的資料表：

```text
applications
    id - integer
    name - string

environments
    id - integer
    application_id - integer
    name - string

deployments
    id - integer
    environment_id - integer
    commit_hash - string
```

現在我們已檢視過此關聯的資料表結構，讓我們在 `Application` 模型上定義關聯：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasManyThrough;

class Application extends Model
{
    /**
     * Get all of the deployments for the application.
     */
    public function deployments(): HasManyThrough
    {
        return $this->hasManyThrough(Deployment::class, Environment::class);
    }
}
```

傳遞給 `hasManyThrough` 方法的第一個引數是我們希望存取的最終模型名稱，而第二個引數是中介模型的名稱。

或者，如果相關的關聯已經定義在參與此關聯的所有模型上，您可以呼叫 `through` 方法並提供這些關聯的名稱，流暢地定義「has-many-through」關聯。例如，如果 `Application` 模型具有 `environments` 關聯，且 `Environment` 模型具有 `deployments` 關聯，您可以像這樣定義連接應用程式與部署的「has-many-through」關聯：

```php
// String based syntax...
return $this->through('environments')->has('deployments');

// Dynamic syntax...
return $this->throughEnvironments()->hasDeployments();
```

雖然 `Deployment` 模型的資料表不包含 `application_id` 欄位，但 `hasManyThrough` 關聯可透過 `$application->deployments` 存取應用程式的部署。為了擷取這些模型，Eloquent 會檢查中介 `Environment` 模型資料表上的 `application_id` 欄位。找到相關的環境 ID 後，便會使用它們來查詢 `Deployment` 模型的資料表。

<a name="has-many-through-key-conventions"></a>
#### 鍵值慣例

執行關聯查詢時，會使用 Eloquent 典型的鍵值慣例。如果您想自訂關聯的鍵值，可以將它們作為第三個與第四個引數傳遞給 `hasManyThrough` 方法。第三個引數是中介模型上外鍵的名稱。第四個引數是最終模型上外鍵的名稱。第五個引數是本機鍵，而第六個引數是中介模型的本機鍵：

```php
class Application extends Model
{
    public function deployments(): HasManyThrough
    {
        return $this->hasManyThrough(
            Deployment::class,
            Environment::class,
            'application_id', // Foreign key on the environments table...
            'environment_id', // Foreign key on the deployments table...
            'id', // Local key on the applications table...
            'id' // Local key on the environments table...
        );
    }
}
```

或者，如前所述，如果相關的關聯已經定義在參與此關聯的所有模型上，您可以呼叫 `through` 方法並提供這些關聯的名稱，流暢地定義「has-many-through」關聯。此做法的優點是可以重複使用現有關聯上已定義的鍵值慣例：

```php
// String based syntax...
return $this->through('environments')->has('deployments');

// Dynamic syntax...
return $this->throughEnvironments()->hasDeployments();
```

<a name="scoped-relationships"></a>
### 限定範圍的關聯

為模型加入限制關聯的其他方法是相當常見的作法。例如，您可能會在 `User` 模型上加入一個 `featuredPosts` 方法，以額外的 `where` 條件約束較廣泛的 `posts` 關聯：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class User extends Model
{
    /**
     * Get the user's posts.
     */
    public function posts(): HasMany
    {
        return $this->hasMany(Post::class)->latest();
    }

    /**
     * Get the user's featured posts.
     */
    public function featuredPosts(): HasMany
    {
        return $this->posts()->where('featured', true);
    }
}
```

然而，如果您嘗試透過 `featuredPosts` 方法建立模型，其 `featured` 屬性將不會被設定為 `true`。如果您想透過關聯方法建立模型，同時又希望指定要加入所有透過該關聯建立的模型的屬性，您可以在建構關聯查詢時使用 `withAttributes` 方法：

```php
/**
 * Get the user's featured posts.
 */
public function featuredPosts(): HasMany
{
    return $this->posts()->withAttributes(['featured' => true]);
}
```

`withAttributes` 方法會使用指定的屬性為查詢加入 `where` 條件，也會將指定的屬性加入任何透過該關聯方法建立的模型：

```php
$post = $user->featuredPosts()->create(['title' => 'Featured Post']);

$post->featured; // true
```

若要指示 `withAttributes` 方法不要在查詢中加入 `where` 條件，您可以將 `asConditions` 引數設定為 `false`：

```php
return $this->posts()->withAttributes(['featured' => true], asConditions: false);
```

<a name="many-to-many"></a>
## 多對多關聯

多對多關聯比 `hasOne` 和 `hasMany` 關聯稍微複雜一些。多對多關聯的一個例子是：一個使用者擁有多個角色，而這些角色也被應用程式中的其他使用者共用。例如，一個使用者可能被指派「Author」和「Editor」角色；然而，這些角色也可能被指派給其他使用者。因此，一個使用者擁有許多角色，而一個角色也擁有許多使用者。

<a name="many-to-many-table-structure"></a>
#### 資料表結構

若要定義此關聯，需要三個資料表：`users`、`roles` 和 `role_user`。`role_user` 資料表是由相關模型名稱的字母順序衍生而來，並包含 `user_id` 和 `role_id` 欄位。此資料表用作連結使用者與角色的中介表。

請記住，由於一個角色可以屬於許多使用者，我們不能簡單地在 `roles` 資料表上放置 `user_id` 欄位。這樣一來，一個角色就只能屬於單一使用者。為了支援將角色指派給多個使用者，需要 `role_user` 資料表。我們可以像這樣總結此關聯的資料表結構：

```text
users
    id - integer
    name - string

roles
    id - integer
    name - string

role_user
    user_id - integer
    role_id - integer
```

<a name="many-to-many-model-structure"></a>
#### 模型結構

多對多關聯是透過撰寫一個傳回 `belongsToMany` 方法結果的方法來定義。`belongsToMany` 方法由應用程式中所有 Eloquent 模型所使用的 `Illuminate\Database\Eloquent\Model` 基底類別提供。例如，讓我們在 `User` 模型上定義一個 `roles` 方法。傳遞給此方法的第一個引數是相關模型類別的名稱：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class User extends Model
{
    /**
     * The roles that belong to the user.
     */
    public function roles(): BelongsToMany
    {
        return $this->belongsToMany(Role::class);
    }
}
```

定義關聯之後，您可以使用 `roles` 動態關聯屬性來存取使用者的角色：

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->roles as $role) {
    // ...
}
```

由於所有關聯也可作為查詢建構器使用，您可以呼叫 `roles` 方法並繼續在查詢上串接條件，為關聯查詢加入進一步的條件約束：

```php
$roles = User::find(1)->roles()->orderBy('name')->get();
```

為了判斷關聯之中介表的資料表名稱，Eloquent 會將兩個相關模型的名稱依字母順序連接。然而，您可以自由覆寫此慣例。您可以將第二個引數傳遞給 `belongsToMany` 方法來做到這點：

```php
return $this->belongsToMany(Role::class, 'role_user');
```

除了自訂中介表的名稱之外，您也可以透過將額外的引數傳遞給 `belongsToMany` 方法，自訂資料表上鍵值的欄位名稱。第三個引數是您定義關聯所依據的模型的外鍵名稱，而第四個引數是您要連接的模型的外鍵名稱：

```php
return $this->belongsToMany(Role::class, 'role_user', 'user_id', 'role_id');
```

<a name="many-to-many-defining-the-inverse-of-the-relationship"></a>
#### 定義關聯的反向

若要定義多對多關聯的「反向」，您應該在相關模型上定義一個同樣傳回 `belongsToMany` 方法結果的方法。為了完成我們的使用者 / 角色範例，讓我們在 `Role` 模型上定義 `users` 方法：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Role extends Model
{
    /**
     * The users that belong to the role.
     */
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class);
    }
}
```

如您所見，此關聯的定義與其 `User` 模型對應的定義完全相同，唯一的差別是參照 `App\Models\User` 模型。由於我們重複使用 `belongsToMany` 方法，定義多對多關聯的「反向」時，所有常見的資料表與鍵值自訂選項都可以使用。

<a name="retrieving-intermediate-table-columns"></a>
### 擷取中介表欄位

如您已經學過的，操作多對多關聯需要中介表的存在。Eloquent 提供了許多非常有用的方式來與此資料表互動。例如，假設我們的 `User` 模型擁有許多與之相關聯的 `Role` 模型。存取此關聯之後，我們可以使用模型上的 `pivot` 屬性來存取中介表：

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->roles as $role) {
    echo $role->pivot->created_at;
}
```

請注意，我們擷取的每個 `Role` 模型都會自動被指派一個 `pivot` 屬性。此屬性包含一個代表中介表的模型。

預設情況下，`pivot` 模型上只會存在模型的鍵值。如果您的中介表包含額外的屬性，您必須在定義關聯時指定它們：

```php
return $this->belongsToMany(Role::class)->withPivot('active', 'created_by');
```

如果您希望中介表具有由 Eloquent 自動維護的 `created_at` 和 `updated_at` 時間戳記，請在定義關聯時呼叫 `withTimestamps` 方法：

```php
return $this->belongsToMany(Role::class)->withTimestamps();
```

> [!WARNING]
> 使用 Eloquent 自動維護之時間戳記的中介表，必須同時具有 `created_at` 和 `updated_at` 時間戳記欄位。

<a name="customizing-the-pivot-attribute-name"></a>
#### 自訂 `pivot` 屬性名稱

如前所述，中介表的屬性可以透過 `pivot` 屬性在模型上存取。然而，您可以自由自訂此屬性的名稱，以更貼切地反映它在應用程式中的用途。

例如，如果您的應用程式包含可以訂閱播客的使用者，您很可能在使用者與播客之間有一個多對多關聯。如果是這樣，您可能希望將中介表屬性從 `pivot` 重新命名為 `subscription`。這可以在定義關聯時使用 `as` 方法來完成：

```php
return $this->belongsToMany(Podcast::class)
    ->as('subscription')
    ->withTimestamps();
```

一旦指定了自訂的中介表屬性，您可以使用自訂的名稱來存取中介表資料：

```php
$users = User::with('podcasts')->get();

foreach ($users->flatMap->podcasts as $podcast) {
    echo $podcast->subscription->created_at;
}
```

<a name="filtering-queries-via-intermediate-table-columns"></a>
### 透過中介表欄位篩選查詢

您也可以在定義關聯時，使用 `wherePivot`、`wherePivotIn`、`wherePivotNotIn`、`wherePivotBetween`、`wherePivotNotBetween`、`wherePivotNull` 和 `wherePivotNotNull` 方法，來篩選 `belongsToMany` 關聯查詢傳回的結果：

```php
return $this->belongsToMany(Role::class)
    ->wherePivot('approved', 1);

return $this->belongsToMany(Role::class)
    ->wherePivotIn('priority', [1, 2]);

return $this->belongsToMany(Role::class)
    ->wherePivotNotIn('priority', [1, 2]);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotBetween('created_at', ['2020-01-01 00:00:00', '2020-12-31 00:00:00']);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNotBetween('created_at', ['2020-01-01 00:00:00', '2020-12-31 00:00:00']);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNull('expired_at');

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNotNull('expired_at');
```

> [!NOTE]
> 當使用來自於使用者輸入的 pivot 值來篩選時，您應該一律明確指定運算子：`->wherePivot('invite_code', '=', $code)`。

`wherePivot` 會為查詢加入 where 子句條件約束，但在透過已定義的關聯建立新模型時，不會加入指定的值。如果您需要同時查詢及建立具有特定 pivot 值的關聯，可以使用 `withPivotValue` 方法：

```php
return $this->belongsToMany(Role::class)
    ->withPivotValue('approved', 1);
```

<a name="ordering-queries-via-intermediate-table-columns"></a>
### 透過中介表欄位排序查詢

您可以使用 `orderByPivot` 和 `orderByPivotDesc` 方法，為 `belongsToMany` 關聯查詢傳回的結果排序。在下列範例中，我們會擷取該使用者所有最新的徽章：

```php
return $this->belongsToMany(Badge::class)
    ->where('rank', 'gold')
    ->orderByPivotDesc('created_at');
```

<a name="defining-custom-intermediate-table-models"></a>
### 定義自訂中介表模型

如果您想定義自訂模型來代表多對多關聯的中介表，您可以在定義關聯時呼叫 `using` 方法。自訂的 pivot 模型讓您有機會在 pivot 模型上定義額外的行為，例如方法與轉型。

自訂的多對多 pivot 模型應擴充 `Illuminate\Database\Eloquent\Relations\Pivot` 類別，而自訂的多型多對多 pivot 模型則應擴充 `Illuminate\Database\Eloquent\Relations\MorphPivot` 類別。例如，我們可以定義一個使用自訂 `RoleUser` pivot 模型的 `Role` 模型：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Role extends Model
{
    /**
     * The users that belong to the role.
     */
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class)->using(RoleUser::class);
    }
}
```

定義 `RoleUser` 模型時，您應該擴充 `Illuminate\Database\Eloquent\Relations\Pivot` 類別：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Relations\Pivot;

class RoleUser extends Pivot
{
    // ...
}
```

> [!WARNING]
> Pivot 模型不可使用 `SoftDeletes` trait。如果您需要對 pivot 記錄進行軟刪除，請考慮將您的 pivot 模型轉換為實際的 Eloquent 模型。

<a name="custom-pivot-models-and-incrementing-ids"></a>
#### 自訂 pivot 模型與遞增 ID

如果您已定義使用自訂 pivot 模型的多對多關聯，且該 pivot 模型具有自動遞增的主鍵，您應該確保自訂 pivot 模型類別使用 `Table` 屬性並將 `incrementing` 設定為 `true`：

```php
use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Relations\Pivot;

#[Table(incrementing: true)]
class RoleUser extends Pivot
{
    // ...
}
```

<a name="automatically-hydrating-pivot-relationships"></a>
#### 自動填入 pivot 關聯

當自訂 pivot 模型為宣告關聯的模型與相關模型定義 `belongsTo` 關聯時，您可以呼叫 `chaperone` 來在每個 pivot 模型上自動填入這些關聯。這可避免透過 pivot 存取模型時產生額外的查詢：

```php
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Database\Eloquent\Relations\Pivot;

class RoleUser extends Pivot
{
    public function role(): BelongsTo
    {
        return $this->belongsTo(Role::class);
    }

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}

class Role extends Model
{
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class)
            ->using(RoleUser::class)
            ->chaperone();
    }
}
```

Eloquent 會嘗試推斷 pivot 關聯名稱。如果您的 pivot 模型使用非標準名稱，請將宣告端與相關端的關聯名稱傳遞給 `chaperone`：

```php
return $this->belongsToMany(User::class)
    ->using(RoleUser::class)
    ->chaperone(declaring: 'role', related: 'user');
```

<a name="polymorphic-relationships"></a>
## 多型關聯

多型關聯允許子模型使用單一關聯來屬於多種類型的模型。例如，想像您正在建構一個允許使用者分享部落格文章與影片的應用程式。在這樣的應用程式中，一個 `Comment` 模型可能同時屬於 `Post` 和 `Video` 模型。

<a name="one-to-one-polymorphic-relations"></a>
### 一對一（多型）

<a name="one-to-one-polymorphic-table-structure"></a>
#### 資料表結構

一對一多型關聯與典型的一對一關聯類似；然而，子模型可以使用單一關聯來屬於多種類型的模型。例如，一篇部落格 `Post` 和一個 `User` 可能共用一個與 `Image` 模型的多型關聯。使用一對一多型關聯可讓您有一個唯一的影像資料表，其中可與文章及使用者相關聯。首先，讓我們檢視資料表結構：

```text
posts
    id - integer
    name - string

users
    id - integer
    name - string

images
    id - integer
    url - string
    imageable_type - string
    imageable_id - integer
```

請注意 `images` 資料表上的 `imageable_id` 和 `imageable_type` 欄位。`imageable_id` 欄位會包含文章或使用者的 ID 值，而 `imageable_type` 欄位則會包含父模型的類別名稱。Eloquent 使用 `imageable_type` 欄位來判斷在存取 `imageable` 關聯時要傳回哪一種「類型」的父模型。在此情況下，該欄位會包含 `App\Models\Post` 或 `App\Models\User`。

<a name="one-to-one-polymorphic-model-structure"></a>
#### 模型結構

接下來，讓我們檢視建構此關聯所需的模型定義：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class Image extends Model
{
    /**
     * Get the parent imageable model (user or post).
     */
    public function imageable(): MorphTo
    {
        return $this->morphTo();
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphOne;

class Post extends Model
{
    /**
     * Get the post's image.
     */
    public function image(): MorphOne
    {
        return $this->morphOne(Image::class, 'imageable');
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphOne;

class User extends Model
{
    /**
     * Get the user's image.
     */
    public function image(): MorphOne
    {
        return $this->morphOne(Image::class, 'imageable');
    }
}
```

<a name="one-to-one-polymorphic-retrieving-the-relationship"></a>
#### 擷取關聯

定義好資料表與模型之後，您可以透過模型存取關聯。例如，若要擷取某篇文章的影像，我們可以存取 `image` 動態關聯屬性：

```php
use App\Models\Post;

$post = Post::find(1);

$image = $post->image;
```

您可以透過存取執行 `morphTo` 呼叫的方法名稱，來擷取多型模型的父模型。在此情況下，就是 `Image` 模型上的 `imageable` 方法。因此，我們會將該方法作為動態關聯屬性來存取：

```php
use App\Models\Image;

$image = Image::find(1);

$imageable = $image->imageable;
```

`Image` 模型上的 `imageable` 關聯會傳回 `Post` 或 `User` 執行個體，取決於影像屬於哪一種類型的模型。

<a name="morph-one-to-one-key-conventions"></a>
#### 鍵值慣例

如有必要，您可以指定多型子模型所使用的「id」與「type」欄位名稱。如果這樣做，請確保您一律將關聯名稱作為第一個引數傳遞給 `morphTo` 方法。通常，此值應與方法名稱相符，因此您可以使用 PHP 的 `__FUNCTION__` 常數：

```php
/**
 * Get the model that the image belongs to.
 */
public function imageable(): MorphTo
{
    return $this->morphTo(__FUNCTION__, 'imageable_type', 'imageable_id');
}
```

<a name="one-to-many-polymorphic-relations"></a>
### 一對多（多型）

<a name="one-to-many-polymorphic-table-structure"></a>
#### 資料表結構

一對多多型關聯與典型的一對多關聯類似；然而，子模型可以使用單一關聯來屬於多種類型的模型。例如，想像您應用程式中的使用者可以對文章與影片「留言」。使用多型關聯，您可以使用單一的 `comments` 資料表來包含文章與影片的留言。首先，讓我們檢視建構此關聯所需的資料表結構：

```text
posts
    id - integer
    title - string
    body - text

videos
    id - integer
    title - string
    url - string

comments
    id - integer
    body - text
    commentable_type - string
    commentable_id - integer
```

<a name="one-to-many-polymorphic-model-structure"></a>
#### 模型結構

接下來，讓我們檢視建構此關聯所需的模型定義：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class Comment extends Model
{
    /**
     * Get the parent commentable model (post or video).
     */
    public function commentable(): MorphTo
    {
        return $this->morphTo();
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphMany;

class Post extends Model
{
    /**
     * Get all of the post's comments.
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphMany;

class Video extends Model
{
    /**
     * Get all of the video's comments.
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}
```

<a name="one-to-many-polymorphic-retrieving-the-relationship"></a>
#### 擷取關聯

定義好資料表與模型之後，您可以透過模型的動態關聯屬性存取關聯。例如，若要存取某篇文章的所有留言，我們可以使用 `comments` 動態屬性：

```php
use App\Models\Post;

$post = Post::find(1);

foreach ($post->comments as $comment) {
    // ...
}
```

您也可以透過存取執行 `morphTo` 呼叫的方法名稱，來擷取多型子模型的父模型。在此情況下，就是 `Comment` 模型上的 `commentable` 方法。因此，我們會將該方法作為動態關聯屬性來存取，以便存取留言的父模型：

```php
use App\Models\Comment;

$comment = Comment::find(1);

$commentable = $comment->commentable;
```

`Comment` 模型上的 `commentable` 關聯會傳回 `Post` 或 `Video` 執行個體，取決於留言的父模型是哪種類型。

<a name="polymorphic-automatically-hydrating-parent-models-on-children"></a>
#### 自動在子模型上填入父模型

即使使用 Eloquent 的預先載入，如果您在迴圈走訪子模型時嘗試從子模型存取父模型，仍可能會發生「N + 1」查詢問題：

```php
$posts = Post::with('comments')->get();

foreach ($posts as $post) {
    foreach ($post->comments as $comment) {
        echo $comment->commentable->title;
    }
}
```

在上述範例中，已經引入了「N + 1」查詢問題，因為即使每個 `Post` 模型都已預先載入留言，Eloquent 仍不會自動將父 `Post` 填入每個子 `Comment` 模型。

如果您希望 Eloquent 自動將父模型填入其子模型，您可以在定義 `morphMany` 關聯時呼叫 `chaperone` 方法：

```php
class Post extends Model
{
    /**
     * Get all of the post's comments.
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable')->chaperone();
    }
}
```

或者，如果您希望在執行階段選擇啟用自動填入父模型，您可以在預先載入關聯時呼叫 `chaperone` 方法：

```php
use App\Models\Post;

$posts = Post::with([
    'comments' => fn ($comments) => $comments->chaperone(),
])->get();
```

<a name="one-of-many-polymorphic-relations"></a>
### 多個中取一（多型）

有時模型可能擁有許多相關模型，但您卻希望能輕鬆擷取該關聯中「最新」或「最舊」的相關模型。例如，一個 `User` 模型可能與許多 `Image` 模型相關聯，但您想定義一個方便的方式來與該使用者所上傳的最新影像互動。您可以使用 `morphOne` 關聯類型搭配 `ofMany` 方法來達成上述目的：

```php
/**
 * Get the user's most recent image.
 */
public function latestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->latestOfMany();
}
```

同樣地，您也可以定義方法來擷取關聯中「最舊」或第一個相關模型：

```php
/**
 * Get the user's oldest image.
 */
public function oldestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->oldestOfMany();
}
```

預設情況下，`latestOfMany` 和 `oldestOfMany` 方法會根據模型的主鍵（必須可排序）來擷取最新或最舊的相關模型。然而，有時您可能希望使用不同的排序條件，從較大的關聯中擷取單一模型。

例如，使用 `ofMany` 方法，您可以擷取該使用者最受「喜愛」的影像。`ofMany` 方法接受可排序的欄位作為第一個引數，以及查詢相關模型時要套用的彙總函式（`min` 或 `max`）：

```php
/**
 * Get the user's most popular image.
 */
public function bestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->ofMany('likes', 'max');
}
```

> [!NOTE]
> 可以建構更進階的「多個中取一」關聯。如需詳細資訊，請參閱[多個中取一說明文件](#advanced-has-one-of-many-relationships)。

<a name="many-to-many-polymorphic-relations"></a>
### 多對多（多型）

<a name="many-to-many-polymorphic-table-structure"></a>
#### 資料表結構

多對多多型關聯比「morph one」和「morph many」關聯稍微複雜一些。例如，一個 `Post` 模型和一個 `Video` 模型可以共用一個與 `Tag` 模型的多型關聯。在這種情況下使用多對多多型關聯，可讓您的應用程式擁有一個唯一的標籤資料表，其中可與文章或影片相關聯。首先，讓我們檢視建構此關聯所需的資料表結構：

```text
posts
    id - integer
    name - string

videos
    id - integer
    name - string

tags
    id - integer
    name - string

taggables
    tag_id - integer
    taggable_type - string
    taggable_id - integer
```

> [!NOTE]
> 在深入了解多對多多型關聯之前，您或許可以閱讀典型[多對多關聯](#many-to-many)的說明文件。

<a name="many-to-many-polymorphic-model-structure"></a>
#### 模型結構

接下來，我們準備好在模型上定義關聯。`Post` 和 `Video` 模型都會包含一個 `tags` 方法，該方法會呼叫基底 Eloquent 模型類別提供的 `morphToMany` 方法。

`morphToMany` 方法接受相關模型的名稱以及「關聯名稱」。根據我們為中介表名稱所指派的名稱以及它所包含的鍵值，我們會將此關聯稱為「taggable」：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Post extends Model
{
    /**
     * Get all of the tags for the post.
     */
    public function tags(): MorphToMany
    {
        return $this->morphToMany(Tag::class, 'taggable');
    }
}
```

<a name="many-to-many-polymorphic-defining-the-inverse-of-the-relationship"></a>
#### 定義關聯的反向

接下來，在 `Tag` 模型上，您應該為其每個可能的父模型定義一個方法。因此，在此範例中，我們會定義一個 `posts` 方法和一個 `videos` 方法。這兩個方法都應傳回 `morphedByMany` 方法的結果。

`morphedByMany` 方法接受相關模型的名稱以及「關聯名稱」。根據我們為中介表名稱所指派的名稱以及它所包含的鍵值，我們會將此關聯稱為「taggable」：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Tag extends Model
{
    /**
     * Get all of the posts that are assigned this tag.
     */
    public function posts(): MorphToMany
    {
        return $this->morphedByMany(Post::class, 'taggable');
    }

    /**
     * Get all of the videos that are assigned this tag.
     */
    public function videos(): MorphToMany
    {
        return $this->morphedByMany(Video::class, 'taggable');
    }
}
```

<a name="many-to-many-polymorphic-retrieving-the-relationship"></a>
#### 擷取關聯

定義好資料表與模型之後，您可以透過模型存取關聯。例如，若要存取某篇文章的所有標籤，您可以使用 `tags` 動態關聯屬性：

```php
use App\Models\Post;

$post = Post::find(1);

foreach ($post->tags as $tag) {
    // ...
}
```

您可以透過存取執行 `morphedByMany` 呼叫的方法名稱，從多型子模型擷取多型關聯的父模型。在此情況下，就是 `Tag` 模型上的 `posts` 或 `videos` 方法：

```php
use App\Models\Tag;

$tag = Tag::find(1);

foreach ($tag->posts as $post) {
    // ...
}

foreach ($tag->videos as $video) {
    // ...
}
```

<a name="custom-polymorphic-types"></a>
### 自訂多型類型

預設情況下，Laravel 會使用完整限定的類別名稱來儲存相關模型的「type」。例如，以上述一對多關聯範例為例，其中 `Comment` 模型可能屬於 `Post` 或 `Video` 模型，則預設的 `commentable_type` 會分別是 `App\Models\Post` 或 `App\Models\Video`。然而，您可能希望將這些值與您應用程式的內部結構解耦。

例如，我們可以不使用模型名稱作為「type」，而是使用像是 `post` 和 `video` 這樣的簡單字串。這樣一來，即使模型被重新命名，我們資料庫中的多型「type」欄位值仍會保持有效：

```php
use Illuminate\Database\Eloquent\Relations\Relation;

Relation::enforceMorphMap([
    'post' => 'App\Models\Post',
    'video' => 'App\Models\Video',
]);
```

您可以在 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中呼叫 `enforceMorphMap` 方法，或者視需要建立一個獨立的服務提供者。

您可以在執行階段使用模型的 `getMorphClass` 方法來判斷指定模型的 morph 別名。相反地，您可以使用 `Relation::getMorphedModel` 方法來判斷與 morph 別名相關聯的完整限定類別名稱：

```php
use Illuminate\Database\Eloquent\Relations\Relation;

$alias = $post->getMorphClass();

$class = Relation::getMorphedModel($alias);
```

> [!WARNING]
> 當在現有應用程式中加入「morph map」時，資料庫中每個仍包含完整限定類別名稱的可多型 `*_type` 欄位值，都需要轉換為其「map」名稱。

<a name="dynamic-relationships"></a>
### 動態關聯

您可以使用 `resolveRelationUsing` 方法在執行階段定義 Eloquent 模型之間的關聯。雖然通常不建議用於一般應用程式開發，但在開發 Laravel 套件時，這偶爾會很有用。

`resolveRelationUsing` 方法接受所需的關聯名稱作為第一個引數。傳遞給該方法的第二個引數應為一個閉包，該閉包接受模型執行個體並傳回有效的 Eloquent 關聯定義。通常，您應該在[服務提供者](/docs/{{version}}/providers)的 boot 方法內設定動態關聯：

```php
use App\Models\Order;
use App\Models\Customer;

Order::resolveRelationUsing('customer', function (Order $orderModel) {
    return $orderModel->belongsTo(Customer::class, 'customer_id');
});
```

> [!WARNING]
> 定義動態關聯時，請一律為 Eloquent 關聯方法提供明確的鍵名稱引數。

<a name="querying-relations"></a>
## 查詢關聯

由於所有 Eloquent 關聯都是透過方法定義，您可以呼叫這些方法來取得關聯的執行個體，而不需實際執行查詢來載入相關模型。此外，所有類型的 Eloquent 關聯也都可作為[查詢建構器](/docs/{{version}}/queries)使用，讓您可以在最後針對資料庫執行 SQL 查詢之前，繼續在關聯查詢上串接條件約束。

例如，想像一個部落格應用程式，其中 `User` 模型擁有許多相關聯的 `Post` 模型：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class User extends Model
{
    /**
     * Get all of the posts for the user.
     */
    public function posts(): HasMany
    {
        return $this->hasMany(Post::class);
    }
}
```

您可以查詢 `posts` 關聯，並像這樣為關聯加入額外的條件約束：

```php
use App\Models\User;

$user = User::find(1);

$user->posts()->where('active', 1)->get();
```

您可以在關聯上使用任何 Laravel [查詢建構器](/docs/{{version}}/queries)的方法，因此請務必探索查詢建構器的說明文件，以了解所有可用的方法。

<a name="chaining-orwhere-clauses-after-relationships"></a>
#### 在關聯之後串接 `orWhere` 子句

如上述範例所示，您可以在查詢關聯時自由地為關聯加入額外的條件約束。然而，在關聯上串接 `orWhere` 子句時請務必小心，因為 `orWhere` 子句會在邏輯上與關聯條件約束分組在同一層級：

```php
$user->posts()
    ->where('active', 1)
    ->orWhere('votes', '>=', 100)
    ->get();
```

上述範例會產生下列 SQL。如您所見，`or` 子句會指示查詢傳回任一篇投票數大於 100 的文章。查詢不再被限制於特定的使用者：

```sql
select *
from posts
where user_id = ? and active = 1 or votes >= 100
```

在大多數情況下，您應該使用[邏輯群組](/docs/{{version}}/queries#logical-grouping)將條件檢查分組於括號內：

```php
use Illuminate\Database\Eloquent\Builder;

$user->posts()
    ->where(function (Builder $query) {
        return $query->where('active', 1)
            ->orWhere('votes', '>=', 100);
    })
    ->get();
```

上述範例會產生下列 SQL。請注意，邏輯群組已正確地將條件約束分組，且查詢仍被限制於特定的使用者：

```sql
select *
from posts
where user_id = ? and (active = 1 or votes >= 100)
```

<a name="relationship-methods-vs-dynamic-properties"></a>
### 關聯方法與動態屬性

如果您不需要為 Eloquent 關聯查詢加入額外的條件約束，您可以將關聯當作屬性來存取。例如，繼續使用我們的 `User` 和 `Post` 範例模型，我們可以像這樣存取使用者的所有文章：

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->posts as $post) {
    // ...
}
```

動態關聯屬性會執行「延遲載入」，這表示它們只會在您實際存取時才載入其關聯資料。因此，開發人員經常使用[預先載入](#eager-loading)來預先載入他們知道會在載入模型之後被存取的關聯。預先載入可大幅減少載入模型關聯所需執行的 SQL 查詢數量。

<a name="querying-relationship-existence"></a>
### 查詢關聯是否存在

擷取模型記錄時，您可能會希望根據關聯是否存在來限制結果。例如，想像您想要擷取所有至少有一則留言的部落格文章。若要這麼做，您可以將關聯名稱傳遞給 `has` 和 `orHas` 方法：

```php
use App\Models\Post;

// Retrieve all posts that have at least one comment...
$posts = Post::has('comments')->get();
```

您也可以指定運算子和計數值，進一步自訂查詢：

```php
// Retrieve all posts that have three or more comments...
$posts = Post::has('comments', '>=', 3)->get();
```

巢狀的 `has` 陳述式可以使用點記法建構。例如，您可以擷取所有至少有一則留言，且該留言至少有一個影像的文章：

```php
// Retrieve posts that have at least one comment with images...
$posts = Post::has('comments.images')->get();
```

如果您需要更強大的功能，可以使用 `whereHas` 和 `orWhereHas` 方法，為您的 `has` 查詢定義額外的查詢條件約束，例如檢查留言的內容：

```php
use Illuminate\Database\Eloquent\Builder;

// Retrieve posts with at least one comment containing words like code%...
$posts = Post::whereHas('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
})->get();

// Retrieve posts with at least ten comments containing words like code%...
$posts = Post::whereHas('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
}, '>=', 10)->get();
```

> [!WARNING]
> Eloquent 目前不支援跨資料庫查詢關聯是否存在。關聯必須存在於同一個資料庫中。

<a name="many-to-many-relationship-existence-queries"></a>
#### 多對多關聯是否存在查詢

`whereAttachedTo` 方法可用於查詢與某個模型或模型集合具有多對多附加關係的模型：

```php
$users = User::whereAttachedTo($role)->get();
```

您也可以提供一個[集合](/docs/{{version}}/eloquent-collections)執行個體給 `whereAttachedTo` 方法。這樣做時，Laravel 會擷取附加到集合中任何模型的模型：

```php
$tags = Tag::whereLike('name', '%laravel%')->get();

$posts = Post::whereAttachedTo($tags)->get();
```

<a name="inline-relationship-existence-queries"></a>
#### 內嵌關聯存在查詢

如果您想以附加到關聯查詢的單一簡單 where 條件來查詢關聯是否存在，您可能會發現使用 `whereRelation`、`orWhereRelation`、`whereMorphRelation` 和 `orWhereMorphRelation` 方法更方便。例如，我們可以查詢所有有未核准留言的文章：

```php
use App\Models\Post;

$posts = Post::whereRelation('comments', 'is_approved', false)->get();
```

您也可以指定運算子：

```php
$posts = Post::whereRelation(
    'comments', 'created_at', '>=', now()->minus(hours: 1)
)->get();
```

與查詢建構器的 `where` 方法不同，當省略運算子時，`whereRelation`、`orWhereRelation`、`whereDoesntHaveRelation`、`orWhereDoesntHaveRelation`、`whereMorphRelation`、`orWhereMorphRelation`、`whereMorphDoesntHaveRelation` 和 `orWhereMorphDoesntHaveRelation` 方法可能會將 `<>` 之類的值解譯為運算子。當值來自於使用者輸入時，您應該一律明確指定運算子：

```php
$posts = Post::whereRelation('comments', 'author_id', '=', $request->input('author'))->get();
```

<a name="querying-relationship-absence"></a>
### 查詢關聯不存在

擷取模型記錄時，您可能會希望根據關聯不存在來限制結果。例如，想像您想要擷取所有**沒有**任何留言的部落格文章。若要這麼做，您可以將關聯名稱傳遞給 `doesntHave` 和 `orDoesntHave` 方法：

```php
use App\Models\Post;

$posts = Post::doesntHave('comments')->get();
```

如果您需要更強大的功能，可以使用 `whereDoesntHave` 和 `orWhereDoesntHave` 方法，為您的 `doesntHave` 查詢加入額外的查詢條件約束，例如檢查留言的內容：

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::whereDoesntHave('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
})->get();
```

您可以使用點記法對巢狀關聯執行查詢。例如，下列查詢會擷取沒有留言的文章，以及有留言但所有留言都不是來自被封鎖使用者的文章：

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::whereDoesntHave('comments.author', function (Builder $query) {
    $query->where('banned', 1);
})->get();
```

<a name="querying-morph-to-relationships"></a>
### 查詢 morphTo 關聯

若要查詢「morph to」關聯是否存在，您可以使用 `whereHasMorph` 和 `whereDoesntHaveMorph` 方法。這些方法接受關聯名稱作為第一個引數。接著，這些方法接受您希望包含在查詢中的相關模型名稱。最後，您可以提供一個閉包來自訂關聯查詢：

```php
use App\Models\Comment;
use App\Models\Post;
use App\Models\Video;
use Illuminate\Database\Eloquent\Builder;

// Retrieve comments associated to posts or videos with a title like code%...
$comments = Comment::whereHasMorph(
    'commentable',
    [Post::class, Video::class],
    function (Builder $query) {
        $query->where('title', 'like', 'code%');
    }
)->get();

// Retrieve comments associated to posts with a title not like code%...
$comments = Comment::whereDoesntHaveMorph(
    'commentable',
    Post::class,
    function (Builder $query) {
        $query->where('title', 'like', 'code%');
    }
)->get();
```

您偶爾可能需要根據相關多型模型的「type」來加入查詢條件約束。傳遞給 `whereHasMorph` 方法的閉包可能會在其第二個引數接收到 `$type` 值。此引數可讓您檢查正在建構之查詢的「type」：

```php
use Illuminate\Database\Eloquent\Builder;

$comments = Comment::whereHasMorph(
    'commentable',
    [Post::class, Video::class],
    function (Builder $query, string $type) {
        $column = $type === Post::class ? 'content' : 'title';

        $query->where($column, 'like', 'code%');
    }
)->get();
```

有時您可能想查詢「morph to」關聯之父模型的子模型。您可以使用 `whereMorphedTo` 和 `whereNotMorphedTo` 方法來達成，這兩個方法會自動為指定的模型判斷適當的 morph 類型對應。這些方法接受 `morphTo` 關聯的名稱作為第一個引數，以及相關的父模型作為第二個引數：

```php
$comments = Comment::whereMorphedTo('commentable', $post)
    ->orWhereMorphedTo('commentable', $video)
    ->get();
```

<a name="querying-all-morph-to-related-models"></a>
#### 查詢所有相關模型

您可以不用傳遞可能的多型模型陣列，而是提供 `*` 作為萬用字元值。這會指示 Laravel 從資料庫擷取所有可能的多型類型。Laravel 會執行額外的查詢來完成此操作：

```php
use Illuminate\Database\Eloquent\Builder;

$comments = Comment::whereHasMorph('commentable', '*', function (Builder $query) {
    $query->where('title', 'like', 'foo%');
})->get();
```

<a name="aggregating-related-models"></a>
## 彙總相關模型

<a name="counting-related-models"></a>
### 計算相關模型數量

有時您可能想計算指定關聯的相關模型數量，而不實際載入模型。若要達成此目的，您可以使用 `withCount` 方法。`withCount` 方法會在結果模型上放置一個 `{relation}_count` 屬性：

```php
use App\Models\Post;

$posts = Post::withCount('comments')->get();

foreach ($posts as $post) {
    echo $post->comments_count;
}
```

透過傳遞陣列給 `withCount` 方法，您可以為多個關聯加入「計數」，也可以為查詢加入額外的條件約束：

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::withCount(['votes', 'comments' => function (Builder $query) {
    $query->where('content', 'like', 'code%');
}])->get();

echo $posts[0]->votes_count;
echo $posts[0]->comments_count;
```

您也可以為關聯計數結果設定別名，讓同一個關聯可以有多個計數：

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::withCount([
    'comments',
    'comments as pending_comments_count' => function (Builder $query) {
        $query->where('approved', false);
    },
])->get();

echo $posts[0]->comments_count;
echo $posts[0]->pending_comments_count;
```

<a name="deferred-count-loading"></a>
#### 延後載入計數

使用 `loadCount` 方法，您可以在擷取父模型之後載入關聯計數：

```php
$book = Book::first();

$book->loadCount('genres');
```

如果您需要在計數查詢上設定額外的查詢條件約束，您可以傳遞一個以您想計算的關聯為索引鍵的陣列。陣列值應為接收查詢建構器執行個體的閉包：

```php
$book->loadCount(['reviews' => function (Builder $query) {
    $query->where('rating', 5);
}]);
```

<a name="relationship-counting-and-custom-select-statements"></a>
#### 關聯計數與自訂 SELECT 陳述式

如果您將 `withCount` 與 `select` 陳述式合併使用，請確保在 `select` 方法之後呼叫 `withCount`：

```php
$posts = Post::select(['title', 'body'])
    ->withCount('comments')
    ->get();
```

<a name="other-aggregate-functions"></a>
### 其他彙總函式

除了 `withCount` 方法之外，Eloquent 還提供 `withMin`、`withMax`、`withAvg`、`withSum` 和 `withExists` 方法。這些方法會在結果模型上放置一個 `{relation}_{function}_{column}` 屬性：

```php
use App\Models\Post;

$posts = Post::withSum('comments', 'votes')->get();

foreach ($posts as $post) {
    echo $post->comments_sum_votes;
}
```

如果您希望以另一個名稱存取彙總函式的結果，您可以指定自己的別名：

```php
$posts = Post::withSum('comments as total_comments', 'votes')->get();

foreach ($posts as $post) {
    echo $post->total_comments;
}
```

如同 `loadCount` 方法，這些方法也提供延後版本。這些額外的彙總操作可以在已經擷取的 Eloquent 模型上執行：

```php
$post = Post::first();

$post->loadSum('comments', 'votes');
```

如果您將這些彙總方法與 `select` 陳述式合併使用，請確保在 `select` 方法之後呼叫彙總方法：

```php
$posts = Post::select(['title', 'body'])
    ->withExists('comments')
    ->get();
```

<a name="counting-related-models-on-morph-to-relationships"></a>
### 在 morphTo 關聯上計算相關模型數量

如果您想預先載入「morph to」關聯，以及該關聯可能傳回的各種實體的相關模型計數，您可以將 `with` 方法與 `morphTo` 關聯的 `morphWithCount` 方法結合使用。

在此範例中，假設 `Photo` 和 `Post` 模型可以建立 `ActivityFeed` 模型。我們假設 `ActivityFeed` 模型定義了一個名為 `parentable` 的「morph to」關聯，讓我們可以為指定的 `ActivityFeed` 實例擷取父 `Photo` 或 `Post` 模型。此外，假設 `Photo` 模型「擁有許多」`Tag` 模型，且 `Post` 模型「擁有許多」`Comment` 模型。

現在，想像我們想擷取 `ActivityFeed` 執行個體，並為每個 `ActivityFeed` 執行個體預先載入 `parentable` 父模型。此外，我們想擷取與每個父照片相關聯的標籤數量，以及與每篇父文章相關聯的留言數量：

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$activities = ActivityFeed::with([
    'parentable' => function (MorphTo $morphTo) {
        $morphTo->morphWithCount([
            Photo::class => ['tags'],
            Post::class => ['comments'],
        ]);
    }])->get();
```

<a name="morph-to-deferred-count-loading"></a>
#### 延後載入計數

假設我們已經擷取了一組 `ActivityFeed` 模型，現在我們想載入與活動摘要相關聯之各種 `parentable` 模型的巢狀關聯計數。您可以使用 `loadMorphCount` 方法來達成此目的：

```php
$activities = ActivityFeed::with('parentable')->get();

$activities->loadMorphCount('parentable', [
    Photo::class => ['tags'],
    Post::class => ['comments'],
]);
```

<a name="eager-loading"></a>
## 預先載入

當將 Eloquent 關聯作為屬性存取時，相關模型會被「延遲載入」。這表示關聯資料直到您首次存取該屬性時才會實際載入。然而，Eloquent 可以在您查詢父模型時「預先載入」關聯。預先載入可減輕「N + 1」查詢問題。為了說明 N + 1 查詢問題，請考慮一個「屬於」`Author` 模型的 `Book` 模型：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Book extends Model
{
    /**
     * Get the author that wrote the book.
     */
    public function author(): BelongsTo
    {
        return $this->belongsTo(Author::class);
    }
}
```

現在，讓我們擷取所有書籍及其作者：

```php
use App\Models\Book;

$books = Book::all();

foreach ($books as $book) {
    echo $book->author->name;
}
```

此迴圈會執行一個查詢來擷取資料庫資料表中的所有書籍，然後為每本書再執行一個查詢來擷取該書的作者。因此，如果我們有 25 本書，上述程式碼會執行 26 個查詢：一個用於原始書籍，以及 25 個額外的查詢來擷取每本書的作者。

幸運的是，我們可以使用預先載入將此操作減少到僅兩個查詢。在建構查詢時，您可以使用 `with` 方法指定應該預先載入哪些關聯：

```php
$books = Book::with('author')->get();

foreach ($books as $book) {
    echo $book->author->name;
}
```

對於此操作，只會執行兩個查詢 - 一個查詢擷取所有書籍，另一個查詢擷取所有書籍的所有作者：

```sql
select * from books

select * from authors where id in (1, 2, 3, 4, 5, ...)
```

<a name="eager-loading-multiple-relationships"></a>
#### 預先載入多個關聯

有時您可能需要預先載入數個不同的關聯。若要這麼做，只需將關聯陣列傳遞給 `with` 方法：

```php
$books = Book::with(['author', 'publisher'])->get();
```

<a name="nested-eager-loading"></a>
#### 巢狀預先載入

若要預先載入關聯的關聯，您可以使用「點記法」。例如，讓我們預先載入一本書的所有作者，以及該作者的所有個人聯絡人：

```php
$books = Book::with('author.contacts')->get();
```

或者，您可以透過提供巢狀陣列給 `with` 方法來指定巢狀預先載入的關聯，這在預先載入多個巢狀關聯時會很方便：

```php
$books = Book::with([
    'author' => [
        'contacts',
        'publisher',
    ],
])->get();
```

<a name="nested-eager-loading-morphto-relationships"></a>
#### 巢狀預先載入 `morphTo` 關聯

如果您想預先載入 `morphTo` 關聯，以及該關聯可能傳回的各種實體上的巢狀關聯，您可以將 `with` 方法與 `morphTo` 關聯的 `morphWith` 方法結合使用。為了協助說明此方法，讓我們考慮下列模型：

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class ActivityFeed extends Model
{
    /**
     * Get the parent of the activity feed record.
     */
    public function parentable(): MorphTo
    {
        return $this->morphTo();
    }
}
```

在此範例中，假設 `Event`、`Photo` 和 `Post` 模型可以建立 `ActivityFeed` 模型。此外，假設 `Event` 模型屬於 `Calendar` 模型，`Photo` 模型與 `Tag` 模型相關聯，而 `Post` 模型屬於 `Author` 模型。

使用這些模型定義與關聯，我們可以擷取 `ActivityFeed` 模型執行個體，並預先載入所有 `parentable` 模型及其各自的巢狀關聯：

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$activities = ActivityFeed::query()
    ->with(['parentable' => function (MorphTo $morphTo) {
        $morphTo->morphWith([
            Event::class => ['calendar'],
            Photo::class => ['tags'],
            Post::class => ['author'],
        ]);
    }])->get();
```

<a name="eager-loading-specific-columns"></a>
#### 預先載入特定欄位

您不一定需要正在擷取之關聯的每一個欄位。因此，Eloquent 可讓您指定希望擷取的關聯欄位：

```php
$books = Book::with('author:id,name,book_id')->get();
```

> [!WARNING]
> 使用此功能時，您應該一律在希望擷取的欄位清單中包含 `id` 欄位及任何相關的外部鍵欄位。

<a name="eager-loading-by-default"></a>
#### 預設預先載入

有時您可能希望在擷取模型時一律載入某些關聯。若要達成此目的，您可以在模型上定義一個 `$with` 屬性：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Book extends Model
{
    /**
     * The relationships that should always be loaded.
     *
     * @var array
     */
    protected $with = ['author'];

    /**
     * Get the author that wrote the book.
     */
    public function author(): BelongsTo
    {
        return $this->belongsTo(Author::class);
    }

    /**
     * Get the genre of the book.
     */
    public function genre(): BelongsTo
    {
        return $this->belongsTo(Genre::class);
    }
}
```

如果您想為單一查詢從 `$with` 屬性中移除某個項目，可以使用 `without` 方法：

```php
$books = Book::without('author')->get();
```

如果您想為單一查詢覆寫 `$with` 屬性中的所有項目，可以使用 `withOnly` 方法：

```php
$books = Book::withOnly('genre')->get();
```

<a name="constraining-eager-loads"></a>
### 限制預先載入

有時您可能希望預先載入一個關聯，同時為預先載入查詢指定額外的查詢條件。您可以透過將關聯陣列傳遞給 `with` 方法來達成，其中陣列的索引鍵是關聯名稱，而陣列值是一個為預先載入查詢加入額外條件約束的閉包：

```php
use App\Models\User;

$users = User::with(['posts' => function ($query) {
    $query->where('title', 'like', '%code%');
}])->get();
```

在此範例中，Eloquent 只會預先載入 `title` 欄位包含 `code` 這個字的文章。您可以呼叫其他[查詢建構器](/docs/{{version}}/queries)方法，進一步自訂預先載入操作：

```php
$users = User::with(['posts' => function ($query) {
    $query->orderBy('created_at', 'desc');
}])->get();
```

<a name="constraining-eager-loading-of-morph-to-relationships"></a>
#### 限制 `morphTo` 關聯的預先載入

如果您正在預先載入 `morphTo` 關聯，Eloquent 會執行多個查詢來擷取每一種類型的相關模型。您可以使用 `MorphTo` 關聯的 `constrain` 方法，為每個查詢加入額外的條件約束：

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$comments = Comment::with(['commentable' => function (MorphTo $morphTo) {
    $morphTo->constrain([
        Post::class => function ($query) {
            $query->whereNull('hidden_at');
        },
        Video::class => function ($query) {
            $query->where('type', 'educational');
        },
    ]);
}])->get();
```

在此範例中，Eloquent 只會預先載入尚未被隱藏的文章，以及 `type` 值為「educational」的影片。

<a name="constraining-eager-loads-with-relationship-existence"></a>
#### 以關聯是否存在來限制預先載入

您有時可能會發現需要檢查關聯是否存在，同時根據相同的條件載入該關聯。例如，您可能希望只擷取有子 `Post` 模型符合指定查詢條件的 `User` 模型，同時預先載入符合條件的文章。您可以使用 `withWhereHas` 方法來達成此目的：

```php
use App\Models\User;

$users = User::withWhereHas('posts', function ($query) {
    $query->where('featured', true);
})->get();
```

<a name="lazy-eager-loading"></a>
### 延遲預先載入

有時您可能需要在擷取父模型之後才預先載入關聯。例如，如果您需要動態決定是否載入相關模型，這可能會很有用：

```php
use App\Models\Book;

$books = Book::all();

if ($condition) {
    $books->load('author', 'publisher');
}
```

如果您需要在預先載入查詢上設定額外的查詢條件約束，您可以傳遞一個以您想載入的關聯為索引鍵的陣列。陣列值應為接收查詢執行個體的閉包執行個體：

```php
$author->load(['books' => function ($query) {
    $query->orderBy('published_date', 'asc');
}]);
```

若要在關聯尚未被載入時才載入它，請使用 `loadMissing` 方法：

```php
$book->loadMissing('author');
```

<a name="nested-lazy-eager-loading-morphto"></a>
#### 巢狀延遲預先載入與 `morphTo`

如果您想預先載入 `morphTo` 關聯，以及該關聯可能傳回的各種實體上的巢狀關聯，您可以使用 `loadMorph` 方法。

此方法接受 `morphTo` 關聯的名稱作為第一個引數，以及模型 / 關聯配對的陣列作為第二個引數。為了協助說明此方法，讓我們考慮下列模型：

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class ActivityFeed extends Model
{
    /**
     * Get the parent of the activity feed record.
     */
    public function parentable(): MorphTo
    {
        return $this->morphTo();
    }
}
```

在此範例中，假設 `Event`、`Photo` 和 `Post` 模型可以建立 `ActivityFeed` 模型。此外，假設 `Event` 模型屬於 `Calendar` 模型，`Photo` 模型與 `Tag` 模型相關聯，而 `Post` 模型屬於 `Author` 模型。

使用這些模型定義與關聯，我們可以擷取 `ActivityFeed` 模型執行個體，並預先載入所有 `parentable` 模型及其各自的巢狀關聯：

```php
$activities = ActivityFeed::with('parentable')
    ->get()
    ->loadMorph('parentable', [
        Event::class => ['calendar'],
        Photo::class => ['tags'],
        Post::class => ['author'],
    ]);
```

<a name="automatic-eager-loading"></a>
### 自動預先載入

在許多情況下，Laravel 可以自動預先載入您所存取的關聯。若要啟用自動預先載入，您應該在應用程式之 `AppServiceProvider` 的 `boot` 方法內呼叫 `Model::automaticallyEagerLoadRelationships` 方法：

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Model::automaticallyEagerLoadRelationships();
}
```

啟用此功能後，Laravel 會嘗試自動載入您存取但先前尚未載入的任何關聯。例如，考慮下列情境：

```php
use App\Models\User;

$users = User::all();

foreach ($users as $user) {
    foreach ($user->posts as $post) {
        foreach ($post->comments as $comment) {
            echo $comment->content;
        }
    }
}
```

通常，上述程式碼會為每個使用者執行一個查詢來擷取其文章，並為每篇文章執行一個查詢來擷取其留言。然而，當 `automaticallyEagerLoadRelationships` 功能已啟用時，當您嘗試存取任何已擷取使用者的文章時，Laravel 會自動為使用者集合中的所有使用者[延遲預先載入](#lazy-eager-loading)文章。同樣地，當您嘗試存取任何已擷取文章的留言時，所有留言都會為所有最初擷取的文章進行延遲預先載入。

如果您不想全域啟用自動預先載入，您仍然可以在集合上呼叫 `withRelationshipAutoloading` 方法，為單一 Eloquent 集合執行個體啟用此功能：

```php
$users = User::where('vip', true)->get();

return $users->withRelationshipAutoloading();
```

<a name="preventing-lazy-loading"></a>
### 防止延遲載入

如前所述，預先載入關聯通常可以為您的應用程式帶來顯著的效能優勢。因此，如果您願意，您可以指示 Laravel 一律防止關聯的延遲載入。若要達成此目的，您可以呼叫基底 Eloquent 模型類別提供的 `preventLazyLoading` 方法。通常，您應該在應用程式之 `AppServiceProvider` 類別的 `boot` 方法內呼叫此方法。

`preventLazyLoading` 方法接受一個可選的布林引數，用來指出是否應防止延遲載入。例如，您可能希望只在非正式環境中停用延遲載入，這樣即使正式環境的程式碼中意外出現延遲載入的關聯，您的正式環境仍能正常運作：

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

防止延遲載入之後，當您的應用程式嘗試延遲載入任何 Eloquent 關聯時，Eloquent 會擲出 `Illuminate\Database\LazyLoadingViolationException` 例外。

您可以使用 `handleLazyLoadingViolationUsing` 方法來自訂延遲載入違規的行為。例如，使用此方法，您可以指示延遲載入違規只被記錄下來，而不用例外中斷應用程式的執行：

```php
Model::handleLazyLoadingViolationUsing(function (Model $model, string $relation) {
    $class = $model::class;

    info("Attempted to lazy load [{$relation}] on model [{$class}].");
});
```

<a name="inserting-and-updating-related-models"></a>
## 插入與更新相關模型

<a name="the-save-method"></a>
### `save` 方法

Eloquent 提供了便利的方法來為關聯加入新模型。例如，也許您需要為一篇文章加入一則新留言。您可以不用手動在 `Comment` 模型上設定 `post_id` 屬性，而是使用關聯的 `save` 方法來插入留言：

```php
use App\Models\Comment;
use App\Models\Post;

$comment = new Comment(['message' => 'A new comment.']);

$post = Post::find(1);

$post->comments()->save($comment);
```

請注意，我們沒有將 `comments` 關聯作為動態屬性來存取。相反地，我們呼叫 `comments` 方法來取得關聯的執行個體。`save` 方法會自動將適當的 `post_id` 值加入新的 `Comment` 模型。

如果您需要儲存多個相關模型，可以使用 `saveMany` 方法：

```php
$post = Post::find(1);

$post->comments()->saveMany([
    new Comment(['message' => 'A new comment.']),
    new Comment(['message' => 'Another new comment.']),
]);
```

`save` 和 `saveMany` 方法會將指定的模型執行個體儲存到資料庫，但不會將新儲存的模型加入任何已載入至父模型的記憶體內關聯。如果您打算在使用 `save` 或 `saveMany` 方法之後存取該關聯，您可能希望使用 `refresh` 方法來重新載入模型及其關聯：

```php
$post->comments()->save($comment);

$post->refresh();

// All comments, including the newly saved comment...
$post->comments;
```

<a name="the-push-method"></a>
#### 遞迴儲存模型與關聯

如果您想 `save` 您的模型及其所有關聯，您可以使用 `push` 方法。在此範例中，`Post` 模型會被儲存，其留言以及留言的作者也會一同儲存：

```php
$post = Post::find(1);

$post->comments[0]->message = 'Message';
$post->comments[0]->author->name = 'Author Name';

$post->push();
```

`pushQuietly` 方法可用於儲存模型及其所有關聯，而不會觸發任何事件：

```php
$post->pushQuietly();
```

<a name="the-create-method"></a>
### `create` 方法

除了 `save` 和 `saveMany` 方法之外，您還可以使用 `create` 方法，該方法接受屬性陣列、建立模型並將其插入資料庫中。`save` 與 `create` 的差異在於 `save` 接受完整的 Eloquent 模型執行個體，而 `create` 接受純 PHP `array`。`create` 方法會傳回新建立的模型：

```php
use App\Models\Post;

$post = Post::find(1);

$comment = $post->comments()->create([
    'message' => 'A new comment.',
]);
```

您可以使用 `createMany` 方法來建立多個相關模型：

```php
$post = Post::find(1);

$post->comments()->createMany([
    ['message' => 'A new comment.'],
    ['message' => 'Another new comment.'],
]);
```

`createQuietly` 和 `createManyQuietly` 方法可用於建立模型，而不派送任何事件：

```php
$user = User::find(1);

$user->posts()->createQuietly([
    'title' => 'Post title.',
]);

$user->posts()->createManyQuietly([
    ['title' => 'First post.'],
    ['title' => 'Second post.'],
]);
```

您也可以使用 `findOrNew`、`firstOrNew`、`firstOrCreate` 和 `updateOrCreate` 方法來[在關聯上建立與更新模型](/docs/{{version}}/eloquent#upserts)。

> [!NOTE]
> 在使用 `create` 方法之前，請務必檢閱[大量指派](/docs/{{version}}/eloquent#mass-assignment)的說明文件。

<a name="updating-belongs-to-relationships"></a>
### 屬於關聯

如果您想將子模型指派給新的父模型，可以使用 `associate` 方法。在此範例中，`User` 模型定義了一個指向 `Account` 模型的 `belongsTo` 關聯。此 `associate` 方法會在子模型上設定外部鍵：

```php
use App\Models\Account;

$account = Account::find(10);

$user->account()->associate($account);

$user->save();
```

若要從子模型移除父模型，您可以使用 `dissociate` 方法。此方法會將關聯的外部鍵設定為 `null`：

```php
$user->account()->dissociate();

$user->save();
```

<a name="updating-many-to-many-relationships"></a>
### 多對多關聯

<a name="attaching-detaching"></a>
#### 附加 / 卸離

Eloquent 也提供了一些方法，讓操作多對多關聯更加方便。例如，假設一個使用者可以擁有多個角色，而一個角色可以擁有多個使用者。您可以使用 `attach` 方法，透過在關聯的中介表中插入一筆記錄來將角色附加到使用者：

```php
use App\Models\User;

$user = User::find(1);

$user->roles()->attach($roleId);
```

將關聯附加到模型時，您也可以傳遞一個包含要插入中介表之額外資料的陣列：

```php
$user->roles()->attach($roleId, ['expires' => $expires]);
```

有時可能需要從使用者移除一個角色。若要移除一筆多對多關聯記錄，請使用 `detach` 方法。`detach` 方法會從中介表中刪除對應的記錄；然而，兩個模型都會保留在資料庫中：

```php
// Detach a single role from the user...
$user->roles()->detach($roleId);

// Detach all roles from the user...
$user->roles()->detach();
```

為方便起見，`attach` 和 `detach` 也接受 ID 陣列作為輸入：

```php
$user = User::find(1);

$user->roles()->detach([1, 2, 3]);

$user->roles()->attach([
    1 => ['expires' => $expires],
    2 => ['expires' => $expires],
]);
```

<a name="syncing-associations"></a>
#### 同步關聯

您也可以使用 `sync` 方法來建構多對多關聯。`sync` 方法接受一個要放置在中介表上的 ID 陣列。任何不在指定陣列中的 ID 都會被從中介表中移除。因此，此操作完成之後，只有指定陣列中的 ID 會存在於中介表中：

```php
$user->roles()->sync([1, 2, 3]);
```

您也可以將額外的中介表值與 ID 一起傳遞：

```php
$user->roles()->sync([1 => ['expires' => true], 2, 3]);
```

如果您想為每個同步的模型 ID 插入相同的中介表值，可以使用 `syncWithPivotValues` 方法：

```php
$user->roles()->syncWithPivotValues([1, 2, 3], ['active' => true]);
```

如果您不想卸離指定陣列中缺少的現有 ID，可以使用 `syncWithoutDetaching` 方法：

```php
$user->roles()->syncWithoutDetaching([1, 2, 3]);
```

<a name="toggling-associations"></a>
#### 切換關聯

多對多關聯也提供了一個 `toggle` 方法，用來「切換」指定相關模型 ID 的附加狀態。如果指定的 ID 目前已附加，它將被卸離。同樣地，如果它目前已卸離，它將被附加：

```php
$user->roles()->toggle([1, 2, 3]);
```

您也可以將額外的中介表值與 ID 一起傳遞：

```php
$user->roles()->toggle([
    1 => ['expires' => true],
    2 => ['expires' => true],
]);
```

<a name="transactional-pivot-operations"></a>
#### 具交易性的 pivot 操作

上述每個 pivot 操作也都有一個 `OrFail` 變體（`attachOrFail`、`detachOrFail`、`syncOrFail`、`syncWithoutDetachingOrFail` 和 `toggleOrFail`），會將操作包裝在資料庫交易中，以便在擲出例外時自動回溯所有變更：

```php
$user->roles()->attachOrFail([1, 2, 3]);

$user->roles()->syncOrFail([1, 2, 3]);
```

<a name="updating-a-record-on-the-intermediate-table"></a>
#### 更新中介表上的記錄

如果您需要更新關聯中介表中的現有資料列，可以使用 `updateExistingPivot` 方法。此方法接受中介記錄的外部鍵以及要更新的屬性陣列：

```php
$user = User::find(1);

$user->roles()->updateExistingPivot($roleId, [
    'active' => false,
]);
```

<a name="touching-parent-timestamps"></a>
## 觸碰父模型的時間戳記

當模型定義了一個指向另一個模型的 `belongsTo` 或 `belongsToMany` 關聯時（例如一個屬於 `Post` 的 `Comment`），在子模型更新時更新父模型的時間戳記有時會很有幫助。

例如，當 `Comment` 模型被更新時，您可能希望自動「觸碰」所屬 `Post` 的 `updated_at` 時間戳記，使其設定為目前的日期與時間。若要達成此目的，您可以在子模型上使用 `Touches` 屬性，其中包含當子模型更新時應更新其 `updated_at` 時間戳記的關聯名稱：

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Touches;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

#[Touches(['post'])]
class Comment extends Model
{
    /**
     * Get the post that the comment belongs to.
     */
    public function post(): BelongsTo
    {
        return $this->belongsTo(Post::class);
    }
}
```

> [!WARNING]
> 只有當子模型是使用 Eloquent 的 `save` 方法更新時，父模型的時間戳記才會被更新。
