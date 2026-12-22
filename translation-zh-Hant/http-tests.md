# HTTP 測試

- [簡介](#introduction)
- [發出請求](#making-requests)
    - [自訂請求標頭](#customizing-request-headers)
    - [Cookie](#cookies)
    - [工作階段 / 身分驗證](#session-and-authentication)
    - [除錯回應](#debugging-responses)
    - [例外處理](#exception-handling)
- [測試 JSON API](#testing-json-apis)
    - [流暢的 JSON 測試](#fluent-json-testing)
- [測試檔案上傳](#testing-file-uploads)
- [測試視圖](#testing-views)
    - [渲染 Blade 與元件](#rendering-blade-and-components)
- [快取路由](#caching-routes)
- [可用的斷言](#available-assertions)
    - [回應斷言](#response-assertions)
    - [身分驗證斷言](#authentication-assertions)
    - [驗證斷言](#validation-assertions)

<a name="introduction"></a>
## 簡介

Laravel 提供了非常流暢的 API，可向應用程式發出 HTTP 請求並檢視回應。例如，請看下方定義的功能測試：

```php tab=Pest
<?php

test('the application returns a successful response', function () {
    $response = $this->get('/');

    $response->assertStatus(200);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_the_application_returns_a_successful_response(): void
    {
        $response = $this->get('/');

        $response->assertStatus(200);
    }
}
```

`get` 方法會向應用程式發出 `GET` 請求，而 `assertStatus` 方法則斷言傳回的回應應具有指定的 HTTP 狀態碼。除了這個簡單的斷言之外，Laravel 還包含各種斷言，可用於檢視回應標頭、內容、JSON 結構等。

<a name="making-requests"></a>
## 發出請求

若要向您的應用程式發出請求，您可以在測試中呼叫 `get`、`post`、`put`、`patch` 或 `delete` 方法。這些方法不會真的向您的應用程式發出「真正的」HTTP 請求。取而代之的是，整個網路請求會在內部模擬。

測試請求方法不會傳回 `Illuminate\Http\Response` 執行個體，而是傳回 `Illuminate\Testing\TestResponse` 的執行個體，它提供了[各種實用的斷言](#available-assertions)，讓您可以檢視應用程式的回應：

```php tab=Pest
<?php

test('basic request', function () {
    $response = $this->get('/');

    $response->assertStatus(200);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_a_basic_request(): void
    {
        $response = $this->get('/');

        $response->assertStatus(200);
    }
}
```

一般而言，每個測試應該只向您的應用程式發出一個請求。如果在單一測試方法中執行多個請求，可能會發生非預期的行為。

> [!NOTE]
> 為了方便起見，執行測試時會自動停用 CSRF 中介層。

<a name="customizing-request-headers"></a>
### 自訂請求標頭

您可以使用 `withHeaders` 方法，在請求傳送給應用程式之前自訂其標頭。此方法可讓您為請求加入任何想要的自訂標頭：

```php tab=Pest
<?php

test('interacting with headers', function () {
    $response = $this->withHeaders([
        'X-Header' => 'Value',
    ])->post('/user', ['name' => 'Sally']);

    $response->assertStatus(201);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_interacting_with_headers(): void
    {
        $response = $this->withHeaders([
            'X-Header' => 'Value',
        ])->post('/user', ['name' => 'Sally']);

        $response->assertStatus(201);
    }
}
```

<a name="cookies"></a>
### Cookie

您可以使用 `withCookie` 或 `withCookies` 方法在發出請求前設定 Cookie 值。`withCookie` 方法接受 Cookie 名稱與值作為兩個引數，而 `withCookies` 方法則接受名稱／值對的陣列：

```php tab=Pest
<?php

test('interacting with cookies', function () {
    $response = $this->withCookie('color', 'blue')->get('/');

    $response = $this->withCookies([
        'color' => 'blue',
        'name' => 'Taylor',
    ])->get('/');

    //
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_interacting_with_cookies(): void
    {
        $response = $this->withCookie('color', 'blue')->get('/');

        $response = $this->withCookies([
            'color' => 'blue',
            'name' => 'Taylor',
        ])->get('/');

        //
    }
}
```

<a name="session-and-authentication"></a>
### 工作階段 / 身分驗證

Laravel 提供了幾個輔助函式，可在 HTTP 測試期間與工作階段互動。首先，您可以使用 `withSession` 方法將工作階段資料設定為指定的陣列。這對於在向應用程式發出請求之前預先載入工作階段資料很有用：

```php tab=Pest
<?php

test('interacting with the session', function () {
    $response = $this->withSession(['banned' => false])->get('/');

    //
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_interacting_with_the_session(): void
    {
        $response = $this->withSession(['banned' => false])->get('/');

        //
    }
}
```

Laravel 的工作階段通常用於維護目前已驗證使用者的狀態。因此，`actingAs` 輔助方法提供了一種簡單的方式，可將指定的使用者驗證為目前的使用者。例如，我們可以使用[模型工廠](/docs/{{version}}/eloquent-factories)來產生並驗證使用者：

```php tab=Pest
<?php

use App\Models\User;

test('an action that requires authentication', function () {
    $user = User::factory()->create();

    $response = $this->actingAs($user)
        ->withSession(['banned' => false])
        ->get('/');

    //
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Models\User;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_an_action_that_requires_authentication(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)
            ->withSession(['banned' => false])
            ->get('/');

        //
    }
}
```

您也可以將守衛名稱作為第二個引數傳遞給 `actingAs` 方法，以指定應該使用哪個守衛來驗證指定的使用者。提供給 `actingAs` 方法的守衛也會在測試期間成為預設守衛：

```php
$this->actingAs($user, 'web');
```

如果您想確保請求是未經驗證的，可以使用 `actingAsGuest` 方法：

```php
$this->actingAsGuest();
```

<a name="debugging-responses"></a>
### 除錯回應

在向您的應用程式發出測試請求之後，可以使用 `dump`、`dumpHeaders` 和 `dumpSession` 方法來檢視並除錯回應內容：

```php tab=Pest
<?php

test('basic test', function () {
    $response = $this->get('/');

    $response->dump();
    $response->dumpHeaders();
    $response->dumpSession();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_basic_test(): void
    {
        $response = $this->get('/');

        $response->dump();
        $response->dumpHeaders();
        $response->dumpSession();
    }
}
```

或者，您可以使用 `dd`、`ddHeaders`、`ddBody`、`ddJson` 和 `ddSession` 方法來傾印回應的相關資訊，然後停止執行：

```php tab=Pest
<?php

test('basic test', function () {
    $response = $this->get('/');

    $response->dd();
    $response->ddHeaders();
    $response->ddBody();
    $response->ddJson();
    $response->ddSession();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_basic_test(): void
    {
        $response = $this->get('/');

        $response->dd();
        $response->ddHeaders();
        $response->ddBody();
        $response->ddJson();
        $response->ddSession();
    }
}
```

<a name="exception-handling"></a>
### 例外處理

有時您可能需要測試應用程式是否擲出特定的例外。為此，您可以透過 `Exceptions` 門面「偽造」例外處理常式。一旦例外處理常式被偽造，您就可以利用 `assertReported` 和 `assertNotReported` 方法，針對請求期間擲出的例外做出斷言：

```php tab=Pest
<?php

use App\Exceptions\InvalidOrderException;
use Illuminate\Support\Facades\Exceptions;

test('exception is thrown', function () {
    Exceptions::fake();

    $response = $this->get('/order/1');

    // Assert an exception was thrown...
    Exceptions::assertReported(InvalidOrderException::class);

    // Assert against the exception...
    Exceptions::assertReported(function (InvalidOrderException $e) {
        return $e->getMessage() === 'The order was invalid.';
    });
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Exceptions\InvalidOrderException;
use Illuminate\Support\Facades\Exceptions;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_exception_is_thrown(): void
    {
        Exceptions::fake();

        $response = $this->get('/');

        // Assert an exception was thrown...
        Exceptions::assertReported(InvalidOrderException::class);

        // Assert against the exception...
        Exceptions::assertReported(function (InvalidOrderException $e) {
            return $e->getMessage() === 'The order was invalid.';
        });
    }
}
```

`assertNotReported` 和 `assertNothingReported` 方法可用於斷言指定的例外未在請求期間擲出，或者未擲出任何例外：

```php
Exceptions::assertNotReported(InvalidOrderException::class);

Exceptions::assertNothingReported();
```

您可以在發出請求之前呼叫 `withoutExceptionHandling` 方法，完全停用指定請求的例外處理：

```php
$response = $this->withoutExceptionHandling()->get('/');
```

此外，如果您想確保應用程式未使用 PHP 語言或應用程式所使用程式庫已淘汰的功能，可以在發出請求之前呼叫 `withoutDeprecationHandling` 方法。停用淘汰處理時，淘汰警告會轉換為例外，因而導致測試失敗：

```php
$response = $this->withoutDeprecationHandling()->get('/');
```

`assertThrows` 方法可用於斷言指定閉包內的程式碼會擲出指定類型的例外：

```php
$this->assertThrows(
    fn () => (new ProcessOrder)->execute(),
    OrderInvalid::class
);
```

如果您想檢視擲出的例外並對其做出斷言，可以將閉包作為第二個引數提供給 `assertThrows` 方法：

```php
$this->assertThrows(
    fn () => (new ProcessOrder)->execute(),
    fn (OrderInvalid $e) => $e->orderId() === 123
);
```

`assertDoesntThrow` 方法可用於斷言指定閉包內的程式碼不會擲出任何例外：

```php
$this->assertDoesntThrow(fn () => (new ProcessOrder)->execute());
```

<a name="testing-json-apis"></a>
## 測試 JSON API

Laravel 也提供了幾個輔助函式，用於測試 JSON API 及其回應。例如，可以使用 `json`、`getJson`、`postJson`、`putJson`、`patchJson`、`deleteJson` 和 `optionsJson` 方法，以各種 HTTP 動詞發出 JSON 請求。您也可以輕鬆地將資料和標頭傳遞給這些方法。首先，讓我們撰寫一個測試，向 `/api/user` 發出 `POST` 請求，並斷言傳回了預期的 JSON 資料：

```php tab=Pest
<?php

test('making an api request', function () {
    $response = $this->postJson('/api/user', ['name' => 'Sally']);

    $response
        ->assertStatus(201)
        ->assertJson([
            'created' => true,
        ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_making_an_api_request(): void
    {
        $response = $this->postJson('/api/user', ['name' => 'Sally']);

        $response
            ->assertStatus(201)
            ->assertJson([
                'created' => true,
            ]);
    }
}
```

此外，JSON 回應資料可以像陣列變數一樣從回應存取，方便您檢視 JSON 回應中傳回的個別值：

```php tab=Pest
expect($response['created'])->toBeTrue();
```

```php tab=PHPUnit
$this->assertTrue($response['created']);
```

> [!NOTE]
> `assertJson` 方法會將回應轉換為陣列，以驗證指定的陣列存在於應用程式傳回的 JSON 回應中。因此，如果 JSON 回應中還有其他屬性，只要指定的片段存在，此測試仍然會通過。

<a name="verifying-exact-match"></a>
#### 斷言完全相符的 JSON

如前所述，`assertJson` 方法可用於斷言 JSON 片段存在於 JSON 回應中。如果您想驗證指定的陣列與應用程式傳回的 JSON **完全相符**，應該使用 `assertExactJson` 方法：

```php tab=Pest
<?php

test('asserting an exact json match', function () {
    $response = $this->postJson('/user', ['name' => 'Sally']);

    $response
        ->assertStatus(201)
        ->assertExactJson([
            'created' => true,
        ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_asserting_an_exact_json_match(): void
    {
        $response = $this->postJson('/user', ['name' => 'Sally']);

        $response
            ->assertStatus(201)
            ->assertExactJson([
                'created' => true,
            ]);
    }
}
```

<a name="verifying-json-paths"></a>
#### 對 JSON 路徑做出斷言

如果您想驗證 JSON 回應在指定路徑包含指定的資料，應該使用 `assertJsonPath` 方法：

```php tab=Pest
<?php

test('asserting a json path value', function () {
    $response = $this->postJson('/user', ['name' => 'Sally']);

    $response
        ->assertStatus(201)
        ->assertJsonPath('team.owner.name', 'Darian');
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_asserting_a_json_paths_value(): void
    {
        $response = $this->postJson('/user', ['name' => 'Sally']);

        $response
            ->assertStatus(201)
            ->assertJsonPath('team.owner.name', 'Darian');
    }
}
```

`assertJsonPath` 方法也接受閉包，可用於動態判斷斷言是否應該通過：

```php
$response->assertJsonPath('team.owner.name', fn (string $name) => strlen($name) >= 3);
```

如果您需要一次斷言多個 JSON 路徑，可以使用 `assertJsonPaths` 方法。每個路徑的預期值也可以是閉包：

```php
$response->assertJsonPaths([
    'team.owner.name' => 'Darian',
    'team.owner.email' => fn (string $email) => str($email)->is('*@laravel.com'),
    'team.members.0.name' => 'Sally',
]);
```

您可以使用 `assertJsonMissingPaths` 方法來斷言回應中缺少多個 JSON 路徑：

```php
$response->assertJsonMissingPaths([
    'team.owner.password',
    'team.members.0.api_token',
]);
```

<a name="fluent-json-testing"></a>
### 流暢的 JSON 測試

Laravel 也提供了一種優雅的方式來流暢地測試應用程式的 JSON 回應。首先，將閉包傳遞給 `assertJson` 方法。此閉包會以 `Illuminate\Testing\Fluent\AssertableJson` 的執行個體來呼叫，可用於對應用程式傳回的 JSON 做出斷言。`where` 方法可用於對 JSON 的特定屬性做出斷言，而 `missing` 方法則可用於斷言 JSON 中缺少特定屬性：

```php tab=Pest
use Illuminate\Testing\Fluent\AssertableJson;

test('fluent json', function () {
    $response = $this->getJson('/users/1');

    $response
        ->assertJson(fn (AssertableJson $json) =>
            $json->where('id', 1)
                ->where('name', 'Victoria Faith')
                ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                ->whereNot('status', 'pending')
                ->missing('password')
                ->etc()
        );
});
```

```php tab=PHPUnit
use Illuminate\Testing\Fluent\AssertableJson;

/**
 * A basic functional test example.
 */
public function test_fluent_json(): void
{
    $response = $this->getJson('/users/1');

    $response
        ->assertJson(fn (AssertableJson $json) =>
            $json->where('id', 1)
                ->where('name', 'Victoria Faith')
                ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                ->whereNot('status', 'pending')
                ->missing('password')
                ->etc()
        );
}
```

#### 瞭解 `etc` 方法

在上面的範例中，您可能注意到我們在斷言鏈的結尾呼叫了 `etc` 方法。此方法會告知 Laravel，JSON 物件上可能還有其他屬性。如果未使用 `etc` 方法，只要 JSON 物件上存在您未對其做出斷言的其他屬性，測試就會失敗。

這種行為背後的用意，是透過強制您明確對屬性做出斷言，或明確透過 `etc` 方法允許其他屬性，來保護您免於在 JSON 回應中無意間洩露敏感資訊。

不過，您應該注意，斷言鏈中未包含 `etc` 方法，並不保證巢狀於 JSON 物件內的陣列不會新增其他屬性。`etc` 方法只確保在呼叫 `etc` 方法的巢狀層級中不存在其他屬性。

<a name="asserting-json-attribute-presence-and-absence"></a>
#### 斷言屬性的存在／不存在

若要斷言屬性的存在或不存在，可以使用 `has` 和 `missing` 方法：

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->has('data')
        ->missing('message')
);
```

此外，`hasAll` 和 `missingAll` 方法可同時斷言多個屬性的存在或不存在：

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->hasAll(['status', 'data'])
        ->missingAll(['message', 'code'])
);
```

您可以使用 `hasAny` 方法來判斷指定屬性清單中是否至少有一個屬性存在：

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->has('status')
        ->hasAny('data', 'message', 'code')
);
```

<a name="asserting-against-json-collections"></a>
#### 對 JSON 集合做出斷言

您的路由經常會傳回包含多個項目（例如多個使用者）的 JSON 回應：

```php
Route::get('/users', function () {
    return User::all();
});
```

在這些情況下，我們可以使用流暢 JSON 物件的 `has` 方法，對回應中包含的使用者做出斷言。例如，讓我們斷言 JSON 回應包含三位使用者。接著，我們會使用 `first` 方法對集合中的第一位使用者做出一些斷言。`first` 方法接受一個閉包，該閉包會接收另一個可斷言的 JSON 字串，我們可用它來對 JSON 集合中的第一個物件做出斷言：

```php
$response
    ->assertJson(fn (AssertableJson $json) =>
        $json->has(3)
            ->first(fn (AssertableJson $json) =>
                $json->where('id', 1)
                    ->where('name', 'Victoria Faith')
                    ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                    ->missing('password')
                    ->etc()
            )
    );
```

如果您想對 JSON 集合中的每個項目做出相同的斷言，可以使用 `each` 方法：

```php
$response
  ->assertJson(fn (AssertableJson $json) =>
      $json->has(3)
          ->each(fn (AssertableJson $json) =>
              $json->whereType('id', 'integer')
                  ->whereType('name', 'string')
                  ->whereType('email', 'string')
                  ->missing('password')
                  ->etc()
          )
  );
```

<a name="scoping-json-collection-assertions"></a>
#### 限定 JSON 集合斷言的範圍

有時，應用程式的路由會傳回被指派具名鍵的 JSON 集合：

```php
Route::get('/users', function () {
    return [
        'meta' => [...],
        'users' => User::all(),
    ];
});
```

在測試這些路由時，您可以使用 `has` 方法來斷言集合中的項目數量。此外，您還可以使用 `has` 方法來限定一串斷言的範圍：

```php
$response
    ->assertJson(fn (AssertableJson $json) =>
        $json->has('meta')
            ->has('users', 3)
            ->has('users.0', fn (AssertableJson $json) =>
                $json->where('id', 1)
                    ->where('name', 'Victoria Faith')
                    ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                    ->missing('password')
                    ->etc()
            )
    );
```

不過，與其分別呼叫 `has` 方法兩次來對 `users` 集合做出斷言，您可以只呼叫一次並在第三個參數提供閉包。這樣做時，該閉包會自動被呼叫並限定在集合中的第一個項目：

```php
$response
    ->assertJson(fn (AssertableJson $json) =>
        $json->has('meta')
            ->has('users', 3, fn (AssertableJson $json) =>
                $json->where('id', 1)
                    ->where('name', 'Victoria Faith')
                    ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                    ->missing('password')
                    ->etc()
            )
    );
```

<a name="asserting-json-types"></a>
#### 斷言 JSON 型別

您可能只想斷言 JSON 回應中的屬性是某種型別。`Illuminate\Testing\Fluent\AssertableJson` 類別提供了 `whereType` 和 `whereAllType` 方法，正是用於此目的：

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->whereType('id', 'integer')
        ->whereAllType([
            'users.0.name' => 'string',
            'meta' => 'array'
        ])
);
```

您可以使用 `|` 字元指定多個型別，或將型別陣列作為第二個參數傳遞給 `whereType` 方法。只要回應值是列出的任何一種型別，斷言就會成功：

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->whereType('name', 'string|null')
        ->whereType('id', ['string', 'integer'])
);
```

`whereType` 和 `whereAllType` 方法可辨識以下型別：`string`、`integer`、`double`、`boolean`、`array` 和 `null`。

<a name="testing-file-uploads"></a>
## 測試檔案上傳

`Illuminate\Http\UploadedFile` 類別提供了 `fake` 方法，可用於產生測試用的虛擬檔案或圖片。這與 `Storage` 門面的 `fake` 方法結合，可大幅簡化檔案上傳的測試。例如，您可以結合這兩項功能，輕鬆測試頭像上傳表單：

```php tab=Pest
<?php

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

test('avatars can be uploaded', function () {
    Storage::fake('avatars');

    $file = UploadedFile::fake()->image('avatar.jpg');

    $response = $this->post('/avatar', [
        'avatar' => $file,
    ]);

    Storage::disk('avatars')->assertExists($file->hashName());
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_avatars_can_be_uploaded(): void
    {
        Storage::fake('avatars');

        $file = UploadedFile::fake()->image('avatar.jpg');

        $response = $this->post('/avatar', [
            'avatar' => $file,
        ]);

        Storage::disk('avatars')->assertExists($file->hashName());
    }
}
```

如果您想斷言指定的檔案不存在，可以使用 `Storage` 門面提供的 `assertMissing` 方法：

```php
Storage::fake('avatars');

// ...

Storage::disk('avatars')->assertMissing('missing.jpg');
```

<a name="fake-file-customization"></a>
#### 自訂偽造檔案

使用 `UploadedFile` 類別提供的 `fake` 方法建立檔案時，您可以指定影像的寬度、高度和大小（以千位元組為單位），以便更妥善地測試應用程式的驗證規則：

```php
UploadedFile::fake()->image('avatar.jpg', $width, $height)->size(100);
```

除了建立影像之外，您還可以使用 `create` 方法建立任何其他類型的檔案：

```php
UploadedFile::fake()->create('document.pdf', $sizeInKilobytes);
```

如有需要，您可以傳遞 `$mimeType` 引數給該方法，明確指定檔案應傳回的 MIME 型別：

```php
UploadedFile::fake()->create(
    'document.pdf', $sizeInKilobytes, 'application/pdf'
);
```

<a name="testing-views"></a>
## 測試視圖

Laravel 也允許您在不向應用程式發出模擬 HTTP 請求的情況下渲染視圖。為此，您可以在測試中呼叫 `view` 方法。`view` 方法接受視圖名稱和選用的資料陣列。該方法會傳回 `Illuminate\Testing\TestView` 的執行個體，它提供了幾個方法，可方便地對視圖內容做出斷言：

```php tab=Pest
<?php

test('a welcome view can be rendered', function () {
    $view = $this->view('welcome', ['name' => 'Taylor']);

    $view->assertSee('Taylor');
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_a_welcome_view_can_be_rendered(): void
    {
        $view = $this->view('welcome', ['name' => 'Taylor']);

        $view->assertSee('Taylor');
    }
}
```

`TestView` 類別提供以下斷言方法：`assertSee`、`assertSeeHtml`、`assertSeeHtmlInOrder`、`assertSeeInOrder`、`assertSeeText`、`assertSeeTextInOrder`、`assertDontSee`、`assertDontSeeHtml` 和 `assertDontSeeText`。

如有需要，您可以將 `TestView` 執行個體轉型為字串，以取得原始的渲染後視圖內容：

```php
$contents = (string) $this->view('welcome');
```

<a name="sharing-errors"></a>
#### 分享錯誤

有些視圖可能依賴於 [Laravel 提供的全域錯誤袋](/docs/{{version}}/validation#quick-displaying-the-validation-errors)中分享的錯誤。若要以錯誤訊息填入錯誤袋，可以使用 `withViewErrors` 方法：

```php
$view = $this->withViewErrors([
    'name' => ['Please provide a valid name.']
])->view('form');

$view->assertSee('Please provide a valid name.');
```

<a name="rendering-blade-and-components"></a>
### 渲染 Blade 與元件

如有必要，您可以使用 `blade` 方法來評估並渲染原始 [Blade](/docs/{{version}}/blade) 字串。與 `view` 方法相同，`blade` 方法會傳回 `Illuminate\Testing\TestView` 的執行個體：

```php
$view = $this->blade(
    '<x-component :name="$name" />',
    ['name' => 'Taylor']
);

$view->assertSee('Taylor');
```

您可以使用 `component` 方法來評估並渲染 [Blade 元件](/docs/{{version}}/blade#components)。`component` 方法會傳回 `Illuminate\Testing\TestComponent` 的執行個體：

```php
$view = $this->component(Profile::class, ['name' => 'Taylor']);

$view->assertSee('Taylor');
```

<a name="caching-routes"></a>
## 快取路由

在測試執行之前，Laravel 會啟動一個全新的應用程式執行個體，其中包括收集所有已定義的路由。如果您的應用程式有許多路由檔案，您可能希望將 `Illuminate\Foundation\Testing\WithCachedRoutes` trait 加入測試案例中。在使用此 trait 的測試中，路由只會建立一次並儲存在記憶體中，這表示路由收集程序在整個測試套件中只會執行一次：

```php tab=Pest
<?php

use App\Http\Controllers\UserController;
use Illuminate\Foundation\Testing\WithCachedRoutes;

pest()->use(WithCachedRoutes::class);

test('basic example', function () {
    $this->get(action([UserController::class, 'index']));

    // ...
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Http\Controllers\UserController;
use Illuminate\Foundation\Testing\WithCachedRoutes;
use Tests\TestCase;

class BasicTest extends TestCase
{
    use WithCachedRoutes;

    /**
     * A basic functional test example.
     */
    public function test_basic_example(): void
    {
        $response = $this->get(action([UserController::class, 'index']));

        // ...
    }
}
```

<a name="available-assertions"></a>
## 可用的斷言

<a name="response-assertions"></a>
### 回應斷言

Laravel 的 `Illuminate\Testing\TestResponse` 類別提供了各種自訂斷言方法，您可以在測試應用程式時使用。這些斷言可以透過 `json`、`get`、`post`、`put` 和 `delete` 測試方法傳回的回應來存取：

<style>
    .collection-method-list > p {
        columns: 14.4em 2; -moz-columns: 14.4em 2; -webkit-columns: 14.4em 2;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
</style>

<div class="collection-method-list" markdown="1">

[assertAccepted](#assert-accepted)
[assertBadRequest](#assert-bad-request)
[assertClientError](#assert-client-error)
[assertConflict](#assert-conflict)
[assertCookie](#assert-cookie)
[assertCookieExpired](#assert-cookie-expired)
[assertCookieNotExpired](#assert-cookie-not-expired)
[assertCookieMissing](#assert-cookie-missing)
[assertCreated](#assert-created)
[assertDontSee](#assert-dont-see)
[assertDontSeeHtml](#assert-dont-see-html)
[assertDontSeeText](#assert-dont-see-text)
[assertDownload](#assert-download)
[assertExactJson](#assert-exact-json)
[assertExactJsonStructure](#assert-exact-json-structure)
[assertFailedDependency](#assert-failed-dependency)
[assertForbidden](#assert-forbidden)
[assertFound](#assert-found)
[assertGone](#assert-gone)
[assertHeader](#assert-header)
[assertHeaderContains](#assert-header-contains)
[assertHeaderMissing](#assert-header-missing)
[assertInternalServerError](#assert-internal-server-error)
[assertJson](#assert-json)
[assertJsonCount](#assert-json-count)
[assertJsonFragment](#assert-json-fragment)
[assertJsonIsArray](#assert-json-is-array)
[assertJsonIsObject](#assert-json-is-object)
[assertJsonMissing](#assert-json-missing)
[assertJsonMissingExact](#assert-json-missing-exact)
[assertJsonMissingValidationErrors](#assert-json-missing-validation-errors)
[assertJsonPath](#assert-json-path)
[assertJsonPaths](#assert-json-paths)
[assertJsonMissingPath](#assert-json-missing-path)
[assertJsonMissingPaths](#assert-json-missing-paths)
[assertJsonStructure](#assert-json-structure)
[assertJsonValidationErrors](#assert-json-validation-errors)
[assertJsonValidationErrorFor](#assert-json-validation-error-for)
[assertLocation](#assert-location)
[assertMethodNotAllowed](#assert-method-not-allowed)
[assertMovedPermanently](#assert-moved-permanently)
[assertContent](#assert-content)
[assertNoContent](#assert-no-content)
[assertStreamed](#assert-streamed)
[assertNotStreamed](#assert-not-streamed)
[assertStreamedContent](#assert-streamed-content)
[assertStreamedJsonContent](#assert-streamed-json-content)
[assertNotFound](#assert-not-found)
[assertOk](#assert-ok)
[assertPaymentRequired](#assert-payment-required)
[assertPlainCookie](#assert-plain-cookie)
[assertRedirect](#assert-redirect)
[assertRedirectBack](#assert-redirect-back)
[assertRedirectBackWithErrors](#assert-redirect-back-with-errors)
[assertRedirectBackWithoutErrors](#assert-redirect-back-without-errors)
[assertRedirectContains](#assert-redirect-contains)
[assertRedirectToAction](#assert-redirect-to-action)
[assertRedirectToRoute](#assert-redirect-to-route)
[assertRedirectToSignedRoute](#assert-redirect-to-signed-route)
[assertRequestTimeout](#assert-request-timeout)
[assertSee](#assert-see)
[assertSeeHtml](#assert-see-html)
[assertSeeHtmlInOrder](#assert-see-html-in-order)
[assertSeeInOrder](#assert-see-in-order)
[assertSeeText](#assert-see-text)
[assertSeeTextInOrder](#assert-see-text-in-order)
[assertServerError](#assert-server-error)
[assertServiceUnavailable](#assert-service-unavailable)
[assertSessionHas](#assert-session-has)
[assertSessionHasInput](#assert-session-has-input)
[assertSessionHasAll](#assert-session-has-all)
[assertSessionHasErrors](#assert-session-has-errors)
[assertSessionHasErrorsIn](#assert-session-has-errors-in)
[assertSessionHasNoErrors](#assert-session-has-no-errors)
[assertSessionDoesntHaveErrors](#assert-session-doesnt-have-errors)
[assertSessionMissing](#assert-session-missing)
[assertSessionMissingInput](#assert-session-missing-input)
[assertStatus](#assert-status)
[assertSuccessful](#assert-successful)
[assertTooManyRequests](#assert-too-many-requests)
[assertUnauthorized](#assert-unauthorized)
[assertUnprocessable](#assert-unprocessable)
[assertUnsupportedMediaType](#assert-unsupported-media-type)
[assertValid](#assert-valid)
[assertInvalid](#assert-invalid)
[assertViewHas](#assert-view-has)
[assertViewHasAll](#assert-view-has-all)
[assertViewIs](#assert-view-is)
[assertViewMissing](#assert-view-missing)

</div>

<a name="assert-accepted"></a>
#### assertAccepted

斷言回應具有已接受 (202) HTTP 狀態碼：

```php
$response->assertAccepted();
```

<a name="assert-bad-request"></a>
#### assertBadRequest

斷言回應具有錯誤請求 (400) HTTP 狀態碼：

```php
$response->assertBadRequest();
```

<a name="assert-client-error"></a>
#### assertClientError

斷言回應具有用戶端錯誤 (>= 400, < 500) HTTP 狀態碼：

```php
$response->assertClientError();
```

<a name="assert-conflict"></a>
#### assertConflict

斷言回應具有衝突 (409) HTTP 狀態碼：

```php
$response->assertConflict();
```

<a name="assert-cookie"></a>
#### assertCookie

斷言回應包含指定的 Cookie：

```php
$response->assertCookie($cookieName, $value = null);
```

<a name="assert-cookie-expired"></a>
#### assertCookieExpired

斷言回應包含指定的 Cookie 且已過期：

```php
$response->assertCookieExpired($cookieName);
```

<a name="assert-cookie-not-expired"></a>
#### assertCookieNotExpired

斷言回應包含指定的 Cookie 且尚未過期：

```php
$response->assertCookieNotExpired($cookieName);
```

<a name="assert-cookie-missing"></a>
#### assertCookieMissing

斷言回應不包含指定的 Cookie：

```php
$response->assertCookieMissing($cookieName);
```

<a name="assert-created"></a>
#### assertCreated

斷言回應具有 201 HTTP 狀態碼：

```php
$response->assertCreated();
```

<a name="assert-dont-see"></a>
#### assertDontSee

斷言指定的字串不包含在應用程式傳回的回應中。除非您傳遞第二個引數 `false`，否則此斷言會自動跳脫指定的字串：

```php
$response->assertDontSee($value, $escape = true);
```

<a name="assert-dont-see-html"></a>
#### assertDontSeeHtml

斷言指定的 HTML 字串不包含在應用程式傳回的回應中。此斷言是 `assertDontSee` 的別名，其跳脫引數設為 `false`：

```php
$response->assertDontSeeHtml($value);
```

<a name="assert-dont-see-text"></a>
#### assertDontSeeText

斷言指定的字串不包含在回應文字中。除非您傳遞第二個引數 `false`，否則此斷言會自動跳脫指定的字串。此方法會先將回應內容傳遞給 `strip_tags` PHP 函式，再進行斷言：

```php
$response->assertDontSeeText($value, $escape = true);
```

<a name="assert-download"></a>
#### assertDownload

斷言回應是一項「下載」。通常，這表示傳回該回應的已呼叫路由傳回了 `Response::download` 回應、`BinaryFileResponse` 或 `Storage::download` 回應：

```php
$response->assertDownload();
```

如有需要，您可以斷言可下載的檔案被指派了指定的檔案名稱：

```php
$response->assertDownload('image.jpg');
```

<a name="assert-exact-json"></a>
#### assertExactJson

斷言回應包含與指定 JSON 資料完全相符的內容：

```php
$response->assertExactJson(array $data);
```

<a name="assert-exact-json-structure"></a>
#### assertExactJsonStructure

斷言回應包含與指定 JSON 結構完全相符的內容：

```php
$response->assertExactJsonStructure(array $data);
```

此方法是 [assertJsonStructure](#assert-json-structure) 的更嚴格版本。與 `assertJsonStructure` 不同的是，如果回應包含未明確包含在預期 JSON 結構中的任何鍵，此方法就會失敗。

<a name="assert-failed-dependency"></a>
#### assertFailedDependency

斷言回應具有失敗的相依性 (424) HTTP 狀態碼：

```php
$response->assertFailedDependency();
```

<a name="assert-forbidden"></a>
#### assertForbidden

斷言回應具有禁止 (403) HTTP 狀態碼：

```php
$response->assertForbidden();
```

<a name="assert-found"></a>
#### assertFound

斷言回應具有找到 (302) HTTP 狀態碼：

```php
$response->assertFound();
```

<a name="assert-gone"></a>
#### assertGone

斷言回應具有已移除 (410) HTTP 狀態碼：

```php
$response->assertGone();
```

<a name="assert-header"></a>
#### assertHeader

斷言指定的標頭和值存在於回應中：

```php
$response->assertHeader($headerName, $value = null);
```

<a name="assert-header-contains"></a>
#### assertHeaderContains

斷言指定的標頭包含指定的子字串值：

```php
$response->assertHeaderContains($headerName, $value);
```

<a name="assert-header-missing"></a>
#### assertHeaderMissing

斷言指定的標頭不存在於回應中：

```php
$response->assertHeaderMissing($headerName);
```

<a name="assert-internal-server-error"></a>
#### assertInternalServerError

斷言回應具有「內部伺服器錯誤」 (500) HTTP 狀態碼：

```php
$response->assertInternalServerError();
```

<a name="assert-json"></a>
#### assertJson

斷言回應包含指定的 JSON 資料：

```php
$response->assertJson(array $data, $strict = false);
```

`assertJson` 方法會將回應轉換為陣列，以驗證指定的陣列存在於應用程式傳回的 JSON 回應中。因此，如果 JSON 回應中還有其他屬性，只要指定的片段存在，此測試仍然會通過。

<a name="assert-json-count"></a>
#### assertJsonCount

斷言回應 JSON 在指定鍵具有包含預期項目數量的陣列：

```php
$response->assertJsonCount($count, $key = null);
```

<a name="assert-json-fragment"></a>
#### assertJsonFragment

斷言回應在回應中的任何位置包含指定的 JSON 資料：

```php
Route::get('/users', function () {
    return [
        'users' => [
            [
                'name' => 'Taylor Otwell',
            ],
        ],
    ];
});

$response->assertJsonFragment(['name' => 'Taylor Otwell']);
```

<a name="assert-json-is-array"></a>
#### assertJsonIsArray

斷言回應 JSON 是陣列：

```php
$response->assertJsonIsArray();
```

<a name="assert-json-is-object"></a>
#### assertJsonIsObject

斷言回應 JSON 是物件：

```php
$response->assertJsonIsObject();
```

<a name="assert-json-missing"></a>
#### assertJsonMissing

斷言回應不包含指定的 JSON 資料：

```php
$response->assertJsonMissing(array $data);
```

<a name="assert-json-missing-exact"></a>
#### assertJsonMissingExact

斷言回應不包含完全相符的 JSON 資料：

```php
$response->assertJsonMissingExact(array $data);
```

<a name="assert-json-missing-validation-errors"></a>
#### assertJsonMissingValidationErrors

斷言回應針對指定鍵沒有 JSON 驗證錯誤：

```php
$response->assertJsonMissingValidationErrors($keys);
```

> [!NOTE]
> 較通用的 [assertValid](#assert-valid) 方法可用於斷言回應沒有以 JSON 傳回的驗證錯誤，**且**沒有錯誤被閃存到工作階段儲存區。

<a name="assert-json-path"></a>
#### assertJsonPath

斷言回應在指定路徑包含指定的資料：

```php
$response->assertJsonPath($path, $expectedValue);
```

例如，如果您的應用程式傳回以下 JSON 回應：

```json
{
    "user": {
        "name": "Steve Schoger"
    }
}
```

您可以像這樣斷言 `user` 物件的 `name` 屬性與指定值相符：

```php
$response->assertJsonPath('user.name', 'Steve Schoger');
```

<a name="assert-json-paths"></a>
#### assertJsonPaths

斷言回應在指定路徑包含指定的資料：

```php
$response->assertJsonPaths(array $paths);
```

例如，您可以一次斷言回應中的多個值：

```php
$response->assertJsonPaths([
    'user.name' => 'Steve Schoger',
    'user.email' => fn (string $email) => str($email)->endsWith('@laravel.com'),
]);
```

<a name="assert-json-missing-path"></a>
#### assertJsonMissingPath

斷言回應不包含指定的路徑：

```php
$response->assertJsonMissingPath($path);
```

例如，如果您的應用程式傳回以下 JSON 回應：

```json
{
    "user": {
        "name": "Steve Schoger"
    }
}
```

您可以斷言它不包含 `user` 物件的 `email` 屬性：

```php
$response->assertJsonMissingPath('user.email');
```

<a name="assert-json-missing-paths"></a>
#### assertJsonMissingPaths

斷言回應不包含指定的路徑：

```php
$response->assertJsonMissingPaths($paths);
```

例如，您可以斷言回應中缺少多個路徑：

```php
$response->assertJsonMissingPaths([
    'user.email',
    'user.password',
]);
```

<a name="assert-json-structure"></a>
#### assertJsonStructure

斷言回應具有指定的 JSON 結構：

```php
$response->assertJsonStructure(array $structure);
```

例如，如果您的應用程式傳回的 JSON 回應包含以下資料：

```json
{
    "user": {
        "name": "Steve Schoger"
    }
}
```

您可以像這樣斷言 JSON 結構與您的預期相符：

```php
$response->assertJsonStructure([
    'user' => [
        'name',
    ]
]);
```

有時，您的應用程式傳回的 JSON 回應可能包含物件陣列：

```json
{
    "user": [
        {
            "name": "Steve Schoger",
            "age": 55,
            "location": "Earth"
        },
        {
            "name": "Mary Schoger",
            "age": 60,
            "location": "Earth"
        }
    ]
}
```

在這種情況下，您可以使用 `*` 字元來斷言陣列中所有物件的結構：

```php
$response->assertJsonStructure([
    'user' => [
        '*' => [
             'name',
             'age',
             'location'
        ]
    ]
]);
```

<a name="assert-json-validation-errors"></a>
#### assertJsonValidationErrors

斷言回應針對指定鍵具有指定的 JSON 驗證錯誤。當斷言的對象是驗證錯誤以 JSON 結構傳回而非閃存到工作階段的回應時，應使用此方法：

```php
$response->assertJsonValidationErrors(array $data, $responseKey = 'errors');
```

> [!NOTE]
> 較通用的 [assertInvalid](#assert-invalid) 方法可用於斷言回應具有以 JSON 傳回的驗證錯誤，**或**錯誤已被閃存到工作階段儲存區。

<a name="assert-json-validation-error-for"></a>
#### assertJsonValidationErrorFor

斷言回應針對指定鍵具有任何 JSON 驗證錯誤：

```php
$response->assertJsonValidationErrorFor(string $key, $responseKey = 'errors');
```

<a name="assert-method-not-allowed"></a>
#### assertMethodNotAllowed

斷言回應具有不允許的方法 (405) HTTP 狀態碼：

```php
$response->assertMethodNotAllowed();
```

<a name="assert-moved-permanently"></a>
#### assertMovedPermanently

斷言回應具有永久移動 (301) HTTP 狀態碼：

```php
$response->assertMovedPermanently();
```

<a name="assert-location"></a>
#### assertLocation

斷言回應在 `Location` 標頭中具有指定的 URI 值：

```php
$response->assertLocation($uri);
```

<a name="assert-content"></a>
#### assertContent

斷言指定的字串與回應內容相符：

```php
$response->assertContent($value);
```

<a name="assert-no-content"></a>
#### assertNoContent

斷言回應具有指定的 HTTP 狀態碼且沒有內容：

```php
$response->assertNoContent($status = 204);
```

<a name="assert-streamed"></a>
#### assertStreamed

斷言回應是串流回應：

```php
$response->assertStreamed();
```

<a name="assert-not-streamed"></a>
#### assertNotStreamed

斷言回應不是串流回應：

```php
$response->assertNotStreamed();
```

<a name="assert-streamed-content"></a>
#### assertStreamedContent

斷言指定的字串與串流回應內容相符：

```php
$response->assertStreamedContent($value);
```

<a name="assert-streamed-json-content"></a>
#### assertStreamedJsonContent

斷言指定的資料與串流 JSON 回應內容相符：

```php
$response->assertStreamedJsonContent($value);
```

<a name="assert-not-found"></a>
#### assertNotFound

斷言回應具有找不到 (404) HTTP 狀態碼：

```php
$response->assertNotFound();
```

<a name="assert-ok"></a>
#### assertOk

斷言回應具有 200 HTTP 狀態碼：

```php
$response->assertOk();
```

<a name="assert-payment-required"></a>
#### assertPaymentRequired

斷言回應具有需要付款 (402) HTTP 狀態碼：

```php
$response->assertPaymentRequired();
```

<a name="assert-plain-cookie"></a>
#### assertPlainCookie

斷言回應包含指定的未加密 Cookie：

```php
$response->assertPlainCookie($cookieName, $value = null);
```

<a name="assert-redirect"></a>
#### assertRedirect

斷言回應是重新導向至指定 URI：

```php
$response->assertRedirect($uri = null);
```

<a name="assert-redirect-back"></a>
#### assertRedirectBack

斷言回應是否重新導向回上一頁：

```php
$response->assertRedirectBack();
```

<a name="assert-redirect-back-with-errors"></a>
#### assertRedirectBackWithErrors

斷言回應是否重新導向回上一頁且[工作階段具有指定的錯誤](#assert-session-has-errors)：

```php
$response->assertRedirectBackWithErrors(
    array $keys = [], $format = null, $errorBag = 'default'
);
```

<a name="assert-redirect-back-without-errors"></a>
#### assertRedirectBackWithoutErrors

斷言回應是否重新導向回上一頁且工作階段不包含任何錯誤訊息：

```php
$response->assertRedirectBackWithoutErrors();
```

<a name="assert-redirect-contains"></a>
#### assertRedirectContains

斷言回應是否重新導向至包含指定字串的 URI：

```php
$response->assertRedirectContains($string);
```

<a name="assert-redirect-to-action"></a>
#### assertRedirectToAction

斷言回應是重新導向至指定的[控制器動作](/docs/{{version}}/controllers)：

```php
$response->assertRedirectToAction($name, parameters: []);
```

<a name="assert-redirect-to-route"></a>
#### assertRedirectToRoute

斷言回應是重新導向至指定的[具名路由](/docs/{{version}}/routing#named-routes)：

```php
$response->assertRedirectToRoute($name, $parameters = []);
```

<a name="assert-redirect-to-signed-route"></a>
#### assertRedirectToSignedRoute

斷言回應是重新導向至指定的[簽署路由](/docs/{{version}}/urls#signed-urls)：

```php
$response->assertRedirectToSignedRoute($name = null, $parameters = []);
```

<a name="assert-request-timeout"></a>
#### assertRequestTimeout

斷言回應具有請求逾時 (408) HTTP 狀態碼：

```php
$response->assertRequestTimeout();
```

<a name="assert-see"></a>
#### assertSee

斷言指定的字串包含在回應中。除非您傳遞第二個引數 `false`，否則此斷言會自動跳脫指定的字串：

```php
$response->assertSee($value, $escape = true);
```

<a name="assert-see-html"></a>
#### assertSeeHtml

斷言指定的 HTML 字串或 HTML 字串陣列包含在回應中。此斷言是 `assertSee` 的別名，其跳脫引數設為 `false`：

```php
$response->assertSeeHtml($value);
```

<a name="assert-see-html-in-order"></a>
#### assertSeeHtmlInOrder

斷言指定的 HTML 字串依序包含在回應中。此斷言是 `assertSeeInOrder` 的別名，其跳脫引數設為 `false`：

```php
$response->assertSeeHtmlInOrder(array $values);
```

<a name="assert-see-in-order"></a>
#### assertSeeInOrder

斷言指定的字串依序包含在回應中。除非您傳遞第二個引數 `false`，否則此斷言會自動跳脫指定的字串：

```php
$response->assertSeeInOrder(array $values, $escape = true);
```

<a name="assert-see-text"></a>
#### assertSeeText

斷言指定的字串包含在回應文字中。除非您傳遞第二個引數 `false`，否則此斷言會自動跳脫指定的字串。在進行斷言之前，回應內容會先傳遞給 `strip_tags` PHP 函式：

```php
$response->assertSeeText($value, $escape = true);
```

<a name="assert-see-text-in-order"></a>
#### assertSeeTextInOrder

斷言指定的字串依序包含在回應文字中。除非您傳遞第二個引數 `false`，否則此斷言會自動跳脫指定的字串。在進行斷言之前，回應內容會先傳遞給 `strip_tags` PHP 函式：

```php
$response->assertSeeTextInOrder(array $values, $escape = true);
```

<a name="assert-server-error"></a>
#### assertServerError

斷言回應具有伺服器錯誤 (>= 500 , < 600) HTTP 狀態碼：

```php
$response->assertServerError();
```

<a name="assert-service-unavailable"></a>
#### assertServiceUnavailable

斷言回應具有「服務無法使用」 (503) HTTP 狀態碼：

```php
$response->assertServiceUnavailable();
```

<a name="assert-session-has"></a>
#### assertSessionHas

斷言工作階段包含指定的資料：

```php
$response->assertSessionHas($key, $value = null);
```

如有需要，可以將閉包作為第二個引數提供給 `assertSessionHas` 方法。如果閉包傳回 `true`，斷言就會通過：

```php
$response->assertSessionHas($key, function (User $value) {
    return $value->name === 'Taylor Otwell';
});
```

<a name="assert-session-has-input"></a>
#### assertSessionHasInput

斷言工作階段在[閃存的輸入陣列](/docs/{{version}}/responses#redirecting-with-flashed-session-data)中具有指定的值：

```php
$response->assertSessionHasInput($key, $value = null);
```

如有需要，可以將閉包作為第二個引數提供給 `assertSessionHasInput` 方法。如果閉包傳回 `true`，斷言就會通過：

```php
use Illuminate\Support\Facades\Crypt;

$response->assertSessionHasInput($key, function (string $value) {
    return Crypt::decryptString($value) === 'secret';
});
```

<a name="assert-session-has-all"></a>
#### assertSessionHasAll

斷言工作階段包含指定的鍵／值對陣列：

```php
$response->assertSessionHasAll(array $data);
```

例如，如果應用程式的工作階段包含 `name` 和 `status` 鍵，您可以像這樣斷言兩者皆存在且具有指定的值：

```php
$response->assertSessionHasAll([
    'name' => 'Taylor Otwell',
    'status' => 'active',
]);
```

<a name="assert-session-has-errors"></a>
#### assertSessionHasErrors

斷言工作階段包含指定 `$keys` 的錯誤。如果 `$keys` 是關聯式陣列，則斷言工作階段針對每個欄位（鍵）包含特定的錯誤訊息（值）。當測試的路由會將驗證錯誤閃存到工作階段而非以 JSON 結構傳回時，應使用此方法：

```php
$response->assertSessionHasErrors(
    array $keys = [], $format = null, $errorBag = 'default'
);
```

例如，若要斷言 `name` 和 `email` 欄位具有已閃存到工作階段的驗證錯誤訊息，可以像這樣呼叫 `assertSessionHasErrors` 方法：

```php
$response->assertSessionHasErrors(['name', 'email']);
```

或者，您可以斷言指定欄位具有特定的驗證錯誤訊息：

```php
$response->assertSessionHasErrors([
    'name' => 'The given name was invalid.'
]);
```

> [!NOTE]
> 較通用的 [assertInvalid](#assert-invalid) 方法可用於斷言回應具有以 JSON 傳回的驗證錯誤，**或**錯誤已被閃存到工作階段儲存區。

<a name="assert-session-has-errors-in"></a>
#### assertSessionHasErrorsIn

斷言工作階段在特定的[錯誤袋](/docs/{{version}}/validation#named-error-bags)中包含指定 `$keys` 的錯誤。如果 `$keys` 是關聯式陣列，則斷言工作階段在該錯誤袋中針對每個欄位（鍵）包含特定的錯誤訊息（值）：

```php
$response->assertSessionHasErrorsIn($errorBag, $keys = [], $format = null);
```

<a name="assert-session-has-no-errors"></a>
#### assertSessionHasNoErrors

斷言工作階段沒有驗證錯誤：

```php
$response->assertSessionHasNoErrors();
```

<a name="assert-session-doesnt-have-errors"></a>
#### assertSessionDoesntHaveErrors

斷言工作階段針對指定鍵沒有驗證錯誤：

```php
$response->assertSessionDoesntHaveErrors($keys = [], $format = null, $errorBag = 'default');
```

> [!NOTE]
> 較通用的 [assertValid](#assert-valid) 方法可用於斷言回應沒有以 JSON 傳回的驗證錯誤，**且**沒有錯誤被閃存到工作階段儲存區。

<a name="assert-session-missing"></a>
#### assertSessionMissing

斷言工作階段不包含指定的鍵：

```php
$response->assertSessionMissing($key);
```

<a name="assert-session-missing-input"></a>
#### assertSessionMissingInput

斷言工作階段在閃存的輸入陣列中缺少指定的輸入鍵：

```php
$response->assertSessionMissingInput($key);
```

<a name="assert-status"></a>
#### assertStatus

斷言回應具有指定的 HTTP 狀態碼：

```php
$response->assertStatus($code);
```

<a name="assert-successful"></a>
#### assertSuccessful

斷言回應具有成功 (>= 200 且 < 300) HTTP 狀態碼：

```php
$response->assertSuccessful();
```

<a name="assert-too-many-requests"></a>
#### assertTooManyRequests

斷言回應具有請求過多 (429) HTTP 狀態碼：

```php
$response->assertTooManyRequests();
```

<a name="assert-unauthorized"></a>
#### assertUnauthorized

斷言回應具有未授權 (401) HTTP 狀態碼：

```php
$response->assertUnauthorized();
```

<a name="assert-unprocessable"></a>
#### assertUnprocessable

斷言回應具有無法處理的實體 (422) HTTP 狀態碼：

```php
$response->assertUnprocessable();
```

<a name="assert-unsupported-media-type"></a>
#### assertUnsupportedMediaType

斷言回應具有不支援的媒體類型 (415) HTTP 狀態碼：

```php
$response->assertUnsupportedMediaType();
```

<a name="assert-valid"></a>
#### assertValid

斷言回應針對指定鍵沒有驗證錯誤。此方法可用於斷言驗證錯誤以 JSON 結構傳回，或驗證錯誤已閃存到工作階段的回應：

```php
// Assert that no validation errors are present...
$response->assertValid();

// Assert that the given keys do not have validation errors...
$response->assertValid(['name', 'email']);
```

<a name="assert-invalid"></a>
#### assertInvalid

斷言回應針對指定鍵具有驗證錯誤。此方法可用於斷言驗證錯誤以 JSON 結構傳回，或驗證錯誤已閃存到工作階段的回應：

```php
$response->assertInvalid(['name', 'email']);
```

您也可以斷言指定鍵具有特定的驗證錯誤訊息。這樣做時，您可以提供完整的訊息或只提供訊息的一小部分：

```php
$response->assertInvalid([
    'name' => 'The name field is required.',
    'email' => 'valid email address',
]);
```

如果您想斷言指定欄位是唯一具有驗證錯誤的欄位，可以使用 `assertOnlyInvalid` 方法：

```php
$response->assertOnlyInvalid(['name', 'email']);
```

<a name="assert-view-has"></a>
#### assertViewHas

斷言回應視圖包含指定的資料：

```php
$response->assertViewHas($key, $value = null);
```

將閉包作為第二個引數傳遞給 `assertViewHas` 方法，可讓您檢視特定的視圖資料並對其做出斷言：

```php
$response->assertViewHas('user', function (User $user) {
    return $user->name === 'Taylor';
});
```

此外，視圖資料可以像陣列變數一樣從回應存取，方便您檢視：

```php tab=Pest
expect($response['name'])->toBe('Taylor');
```

```php tab=PHPUnit
$this->assertEquals('Taylor', $response['name']);
```

<a name="assert-view-has-all"></a>
#### assertViewHasAll

斷言回應視圖具有指定的資料清單：

```php
$response->assertViewHasAll(array $data);
```

此方法可用於斷言視圖僅包含與指定鍵相符的資料：

```php
$response->assertViewHasAll([
    'name',
    'email',
]);
```

或者，您可以斷言視圖資料存在且具有特定的值：

```php
$response->assertViewHasAll([
    'name' => 'Taylor Otwell',
    'email' => 'taylor@example.com,',
]);
```

<a name="assert-view-is"></a>
#### assertViewIs

斷言路由傳回了指定的視圖：

```php
$response->assertViewIs($value);
```

<a name="assert-view-missing"></a>
#### assertViewMissing

斷言指定資料鍵未提供給應用程式回應中傳回的視圖：

```php
$response->assertViewMissing($key);
```

<a name="authentication-assertions"></a>
### 身分驗證斷言

Laravel 也提供了各種與身分驗證相關的斷言，您可以在應用程式的功能測試中使用。請注意，這些方法是在測試類別本身呼叫，而不是在由 `get` 和 `post` 等方法傳回的 `Illuminate\Testing\TestResponse` 執行個體上呼叫。

<a name="assert-authenticated"></a>
#### assertAuthenticated

斷言使用者已驗證：

```php
$this->assertAuthenticated($guard = null);
```

<a name="assert-guest"></a>
#### assertGuest

斷言使用者未驗證：

```php
$this->assertGuest($guard = null);
```

<a name="assert-authenticated-as"></a>
#### assertAuthenticatedAs

斷言特定使用者已驗證：

```php
$this->assertAuthenticatedAs($user, $guard = null);
```

<a name="validation-assertions"></a>
## 驗證斷言

Laravel 提供了兩個主要的驗證相關斷言，您可以用來確保請求中提供的資料是有效或無效的。

<a name="validation-assert-valid"></a>
#### assertValid

斷言回應針對指定鍵沒有驗證錯誤。此方法可用於斷言驗證錯誤以 JSON 結構傳回，或驗證錯誤已閃存到工作階段的回應：

```php
// Assert that no validation errors are present...
$response->assertValid();

// Assert that the given keys do not have validation errors...
$response->assertValid(['name', 'email']);
```

<a name="validation-assert-invalid"></a>
#### assertInvalid

斷言回應針對指定鍵具有驗證錯誤。此方法可用於斷言驗證錯誤以 JSON 結構傳回，或驗證錯誤已閃存到工作階段的回應：

```php
$response->assertInvalid(['name', 'email']);
```

您也可以斷言指定鍵具有特定的驗證錯誤訊息。這樣做時，您可以提供完整的訊息或只提供訊息的一小部分：

```php
$response->assertInvalid([
    'name' => 'The name field is required.',
    'email' => 'valid email address',
]);
```
