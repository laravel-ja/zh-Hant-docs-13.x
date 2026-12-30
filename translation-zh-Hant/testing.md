# 測試：入門

- [簡介](#introduction)
- [環境](#environment)
- [建立測試](#creating-tests)
- [執行測試](#running-tests)
    - [平行執行測試](#running-tests-in-parallel)
    - [回報測試涵蓋範圍](#reporting-test-coverage)
    - [效能剖析測試](#profiling-tests)
- [設定快取](#configuration-caching)
- [事件探索快取](#event-discovery-caching)

<a name="introduction"></a>
## 簡介

Laravel 在設計時就考量到測試。事實上，[Pest](https://pestphp.com) 與 [PHPUnit](https://phpunit.de) 的測試支援已內建其中，而且您的應用程式也已經設定好 `phpunit.xml` 檔案。此框架還附帶了方便的輔助方法，讓您能夠清楚地表達並測試您的應用程式。

預設情況下，您應用程式的 `tests` 目錄包含兩個目錄：`Feature` 與 `Unit`。單元測試是專注於程式碼中極小且獨立部分的測試。事實上，大多數單元測試可能只專注於單一方法。您「Unit」測試目錄中的測試不會啟動您的 Laravel 應用程式，因此無法存取您應用程式的資料庫或其他框架服務。

功能測試可以測試您程式碼中較大的部分，包括數個物件之間如何互動，甚至是對 JSON 端點發出完整的 HTTP 請求。**一般而言，您大部分的測試應該是功能測試。這類測試最能讓您確信您的系統整體而言正按預期運作。**

`Feature` 與 `Unit` 測試目錄中都提供了 `ExampleTest.php` 檔案。安裝新的 Laravel 應用程式之後，請執行 `vendor/bin/pest`、`vendor/bin/phpunit` 或 `php artisan test` 指令來執行您的測試。

<a name="environment"></a>
## 環境

執行測試時，Laravel 會自動將[設定環境](/docs/{{version}}/configuration#environment-configuration)設為 `testing`，因為 `phpunit.xml` 檔案中定義了環境變數。Laravel 也會自動將工作階段與快取設定為 `array` 驅動程式，因此在測試期間不會保存任何工作階段或快取資料。

您可以視需要自由定義其他測試環境設定值。`testing` 環境變數可以在您應用程式的 `phpunit.xml` 檔案中設定，但請務必在執行測試之前，使用 `config:clear` Artisan 指令清除您的設定快取！

<a name="the-env-testing-environment-file"></a>
#### `.env.testing` 環境檔案

此外，您可以在專案根目錄中建立 `.env.testing` 檔案。當執行 Pest 與 PHPUnit 測試，或是以 `--env=testing` 選項執行 Artisan 指令時，將會改用此檔案，而不使用 `.env` 檔案。

<a name="creating-tests"></a>
## 建立測試

若要建立新的測試案例，請使用 `make:test` Artisan 指令。預設情況下，測試會放在 `tests/Feature` 目錄中：

```shell
php artisan make:test UserTest
```

如果您想要在 `tests/Unit` 目錄中建立測試，可以在執行 `make:test` 指令時使用 `--unit` 選項：

```shell
php artisan make:test UserTest --unit
```

如果您的測試類別大多依賴 Laravel 的測試功能，但某個特定測試方法不需要啟動框架，您可以將 `#[UnitTest]` 屬性套用至該方法，以便僅針對該測試略過啟動應用程式。

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\Attributes\UnitTest;
use Tests\TestCase;

class LocationServiceTest extends TestCase
{
    public function test_get_coordinates_resolves_address(): void
    {
        // This test uses Laravel's testing features...
    }

    #[UnitTest]
    public function test_get_state_returns_state_from_abbreviation(): void
    {
        // This test runs without booting the application...
    }
}
```

> [!NOTE]
> 測試存根可以使用[存根發佈](/docs/{{version}}/artisan#stub-customization)來自訂。

測試產生之後，您就可以像平常使用 Pest 或 PHPUnit 一樣定義您的測試。若要執行測試，請從終端機執行 `vendor/bin/pest`、`vendor/bin/phpunit` 或 `php artisan test` 指令：

```php tab=Pest
<?php

test('basic', function () {
    expect(true)->toBeTrue();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_basic_test(): void
    {
        $this->assertTrue(true);
    }
}
```

> [!WARNING]
> 如果您在測試類別中定義自己的 `setUp` / `tearDown` 方法，請務必呼叫父類別上對應的 `parent::setUp()` / `parent::tearDown()` 方法。通常，您應該在自己 `setUp` 方法的開頭呼叫 `parent::setUp()`，並在自己 `tearDown` 方法的結尾呼叫 `parent::tearDown()`。

<a name="running-tests"></a>
## 執行測試

如先前所述，撰寫好測試之後，您可以使用 `pest` 或 `phpunit` 來執行它們：

```shell tab=Pest
./vendor/bin/pest
```

```shell tab=PHPUnit
./vendor/bin/phpunit
```

除了 `pest` 或 `phpunit` 指令之外，您也可以使用 `test` Artisan 指令來執行測試。Artisan 測試執行器會提供詳細的測試報告，以便於開發與除錯：

```shell
php artisan test
```

任何可以傳遞給 `pest` 或 `phpunit` 指令的引數，也都可以傳遞給 Artisan `test` 指令：

```shell
php artisan test --testsuite=Feature --stop-on-failure
```

<a name="running-tests-in-parallel"></a>
### 平行執行測試

預設情況下，Laravel 與 Pest / PHPUnit 會在單一處理程序中依序執行您的測試。不過，您可以透過在多個處理程序之間同時執行測試，大幅減少執行測試所需的時間。首先，您應該將 `brianium/paratest` Composer 套件安裝為「dev」相依套件。然後，在執行 `test` Artisan 指令時加入 `--parallel` 選項：

```shell
composer require brianium/paratest --dev

php artisan test --parallel
```

預設情況下，Laravel 會建立與您機器上可用 CPU 核心數量相同的處理程序。不過，您可以使用 `--processes` 選項調整處理程序的數量：

```shell
php artisan test --parallel --processes=4
```

> [!WARNING]
> 平行執行測試時，某些 Pest / PHPUnit 選項（例如 `--do-not-cache-result`）可能無法使用。

<a name="parallel-testing-and-databases"></a>
#### 平行測試與資料庫

只要您設定了主要資料庫連線，Laravel 就會自動為執行您測試的每個平行處理程序建立並遷移測試資料庫。測試資料庫會加上每個處理程序唯一的處理程序權杖作為後綴。例如，如果您有兩個平行測試處理程序，Laravel 會建立並使用 `your_db_test_1` 與 `your_db_test_2` 測試資料庫。

預設情況下，測試資料庫會在多次呼叫 `test` Artisan 指令之間保留，以便後續的 `test` 呼叫能夠再次使用它們。不過，您可以使用 `--recreate-databases` 選項重新建立它們：

```shell
php artisan test --parallel --recreate-databases
```

<a name="parallel-testing-hooks"></a>
#### 平行測試 Hook

有時您可能需要準備應用程式測試所使用的特定資源，以便多個測試處理程序都能安全地使用它們。

使用 `ParallelTesting` 門面，您可以指定要在處理程序或測試案例的 `setUp` 與 `tearDown` 時執行的程式碼。指定的閉包會接收 `$token` 與 `$testCase` 變數，其中分別包含處理程序權杖與目前的測試案例：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\ParallelTesting;
use Illuminate\Support\ServiceProvider;
use PHPUnit\Framework\TestCase;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        ParallelTesting::setUpProcess(function (int $token) {
            // ...
        });

        ParallelTesting::setUpTestCase(function (int $token, TestCase $testCase) {
            // ...
        });

        // Executed when a test database is created...
        ParallelTesting::setUpTestDatabase(function (string $database, int $token) {
            Artisan::call('db:seed');
        });

        ParallelTesting::tearDownTestCase(function (int $token, TestCase $testCase) {
            // ...
        });

        ParallelTesting::tearDownProcess(function (int $token) {
            // ...
        });
    }
}
```

<a name="accessing-the-parallel-testing-token"></a>
#### 存取平行測試權杖

如果您想從應用程式測試程式碼中的任何其他位置存取目前的平行處理程序「權杖」，可以使用 `token` 方法。此權杖是單一測試處理程序的唯一字串識別碼，可用來在平行測試處理程序之間區隔資源。例如，Laravel 會自動將此權杖附加到每個平行測試處理程序所建立之測試資料庫的結尾：

    $token = ParallelTesting::token();

<a name="reporting-test-coverage"></a>
### 回報測試涵蓋範圍

> [!WARNING]
> 此功能需要 [Xdebug](https://xdebug.org) 或 [PCOV](https://pecl.php.net/package/pcov)。

執行應用程式測試時，您可能想要判斷測試案例是否確實涵蓋應用程式程式碼，以及執行測試時使用了多少應用程式程式碼。若要達成此目的，您可以在叫用 `test` 指令時提供 `--coverage` 選項：

```shell
php artisan test --coverage
```

<a name="enforcing-a-minimum-coverage-threshold"></a>
#### 強制執行最低涵蓋範圍閾值

您可以使用 `--min` 選項來為您的應用程式定義最低測試涵蓋範圍閾值。如果未達到此閾值，測試套件將會失敗：

```shell
php artisan test --coverage --min=80.3
```

<a name="profiling-tests"></a>
### 效能剖析測試

Artisan 測試執行器也包含一個方便的機制，可列出您應用程式中執行最慢的測試。以 `--profile` 選項叫用 `test` 指令，就會為您呈現最慢的十個測試清單，讓您輕鬆找出哪些測試可以改進，以加快測試套件的執行速度：

```shell
php artisan test --profile
```

<a name="configuration-caching"></a>
## 設定快取

執行測試時，Laravel 會為每個個別測試方法啟動應用程式。如果沒有快取的設定檔案，您應用程式中的每個設定檔案都必須在測試開始時載入。若要建立一次設定，並在同一輪執行的所有測試中重複使用，您可以使用 `Illuminate\Foundation\Testing\WithCachedConfig` trait：

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\WithCachedConfig;

pest()->use(WithCachedConfig::class);

// ...
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\WithCachedConfig;
use Tests\TestCase;

class ConfigTest extends TestCase
{
    use WithCachedConfig;

    // ...
}
```

<a name="event-discovery-caching"></a>
## 事件探索快取

為了避免 Laravel 每次為測試啟動應用程式時都掃描您應用程式的[事件探索](/docs/{{version}}/events#event-discovery)路徑，您可以使用 `Illuminate\Foundation\Testing\WithCachedEvents` trait。使用此 trait 的測試會在同一個測試處理程序內，於記憶體中重複使用已探索到的監聽器：

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\WithCachedEvents;

pest()->use(WithCachedEvents::class);

// ...
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\WithCachedEvents;
use Tests\TestCase;

class EventTest extends TestCase
{
    use WithCachedEvents;

    // ...
}
```

如果您的測試依賴不同的[動態探索到的監聽器](/docs/{{version}}/events#dynamic-event-discovery)，請勿在這些測試中使用此 trait，讓 Laravel 每次都重新探索它們的監聽器。
