# 服務容器

- [簡介](#introduction)
    - [零設定解析](#zero-configuration-resolution)
    - [何時使用容器](#when-to-use-the-container)
- [繫結](#binding)
    - [繫結基礎](#binding-basics)
    - [將介面繫結至實作](#binding-interfaces-to-implementations)
    - [情境繫結](#contextual-binding)
    - [情境屬性](#contextual-attributes)
    - [繫結基本項目](#binding-primitives)
    - [繫結具型別的可變參數](#binding-typed-variadics)
    - [標籤](#tagging)
    - [擴充繫結](#extending-bindings)
- [解析](#resolving)
    - [make 方法](#the-make-method)
    - [自動注入](#automatic-injection)
- [方法叫用與注入](#method-invocation-and-injection)
- [容器事件](#container-events)
    - [重新繫結](#rebinding)
- [PSR-11](#psr-11)

<a name="introduction"></a>
## 簡介

Laravel 服務容器是一個強大的工具，可用於管理類別相依性並執行依賴注入。依賴注入是一個聽起來很花俏的說法，本質上意思是：類別的相依性會透過建構函式，或是在某些情況下透過「setter」方法，「注入」到類別中。

讓我們看一個簡單的範例：

```php
<?php

namespace App\Http\Controllers;

use App\Services\AppleMusic;
use Illuminate\View\View;

class PodcastController extends Controller
{
    /**
     * Create a new controller instance.
     */
    public function __construct(
        protected AppleMusic $apple,
    ) {}

    /**
     * Show information about the given podcast.
     */
    public function show(string $id): View
    {
        return view('podcasts.show', [
            'podcast' => $this->apple->findPodcast($id)
        ]);
    }
}
```

在這個範例中，`PodcastController` 需要從 Apple Music 之類的資料來源擷取 podcast。因此，我們會**注入**一個能夠擷取 podcast 的服務。由於該服務是注入的，當測試應用程式時，我們就能輕鬆地「模擬」，或建立 `AppleMusic` 服務的虛擬實作。

深入瞭解 Laravel 服務容器，對於建置功能強大的大型應用程式，以及為 Laravel 核心本身貢獻，都是不可或缺的。

<a name="zero-configuration-resolution"></a>
### 零設定解析

如果類別沒有相依性，或只相依於其他具體類別（而非介面），就不需要告知容器如何解析該類別。例如，您可以將下列程式碼放在 `routes/web.php` 檔案中：

```php
<?php

class Service
{
    // ...
}

Route::get('/', function (Service $service) {
    dd($service::class);
});
```

在這個範例中，存取應用程式的 `/` 路由時，會自動解析 `Service` 類別並將其注入路由的處理常式。這是一項重大變革。它表示您可以開發應用程式並善用依賴注入，而不必擔心設定檔過於臃腫。

幸運的是，您在建置 Laravel 應用程式時所撰寫的許多類別，都會透過容器自動取得其相依性，包括[控制器](/docs/{{version}}/controllers)、[事件監聽器](/docs/{{version}}/events)、[中介層](/docs/{{version}}/middleware)等。此外，您也可以在[佇列任務](/docs/{{version}}/queues)的 `handle` 方法中型別提示相依性。一旦您體驗過自動且零設定依賴注入的威力，就會覺得沒有它便無法開發。

<a name="when-to-use-the-container"></a>
### 何時使用容器

拜零設定解析所賜，您通常可以在路由、控制器、事件監聽器和其他地方型別提示相依性，而完全不需要手動與容器互動。例如，您可以在路由定義中型別提示 `Illuminate\Http\Request` 物件，以便輕鬆存取目前的請求。儘管我們撰寫這段程式碼時從未需要與容器互動，但它正在幕後管理這些相依性的注入：

```php
use Illuminate\Http\Request;

Route::get('/', function (Request $request) {
    // ...
});
```

在許多情況下，拜自動依賴注入與[門面](/docs/{{version}}/facades)所賜，您可以建置 Laravel 應用程式，而**完全不需要**從容器手動繫結或解析任何項目。**那麼，您究竟會在什麼時候手動與容器互動呢？** 讓我們來檢視兩種情況。

首先，如果您撰寫了一個實作介面的類別，並希望在路由或類別建構函式中型別提示該介面，就必須[告訴容器如何解析該介面](#binding-interfaces-to-implementations)。其次，如果您正在[撰寫 Laravel 套件](/docs/{{version}}/packages)，並打算與其他 Laravel 開發人員分享，您可能需要將套件的服務繫結到容器中。

<a name="binding"></a>
## 繫結

<a name="binding-basics"></a>
### 繫結基礎

<a name="simple-bindings"></a>
#### 簡單繫結

您幾乎所有的服務容器繫結都會在[服務提供者](/docs/{{version}}/providers)內註冊，因此這些範例大多會示範在該情境下使用容器。

在服務提供者內部，您隨時可以透過 `$this->app` 屬性存取容器。我們可以使用 `bind` 方法註冊繫結，傳入想註冊的類別或介面名稱，以及一個會傳回該類別執行個體的閉包：

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

請注意，我們會將容器本身作為解析器的引數接收。接著我們就可以使用該容器來解析正在建置之物件的子相依性。

如前所述，您通常會在服務提供者內與容器互動；不過，如果想在服務提供者之外與容器互動，可以透過 `App` [門面](/docs/{{version}}/facades)來進行：

```php
use App\Services\Transistor;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\App;

App::bind(Transistor::class, function (Application $app) {
    // ...
});
```

您可以使用 `bindIf` 方法，僅在指定的型別尚未註冊繫結時，才註冊容器繫結：

```php
$this->app->bindIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

為了方便起見，您可以省略以個別引數提供想註冊的類別或介面名稱，改讓 Laravel 從您提供給 `bind` 方法之閉包的傳回型別推斷型別：

```php
App::bind(function (Application $app): Transistor {
    return new Transistor($app->make(PodcastParser::class));
});
```

> [!NOTE]
> 如果類別不相依於任何介面，就不需要將它們繫結到容器中。容器不需要被告知如何建置這些物件，因為它可以使用反射自動解析這些物件。

<a name="binding-a-singleton"></a>
#### 繫結單例

`singleton` 方法會將類別或介面繫結到容器，使其只會解析一次。一旦單例繫結被解析，後續對容器的呼叫都會傳回相同的物件執行個體：

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->singleton(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

您可以使用 `singletonIf` 方法，僅在指定的型別尚未註冊繫結時，才註冊單例容器繫結：

```php
$this->app->singletonIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

<a name="singleton-attribute"></a>
#### 單例屬性

或者，您可以使用 `#[Singleton]` 屬性標記介面或類別，向容器指出它只應解析一次：

```php
<?php

namespace App\Services;

use Illuminate\Container\Attributes\Singleton;

#[Singleton]
class Transistor
{
    // ...
}
```

<a name="binding-scoped"></a>
#### 繫結限定範圍的單例

`scoped` 方法會將類別或介面繫結到容器，使其在給定的 Laravel 請求／任務生命週期中僅解析一次。雖然此方法與 `singleton` 方法類似，但使用 `scoped` 方法註冊的執行個體，會在 Laravel 應用程式啟動新的「生命週期」時被清除，例如當 [Laravel Octane](/docs/{{version}}/octane) 工作者處理新請求，或 Laravel [佇列工作者](/docs/{{version}}/queues)處理新任務時：

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->scoped(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

您可以使用 `scopedIf` 方法，僅在指定的型別尚未註冊繫結時，才註冊限定範圍的容器繫結：

```php
$this->app->scopedIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

<a name="scoped-attribute"></a>
#### 限定範圍屬性

或者，您可以使用 `#[Scoped]` 屬性標記介面或類別，向容器指出它應在給定的 Laravel 請求／任務生命週期中只解析一次：

```php
<?php

namespace App\Services;

use Illuminate\Container\Attributes\Scoped;

#[Scoped]
class Transistor
{
    // ...
}
```

<a name="binding-instances"></a>
#### 繫結執行個體

您也可以使用 `instance` 方法，將現有的物件執行個體繫結到容器中。後續對容器的呼叫一律會傳回指定的執行個體：

```php
use App\Services\Transistor;
use App\Services\PodcastParser;

$service = new Transistor(new PodcastParser);

$this->app->instance(Transistor::class, $service);
```

<a name="binding-interfaces-to-implementations"></a>
### 將介面繫結至實作

服務容器一項非常強大的功能，就是能將介面繫結到指定的實作。例如，假設我們有一個 `EventPusher` 介面與一個 `RedisEventPusher` 實作。一旦我們完成此介面的 `RedisEventPusher` 實作，就可以像這樣向服務容器註冊它：

```php
use App\Contracts\EventPusher;
use App\Services\RedisEventPusher;

$this->app->bind(EventPusher::class, RedisEventPusher::class);
```

這個陳述式會告訴容器，當類別需要 `EventPusher` 的實作時，應該注入 `RedisEventPusher`。現在，我們可以在由容器解析之類別的建構函式中型別提示 `EventPusher` 介面。請記住，Laravel 應用程式中的控制器、事件監聽器、中介層以及各種其他類型的類別，一律都是使用容器解析的：

```php
use App\Contracts\EventPusher;

/**
 * Create a new class instance.
 */
public function __construct(
    protected EventPusher $pusher,
) {}
```

<a name="bind-attribute"></a>
#### Bind 屬性

Laravel 也提供 `Bind` 屬性以方便使用。您可以將此屬性套用到任何介面，告訴 Laravel 每當該介面被請求時，應自動注入哪一個實作。使用 `Bind` 屬性時，不需要在應用程式的服務提供者中進行任何額外的服務註冊。

此外，介面上可以放置多個 `Bind` 屬性，以便為指定的一組環境設定應注入的不同實作：

```php
<?php

namespace App\Contracts;

use App\Services\FakeEventPusher;
use App\Services\RedisEventPusher;
use Illuminate\Container\Attributes\Bind;

#[Bind(RedisEventPusher::class)]
#[Bind(FakeEventPusher::class, environments: ['local', 'testing'])]
interface EventPusher
{
    // ...
}
```

此外，也可以套用 [Singleton](#singleton-attribute) 與 [Scoped](#scoped-attribute) 屬性，指出容器繫結應該只解析一次，還是每個請求／任務生命週期解析一次：

```php
use App\Services\RedisEventPusher;
use Illuminate\Container\Attributes\Bind;
use Illuminate\Container\Attributes\Singleton;

#[Bind(RedisEventPusher::class)]
#[Singleton]
interface EventPusher
{
    // ...
}
```

對於相依於任意條件的繫結，您可以使用 `BindWhen` 屬性。該閉包可以接收容器，並在應該套用該繫結時傳回 `true`。`Bind` 與 `BindWhen` 屬性會依其宣告的順序進行評估：

```php
use App\Services\BetaEventPusher;
use Illuminate\Container\Attributes\BindWhen;
use Laravel\Pennant\Feature;

#[BindWhen(BetaEventPusher::class, static fn () => Feature::active('beta-events'))]
interface EventPusher
{
    // ...
}
```

> [!NOTE]
> `BindWhen` 屬性需要 PHP 8.5 或更高版本。

<a name="contextual-binding"></a>
### 情境繫結

有時您可能會有兩個類別使用相同的介面，但希望將不同的實作注入各自的類別。例如，兩個控制器可能相依於 `Illuminate\Contracts\Filesystem\Filesystem` [契約](/docs/{{version}}/contracts)的不同實作。Laravel 提供了一個簡單、流暢的介面來定義此行為：

```php
use App\Http\Controllers\PhotoController;
use App\Http\Controllers\UploadController;
use App\Http\Controllers\VideoController;
use Illuminate\Contracts\Filesystem\Filesystem;
use Illuminate\Support\Facades\Storage;

$this->app->when(PhotoController::class)
    ->needs(Filesystem::class)
    ->give(function () {
        return Storage::disk('local');
    });

$this->app->when([VideoController::class, UploadController::class])
    ->needs(Filesystem::class)
    ->give(function () {
        return Storage::disk('s3');
    });
```

<a name="contextual-attributes"></a>
### 情境屬性

由於情境繫結常用來注入驅動程式或設定值的實作，Laravel 提供了多種情境繫結屬性，讓您不必在服務提供者中手動定義情境繫結，就能注入這些類型的值。

例如，`Storage` 屬性可用來注入特定的[儲存磁碟](/docs/{{version}}/filesystem)：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Container\Attributes\Storage;
use Illuminate\Contracts\Filesystem\Filesystem;

class PhotoController extends Controller
{
    public function __construct(
        #[Storage('local')] protected Filesystem $filesystem
    ) {
        // ...
    }
}
```

除了 `Storage` 屬性之外，Laravel 還提供 `Auth`、`Cache`、`Config`、`Context`、`DB`、`Give`、`Log`、`RequestAttribute`、`RouteParameter` 與 [Tag](#tagging) 屬性：

```php
<?php

namespace App\Http\Controllers;

use App\Contracts\UserRepository;
use App\Models\Organization;
use App\Models\Photo;
use App\Repositories\DatabaseRepository;
use Illuminate\Container\Attributes\Auth;
use Illuminate\Container\Attributes\Cache;
use Illuminate\Container\Attributes\Config;
use Illuminate\Container\Attributes\Context;
use Illuminate\Container\Attributes\DB;
use Illuminate\Container\Attributes\Give;
use Illuminate\Container\Attributes\Log;
use Illuminate\Container\Attributes\RequestAttribute;
use Illuminate\Container\Attributes\RouteParameter;
use Illuminate\Container\Attributes\Tag;
use Illuminate\Contracts\Auth\Guard;
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Database\Connection;
use Psr\Log\LoggerInterface;

class PhotoController extends Controller
{
    public function __construct(
        #[Auth('web')] protected Guard $auth,
        #[Cache('redis')] protected Repository $cache,
        #[Config('app.timezone')] protected string $timezone,
        #[Context('uuid')] protected string $uuid,
        #[Context('ulid', hidden: true)] protected string $ulid,
        #[DB('mysql')] protected Connection $connection,
        #[Give(DatabaseRepository::class)] protected UserRepository $users,
        #[Log('daily')] protected LoggerInterface $log,
        #[RequestAttribute('organization')] protected Organization $organization,
        #[RouteParameter] protected Photo $photo,
        #[Tag('reports')] protected iterable $reports,
    ) {
        // ...
    }
}
```

`RouteParameter` 屬性會解析與變數名稱相符的路由參數。如有需要，您可以明確指定路由參數名稱：`#[RouteParameter('photo')]`。

`RequestAttribute` 屬性會解析目前請求的[屬性袋](https://symfony.com/doc/current/components/http_foundation.html#accessing-request-data)中，儲存在指定索引鍵下的值：`#[RequestAttribute('organization')]`。

此外，Laravel 提供 `CurrentUser` 屬性，用於將目前通過身分驗證的使用者注入指定的路由或類別：

```php
use App\Models\User;
use Illuminate\Container\Attributes\CurrentUser;

Route::get('/user', function (#[CurrentUser] User $user) {
    return $user;
})->middleware('auth');
```

<a name="defining-custom-attributes"></a>
#### 定義自訂屬性

您可以實作 `Illuminate\Contracts\Container\ContextualAttribute` 契約，建立自己的情境屬性。容器會呼叫您屬性的 `resolve` 方法，該方法應解析出要注入使用該屬性之類別的值。在下列範例中，我們會重新實作 Laravel 內建的 `Config` 屬性：

```php
<?php

namespace App\Attributes;

use Attribute;
use Illuminate\Contracts\Container\Container;
use Illuminate\Contracts\Container\ContextualAttribute;
use ReflectionParameter;

#[Attribute(Attribute::TARGET_PARAMETER)]
class Config implements ContextualAttribute
{
    /**
     * Create a new attribute instance.
     */
    public function __construct(public string $key, public mixed $default = null)
    {
    }

    /**
     * Resolve the configuration value.
     *
     * @param  self  $attribute
     * @param  \Illuminate\Contracts\Container\Container  $container
     * @param  \ReflectionParameter  $parameter
     * @return mixed
     */
    public static function resolve(self $attribute, Container $container, ReflectionParameter $parameter)
    {
        return $container->make('config')->get($attribute->key, $attribute->default);
    }
}
```

<a name="binding-primitives"></a>
### 繫結基本項目

有時您可能會有個類別接收了一些注入的類別，但同時也需要一個注入的基本項目值，例如整數。您可以輕鬆使用情境繫結來注入類別所需的任何值：

```php
use App\Http\Controllers\UserController;

$this->app->when(UserController::class)
    ->needs('$variableName')
    ->give($value);
```

有時類別可能會相依於一組[已標記](#tagging)的執行個體陣列。使用 `giveTagged` 方法，您可以輕鬆注入具有該標籤的所有容器繫結：

```php
$this->app->when(ReportAggregator::class)
    ->needs('$reports')
    ->giveTagged('reports');
```

如果您需要從應用程式的其中一個設定檔注入值，可以使用 `giveConfig` 方法：

```php
$this->app->when(ReportAggregator::class)
    ->needs('$timezone')
    ->giveConfig('app.timezone');
```

<a name="binding-typed-variadics"></a>
### 繫結具型別的可變參數

有時，您可能會有個類別透過可變參數建構函式引數，接收一組具型別的物件：

```php
<?php

use App\Models\Filter;
use App\Services\Logger;

class Firewall
{
    /**
     * The filter instances.
     *
     * @var array
     */
    protected $filters;

    /**
     * Create a new class instance.
     */
    public function __construct(
        protected Logger $logger,
        Filter ...$filters,
    ) {
        $this->filters = $filters;
    }
}
```

使用情境繫結，您可以提供一個會傳回已解析 `Filter` 執行個體陣列的閉包給 `give` 方法，來解析此相依性：

```php
$this->app->when(Firewall::class)
    ->needs(Filter::class)
    ->give(function (Application $app) {
          return [
              $app->make(NullFilter::class),
              $app->make(ProfanityFilter::class),
              $app->make(TooLongFilter::class),
          ];
    });
```

為了方便起見，您也可以只提供一組類別名稱陣列，讓容器在 `Firewall` 需要 `Filter` 執行個體時進行解析：

```php
$this->app->when(Firewall::class)
    ->needs(Filter::class)
    ->give([
        NullFilter::class,
        ProfanityFilter::class,
        TooLongFilter::class,
    ]);
```

<a name="variadic-tag-dependencies"></a>
#### 可變參數標籤相依性

有時類別可能有一個以指定類別作為型別提示的可變參數相依性（`Report ...$reports`）。使用 `needs` 與 `giveTagged` 方法，您可以輕鬆為指定的相依性注入具有該[標籤](#tagging)的所有容器繫結：

```php
$this->app->when(ReportAggregator::class)
    ->needs(Report::class)
    ->giveTagged('reports');
```

<a name="tagging"></a>
### 標籤

有時，您可能需要解析屬於某個「分類」的全部繫結。例如，也許您正在建置一個報表分析器，它會接收由許多不同 `Report` 介面實作組成的陣列。註冊 `Report` 實作之後，您可以使用 `tag` 方法為它們指派標籤：

```php
$this->app->bind(CpuReport::class, function () {
    // ...
});

$this->app->bind(MemoryReport::class, function () {
    // ...
});

$this->app->tag([CpuReport::class, MemoryReport::class], 'reports');
```

服務標記完成後，您就可以透過容器的 `tagged` 方法輕鬆解析它們全部：

```php
$this->app->bind(ReportAnalyzer::class, function (Application $app) {
    return new ReportAnalyzer($app->tagged('reports'));
});
```

<a name="extending-bindings"></a>
### 擴充繫結

`extend` 方法允許修改已解析的服務。例如，當服務被解析時，您可以執行額外的程式碼來裝飾或設定該服務。`extend` 方法接受兩個引數：您要擴充的服務類別，以及一個應傳回修改後服務的閉包。該閉包會收到正在解析的服務與容器執行個體：

```php
$this->app->extend(Service::class, function (Service $service, Application $app) {
    return new DecoratedService($service);
});
```

<a name="resolving"></a>
## 解析

<a name="the-make-method"></a>
### `make` 方法

您可以使用 `make` 方法從容器解析類別執行個體。`make` 方法接受您想解析的類別或介面名稱：

```php
use App\Services\Transistor;

$transistor = $this->app->make(Transistor::class);
```

如果類別的某些相依性是容器無法解析的，您可以將它們以關聯式陣列傳入 `makeWith` 方法來注入。例如，我們可以手動傳入 `Transistor` 服務所需的 `$id` 建構函式引數：

```php
use App\Services\Transistor;

$transistor = $this->app->makeWith(Transistor::class, ['id' => 1]);
```

`bound` 方法可用來判斷類別或介面是否已在容器中明確繫結：

```php
if ($this->app->bound(Transistor::class)) {
    // ...
}
```

如果您在服務提供者之外，程式碼所在位置無法存取 `$app` 變數，您可以使用 `App` [門面](/docs/{{version}}/facades)或 `app` [輔助函式](/docs/{{version}}/helpers#method-app)，從容器解析類別執行個體：

```php
use App\Services\Transistor;
use Illuminate\Support\Facades\App;

$transistor = App::make(Transistor::class);

$transistor = app(Transistor::class);
```

如果您希望將 Laravel 容器執行個體本身注入到由容器解析的類別中，可以在類別的建構函式上型別提示 `Illuminate\Container\Container` 類別：

```php
use Illuminate\Container\Container;

/**
 * Create a new class instance.
 */
public function __construct(
    protected Container $container,
) {}
```

<a name="automatic-injection"></a>
### 自動注入

或者，更重要的是，您可以在由容器解析之類別的建構函式中型別提示相依性，包括[控制器](/docs/{{version}}/controllers)、[事件監聽器](/docs/{{version}}/events)、[中介層](/docs/{{version}}/middleware)等。此外，您也可以在[佇列任務](/docs/{{version}}/queues)的 `handle` 方法中型別提示相依性。實際上，這就是大多數物件應由容器解析的方式。

例如，您可以在控制器的建構函式中型別提示應用程式定義的服務。該服務會自動解析並注入類別中：

```php
<?php

namespace App\Http\Controllers;

use App\Services\AppleMusic;

class PodcastController extends Controller
{
    /**
     * Create a new controller instance.
     */
    public function __construct(
        protected AppleMusic $apple,
    ) {}

    /**
     * Show information about the given podcast.
     */
    public function show(string $id): Podcast
    {
        return $this->apple->findPodcast($id);
    }
}
```

<a name="method-invocation-and-injection"></a>
## 方法叫用與注入

有時您可能希望叫用物件執行個體上的方法，同時讓容器自動注入該方法的相依性。例如，給定下列類別：

```php
<?php

namespace App;

use App\Services\AppleMusic;

class PodcastStats
{
    /**
     * Generate a new podcast stats report.
     */
    public function generate(AppleMusic $apple): array
    {
        return [
            // ...
        ];
    }
}
```

您可以像這樣透過容器叫用 `generate` 方法：

```php
use App\PodcastStats;
use Illuminate\Support\Facades\App;

$stats = App::call([new PodcastStats, 'generate']);
```

`call` 方法接受任何 PHP 可呼叫物件。容器的 `call` 方法甚至可以用來叫用閉包，並自動注入其相依性：

```php
use App\Services\AppleMusic;
use Illuminate\Support\Facades\App;

$result = App::call(function (AppleMusic $apple) {
    // ...
});
```

<a name="container-events"></a>
## 容器事件

服務容器每次解析物件時都會觸發事件。您可以使用 `resolving` 方法監聽此事件：

```php
use App\Services\Transistor;
use Illuminate\Contracts\Foundation\Application;

$this->app->resolving(Transistor::class, function (Transistor $transistor, Application $app) {
    // Called when container resolves objects of type "Transistor"...
});

$this->app->resolving(function (mixed $object, Application $app) {
    // Called when container resolves object of any type...
});
```

如您所見，正在解析的物件會傳遞給回呼，讓您可以在物件被交給其取用者之前，於該物件上設定任何額外的屬性。

<a name="rebinding"></a>
### 重新繫結

`rebinding` 方法可讓您監聽服務何時重新繫結到容器，也就是在初始繫結之後再次註冊或覆寫該服務。當您需要在每次更新特定繫結時更新相依性或修改行為，這會很實用：

```php
use App\Contracts\PodcastPublisher;
use App\Services\SpotifyPublisher;
use App\Services\TransistorPublisher;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(PodcastPublisher::class, SpotifyPublisher::class);

$this->app->rebinding(
    PodcastPublisher::class,
    function (Application $app, PodcastPublisher $newInstance) {
        //
    },
);

// New binding will trigger rebinding closure...
$this->app->bind(PodcastPublisher::class, TransistorPublisher::class);
```

<a name="psr-11"></a>
## PSR-11

Laravel 的服務容器實作了 [PSR-11](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-11-container.md) 介面。因此，您可以型別提示 PSR-11 容器介面，以取得 Laravel 容器的執行個體：

```php
use App\Services\Transistor;
use Psr\Container\ContainerInterface;

Route::get('/', function (ContainerInterface $container) {
    $service = $container->get(Transistor::class);

    // ...
});
```

如果指定的識別碼無法解析，就會擲出例外。如果該識別碼從未繫結，例外將是 `Psr\Container\NotFoundExceptionInterface` 的執行個體。如果該識別碼已繫結但無法解析，則會擲出 `Psr\Container\ContainerExceptionInterface` 的執行個體。
