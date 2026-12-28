# 模擬

- [簡介](#introduction)
- [模擬物件](#mocking-objects)
- [模擬門面](#mocking-facades)
    - [門面間諜](#facade-spies)
- [與時間互動](#interacting-with-time)

<a name="introduction"></a>
## 簡介

在測試 Laravel 應用程式時，您可能會想「模擬」應用程式的某些層面，讓它們在特定測試期間不會實際執行。例如，測試會派送事件的控制器時，您可能會想模擬事件監聽器，讓它們在測試期間不會實際執行。這可讓您只測試控制器的 HTTP 回應，而不必擔心事件監聽器的執行，因為事件監聽器可以在各自的測試案例中單獨測試。

Laravel 內建了可用於模擬事件、任務及其他門面的實用方法。這些輔助函式主要是在 Mockery 之上提供一層便利的包裝，讓您不必手動進行複雜的 Mockery 方法呼叫。

<a name="mocking-objects"></a>
## 模擬物件

當您模擬的物件將透過 Laravel 的[服務容器](/docs/{{version}}/container)注入應用程式時，您必須將模擬的執行個體以 `instance` 繫結的方式繫結至容器中。這會指示容器改用該物件的模擬執行個體，而不是自行建構該物件：

```php tab=Pest
use App\Service;
use Mockery;
use Mockery\MockInterface;

test('something can be mocked', function () {
    $this->instance(
        Service::class,
        Mockery::mock(Service::class, function (MockInterface $mock) {
            $mock->expects('process');
        })
    );
});
```

```php tab=PHPUnit
use App\Service;
use Mockery;
use Mockery\MockInterface;

public function test_something_can_be_mocked(): void
{
    $this->instance(
        Service::class,
        Mockery::mock(Service::class, function (MockInterface $mock) {
            $mock->expects('process');
        })
    );
}
```

為了讓這更方便，您可以使用 Laravel 基底測試案例類別提供的 `mock` 方法。例如，下列範例與上方的範例等效：

```php
use App\Service;
use Mockery\MockInterface;

$mock = $this->mock(Service::class, function (MockInterface $mock) {
    $mock->expects('process');
});
```

當您只需要模擬物件的少數幾個方法時，可以使用 `partialMock` 方法。未被模擬的方法在被呼叫時會正常執行：

```php
use App\Service;
use Mockery\MockInterface;

$mock = $this->partialMock(Service::class, function (MockInterface $mock) {
    $mock->expects('process');
});
```

同樣地，如果您想要對某個物件進行[間諜](http://docs.mockery.io/en/latest/reference/spies.html)（spy）觀察，Laravel 的基底測試案例類別提供了 `spy` 方法，作為 `Mockery::spy` 方法的便利包裝。間諜與模擬類似；然而，間諜會記錄它與受測程式碼之間的任何互動，讓您可以在程式碼執行後進行斷言：

```php
use App\Service;

$spy = $this->spy(Service::class);

// ...

$spy->shouldHaveReceived('process');
```

<a name="mocking-facades"></a>
## 模擬門面

與傳統的靜態方法呼叫不同，[門面](/docs/{{version}}/facades)（包括[即時門面](/docs/{{version}}/facades#real-time-facades)）可以被模擬。這相較於傳統靜態方法具有很大的優勢，並讓您擁有與使用傳統依賴注入時相同的可測試性。測試時，您經常會想模擬控制器中對 Laravel 門面的呼叫。例如，請看下列控制器動作：

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Cache;

class UserController extends Controller
{
    /**
     * Retrieve a list of all users of the application.
     */
    public function index(): array
    {
        $value = Cache::get('key');

        return [
            // ...
        ];
    }
}
```

我們可以使用 `expects` 方法來模擬對 `Cache` 門面的呼叫，該方法會傳回一個 [Mockery](https://github.com/padraic/mockery) 模擬物件的執行個體。由於門面實際上是由 Laravel [服務容器](/docs/{{version}}/container)解析與管理，因此它們的可測試性遠高於典型的靜態類別。例如，讓我們模擬對 `Cache` 門面 `get` 方法的呼叫：

```php tab=Pest
<?php

use Illuminate\Support\Facades\Cache;

test('get index', function () {
    Cache::expects('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/users');

    // ...
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Support\Facades\Cache;
use Tests\TestCase;

class UserControllerTest extends TestCase
{
    public function test_get_index(): void
    {
        Cache::expects('get')
            ->with('key')
            ->andReturn('value');

        $response = $this->get('/users');

        // ...
    }
}
```

> [!WARNING]
> 您不應該模擬 `Request` 門面。反之，執行測試時，請將您想要的輸入傳遞給 [HTTP 測試方法](/docs/{{version}}/http-tests)，例如 `get` 與 `post`。同樣地，請不要在測試中模擬 `Config` 門面，而是呼叫 `Config::set` 方法。

<a name="facade-spies"></a>
### 門面間諜

如果您想要對某個門面進行[間諜](http://docs.mockery.io/en/latest/reference/spies.html)（spy）觀察，您可以在對應的門面上呼叫 `spy` 方法。間諜與模擬類似；然而，間諜會記錄它與受測程式碼之間的任何互動，讓您可以在程式碼執行後進行斷言：

```php tab=Pest
<?php

use Illuminate\Support\Facades\Cache;

test('values are stored in cache', function () {
    Cache::spy();

    $response = $this->get('/');

    $response->assertStatus(200);

    Cache::shouldHaveReceived('put')->with('name', 'Taylor', 10);
});
```

```php tab=PHPUnit
use Illuminate\Support\Facades\Cache;

public function test_values_are_stored_in_cache(): void
{
    Cache::spy();

    $response = $this->get('/');

    $response->assertStatus(200);

    Cache::shouldHaveReceived('put')->with('name', 'Taylor', 10);
}
```

<a name="interacting-with-time"></a>
## 與時間互動

測試時，您偶爾可能需要修改由 `now` 或 `Illuminate\Support\Carbon::now()` 等輔助函式所傳回的時間。所幸，Laravel 的基底功能測試類別包含了可讓您操控目前時間的輔助函式：

```php tab=Pest
test('time can be manipulated', function () {
    // Travel into the future...
    $this->travel(5)->milliseconds();
    $this->travel(5)->seconds();
    $this->travel(5)->minutes();
    $this->travel(5)->hours();
    $this->travel(5)->days();
    $this->travel(5)->weeks();
    $this->travel(5)->years();

    // Travel into the past...
    $this->travel(-5)->hours();

    // Travel to an explicit time...
    $this->travelTo(now()->minus(hours: 6));

    // Return back to the present time...
    $this->travelBack();
});
```

```php tab=PHPUnit
public function test_time_can_be_manipulated(): void
{
    // Travel into the future...
    $this->travel(5)->milliseconds();
    $this->travel(5)->seconds();
    $this->travel(5)->minutes();
    $this->travel(5)->hours();
    $this->travel(5)->days();
    $this->travel(5)->weeks();
    $this->travel(5)->years();

    // Travel into the past...
    $this->travel(-5)->hours();

    // Travel to an explicit time...
    $this->travelTo(now()->minus(hours: 6));

    // Return back to the present time...
    $this->travelBack();
}
```

您也可以將閉包傳遞給各種時間旅行方法。閉包會在時間凍結於指定時間的情況下被叫用。閉包執行完畢後，時間便會恢復正常流動：

```php
$this->travel(5)->days(function () {
    // Test something five days into the future...
});

$this->travelTo(now()->minus(days: 10), function () {
    // Test something during a given moment...
});
```

`freezeTime` 方法可用於凍結目前時間。同樣地，`freezeSecond` 方法會凍結目前時間，但會凍結在目前那一秒的開頭：

```php
use Illuminate\Support\Carbon;

// Freeze time and resume normal time after executing closure...
$this->freezeTime(function (Carbon $time) {
    // ...
});

// Freeze time at the current second and resume normal time after executing closure...
$this->freezeSecond(function (Carbon $time) {
    // ...
});
```

如您所預期，上述所有方法主要適用於測試對時間敏感的應用程式行為，例如在討論論壇中鎖定閒置的文章：

```php tab=Pest
use App\Models\Thread;

test('forum threads lock after one week of inactivity', function () {
    $thread = Thread::factory()->create();

    $this->travel(1)->week();

    expect($thread->isLockedByInactivity())->toBeTrue();
});
```

```php tab=PHPUnit
use App\Models\Thread;

public function test_forum_threads_lock_after_one_week_of_inactivity()
{
    $thread = Thread::factory()->create();

    $this->travel(1)->week();

    $this->assertTrue($thread->isLockedByInactivity());
}
```
