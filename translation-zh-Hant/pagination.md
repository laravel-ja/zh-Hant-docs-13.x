# 資料庫：分頁

- [簡介](#introduction)
- [基本用法](#basic-usage)
    - [為查詢建構器結果分頁](#paginating-query-builder-results)
    - [為 Eloquent 結果分頁](#paginating-eloquent-results)
    - [游標分頁](#cursor-pagination)
    - [手動建立分頁器](#manually-creating-a-paginator)
    - [自訂分頁 URL](#customizing-pagination-urls)
- [顯示分頁結果](#displaying-pagination-results)
    - [調整分頁連結視窗](#adjusting-the-pagination-link-window)
    - [將結果轉換為 JSON](#converting-results-to-json)
- [自訂分頁視圖](#customizing-the-pagination-view)
    - [使用 Bootstrap](#using-bootstrap)
- [分頁器與 LengthAwarePaginator 執行個體方法](#paginator-instance-methods)
- [游標分頁器執行個體方法](#cursor-paginator-instance-methods)

<a name="introduction"></a>
## 簡介

在其他框架中，分頁可能會非常痛苦。我們希望 Laravel 的分頁方式能讓您耳目一新。Laravel 的分頁器與[查詢建構器](/docs/{{version}}/queries)及 [Eloquent ORM](/docs/{{version}}/eloquent) 整合，無需任何設定即可提供方便且易於使用的資料庫記錄分頁功能。

預設情況下，分頁器產生的 HTML 與 [Tailwind CSS 框架](https://tailwindcss.com/) 相容；然而，也提供 Bootstrap 分頁支援。

<a name="tailwind"></a>
#### Tailwind

如果您在 Tailwind 4.x 中使用 Laravel 預設的 Tailwind 分頁視圖，您應用程式的 `resources/css/app.css` 檔案已經正確設定為對 Laravel 的分頁視圖使用 `@source`：

```css
@import 'tailwindcss';

@source '../../vendor/laravel/framework/src/Illuminate/Pagination/resources/views/*.blade.php';
```

<a name="basic-usage"></a>
## 基本用法

<a name="paginating-query-builder-results"></a>
### 為查詢建構器結果分頁

有幾種方法可以為項目分頁。最簡單的方法是使用[查詢建構器](/docs/{{version}}/queries)或 [Eloquent 查詢](/docs/{{version}}/eloquent)上的 `paginate` 方法。`paginate` 方法會根據使用者目前檢視的頁面，自動處理查詢的「limit」與「offset」設定。預設情況下，會根據 HTTP 請求上的 `page` 查詢字串引數值來偵測目前頁面。Laravel 會自動偵測此值，也會自動將它插入分頁器產生的連結中。

在此範例中，傳遞給 `paginate` 方法的唯一引數是您希望「每頁」顯示的項目數量。在這個情況下，讓我們指定每頁顯示 `15` 個項目：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show all application users.
     */
    public function index(): View
    {
        return view('user.index', [
            'users' => DB::table('users')->paginate(15)
        ]);
    }
}
```

<a name="simple-pagination"></a>
#### 簡單分頁

`paginate` 方法會先計算查詢相符的記錄總數，再從資料庫擷取記錄。這麼做是為了讓分頁器知道總共有多少頁記錄。然而，如果您不打算在應用程式的 UI 中顯示總頁數，那麼記錄計數查詢就不必要了。

因此，如果您只需要在應用程式的 UI 中顯示簡單的「下一頁」與「上一頁」連結，您可以使用 `simplePaginate` 方法來執行單一且高效率的查詢：

```php
$users = DB::table('users')->simplePaginate(15);
```

<a name="paginating-eloquent-results"></a>
### 為 Eloquent 結果分頁

您也可以為 [Eloquent](/docs/{{version}}/eloquent) 查詢分頁。在此範例中，我們將為 `App\Models\User` 模型分頁，並指出我們計畫每頁顯示 15 筆記錄。如您所見，其語法幾乎與為查詢建構器結果分頁相同：

```php
use App\Models\User;

$users = User::paginate(15);
```

當然，您可以在對查詢設定其他條件約束（例如 `where` 子句）之後，再呼叫 `paginate` 方法：

```php
$users = User::where('votes', '>', 100)->paginate(15);
```

在為 Eloquent 模型分頁時，您也可以使用 `simplePaginate` 方法：

```php
$users = User::where('votes', '>', 100)->simplePaginate(15);
```

同樣地，您可以使用 `cursorPaginate` 方法來為 Eloquent 模型進行游標分頁：

```php
$users = User::where('votes', '>', 100)->cursorPaginate(15);
```

<a name="multiple-paginator-instances-per-page"></a>
#### 每頁多個分頁器執行個體

有時您可能需要在應用程式所渲染的單一畫面上，渲染兩個獨立的分頁器。然而，如果兩個分頁器執行個體都使用 `page` 查詢字串參數來儲存目前頁面，這兩個分頁器就會衝突。為了解決此衝突，您可以透過傳遞給 `paginate`、`simplePaginate` 與 `cursorPaginate` 方法的第三個引數，傳入您希望用來儲存分頁器目前頁面的查詢字串參數名稱：

```php
use App\Models\User;

$users = User::where('votes', '>', 100)->paginate(
    $perPage = 15, $columns = ['*'], $pageName = 'users'
);
```

<a name="cursor-pagination"></a>
### 游標分頁

`paginate` 與 `simplePaginate` 會使用 SQL「offset」子句建立查詢，而游標分頁則是建構「where」子句，比較查詢中所包含的已排序欄位值，在 Laravel 的所有分頁方法中提供最有效率的資料庫效能。這種分頁方法特別適合大型資料集與「無限」捲動的使用者介面。

以偏移為基礎的分頁會在分頁器產生的 URL 查詢字串中包含頁碼，相較之下，以游標為基礎的分頁會在查詢字串中放置「cursor」字串。游標是一個編碼字串，包含下一個分頁查詢應該開始分頁的位置以及應該分頁的方向：

```text
http://localhost/users?cursor=eyJpZCI6MTUsIl9wb2ludHNUb05leHRJdGVtcyI6dHJ1ZX0
```

您可以透過查詢建構器提供的 `cursorPaginate` 方法建立以游標為基礎的分頁器執行個體。此方法會傳回 `Illuminate\Pagination\CursorPaginator` 的執行個體：

```php
$users = DB::table('users')->orderBy('id')->cursorPaginate(15);
```

擷取游標分頁器執行個體之後，您可以像通常使用 `paginate` 與 `simplePaginate` 方法時那樣[顯示分頁結果](#displaying-pagination-results)。如需游標分頁器提供的執行個體方法詳細資訊，請參閱[游標分頁器執行個體方法說明文件](#cursor-paginator-instance-methods)。

> [!WARNING]
> 您的查詢必須包含「order by」子句，才能利用游標分頁。此外，查詢排序所依據的欄位必須屬於您正在分頁的資料表。

<a name="cursor-vs-offset-pagination"></a>
#### 游標分頁與偏移分頁的比較

為了說明偏移分頁與游標分頁之間的差異，讓我們來看一些 SQL 查詢範例。以下兩個查詢都會針對依 `id` 排序的 `users` 資料表顯示結果的「第二頁」：

```sql
# Offset Pagination...
select * from users order by id asc limit 15 offset 15;

# Cursor Pagination...
select * from users where id > 15 order by id asc limit 15;
```

相較於偏移分頁，游標分頁查詢提供以下優點：

- 對於大型資料集，如果「order by」欄位有索引，游標分頁會提供更好的效能。這是因為「offset」子句會掃描所有先前相符的資料。
- 對於頻繁寫入的資料集，如果使用者目前檢視的頁面最近新增或刪除了結果，偏移分頁可能會略過記錄或顯示重複的記錄。

然而，游標分頁有以下限制：

- 與 `simplePaginate` 一樣，游標分頁只能用來顯示「下一頁」與「上一頁」連結，不支援產生含頁碼的連結。
- 它要求排序必須基於至少一個唯一欄位，或多個欄位組成的唯一組合。不支援含有 `null` 值的欄位。
- 只有當「order by」子句中的查詢運算式已設定別名，且同時加入「select」子句時，才支援這些運算式。
- 不支援帶有參數的查詢運算式。

<a name="manually-creating-a-paginator"></a>
### 手動建立分頁器

有時您可能希望手動建立分頁執行個體，並傳入一個您已在記憶體中備妥的項目陣列。您可以根據需求，建立 `Illuminate\Pagination\Paginator`、`Illuminate\Pagination\LengthAwarePaginator` 或 `Illuminate\Pagination\CursorPaginator` 執行個體來完成。

`Paginator` 與 `CursorPaginator` 類別不需要知道結果集中的項目總數；然而，正因如此，這些類別沒有方法可以擷取最後一頁的索引。`LengthAwarePaginator` 接受與 `Paginator` 幾乎相同的引數；不過，它需要結果集中項目總數的計數。

換句話說，`Paginator` 對應查詢建構器上的 `simplePaginate` 方法，`CursorPaginator` 對應 `cursorPaginate` 方法，而 `LengthAwarePaginator` 對應 `paginate` 方法。

> [!WARNING]
> 手動建立分頁器執行個體時，您應該手動對傳遞給分頁器的結果陣列進行片段處理。如果您不確定該怎麼做，請查看 [array_slice](https://secure.php.net/manual/en/function.array-slice.php) PHP 函式。

<a name="customizing-pagination-urls"></a>
### 自訂分頁 URL

預設情況下，分頁器產生的連結會符合目前請求的 URI。然而，分頁器的 `withPath` 方法可讓您自訂分頁器產生連結時所使用的 URI。例如，如果您希望分頁器產生像 `http://example.com/admin/users?page=N` 這樣的連結，您應該將 `/admin/users` 傳遞給 `withPath` 方法：

```php
use App\Models\User;

Route::get('/users', function () {
    $users = User::paginate(15);

    $users->withPath('/admin/users');

    // ...
});
```

<a name="appending-query-string-values"></a>
#### 附加查詢字串值

您可以使用 `appends` 方法將值附加到分頁連結的查詢字串。例如，若要將 `sort=votes` 附加到每個分頁連結，您應該對 `appends` 進行以下呼叫：

```php
use App\Models\User;

Route::get('/users', function () {
    $users = User::paginate(15);

    $users->appends(['sort' => 'votes']);

    // ...
});
```

如果您想將目前請求的所有查詢字串值附加到分頁連結，可以使用 `withQueryString` 方法：

```php
$users = User::paginate(15)->withQueryString();
```

<a name="appending-hash-fragments"></a>
#### 附加雜湊片段

如果您需要在分頁器產生的 URL 附加「雜湊片段」，可以使用 `fragment` 方法。例如，若要將 `#users` 附加到每個分頁連結的結尾，您應該像這樣叫用 `fragment` 方法：

```php
$users = User::paginate(15)->fragment('users');
```

<a name="displaying-pagination-results"></a>
## 顯示分頁結果

呼叫 `paginate` 方法時，您會收到 `Illuminate\Pagination\LengthAwarePaginator` 的執行個體，而呼叫 `simplePaginate` 方法會傳回 `Illuminate\Pagination\Paginator` 的執行個體。最後，呼叫 `cursorPaginate` 方法會傳回 `Illuminate\Pagination\CursorPaginator` 的執行個體。

這些物件提供數個描述結果集的方法。除了這些輔助方法之外，分頁器執行個體也是迭代器，可以像陣列一樣迭代。因此，擷取結果之後，您可以使用 [Blade](/docs/{{version}}/blade) 顯示結果並渲染頁面連結：

```blade
<div class="container">
    @foreach ($users as $user)
        {{ $user->name }}
    @endforeach
</div>

{{ $users->links() }}
```

`links` 方法會渲染結果集中其餘頁面的連結。這些連結都已經包含正確的 `page` 查詢字串變數。請記住，`links` 方法產生的 HTML 與 [Tailwind CSS 框架](https://tailwindcss.com) 相容。

<a name="adjusting-the-pagination-link-window"></a>
### 調整分頁連結視窗

當分頁器顯示分頁連結時，會顯示目前頁碼，以及目前頁面前後各三頁的連結。使用 `onEachSide` 方法，您可以控制在分頁器所產生連結的中間滑動視窗中，目前頁面兩側各顯示多少個額外連結：

```blade
{{ $users->onEachSide(5)->links() }}
```

<a name="converting-results-to-json"></a>
### 將結果轉換為 JSON

Laravel 的分頁器類別實作了 `Illuminate\Contracts\Support\Jsonable` 介面契約，並公開 `toJson` 方法，因此將分頁結果轉換為 JSON 非常容易。您也可以透過從路由或控制器動作傳回分頁器執行個體，將它轉換為 JSON：

```php
use App\Models\User;

Route::get('/users', function () {
    return User::paginate();
});
```

分頁器產生的 JSON 會包含中繼資料，例如 `total`、`current_page`、`last_page` 等。結果記錄可透過 JSON 陣列中的 `data` 鍵取得。以下是從路由傳回分頁器執行個體所建立之 JSON 的範例：

```json
{
   "total": 50,
   "per_page": 15,
   "current_page": 1,
   "last_page": 4,
   "first_page_url": "http://laravel.app?page=1",
   "last_page_url": "http://laravel.app?page=4",
   "next_page_url": "http://laravel.app?page=2",
   "prev_page_url": null,
   "path": "http://laravel.app",
   "from": 1,
   "to": 15,
   "data":[
        {
            // Record...
        },
        {
            // Record...
        }
   ]
}
```

<a name="customizing-the-pagination-view"></a>
## 自訂分頁視圖

預設情況下，用來顯示分頁連結的視圖與 [Tailwind CSS](https://tailwindcss.com) 框架相容。然而，如果您不使用 Tailwind，您可以自由定義自己的視圖來渲染這些連結。在分頁器執行個體上呼叫 `links` 方法時，您可以將視圖名稱作為該方法的第一個引數傳入：

```blade
{{ $paginator->links('view.name') }}

<!-- Passing additional data to the view... -->
{{ $paginator->links('view.name', ['foo' => 'bar']) }}
```

然而，自訂分頁視圖最簡單的方式，是使用 `vendor:publish` 指令將它們匯出到您的 `resources/views/vendor` 目錄：

```shell
php artisan vendor:publish --tag=laravel-pagination
```

此指令會將視圖放在應用程式的 `resources/views/vendor/pagination` 目錄中。此目錄內的 `tailwind.blade.php` 檔案對應預設分頁視圖。您可以編輯此檔案來修改分頁 HTML。

如果您想指定不同的檔案作為預設分頁視圖，可以在 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中叫用分頁器的 `defaultView` 與 `defaultSimpleView` 方法：

```php
<?php

namespace App\Providers;

use Illuminate\Pagination\Paginator;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Paginator::defaultView('view-name');

        Paginator::defaultSimpleView('view-name');
    }
}
```

<a name="using-bootstrap"></a>
### 使用 Bootstrap

Laravel 包含使用 [Bootstrap CSS](https://getbootstrap.com/) 建置的分頁視圖。若要使用這些視圖而非預設的 Tailwind 視圖，您可以在 `App\Providers\AppServiceProvider` 類別的 `boot` 方法中呼叫分頁器的 `useBootstrapFour` 或 `useBootstrapFive` 方法：

```php
use Illuminate\Pagination\Paginator;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Paginator::useBootstrapFive();
    Paginator::useBootstrapFour();
}
```

<a name="paginator-instance-methods"></a>
## 分頁器 / LengthAwarePaginator 執行個體方法

每個分頁器執行個體都透過以下方法提供額外的分頁資訊：

<div class="overflow-auto">

| 方法                                    | 說明                                                                                                         |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `$paginator->count()`                   | 取得目前頁面的項目數量。                                                                                     |
| `$paginator->currentPage()`             | 取得目前頁碼。                                                                                               |
| `$paginator->firstItem()`               | 取得第一個項目在結果中的編號。                                                                             |
| `$paginator->getOptions()`              | 取得分頁器選項。                                                                                             |
| `$paginator->getUrlRange($start, $end)` | 建立一個範圍的分頁 URL。                                                                                     |
| `$paginator->hasPages()`                | 判斷是否有足夠的項目可以分成多頁。                                                                           |
| `$paginator->hasMorePages()`            | 判斷資料儲存中是否有更多項目。                                                                               |
| `$paginator->items()`                   | 取得目前頁面的項目。                                                                                         |
| `$paginator->lastItem()`                | 取得最後一個項目在結果中的編號。                                                                           |
| `$paginator->lastPage()`                | 取得最後可用頁面的頁碼。（使用 `simplePaginate` 時無法使用）。                                               |
| `$paginator->nextPageUrl()`             | 取得下一頁的 URL。                                                                                           |
| `$paginator->onFirstPage()`             | 判斷分頁器是否在第一頁。                                                                                     |
| `$paginator->onLastPage()`              | 判斷分頁器是否在最後一頁。                                                                                   |
| `$paginator->perPage()`                 | 每頁要顯示的項目數量。                                                                                       |
| `$paginator->previousPageUrl()`         | 取得上一頁的 URL。                                                                                           |
| `$paginator->total()`                   | 判斷資料儲存中相符項目的總數。（使用 `simplePaginate` 時無法使用）。                                         |
| `$paginator->url($page)`                | 取得指定頁碼的 URL。                                                                                         |
| `$paginator->getPageName()`             | 取得用來儲存頁面的查詢字串變數。                                                                             |
| `$paginator->setPageName($name)`        | 設定用來儲存頁面的查詢字串變數。                                                                             |
| `$paginator->through($callback)`        | 使用回呼轉換每個項目。                                                                                       |

</div>

<a name="cursor-paginator-instance-methods"></a>
## 游標分頁器執行個體方法

每個游標分頁器執行個體都透過以下方法提供額外的分頁資訊：

<div class="overflow-auto">

| 方法                            | 說明                                                              |
| ------------------------------- | ----------------------------------------------------------------- |
| `$paginator->count()`           | 取得目前頁面的項目數量。                                          |
| `$paginator->cursor()`          | 取得目前的游標執行個體。                                          |
| `$paginator->getOptions()`      | 取得分頁器選項。                                                  |
| `$paginator->hasPages()`        | 判斷是否有足夠的項目可以分成多頁。                                |
| `$paginator->hasMorePages()`    | 判斷資料儲存中是否有更多項目。                                    |
| `$paginator->getCursorName()`   | 取得用來儲存游標的查詢字串變數。                                  |
| `$paginator->items()`           | 取得目前頁面的項目。                                              |
| `$paginator->nextCursor()`      | 取得下一組項目的游標執行個體。                                    |
| `$paginator->nextPageUrl()`     | 取得下一頁的 URL。                                                |
| `$paginator->onFirstPage()`     | 判斷分頁器是否在第一頁。                                          |
| `$paginator->onLastPage()`      | 判斷分頁器是否在最後一頁。                                        |
| `$paginator->perPage()`         | 每頁要顯示的項目數量。                                            |
| `$paginator->previousCursor()`  | 取得上一組項目的游標執行個體。                                    |
| `$paginator->previousPageUrl()` | 取得上一頁的 URL。                                                |
| `$paginator->setCursorName()`   | 設定用來儲存游標的查詢字串變數。                                  |
| `$paginator->url($cursor)`      | 取得指定游標執行個體的 URL。                                      |

</div>
