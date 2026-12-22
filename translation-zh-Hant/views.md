# 視圖

- [簡介](#introduction)
    - [以 React / Svelte / Vue 撰寫視圖](#writing-views-in-react-svelte-or-vue)
- [建立與渲染視圖](#creating-and-rendering-views)
    - [巢狀視圖目錄](#nested-view-directories)
    - [建立第一個可用的視圖](#creating-the-first-available-view)
    - [判斷視圖是否存在](#determining-if-a-view-exists)
- [傳遞資料給視圖](#passing-data-to-views)
    - [與所有視圖共用資料](#sharing-data-with-all-views)
- [視圖合成器](#view-composers)
    - [視圖建立者](#view-creators)
- [最佳化視圖](#optimizing-views)

<a name="introduction"></a>
## 簡介

當然，直接從路由與控制器傳回整個 HTML 文件字串並不切實際。所幸，視圖提供了一個方便的方式，能將我們所有的 HTML 放置在個別的檔案中。

視圖會將您的控制器／應用程式邏輯與呈現邏輯分開，並儲存在 `resources/views` 目錄中。使用 Laravel 時，視圖範本通常是以 [Blade 範本語言](/docs/{{version}}/blade) 撰寫。一個簡單的視圖可能看起來像這樣：

```blade
<!-- View stored in resources/views/greeting.blade.php -->

<html>
    <body>
        <h1>Hello, {{ $name }}</h1>
    </body>
</html>
```

由於此視圖儲存在 `resources/views/greeting.blade.php`，我們可以使用全域 `view` 輔助函式將它傳回，如下所示：

```php
Route::get('/', function () {
    return view('greeting', ['name' => 'James']);
});
```

> [!NOTE]
> 想進一步瞭解如何撰寫 Blade 範本嗎？請查看完整的 [Blade 說明文件](/docs/{{version}}/blade) 以開始使用。

<a name="writing-views-in-react-svelte-or-vue"></a>
### 以 React / Svelte / Vue 撰寫視圖

許多開發者已開始偏好使用 React、Svelte 或 Vue 來撰寫範本，而不是透過 Blade 以 PHP 撰寫前端範本。拜 [Inertia](https://inertiajs.com/) 之賜，Laravel 讓這件事變得毫不費力；Inertia 是一個函式庫，能輕鬆地將您的 React / Svelte / Vue 前端與 Laravel 後端串接起來，而不需要面對建置 SPA 時常見的複雜性。

我們的 [React、Svelte 與 Vue 應用程式入門套件](/docs/{{version}}/starter-kits) 為您的下一個由 Inertia 驅動的 Laravel 應用程式提供了絕佳的起點。

<a name="creating-and-rendering-views"></a>
## 建立與渲染視圖

您可以將副檔名為 `.blade.php` 的檔案放置在應用程式的 `resources/views` 目錄中，或使用 `make:view` Artisan 指令來建立視圖：

```shell
php artisan make:view greeting
```

`.blade.php` 副檔名會告知框架該檔案包含一個 [Blade 範本](/docs/{{version}}/blade)。Blade 範本包含 HTML 以及 Blade 指令，讓您能輕鬆輸出值、建立「if」陳述式、迭代資料，以及更多功能。

建立視圖之後，您可以使用全域 `view` 輔助函式，從應用程式的路由或控制器傳回該視圖：

```php
Route::get('/', function () {
    return view('greeting', ['name' => 'James']);
});
```

視圖也可以使用 `View` 門面傳回：

```php
use Illuminate\Support\Facades\View;

return View::make('greeting', ['name' => 'James']);
```

如您所見，傳遞給 `view` 輔助函式的第一個引數對應於 `resources/views` 目錄中的視圖檔案名稱。第二個引數是應該提供給視圖使用的資料陣列。在此情況下，我們傳遞 `name` 變數，並在視圖中使用 [Blade 語法](/docs/{{version}}/blade) 來顯示它。

<a name="nested-view-directories"></a>
### 巢狀視圖目錄

視圖也可以巢狀放置在 `resources/views` 目錄的子目錄中。可以使用「點」記法來參照巢狀視圖。例如，如果您的視圖儲存在 `resources/views/admin/profile.blade.php`，您可以從應用程式的路由／控制器將它傳回，如下所示：

```php
return view('admin.profile', $data);
```

> [!WARNING]
> 視圖目錄名稱不應包含 `.` 字元。

<a name="creating-the-first-available-view"></a>
### 建立第一個可用的視圖

使用 `View` 門面的 `first` 方法，您可以建立給定視圖陣列中第一個存在的視圖。如果您的應用程式或套件允許自訂或覆寫視圖，這可能會很有用：

```php
use Illuminate\Support\Facades\View;

return View::first(['custom.admin', 'admin'], $data);
```

<a name="determining-if-a-view-exists"></a>
### 判斷視圖是否存在

如果您需要判斷視圖是否存在，可以使用 `View` 門面。如果視圖存在，`exists` 方法會傳回 `true`：

```php
use Illuminate\Support\Facades\View;

if (View::exists('admin.profile')) {
    // ...
}
```

<a name="passing-data-to-views"></a>
## 傳遞資料給視圖

如您在先前的範例中所見，您可以傳遞資料陣列給視圖，使該資料可供視圖使用：

```php
return view('greetings', ['name' => 'Victoria']);
```

以這種方式傳遞資訊時，資料應該是包含鍵／值對的陣列。將資料提供給視圖之後，您就可以在視圖中使用資料的鍵來存取每個值，例如 `<?php echo $name; ?>`。

除了傳遞完整的資料陣列給 `view` 輔助函式之外，您也可以使用 `with` 方法將個別資料加入視圖。`with` 方法會傳回視圖物件的執行個體，以便您在傳回視圖之前繼續串接方法：

```php
return view('greeting')
    ->with('name', 'Victoria')
    ->with('occupation', 'Astronaut');
```

<a name="sharing-data-with-all-views"></a>
### 與所有視圖共用資料

有時，您可能需要與應用程式所渲染的所有視圖共用資料。您可以使用 `View` 門面的 `share` 方法來達成。通常，您應該將對 `share` 方法的呼叫放在服務提供者的 `boot` 方法中。您可以自由將它們加入 `App\Providers\AppServiceProvider` 類別，或產生個別的服務提供者來存放它們：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\View;
use Illuminate\Support\ServiceProvider;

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
        View::share('key', 'value');
    }
}
```

<a name="view-composers"></a>
## 視圖合成器

視圖合成器是當視圖被渲染時所呼叫的回呼或類別方法。如果您有資料希望每次渲染該視圖時都繫結到視圖，視圖合成器可以協助您將該邏輯組織在單一位置。如果同一個視圖會在您的應用程式中由多個路由或控制器傳回，且總是需要某筆特定資料，視圖合成器可能會特別有用。

通常，視圖合成器會註冊在應用程式的其中一個[服務提供者](/docs/{{version}}/providers)中。在此範例中，我們假設 `App\Providers\AppServiceProvider` 會存放此邏輯。

我們將使用 `View` 門面的 `composer` 方法來註冊視圖合成器。Laravel 並未包含類別式視圖合成器的預設目錄，因此您可以隨心所欲地組織它們。例如，您可以建立一個 `app/View/Composers` 目錄來存放應用程式的所有視圖合成器：

```php
<?php

namespace App\Providers;

use App\View\Composers\ProfileComposer;
use Illuminate\Support\Facades;
use Illuminate\Support\ServiceProvider;
use Illuminate\View\View;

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
        // Using class-based composers...
        Facades\View::composer('profile', ProfileComposer::class);

        // Using closure-based composers...
        Facades\View::composer('welcome', function (View $view) {
            // ...
        });

        Facades\View::composer('dashboard', function (View $view) {
            // ...
        });
    }
}
```

現在我們已經註冊了合成器，每次渲染 `profile` 視圖時，都會執行 `App\View\Composers\ProfileComposer` 類別的 `compose` 方法。讓我們看看合成器類別的範例：

```php
<?php

namespace App\View\Composers;

use App\Repositories\UserRepository;
use Illuminate\View\View;

class ProfileComposer
{
    /**
     * Create a new profile composer.
     */
    public function __construct(
        protected UserRepository $users,
    ) {}

    /**
     * Bind data to the view.
     */
    public function compose(View $view): void
    {
        $view->with('count', $this->users->count());
    }
}
```

如您所見，所有視圖合成器都是透過[服務容器](/docs/{{version}}/container)解析的，因此您可以在合成器的建構函式中，對所需的任何相依性進行型別提示。

<a name="attaching-a-composer-to-multiple-views"></a>
#### 將合成器附加到多個視圖

您可以將視圖陣列作為第一個引數傳遞給 `composer` 方法，一次將視圖合成器附加到多個視圖：

```php
use App\Views\Composers\MultiComposer;
use Illuminate\Support\Facades\View;

View::composer(
    ['profile', 'dashboard'],
    MultiComposer::class
);
```

`composer` 方法也接受 `*` 字元作為萬用字元，讓您可以將合成器附加到所有視圖：

```php
use Illuminate\Support\Facades;
use Illuminate\View\View;

Facades\View::composer('*', function (View $view) {
    // ...
});
```

<a name="view-creators"></a>
### 視圖建立者

視圖「建立者」與視圖合成器非常相似；不過，它們是在視圖具現化之後立即執行，而不是等到視圖即將渲染時才執行。若要註冊視圖建立者，請使用 `creator` 方法：

```php
use App\View\Creators\ProfileCreator;
use Illuminate\Support\Facades\View;

View::creator('profile', ProfileCreator::class);
```

<a name="optimizing-views"></a>
## 最佳化視圖

預設情況下，Blade 範本視圖會視需要編譯。當執行會渲染視圖的請求時，Laravel 會判斷視圖的編譯版本是否存在。如果檔案存在，Laravel 接著會判斷未編譯視圖的修改時間是否晚於已編譯視圖。如果編譯後的視圖不存在，或未編譯的視圖已被修改，Laravel 就會重新編譯該視圖。

在請求期間編譯視圖可能會對效能造成輕微的負面影響，因此 Laravel 提供了 `view:cache` Artisan 指令，用來預先編譯應用程式所使用的所有視圖。為了提升效能，您可能會希望在部署流程中執行此指令：

```shell
php artisan view:cache
```

您可以使用 `view:clear` 指令來清除視圖快取：

```shell
php artisan view:clear
```
