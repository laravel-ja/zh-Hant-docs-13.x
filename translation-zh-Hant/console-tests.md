# 主控台測試

- [簡介](#introduction)
- [成功 / 失敗預期](#success-failure-expectations)
- [輸入 / 輸出預期](#input-output-expectations)
- [主控台事件](#console-events)

<a name="introduction"></a>
## 簡介

除了簡化 HTTP 測試之外，Laravel 還提供了簡單的 API，可用於測試應用程式的[自訂主控台指令](/docs/{{version}}/artisan)。

<a name="success-failure-expectations"></a>
## 成功 / 失敗預期

首先，讓我們探討如何針對 Artisan 指令的結束代碼進行斷言。為了達成這一點，我們將使用 `artisan` 方法從測試中叫用 Artisan 指令。接著，我們將使用 `assertExitCode` 方法來斷言該指令以指定的結束代碼完成：

```php tab=Pest
test('console command', function () {
    $this->artisan('inspire')->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('inspire')->assertExitCode(0);
}
```

您可以使用 `assertNotExitCode` 方法來斷言該指令未以指定的結束代碼結束：

```php
$this->artisan('inspire')->assertNotExitCode(1);
```

當然，所有終端機指令通常在成功時會以狀態碼 `0` 結束，而在不成功時則以非零的結束代碼結束。因此，為了方便起見，您可以使用 `assertSuccessful` 和 `assertFailed` 斷言來斷言指定指令是否以成功的結束代碼結束：

```php
$this->artisan('inspire')->assertSuccessful();

$this->artisan('inspire')->assertFailed();
```

<a name="input-output-expectations"></a>
## 輸入 / 輸出預期

Laravel 可讓您使用 `expectsQuestion` 方法輕鬆「模擬」主控台指令的使用者輸入。此外，您還可以使用 `assertExitCode` 和 `expectsOutput` 方法，指定您預期的結束代碼，以及主控台指令應輸出的文字。例如，請考慮以下的主控台指令：

```php
Artisan::command('question', function () {
    $name = $this->ask('What is your name?');

    $language = $this->choice('Which language do you prefer?', [
        'PHP',
        'Ruby',
        'Python',
    ]);

    $this->line('Your name is '.$name.' and you prefer '.$language.'.');
});
```

您可以使用以下測試來測試此指令：

```php tab=Pest
test('console command', function () {
    $this->artisan('question')
        ->expectsQuestion('What is your name?', 'Taylor Otwell')
        ->expectsQuestion('Which language do you prefer?', 'PHP')
        ->expectsOutput('Your name is Taylor Otwell and you prefer PHP.')
        ->doesntExpectOutput('Your name is Taylor Otwell and you prefer Ruby.')
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('question')
        ->expectsQuestion('What is your name?', 'Taylor Otwell')
        ->expectsQuestion('Which language do you prefer?', 'PHP')
        ->expectsOutput('Your name is Taylor Otwell and you prefer PHP.')
        ->doesntExpectOutput('Your name is Taylor Otwell and you prefer Ruby.')
        ->assertExitCode(0);
}
```

如果您使用 [Laravel Prompts](/docs/{{version}}/prompts) 提供的 `search` 或 `multisearch` 函式，您可以使用 `expectsSearch` 斷言來模擬使用者的輸入、搜尋結果與選擇：

```php tab=Pest
test('console command', function () {
    $this->artisan('example')
        ->expectsSearch('What is your name?', search: 'Tay', answers: [
            'Taylor Otwell',
            'Taylor Swift',
            'Darian Taylor'
        ], answer: 'Taylor Otwell')
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('example')
        ->expectsSearch('What is your name?', search: 'Tay', answers: [
            'Taylor Otwell',
            'Taylor Swift',
            'Darian Taylor'
        ], answer: 'Taylor Otwell')
        ->assertExitCode(0);
}
```

您也可以使用 `doesntExpectOutput` 方法來斷言主控台指令不會產生任何輸出：

```php tab=Pest
test('console command', function () {
    $this->artisan('example')
        ->doesntExpectOutput()
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('example')
        ->doesntExpectOutput()
        ->assertExitCode(0);
}
```

您可以使用 `expectsOutputToContain` 和 `doesntExpectOutputToContain` 方法來針對輸出的某個部分進行斷言：

```php tab=Pest
test('console command', function () {
    $this->artisan('example')
        ->expectsOutputToContain('Taylor')
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('example')
        ->expectsOutputToContain('Taylor')
        ->assertExitCode(0);
}
```

<a name="confirmation-expectations"></a>
#### 確認預期

當您撰寫需要以「是」或「否」回答進行確認的指令時，您可以使用 `expectsConfirmation` 方法：

```php
$this->artisan('module:import')
    ->expectsConfirmation('Do you really wish to run this command?', 'no')
    ->assertExitCode(1);
```

<a name="table-expectations"></a>
#### 表格預期

如果您的指令使用 Artisan 的 `table` 方法顯示資訊表格，要為整個表格撰寫輸出預期可能會很繁瑣。取而代之的是，您可以使用 `expectsTable` 方法。此方法接受表格的標頭作為第一個引數，並接受表格的資料作為第二個引數：

```php
$this->artisan('users:all')
    ->expectsTable([
        'ID',
        'Email',
    ], [
        [1, 'taylor@example.com'],
        [2, 'abigail@example.com'],
    ]);
```

<a name="console-events"></a>
## 主控台事件

預設情況下，執行應用程式的測試時，不會派送 `Illuminate\Console\Events\CommandStarting` 和 `Illuminate\Console\Events\CommandFinished` 事件。然而，您可以將 `Illuminate\Foundation\Testing\WithConsoleEvents` trait 加入指定的測試類別，來為該類別啟用這些事件：

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\WithConsoleEvents;

pest()->use(WithConsoleEvents::class);

// ...
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\WithConsoleEvents;
use Tests\TestCase;

class ConsoleEventTest extends TestCase
{
    use WithConsoleEvents;

    // ...
}
```
