# Laravel Pennant

- [簡介](#introduction)
- [安裝](#installation)
- [設定](#configuration)
- [定義功能](#defining-features)
    - [以類別為基礎的功能](#class-based-features)
- [檢查功能](#checking-features)
    - [條件式執行](#conditional-execution)
    - [`HasFeatures` trait](#the-has-features-trait)
    - [Blade 指令](#blade-directive)
    - [中介層](#middleware)
    - [攔截功能檢查](#intercepting-feature-checks)
    - [記憶體內快取](#in-memory-cache)
- [範圍](#scope)
    - [指定範圍](#specifying-the-scope)
    - [全域範圍](#global-scope)
    - [預設範圍](#default-scope)
    - [可為 null 的範圍](#nullable-scope)
    - [識別範圍](#identifying-scope)
    - [序列化範圍](#serializing-scope)
- [豐富的功能值](#rich-feature-values)
- [擷取多個功能](#retrieving-multiple-features)
- [預先載入](#eager-loading)
- [更新值](#updating-values)
    - [大量更新](#bulk-updates)
    - [清除功能](#purging-features)
- [測試](#testing)
- [新增自訂 Pennant 驅動程式](#adding-custom-pennant-drivers)
    - [實作驅動程式](#implementing-the-driver)
    - [註冊驅動程式](#registering-the-driver)
    - [從外部定義功能](#defining-features-externally)
- [事件](#events)

<a name="introduction"></a>
## 簡介

[Laravel Pennant](https://github.com/laravel/pennant) 是一個簡單、輕量的功能旗標套件——沒有多餘的雜物。功能旗標讓您能夠自信地逐步推出新的應用程式功能、對新的介面設計進行 A/B 測試、補強主幹式開發策略，還有許多其他用途。

<a name="installation"></a>
## 安裝

首先，使用 Composer 套件管理器將 Pennant 安裝到您的專案中：

```shell
composer require laravel/pennant
```

接著，您應該使用 `vendor:publish` Artisan 指令發佈 Pennant 的設定檔與遷移檔案：

```shell
php artisan vendor:publish --provider="Laravel\Pennant\PennantServiceProvider"
```

最後，您應該執行應用程式的資料庫遷移。這會建立一個 `features` 資料表，Pennant 以它作為其 `database` 驅動程式的儲存基礎：

```shell
php artisan migrate
```

<a name="configuration"></a>
## 設定

發佈 Pennant 的資源後，其設定檔會位於 `config/pennant.php`。這個設定檔可讓您指定 Pennant 儲存已解析功能旗標值時所使用的預設儲存機制。

Pennant 支援透過 `array` 驅動程式將已解析的功能旗標值儲存在記憶體內的陣列中。或者，Pennant 可以透過 `database` 驅動程式將已解析的功能旗標值永久儲存在關聯式資料庫中，這是 Pennant 所使用的預設儲存機制。

<a name="defining-features"></a>
## 定義功能

若要定義功能，您可以使用 `Feature` 門面提供的 `define` 方法。您需要提供功能的名稱，以及一個在被叫用時用來解析該功能初始值的閉包。

通常，功能會在服務提供者中使用 `Feature` 門面來定義。該閉包會接收功能檢查的「範圍」。最常見的情況是，範圍為目前已驗證的使用者。在這個範例中，我們會定義一個功能，以便逐步將新的 API 推出給應用程式的使用者：

```php
<?php

namespace App\Providers;

use App\Models\User;
use Illuminate\Support\Lottery;
use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Feature::define('new-api', fn (User $user) => match (true) {
            $user->isInternalTeamMember() => true,
            $user->isHighTrafficCustomer() => false,
            default => Lottery::odds(1 / 100),
        });
    }
}
```

如您所見，我們為功能設定了以下規則：

- 所有內部團隊成員都應該使用新的 API。
- 任何高流量客戶都不應該使用新的 API。
- 否則，功能應隨機指派給使用者，啟用的機率為百分之一。

第一次針對特定使用者檢查 `new-api` 功能時，閉包的結果會由儲存驅動程式儲存起來。下次再針對同一位使用者檢查該功能時，值會從儲存空間擷取，而閉包不會被叫用。

為了方便起見，如果功能定義只傳回樂透，您可以完全省略閉包：

    Feature::define('site-redesign', Lottery::odds(1, 1000));

<a name="class-based-features"></a>
### 以類別為基礎的功能

Pennant 也允許您定義以類別為基礎的功能。與以閉包為基礎的功能定義不同，以類別為基礎的功能不需要在服務提供者中註冊。若要建立以類別為基礎的功能，您可以叫用 `pennant:feature` Artisan 指令。根據預設，功能類別會被放在應用程式的 `app/Features` 目錄中：

```shell
php artisan pennant:feature NewApi
```

撰寫功能類別時，您只需要定義 `resolve` 方法，這個方法會針對指定的範圍被叫用，以解析該功能的初始值。同樣地，範圍通常會是目前已驗證的使用者：

```php
<?php

namespace App\Features;

use App\Models\User;
use Illuminate\Support\Lottery;

class NewApi
{
    /**
     * Resolve the feature's initial value.
     */
    public function resolve(User $user): mixed
    {
        return match (true) {
            $user->isInternalTeamMember() => true,
            $user->isHighTrafficCustomer() => false,
            default => Lottery::odds(1 / 100),
        };
    }
}
```

如果您想要手動解析以類別為基礎的功能執行個體，可以在 `Feature` 門面上叫用 `instance` 方法：

```php
use App\Features\NewApi;
use Laravel\Pennant\Feature;

$instance = Feature::instance(NewApi::class);
```

> [!NOTE]
> 功能類別是透過[容器](/docs/{{version}}/container)解析的，因此您可以在需要時將相依性注入功能類別的建構子中。

#### 自訂儲存的功能名稱

根據預設，Pennant 會儲存功能類別的完整限定類別名稱。如果您想要將儲存的功能名稱與應用程式的內部結構分開，可以在功能類別上新增 `Name` 屬性。此屬性的值將會取代類別名稱被儲存起來：

```php
<?php

namespace App\Features;

use Laravel\Pennant\Attributes\Name;

#[Name('new-api')]
class NewApi
{
    // ...
}
```

<a name="checking-features"></a>
## 檢查功能

若要判斷功能是否啟用，您可以使用 `Feature` 門面上的 `active` 方法。根據預設，功能是針對目前已驗證的使用者進行檢查：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Feature;

class PodcastController
{
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): Response
    {
        return Feature::active('new-api')
            ? $this->resolveNewApiResponse($request)
            : $this->resolveLegacyApiResponse($request);
    }

    // ...
}
```

雖然功能預設是針對目前已驗證的使用者進行檢查，但您可以輕鬆地針對其他使用者或[範圍](#scope)檢查功能。若要達成這一點，請使用 `Feature` 門面提供的 `for` 方法：

```php
return Feature::for($user)->active('new-api')
    ? $this->resolveNewApiResponse($request)
    : $this->resolveLegacyApiResponse($request);
```

Pennant 還提供了一些額外的便利方法，在判斷功能是否啟用時可能很有用：

```php
// Determine if all of the given features are active...
Feature::allAreActive(['new-api', 'site-redesign']);

// Determine if any of the given features are active...
Feature::someAreActive(['new-api', 'site-redesign']);

// Determine if a feature is inactive...
Feature::inactive('new-api');

// Determine if all of the given features are inactive...
Feature::allAreInactive(['new-api', 'site-redesign']);

// Determine if any of the given features are inactive...
Feature::someAreInactive(['new-api', 'site-redesign']);
```

> [!NOTE]
> 在 HTTP 情境之外使用 Pennant 時，例如在 Artisan 指令或排入佇列的任務中，您通常應該[明確指定功能的範圍](#specifying-the-scope)。或者，您可以定義一個同時考量已驗證 HTTP 情境與未驗證情境的[預設範圍](#default-scope)。

<a name="checking-class-based-features"></a>
#### 檢查以類別為基礎的功能

對於以類別為基礎的功能，在檢查功能時您應該提供類別名稱：

```php
<?php

namespace App\Http\Controllers;

use App\Features\NewApi;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Feature;

class PodcastController
{
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): Response
    {
        return Feature::active(NewApi::class)
            ? $this->resolveNewApiResponse($request)
            : $this->resolveLegacyApiResponse($request);
    }

    // ...
}
```

<a name="conditional-execution"></a>
### 條件式執行

如果功能已啟用，`when` 方法可以用來流暢地執行指定的閉包。此外，您可以提供第二個閉包，在功能未啟用時執行：

```php
<?php

namespace App\Http\Controllers;

use App\Features\NewApi;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Feature;

class PodcastController
{
    /**
     * Display a listing of the resource.
     */
    public function index(Request $request): Response
    {
        return Feature::when(NewApi::class,
            fn () => $this->resolveNewApiResponse($request),
            fn () => $this->resolveLegacyApiResponse($request),
        );
    }

    // ...
}
```

`unless` 方法的作用與 `when` 方法相反，會在功能未啟用時執行第一個閉包：

```php
return Feature::unless(NewApi::class,
    fn () => $this->resolveLegacyApiResponse($request),
    fn () => $this->resolveNewApiResponse($request),
);
```

<a name="the-has-features-trait"></a>
### `HasFeatures` trait

Pennant 的 `HasFeatures` trait 可以新增到應用程式的 `User` 模型（或其他任何擁有功能的模型），以提供流暢、便利的方式直接從模型檢查功能：

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Laravel\Pennant\Concerns\HasFeatures;

class User extends Authenticatable
{
    use HasFeatures;

    // ...
}
```

將 trait 新增到模型後，您可以叫用 `features` 方法輕鬆地檢查功能：

```php
if ($user->features()->active('new-api')) {
    // ...
}
```

當然，`features` 方法提供了許多其他便利的方法來與功能互動：

```php
// Values...
$value = $user->features()->value('purchase-button');
$values = $user->features()->values(['new-api', 'purchase-button']);

// State...
$user->features()->active('new-api');
$user->features()->allAreActive(['new-api', 'server-api']);
$user->features()->someAreActive(['new-api', 'server-api']);

$user->features()->inactive('new-api');
$user->features()->allAreInactive(['new-api', 'server-api']);
$user->features()->someAreInactive(['new-api', 'server-api']);

// Conditional execution...
$user->features()->when('new-api',
    fn () => /* ... */,
    fn () => /* ... */,
);

$user->features()->unless('new-api',
    fn () => /* ... */,
    fn () => /* ... */,
);
```

<a name="blade-directive"></a>
### Blade 指令

為了讓在 Blade 中檢查功能成為順暢的體驗，Pennant 提供了 `@feature` 與 `@featureany` 指令：

```blade
@feature('site-redesign')
    <!-- 'site-redesign' is active -->
@else
    <!-- 'site-redesign' is inactive -->
@endfeature

@featureany(['site-redesign', 'beta'])
    <!-- 'site-redesign' or `beta` is active -->
@endfeatureany
```

<a name="middleware"></a>
### 中介層

Pennant 也包含一個[中介層](/docs/{{version}}/middleware)，可用來在路由被叫用之前，先驗證目前已驗證的使用者是否有權存取某項功能。您可以將此中介層指派給路由，並指定存取該路由所需的功能。如果指定的功能中有任何一項對目前已驗證的使用者而言未啟用，該路由就會傳回 `400 Bad Request` HTTP 回應。可以將多個功能傳遞給靜態的 `using` 方法。

```php
use Illuminate\Support\Facades\Route;
use Laravel\Pennant\Middleware\EnsureFeaturesAreActive;

Route::get('/api/servers', function () {
    // ...
})->middleware(EnsureFeaturesAreActive::using('new-api', 'servers-api'));
```

<a name="customizing-the-response"></a>
#### 自訂回應

如果您想要自訂當所列出的其中一項功能未啟用時，中介層所傳回的回應，可以使用 `EnsureFeaturesAreActive` 中介層提供的 `whenInactive` 方法。通常，這個方法應該在應用程式的某個服務提供者的 `boot` 方法中叫用：

```php
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Middleware\EnsureFeaturesAreActive;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    EnsureFeaturesAreActive::whenInactive(
        function (Request $request, array $features) {
            return new Response(status: 403);
        }
    );

    // ...
}
```

<a name="intercepting-feature-checks"></a>
### 攔截功能檢查

有時候，在擷取特定功能的已儲存值之前，先執行一些記憶體內的檢查會很有用。想像您正在功能旗標的保護下開發新的 API，並且希望能夠停用新的 API，同時不遺失儲存空間中任何已解析的功能值。如果您發現新 API 中有錯誤，您可以輕鬆地為所有人（內部團隊成員除外）停用它、修正錯誤，然後為先前有權存取該功能的使用者重新啟用新的 API。

您可以使用[以類別為基礎的功能](#class-based-features)的 `before` 方法來達成這一點。若有定義，`before` 方法一律會在從儲存空間擷取值之前於記憶體內執行。如果該方法傳回非 `null` 的值，在請求期間就會改用該值來代替功能已儲存的值：

```php
<?php

namespace App\Features;

use App\Models\User;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Lottery;

class NewApi
{
    /**
     * Run an always-in-memory check before the stored value is retrieved.
     */
    public function before(User $user): mixed
    {
        if (Config::get('features.new-api.disabled')) {
            return $user->isInternalTeamMember();
        }
    }

    /**
     * Resolve the feature's initial value.
     */
    public function resolve(User $user): mixed
    {
        return match (true) {
            $user->isInternalTeamMember() => true,
            $user->isHighTrafficCustomer() => false,
            default => Lottery::odds(1 / 100),
        };
    }
}
```

您也可以使用這項功能，為先前受功能旗標保護的功能排程全域推出：

```php
<?php

namespace App\Features;

use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Config;

class NewApi
{
    /**
     * Run an always-in-memory check before the stored value is retrieved.
     */
    public function before(User $user): mixed
    {
        if (Config::get('features.new-api.disabled')) {
            return $user->isInternalTeamMember();
        }

        if (Carbon::parse(Config::get('features.new-api.rollout-date'))->isPast()) {
            return true;
        }
    }

    // ...
}
```

<a name="in-memory-cache"></a>
### 記憶體內快取

檢查功能時，Pennant 會建立結果的記憶體內快取。如果您使用 `database` 驅動程式，這表示在單一請求內重複檢查相同的功能旗標不會觸發額外的資料庫查詢。這也確保了功能在請求期間維持一致的結果。

如果您需要手動清除記憶體內快取，可以使用 `Feature` 門面提供的 `flushCache` 方法：

```php
Feature::flushCache();
```

<a name="scope"></a>
## 範圍

<a name="specifying-the-scope"></a>
### 指定範圍

如前所述，功能通常是針對目前已驗證的使用者進行檢查。然而，這不一定總是符合您的需求。因此，您可以透過 `Feature` 門面的 `for` 方法，指定您想要用來檢查特定功能的範圍：

```php
return Feature::for($user)->active('new-api')
    ? $this->resolveNewApiResponse($request)
    : $this->resolveLegacyApiResponse($request);
```

當然，功能範圍並不限於「使用者」。想像您建立了一套新的計費體驗，並正在將其推出給整個團隊，而不是個別使用者。也許您希望最舊的團隊推出得比新團隊慢。您的功能解析閉包可能看起來像下面這樣：

```php
use App\Models\Team;
use Illuminate\Support\Carbon;
use Illuminate\Support\Lottery;
use Laravel\Pennant\Feature;

Feature::define('billing-v2', function (Team $team) {
    if ($team->created_at->isAfter(new Carbon('1st Jan, 2023'))) {
        return true;
    }

    if ($team->created_at->isAfter(new Carbon('1st Jan, 2019'))) {
        return Lottery::odds(1 / 100);
    }

    return Lottery::odds(1 / 1000);
});
```

您會注意到，我們定義的閉包所預期的不是 `User`，而是 `Team` 模型。若要判斷此功能對某位使用者的團隊是否啟用，您應該將團隊傳遞給 `Feature` 門面提供的 `for` 方法：

```php
if (Feature::for($user->team)->active('billing-v2')) {
    return redirect('/billing/v2');
}

// ...
```

<a name="global-scope"></a>
### 全域範圍

若要使用全域範圍來檢查或與功能互動，而不論已設定的預設範圍解析器為何，請使用 `globally` 方法。這對於應用程式範圍的功能旗標很有用，例如暫時啟用維護行為，或將功能推出給每位使用者：

```php
Feature::globally()->active('new-api');

Feature::globally()->activate('new-api');
```

<a name="default-scope"></a>
### 預設範圍

您也可以自訂 Pennant 用來檢查功能的預設範圍。例如，也許您的所有功能都是針對目前已驗證使用者的團隊進行檢查，而不是針對使用者。您不必每次檢查功能時都呼叫 `Feature::for($user->team)`，而是可以改為將團隊指定為預設範圍。通常，這應該在應用程式的某個服務提供者中完成：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Auth;
use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Feature::resolveScopeUsing(fn ($driver) => Auth::user()?->team);

        // ...
    }
}
```

如果沒有透過 `for` 方法明確提供範圍，功能檢查現在就會使用目前已驗證使用者的團隊作為預設範圍：

```php
Feature::active('billing-v2');

// Is now equivalent to...

Feature::for($user->team)->active('billing-v2');
```

<a name="nullable-scope"></a>
### 可為 null 的範圍

如果您在檢查功能時提供的範圍是 `null`，而功能的定義並未透過可為 null 的型別或在聯合型別中包含 `null` 來支援 `null`，Pennant 會自動傳回 `false` 作為功能的結果值。

因此，如果您傳遞給功能的範圍可能是 `null`，而您希望功能的解析器被叫用，您應該在功能定義中處理這種情況。當您在 Artisan 指令、排入佇列的任務或未驗證的路由中檢查功能時，可能會出現 `null` 範圍。由於這些情境中通常沒有已驗證的使用者，預設範圍會是 `null`。

如果您不總是[明確指定您的功能範圍](#specifying-the-scope)，則應該確保範圍的型別是「可為 null」，並在功能定義邏輯中處理 `null` 範圍值：

```php
use App\Models\User;
use Illuminate\Support\Lottery;
use Laravel\Pennant\Feature;

Feature::define('new-api', fn (User $user) => match (true) {// [tl! remove]
Feature::define('new-api', fn (User|null $user) => match (true) {// [tl! add]
    $user === null => true,// [tl! add]
    $user->isInternalTeamMember() => true,
    $user->isHighTrafficCustomer() => false,
    default => Lottery::odds(1 / 100),
});
```

<a name="identifying-scope"></a>
### 識別範圍

Pennant 內建的 `array` 與 `database` 儲存驅動程式知道如何正確地為所有 PHP 資料型別以及 Eloquent 模型儲存範圍識別碼。然而，如果您的應用程式使用第三方 Pennant 驅動程式，該驅動程式可能不知道如何正確地為 Eloquent 模型或應用程式中的其他自訂型別儲存識別碼。

有鑑於此，Pennant 允許您在應用程式中當作 Pennant 範圍使用的物件上實作 `FeatureScopeable` 契約，以格式化要儲存的範圍值。

例如，想像您在單一應用程式中使用了兩個不同的功能驅動程式：內建的 `database` 驅動程式，以及第三方的「Flag Rocket」驅動程式。「Flag Rocket」驅動程式不知道如何正確地儲存 Eloquent 模型。相反地，它需要 `FlagRocketUser` 執行個體。透過實作 `FeatureScopeable` 契約所定義的 `toFeatureIdentifier`，我們可以自訂提供給應用程式所使用之每個驅動程式的可儲存範圍值：

```php
<?php

namespace App\Models;

use FlagRocket\FlagRocketUser;
use Illuminate\Database\Eloquent\Model;
use Laravel\Pennant\Contracts\FeatureScopeable;

class User extends Model implements FeatureScopeable
{
    /**
     * Cast the object to a feature scope identifier for the given driver.
     */
    public function toFeatureIdentifier(string $driver): mixed
    {
        return match($driver) {
            'database' => $this,
            'flag-rocket' => FlagRocketUser::fromId($this->flag_rocket_id),
        };
    }
}
```

<a name="serializing-scope"></a>
### 序列化範圍

根據預設，Pennant 在儲存與 Eloquent 模型關聯的功能時，會使用完整限定類別名稱。如果您已經在使用 [Eloquent morph map](/docs/{{version}}/eloquent-relationships#custom-polymorphic-types)，您可以選擇讓 Pennant 也使用該 morph map，將儲存的功能與應用程式結構分開。

若要達成這一點，請在服務提供者中定義您的 Eloquent morph map 之後，叫用 `Feature` 門面的 `useMorphMap` 方法：

```php
use Illuminate\Database\Eloquent\Relations\Relation;
use Laravel\Pennant\Feature;

Relation::enforceMorphMap([
    'post' => 'App\Models\Post',
    'video' => 'App\Models\Video',
]);

Feature::useMorphMap();
```

<a name="rich-feature-values"></a>
## 豐富的功能值

到目前為止，我們主要將功能視為二元狀態，也就是它們不是「啟用」就是「未啟用」，但 Pennant 也允許您儲存豐富的值。

例如，想像您正在為應用程式的「立即購買」按鈕測試三種新顏色。您可以從功能定義傳回字串，而不是傳回 `true` 或 `false`：

```php
use Illuminate\Support\Arr;
use Laravel\Pennant\Feature;

Feature::define('purchase-button', fn (User $user) => Arr::random([
    'blue-sapphire',
    'seafoam-green',
    'tart-orange',
]));
```

您可以使用 `value` 方法擷取 `purchase-button` 功能的值：

```php
$color = Feature::value('purchase-button');
```

Pennant 內含的 Blade 指令也讓您可以根據功能的目前值，輕鬆地有條件地渲染內容：

```blade
@feature('purchase-button', 'blue-sapphire')
    <!-- 'blue-sapphire' is active -->
@elsefeature('purchase-button', 'seafoam-green')
    <!-- 'seafoam-green' is active -->
@elsefeature('purchase-button', 'tart-orange')
    <!-- 'tart-orange' is active -->
@endfeature
```

> [!NOTE]
> 使用豐富的值時，重要的是要知道，當功能具有 `false` 以外的任何值時，就會被視為「啟用」。

呼叫[條件式 `when`](#conditional-execution) 方法時，功能的豐富值會傳遞給第一個閉包：

```php
Feature::when('purchase-button',
    fn ($color) => /* ... */,
    fn () => /* ... */,
);
```

同樣地，呼叫條件式 `unless` 方法時，功能的豐富值會傳遞給選用的第二個閉包：

```php
Feature::unless('purchase-button',
    fn () => /* ... */,
    fn ($color) => /* ... */,
);
```

<a name="retrieving-multiple-features"></a>
## 擷取多個功能

`values` 方法允許為指定範圍擷取多個功能：

```php
Feature::values(['billing-v2', 'purchase-button']);

// [
//     'billing-v2' => false,
//     'purchase-button' => 'blue-sapphire',
// ]
```

或者，您可以使用 `all` 方法來擷取指定範圍中所有已定義功能的值：

```php
Feature::all();

// [
//     'billing-v2' => false,
//     'purchase-button' => 'blue-sapphire',
//     'site-redesign' => true,
// ]
```

然而，以類別為基礎的功能是動態註冊的，Pennant 在它們被明確檢查之前並不知道它們。這意味著如果您應用程式中以類別為基礎的功能在目前請求期間尚未被檢查過，可能不會出現在 `all` 方法傳回的結果中。

如果您想要確保使用 `all` 方法時一律包含功能類別，可以使用 Pennant 的功能探索能力。若要開始使用，請在應用程式的某個服務提供者中叫用 `discover` 方法：

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Feature::discover();

        // ...
    }
}
```

`discover` 方法會註冊應用程式 `app/Features` 目錄中所有的功能類別。`all` 方法現在會在其結果中包含這些類別，無論它們在目前請求期間是否已被檢查：

```php
Feature::all();

// [
//     'App\Features\NewApi' => true,
//     'billing-v2' => false,
//     'purchase-button' => 'blue-sapphire',
//     'site-redesign' => true,
// ]
```

<a name="eager-loading"></a>
## 預先載入

雖然 Pennant 會在單一請求期間為所有已解析的功能保留記憶體內快取，仍然可能遇到效能問題。為了緩解這個問題，Pennant 提供了預先載入功能值的能力。

為了說明這一點，想像我們正在迴圈中檢查某個功能是否啟用：

```php
use Laravel\Pennant\Feature;

foreach ($users as $user) {
    if (Feature::for($user)->active('notifications-beta')) {
        $user->notify(new RegistrationSuccess);
    }
}
```

假設我們使用資料庫驅動程式，這段程式碼會在迴圈中為每位使用者執行一次資料庫查詢——可能執行數百次查詢。然而，使用 Pennant 的 `load` 方法，我們可以為一組使用者或範圍預先載入功能值，從而消除這個潛在的效能瓶頸：

```php
Feature::for($users)->load(['notifications-beta']);

foreach ($users as $user) {
    if (Feature::for($user)->active('notifications-beta')) {
        $user->notify(new RegistrationSuccess);
    }
}
```

若只在功能值尚未載入時才載入它們，您可以使用 `loadMissing` 方法：

```php
Feature::for($users)->loadMissing([
    'new-api',
    'purchase-button',
    'notifications-beta',
]);
```

您可以使用 `loadAll` 方法載入所有已定義的功能：

```php
Feature::for($users)->loadAll();
```

<a name="updating-values"></a>
## 更新值

當功能的值第一次被解析時，底層驅動程式會將結果儲存在儲存空間中。這通常是必要的，以確保使用者在不同請求之間獲得一致的體驗。然而，有時候您可能想要手動更新功能的已儲存值。

若要達成這一點，您可以使用 `activate` 與 `deactivate` 方法來切換功能的「開啟」或「關閉」：

```php
use Laravel\Pennant\Feature;

// Activate the feature for the default scope...
Feature::activate('new-api');

// Deactivate the feature for the given scope...
Feature::for($user->team)->deactivate('billing-v2');
```

您也可以在 `activate` 方法中提供第二個引數，手動為功能設定豐富的值：

```php
Feature::activate('purchase-button', 'seafoam-green');
```

若要指示 Pennant 忘記功能的已儲存值，您可以使用 `forget` 方法。再次檢查該功能時，Pennant 會從其功能定義解析功能的值：

```php
Feature::forget('purchase-button');
```

<a name="bulk-updates"></a>
### 大量更新

若要大量更新已儲存的功能值，您可以使用 `activateForEveryone` 與 `deactivateForEveryone` 方法。

例如，想像您現在對 `new-api` 功能的穩定性充滿信心，並且已經為結帳流程找到最佳的 `'purchase-button'` 顏色——您可以相應地為所有使用者更新已儲存的值：

```php
use Laravel\Pennant\Feature;

Feature::activateForEveryone('new-api');

Feature::activateForEveryone('purchase-button', 'seafoam-green');
```

或者，您可以為所有使用者停用該功能：

```php
Feature::deactivateForEveryone('new-api');
```

> [!NOTE]
> 這只會更新 Pennant 儲存驅動程式已儲存的已解析功能值。您還需要在應用程式中更新功能定義。

<a name="purging-features"></a>
### 清除功能

有時候，將整個功能從儲存空間中清除可能很有用。通常在您已從應用程式移除該功能，或您已調整功能定義並希望推出給所有使用者時，這是必要的。

您可以使用 `purge` 方法移除某個功能的所有已儲存值：

```php
// Purging a single feature...
Feature::purge('new-api');

// Purging multiple features...
Feature::purge(['new-api', 'purchase-button']);
```

如果您想要將「所有」功能從儲存空間中清除，可以叫用不帶任何引數的 `purge` 方法：

```php
Feature::purge();
```

由於清除功能可以是應用程式部署管線的一部分，Pennant 包含一個 `pennant:purge` Artisan 指令，會從儲存空間清除提供的功能：

```shell
php artisan pennant:purge new-api

php artisan pennant:purge new-api purchase-button
```

您也可以清除所有功能，「除了」指定功能清單中的功能以外。例如，想像您想要清除所有功能，但保留「new-api」與「purchase-button」功能在儲存空間中的值。若要達成這一點，您可以將那些功能名稱傳遞給 `--except` 選項：

```shell
php artisan pennant:purge --except=new-api --except=purchase-button
```

為了方便起見，`pennant:purge` 指令也支援 `--except-registered` 旗標。此旗標表示應該清除除了在服務提供者中明確註冊的功能以外的所有功能：

```shell
php artisan pennant:purge --except-registered
```

<a name="testing"></a>
## 測試

在測試與功能旗標互動的程式碼時，要在測試中控制功能旗標傳回值的最簡單方式，就是重新定義該功能。例如，想像您在應用程式的某個服務提供者中定義了以下功能：

```php
use Illuminate\Support\Arr;
use Laravel\Pennant\Feature;

Feature::define('purchase-button', fn () => Arr::random([
    'blue-sapphire',
    'seafoam-green',
    'tart-orange',
]));
```

若要在測試中修改功能的傳回值，您可以在測試開始時重新定義該功能。即使服務提供者中仍然存在 `Arr::random()` 實作，下列測試仍會永遠通過：

```php tab=Pest
use Laravel\Pennant\Feature;

test('it can control feature values', function () {
    Feature::define('purchase-button', 'seafoam-green');

    expect(Feature::value('purchase-button'))->toBe('seafoam-green');
});
```

```php tab=PHPUnit
use Laravel\Pennant\Feature;

public function test_it_can_control_feature_values()
{
    Feature::define('purchase-button', 'seafoam-green');

    $this->assertSame('seafoam-green', Feature::value('purchase-button'));
}
```

同樣的方式也可以用於以類別為基礎的功能：

```php tab=Pest
use Laravel\Pennant\Feature;

test('it can control feature values', function () {
    Feature::define(NewApi::class, true);

    expect(Feature::value(NewApi::class))->toBeTrue();
});
```

```php tab=PHPUnit
use App\Features\NewApi;
use Laravel\Pennant\Feature;

public function test_it_can_control_feature_values()
{
    Feature::define(NewApi::class, true);

    $this->assertTrue(Feature::value(NewApi::class));
}
```

如果您的功能傳回 `Lottery` 執行個體，有幾個有用的[測試輔助函式](/docs/{{version}}/helpers#testing-lotteries)可用。

<a name="store-configuration"></a>
#### 存放區設定

您可以透過在應用程式的 `phpunit.xml` 檔案中定義 `PENNANT_STORE` 環境變數，來設定 Pennant 在測試期間使用的存放區：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit colors="true">
    <!-- ... -->
    <php>
        <env name="PENNANT_STORE" value="array"/>
        <!-- ... -->
    </php>
</phpunit>
```

<a name="adding-custom-pennant-drivers"></a>
## 新增自訂 Pennant 驅動程式

<a name="implementing-the-driver"></a>
#### 實作驅動程式

如果 Pennant 現有的儲存驅動程式都不符合您的應用程式需求，您可以撰寫自己的儲存驅動程式。您的自訂驅動程式應該實作 `Laravel\Pennant\Contracts\Driver` 介面：

```php
<?php

namespace App\Extensions;

use Laravel\Pennant\Contracts\Driver;

class RedisFeatureDriver implements Driver
{
    public function define(string $feature, callable $resolver): void {}
    public function defined(): array {}
    public function getAll(array $features): array {}
    public function get(string $feature, mixed $scope): mixed {}
    public function set(string $feature, mixed $scope, mixed $value): void {}
    public function setForAllScopes(string $feature, mixed $value): void {}
    public function delete(string $feature, mixed $scope): void {}
    public function purge(array|null $features): void {}
}
```

現在，我們只需要使用 Redis 連線來實作上述每個方法。關於如何實作這些方法的範例，請查看 [Pennant 原始碼](https://github.com/laravel/pennant/blob/1.x/src/Drivers/DatabaseDriver.php) 中的 `Laravel\Pennant\Drivers\DatabaseDriver`。

> [!NOTE]
> Laravel 不會提供用來放置擴充功能的目錄。您可以自由地將它們放在任何您喜歡的位置。在這個範例中，我們建立了一個 `Extensions` 目錄來放置 `RedisFeatureDriver`。

<a name="registering-the-driver"></a>
#### 註冊驅動程式

一旦您的驅動程式實作完成，就可以將它註冊到 Laravel 中。若要為 Pennant 新增額外的驅動程式，您可以使用 `Feature` 門面提供的 `extend` 方法。您應該從應用程式的某個[服務提供者](/docs/{{version}}/providers)的 `boot` 方法中呼叫 `extend` 方法：

```php
<?php

namespace App\Providers;

use App\Extensions\RedisFeatureDriver;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Feature::extend('redis', function (Application $app) {
            return new RedisFeatureDriver($app->make('redis'), $app->make('events'), []);
        });
    }
}
```

驅動程式註冊完成後，您就可以在應用程式的 `config/pennant.php` 設定檔中使用 `redis` 驅動程式：

```php
'stores' => [

    'redis' => [
        'driver' => 'redis',
        'connection' => null,
    ],

    // ...

],
```

<a name="defining-features-externally"></a>
### 從外部定義功能

如果您的驅動程式是第三方功能旗標平台的包裝器，您很可能會在平台上定義功能，而不是使用 Pennant 的 `Feature::define` 方法。如果是這種情況，您的自訂驅動程式也應該實作 `Laravel\Pennant\Contracts\DefinesFeaturesExternally` 介面：

```php
<?php

namespace App\Extensions;

use Laravel\Pennant\Contracts\Driver;
use Laravel\Pennant\Contracts\DefinesFeaturesExternally;

class FeatureFlagServiceDriver implements Driver, DefinesFeaturesExternally
{
    /**
     * Get the features defined for the given scope.
     */
    public function definedFeaturesForScope(mixed $scope): array {}

    /* ... */
}
```

`definedFeaturesForScope` 方法應該傳回為所提供範圍定義的功能名稱清單。

<a name="events"></a>
## 事件

Pennant 會派送各種事件，這些事件在追蹤整個應用程式的功能旗標時可能很有用。

### `Laravel\Pennant\Events\FeatureRetrieved`

每當[檢查功能](#checking-features)時，就會派送此事件。此事件在針對應用程式中功能旗標的使用情況建立與追蹤指標時可能很有用。

### `Laravel\Pennant\Events\FeatureResolved`

此事件會在特定範圍的功能值第一次被解析時派送。

### `Laravel\Pennant\Events\UnknownFeatureResolved`

此事件會在特定範圍的未知功能第一次被解析時派送。如果您原本打算移除某個功能旗標，卻不小心在應用程式中留下對它的未預期參考，監聽此事件可能很有用：

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Laravel\Pennant\Events\UnknownFeatureResolved;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Event::listen(function (UnknownFeatureResolved $event) {
            Log::error("Resolving unknown feature [{$event->feature}].");
        });
    }
}
```

### `Laravel\Pennant\Events\DynamicallyRegisteringFeatureClass`

當[以類別為基礎的功能](#class-based-features)在請求期間第一次被動態檢查時，就會派送此事件。

### `Laravel\Pennant\Events\UnexpectedNullScopeEncountered`

當 `null` 範圍傳遞給[不支援 null](#nullable-scope) 的功能定義時，就會派送此事件。

此情況會以優雅的方式處理，而功能會傳回 `false`。然而，如果您想要選擇不參與此功能的預設優雅行為，您可以在應用程式的 `AppServiceProvider` 的 `boot` 方法中為此事件註冊監聽器：

```php
use Illuminate\Support\Facades\Log;
use Laravel\Pennant\Events\UnexpectedNullScopeEncountered;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(UnexpectedNullScopeEncountered::class, fn () => abort(500));
}
```

### `Laravel\Pennant\Events\FeatureUpdated`

此事件會在更新某個範圍的功能時派送，通常是透過呼叫 `activate` 或 `deactivate`。

### `Laravel\Pennant\Events\FeatureUpdatedForAllScopes`

此事件會在更新所有範圍的功能時派送，通常是透過呼叫 `activateForEveryone` 或 `deactivateForEveryone`。

### `Laravel\Pennant\Events\FeatureDeleted`

此事件會在刪除某個範圍的功能時派送，通常是透過呼叫 `forget`。

### `Laravel\Pennant\Events\FeaturesPurged`

此事件會在清除特定功能時派送。

### `Laravel\Pennant\Events\AllFeaturesPurged`

此事件會在清除所有功能時派送。
