# HTTP 工作階段

- [簡介](#introduction)
    - [設定](#configuration)
    - [驅動程式先決條件](#driver-prerequisites)
- [與工作階段互動](#interacting-with-the-session)
    - [擷取資料](#retrieving-data)
    - [儲存資料](#storing-data)
    - [閃存資料](#flash-data)
    - [刪除資料](#deleting-data)
    - [重新產生工作階段 ID](#regenerating-the-session-id)
- [工作階段快取](#session-cache)
- [工作階段封鎖](#session-blocking)
- [新增自訂工作階段驅動程式](#adding-custom-session-drivers)
    - [實作驅動程式](#implementing-the-driver)
    - [註冊驅動程式](#registering-the-driver)

<a name="introduction"></a>
## 簡介

由於 HTTP 驅動的應用程式是無狀態的，工作階段提供了一種方式，可在多個請求之間儲存關於使用者的資訊。該使用者資訊通常會放置在持久性存放區／後端中，以便後續的請求存取。

Laravel 內建多種工作階段後端，可透過具表達力且統一的 API 存取。其中也包含了對 [Memcached](https://memcached.org)、[Redis](https://redis.io) 與資料庫等熱門後端的支援。

<a name="configuration"></a>
### 設定

您應用程式的工作階段設定檔儲存在 `config/session.php`。請務必檢視此檔案中可用的選項。預設情況下，Laravel 設定為使用 `database` 工作階段驅動程式。

工作階段 `driver` 設定選項定義了每個請求的工作階段資料將儲存在何處。Laravel 包含多種驅動程式：

<div class="content-list" markdown="1">

- `file` - 工作階段儲存在 `storage/framework/sessions`。
- `cookie` - 工作階段儲存在安全且加密的 Cookie 中。
- `database` - 工作階段儲存在關聯式資料庫中。
- `memcached` / `redis` - 工作階段儲存在這些快速、以快取為基礎的存放區之一。
- `dynamodb` - 工作階段儲存在 AWS DynamoDB。
- `array` - 工作階段儲存在 PHP 陣列中，且不會被持久化保存。

</div>

> [!NOTE]
> array 驅動程式主要用於[測試](/docs/{{version}}/testing)期間，並且會防止儲存在工作階段中的資料被持久化保存。

<a name="driver-prerequisites"></a>
### 驅動程式先決條件

<a name="database"></a>
#### 資料庫

使用 `database` 工作階段驅動程式時，您需要確保有一個資料表可容納工作階段資料。通常，這已包含在 Laravel 預設的 `0001_01_01_000000_create_users_table.php` [資料庫遷移](/docs/{{version}}/migrations)中；然而，如果出於任何原因您沒有 `sessions` 資料表，您可以使用 `make:session-table` Artisan 指令來產生此遷移：

```shell
php artisan make:session-table

php artisan migrate
```

<a name="redis"></a>
#### Redis

在 Laravel 中使用 Redis 工作階段之前，您需要透過 PECL 安裝 PhpRedis PHP 擴充功能，或透過 Composer 安裝 `predis/predis` 套件。如需有關設定 Redis 的詳細資訊，請參閱 Laravel 的 [Redis 說明文件](/docs/{{version}}/redis#configuration)。

> [!NOTE]
> `SESSION_CONNECTION` 環境變數或 `session.php` 設定檔中的 `connection` 選項，可用來指定哪個 Redis 連線用於工作階段儲存。

<a name="interacting-with-the-session"></a>
## 與工作階段互動

<a name="retrieving-data"></a>
### 擷取資料

在 Laravel 中有兩種主要處理工作階段資料的方式：全域 `session` 輔助函式，以及透過 `Request` 執行個體。首先，讓我們看看如何透過 `Request` 執行個體存取工作階段，您可以在路由閉包或控制器方法上為其加上型別提示。請記住，控制器方法的相依性會透過 Laravel [服務容器](/docs/{{version}}/container)自動注入：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     */
    public function show(Request $request, string $id): View
    {
        $value = $request->session()->get('key');

        // ...

        $user = $this->users->find($id);

        return view('user.profile', ['user' => $user]);
    }
}
```

當您從工作階段擷取項目時，您也可以傳遞預設值作為 `get` 方法的第二個引數。如果指定的索引鍵不存在於工作階段中，就會傳回此預設值。如果您將閉包作為預設值傳遞給 `get` 方法，而請求的索引鍵不存在，則會執行該閉包並傳回其結果：

```php
$value = $request->session()->get('key', 'default');

$value = $request->session()->get('key', function () {
    return 'default';
});
```

<a name="the-global-session-helper"></a>
#### 全域工作階段輔助函式

您也可以使用全域 `session` PHP 函式來擷取及儲存工作階段中的資料。當 `session` 輔助函式以單一字串引數呼叫時，它會傳回該工作階段索引鍵的值。當輔助函式以索引鍵／值對的陣列呼叫時，那些值將會儲存在工作階段中：

```php
Route::get('/home', function () {
    // Retrieve a piece of data from the session...
    $value = session('key');

    // Specifying a default value...
    $value = session('key', 'default');

    // Store a piece of data in the session...
    session(['key' => 'value']);
});
```

> [!NOTE]
> 透過 HTTP 請求執行個體使用工作階段，與使用全域 `session` 輔助函式之間，實際上幾乎沒有差別。這兩種方法都可透過 `assertSessionHas` 方法進行[測試](/docs/{{version}}/testing)，該方法可在您所有的測試案例中使用。

<a name="retrieving-all-session-data"></a>
#### 擷取所有工作階段資料

如果您想要擷取工作階段中的所有資料，您可以使用 `all` 方法：

```php
$data = $request->session()->all();
```

<a name="retrieving-a-portion-of-the-session-data"></a>
#### 擷取部分工作階段資料

`only` 與 `except` 方法可用來擷取工作階段資料的子集：

```php
$data = $request->session()->only(['username', 'email']);

$data = $request->session()->except(['username', 'email']);
```

<a name="determining-if-an-item-exists-in-the-session"></a>
#### 判斷項目是否存在於工作階段中

若要判斷項目是否存在於工作階段中，您可以使用 `has` 方法。如果該項目存在且不是 `null`，`has` 方法會傳回 `true`：

```php
if ($request->session()->has('users')) {
    // ...
}
```

若要判斷項目是否存在於工作階段中，即使其值為 `null`，您可以使用 `exists` 方法：

```php
if ($request->session()->exists('users')) {
    // ...
}
```

若要判斷項目是否不存在於工作階段中，您可以使用 `missing` 方法。如果該項目不存在，`missing` 方法會傳回 `true`：

```php
if ($request->session()->missing('users')) {
    // ...
}
```

<a name="storing-data"></a>
### 儲存資料

若要將資料儲存在工作階段中，您通常會使用請求執行個體的 `put` 方法或全域 `session` 輔助函式：

```php
// Via a request instance...
$request->session()->put('key', 'value');

// Via the global "session" helper...
session(['key' => 'value']);
```

<a name="pushing-to-array-session-values"></a>
#### 推入陣列形式的工作階段值

`push` 方法可用來將新值推入本身為陣列的工作階段值。例如，如果 `user.teams` 索引鍵包含團隊名稱的陣列，您可以像這樣將新值推入該陣列：

```php
$request->session()->push('user.teams', 'developers');
```

<a name="retrieving-deleting-an-item"></a>
#### 擷取並刪除項目

`pull` 方法會在單一陳述式中擷取並刪除工作階段中的項目：

```php
$value = $request->session()->pull('key', 'default');
```

<a name="incrementing-and-decrementing-session-values"></a>
#### 遞增與遞減工作階段值

如果您的工作階段資料包含您想要遞增或遞減的整數，您可以使用 `increment` 與 `decrement` 方法：

```php
$request->session()->increment('count');

$request->session()->increment('count', $incrementBy = 2);

$request->session()->decrement('count');

$request->session()->decrement('count', $decrementBy = 2);
```

<a name="flash-data"></a>
### 閃存資料

有時您會希望將項目儲存在工作階段中，供下一個請求使用。您可以使用 `flash` 方法來這麼做。以此方法儲存在工作階段中的資料會立即可用，並在後續的 HTTP 請求期間可用。在後續的 HTTP 請求之後，閃存的資料將會被刪除。閃存資料主要適用於短暫的狀態訊息：

```php
$request->session()->flash('status', 'Task was successful!');
```

如果您需要讓閃存資料保留數個請求，您可以使用 `reflash` 方法，它會將所有閃存資料再保留一個額外的請求。如果您只需要保留特定的閃存資料，您可以使用 `keep` 方法：

```php
$request->session()->reflash();

$request->session()->keep(['username', 'email']);
```

若要使您的閃存資料僅保留於目前的請求，您可以使用 `now` 方法：

```php
$request->session()->now('status', 'Task was successful!');
```

<a name="deleting-data"></a>
### 刪除資料

`forget` 方法會從工作階段中移除一筆資料。如果您想要移除工作階段中的所有資料，您可以使用 `flush` 方法：

```php
// Forget a single key...
$request->session()->forget('name');

// Forget multiple keys...
$request->session()->forget(['name', 'status']);

$request->session()->flush();
```

<a name="regenerating-the-session-id"></a>
### 重新產生工作階段 ID

重新產生工作階段 ID 通常是為了防止惡意使用者利用[工作階段固定攻擊](https://owasp.org/www-community/attacks/Session_fixation)攻擊您的應用程式。

如果您使用 Laravel [應用程式入門套件](/docs/{{version}}/starter-kits)之一或 [Laravel Fortify](/docs/{{version}}/fortify)，Laravel 會在身分驗證期間自動重新產生工作階段 ID；然而，如果您需要手動重新產生工作階段 ID，您可以使用 `regenerate` 方法：

```php
$request->session()->regenerate();
```

如果您需要在單一陳述式中重新產生工作階段 ID 並移除工作階段中的所有資料，您可以使用 `invalidate` 方法：

```php
$request->session()->invalidate();
```

<a name="session-cache"></a>
## 工作階段快取

Laravel 的工作階段快取提供了一種便利的方式，可快取範圍限定於個別使用者工作階段的資料。不同於全域應用程式快取，工作階段快取資料會自動依工作階段隔離，並在工作階段過期或被銷毀時清除。工作階段快取支援所有熟悉的 [Laravel 快取方法](/docs/{{version}}/cache)，例如 `get`、`put`、`remember`、`forget` 等，但範圍限定於目前的工作階段。

工作階段快取非常適合用來儲存暫存且專屬於使用者的資料——您希望這些資料能在相同工作階段內的多個請求之間保留，但不需要永久儲存。這包括表單資料、暫存計算、API 回應，或任何其他應與特定使用者工作階段繫結的暫時性資料。

您可以透過工作階段上的 `cache` 方法存取工作階段快取：

```php
$discount = $request->session()->cache()->get('discount');

$request->session()->cache()->put(
    'discount', 10, now()->plus(minutes: 5)
);
```

如需 Laravel 快取方法的詳細資訊，請參閱[快取說明文件](/docs/{{version}}/cache)。

<a name="session-blocking"></a>
## 工作階段封鎖

> [!WARNING]
> 若要使用工作階段封鎖，您的應用程式必須使用支援[原子鎖定](/docs/{{version}}/cache#atomic-locks)的快取驅動程式。目前，這些快取驅動程式包括 `memcached`、`dynamodb`、`redis`、`mongodb`（包含於官方 `mongodb/laravel-mongodb` 套件中）、`database`、`file` 與 `array` 驅動程式。此外，您不得使用 `cookie` 工作階段驅動程式。

預設情況下，Laravel 允許使用相同工作階段的請求並行執行。因此，舉例來說，如果您使用 JavaScript HTTP 程式庫向應用程式發出兩個 HTTP 請求，它們將會同時執行。對許多應用程式而言，這不是問題；然而，在少數會同時向兩個不同的應用程式端點發出並行請求，且兩者都會寫入工作階段資料的應用程式中，可能會發生工作階段資料遺失的情況。

為了減輕此問題，Laravel 提供了可讓您限制指定工作階段的並行請求的功能。若要開始使用，您只需在路由定義上串接 `block` 方法。在此範例中，傳入 `/profile` 端點的請求會取得工作階段鎖定。在持有此鎖定期間，任何共用相同工作階段 ID 且傳入 `/profile` 或 `/order` 端點的請求，都會等待第一個請求執行完成後，再繼續執行：

```php
Route::post('/profile', function () {
    // ...
})->block($lockSeconds = 10, $waitSeconds = 10);

Route::post('/order', function () {
    // ...
})->block($lockSeconds = 10, $waitSeconds = 10);
```

`block` 方法接受兩個選用引數。`block` 方法接受的第一個引數是工作階段鎖定在釋放之前應持有的最大秒數。當然，如果請求在此時間之前執行完成，鎖定將會提早釋放。

`block` 方法接受的第二個引數是請求在嘗試取得工作階段鎖定時應等待的秒數。如果請求無法在指定秒數內取得工作階段鎖定，將會擲出 `Illuminate\Contracts\Cache\LockTimeoutException`。

如果這兩個引數都未傳遞，鎖定最多會被持有 10 秒，而請求在嘗試取得鎖定時最多會等待 10 秒：

```php
Route::post('/profile', function () {
    // ...
})->block();
```

<a name="adding-custom-session-drivers"></a>
## 新增自訂工作階段驅動程式

<a name="implementing-the-driver"></a>
### 實作驅動程式

如果現有的工作階段驅動程式都不符合您應用程式的需求，Laravel 讓您可以自行撰寫工作階段處理常式。您的自訂工作階段驅動程式應實作 PHP 內建的 `SessionHandlerInterface`。此介面只包含幾個簡單的方法。一個存根化的 MongoDB 實作如下所示：

```php
<?php

namespace App\Extensions;

class MongoSessionHandler implements \SessionHandlerInterface
{
    public function open($savePath, $sessionName) {}
    public function close() {}
    public function read($sessionId) {}
    public function write($sessionId, $data) {}
    public function destroy($sessionId) {}
    public function gc($lifetime) {}
}
```

由於 Laravel 並未內建用來放置您的擴充功能的預設目錄，您可以自由地將它們放在任何位置。在此範例中，我們建立了 `Extensions` 目錄來放置 `MongoSessionHandler`。

由於這些方法的用途並不容易理解，以下是每個方法用途的概覽：

<div class="content-list" markdown="1">

- `open` 方法通常會用於以檔案為基礎的工作階段存放系統。由於 Laravel 內建 `file` 工作階段驅動程式，您很少需要在此方法中放入任何內容。您可以直接讓此方法保持空白。
- `close` 方法與 `open` 方法一樣，通常也可以忽略。對大多數驅動程式而言，並不需要實作此方法。
- `read` 方法應傳回與指定 `$sessionId` 相關聯的工作階段資料字串版本。在驅動程式中擷取或儲存工作階段資料時，不需要進行任何序列化或其他編碼，因為 Laravel 會為您執行序列化。
- `write` 方法應將與 `$sessionId` 相關聯的指定 `$data` 字串寫入某個持久性儲存系統，例如 MongoDB 或您選擇的其他儲存系統。再次強調，您不應執行任何序列化——Laravel 已經為您處理好了。
- `destroy` 方法應從持久性儲存中移除與 `$sessionId` 相關聯的資料。
- `gc` 方法應銷毀所有比指定 `$lifetime`（以秒為單位的數字）更舊的工作階段資料。對於像 Memcached 與 Redis 這類自動過期的系統，此方法可以留空。

</div>

<a name="registering-the-driver"></a>
### 註冊驅動程式

驅動程式實作完成後，您就可以將它註冊到 Laravel。若要將額外的驅動程式新增至 Laravel 的工作階段後端，您可以使用 `Session` [門面](/docs/{{version}}/facades)所提供的 `extend` 方法。您應在[服務提供者](/docs/{{version}}/providers)的 `boot` 方法中呼叫 `extend` 方法。您可以在現有的 `App\Providers\AppServiceProvider` 中執行此操作，或建立全新的服務提供者：

```php
<?php

namespace App\Providers;

use App\Extensions\MongoSessionHandler;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Session;
use Illuminate\Support\ServiceProvider;

class SessionServiceProvider extends ServiceProvider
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
        Session::extend('mongo', function (Application $app) {
            // Return an implementation of SessionHandlerInterface...
            return new MongoSessionHandler;
        });
    }
}
```

工作階段驅動程式註冊完成後，您可以使用 `SESSION_DRIVER` 環境變數，或在應用程式的 `config/session.php` 設定檔中，將 `mongo` 驅動程式指定為您應用程式的工作階段驅動程式。
