# 處理程序

- [簡介](#introduction)
- [叫用處理程序](#invoking-processes)
    - [處理程序選項](#process-options)
    - [處理程序輸出](#process-output)
    - [管線](#process-pipelines)
- [非同步處理程序](#asynchronous-processes)
    - [處理程序 ID 與訊號](#process-ids-and-signals)
    - [非同步處理程序輸出](#asynchronous-process-output)
    - [非同步處理程序逾時](#asynchronous-process-timeouts)
- [並行處理程序](#concurrent-processes)
    - [為集區處理程序命名](#naming-pool-processes)
    - [集區處理程序 ID 與訊號](#pool-process-ids-and-signals)
- [測試](#testing)
    - [模擬處理程序](#faking-processes)
    - [模擬特定處理程序](#faking-specific-processes)
    - [模擬處理程序序列](#faking-process-sequences)
    - [模擬非同步處理程序的生命週期](#faking-asynchronous-process-lifecycles)
    - [可用的斷言](#available-assertions)
    - [防止未預期的處理程序](#preventing-stray-processes)

<a name="introduction"></a>
## 簡介

Laravel 圍繞 [Symfony Process 元件](https://symfony.com/doc/current/components/process.html) 提供了一個具表達力且精簡的 API，讓您可以從 Laravel 應用程式中方便地叫用外部處理程序。Laravel 的處理程序功能著重於最常見的使用案例，並提供絕佳的開發者體驗。

<a name="invoking-processes"></a>
## 叫用處理程序

若要叫用處理程序，您可以使用 `Process` 門面提供的 `run` 與 `start` 方法。`run` 方法會叫用處理程序並等待該處理程序執行完畢，而 `start` 方法則用於非同步執行處理程序。我們將在本說明文件中探討這兩種方式。首先，讓我們來看看如何叫用一個基本的同步處理程序，並檢視其結果：

```php
use Illuminate\Support\Facades\Process;

$result = Process::run('ls -la');

return $result->output();
```

當然，`run` 方法所傳回的 `Illuminate\Contracts\Process\ProcessResult` 執行個體提供了許多實用的方法，可用來檢視處理程序的結果：

```php
$result = Process::run('ls -la');

$result->command();
$result->successful();
$result->failed();
$result->output();
$result->errorOutput();
$result->exitCode();
```

<a name="throwing-exceptions"></a>
#### 擲出例外

如果您有一個處理程序結果，並希望在結束代碼大於零（表示失敗）時擲出 `Illuminate\Process\Exceptions\ProcessFailedException` 的執行個體，您可以使用 `throw` 與 `throwIf` 方法。如果處理程序沒有失敗，則會傳回 `ProcessResult` 執行個體：

```php
$result = Process::run('ls -la')->throw();

$result = Process::run('ls -la')->throwIf($condition);
```

<a name="process-options"></a>
### 處理程序選項

當然，您可能需要在叫用處理程序之前自訂其行為。幸運的是，Laravel 讓您可以調整多種處理程序功能，例如工作目錄、逾時與環境變數。

<a name="working-directory-path"></a>
#### 工作目錄路徑

您可以使用 `path` 方法來指定處理程序的工作目錄。如果沒有叫用此方法，處理程序將會繼承目前執行中 PHP 指令碼的工作目錄：

```php
$result = Process::path(__DIR__)->run('ls -la');
```

<a name="input"></a>
#### 輸入

您可以使用 `input` 方法，透過處理程序的「標準輸入」提供輸入：

```php
$result = Process::input('Hello World')->run('cat');
```

<a name="timeouts"></a>
#### 逾時

依照預設，處理程序在執行超過 60 秒後會擲出 `Illuminate\Process\Exceptions\ProcessTimedOutException` 的執行個體。不過，您可以使用 `timeout` 方法來自訂此行為：

```php
$result = Process::timeout(120)->run('bash import.sh');
```

`timeout` 與 `idleTimeout` 方法也接受 `CarbonInterval` 執行個體：

```php
use function Illuminate\Support\minutes;

$result = Process::timeout(minutes(2))->run('bash import.sh');
```

或者，如果您想完全停用處理程序逾時，可以叫用 `forever` 方法：

```php
$result = Process::forever()->run('bash import.sh');
```

`idleTimeout` 方法可用來指定處理程序在未傳回任何輸出的情況下，最多可以執行的秒數：

```php
$result = Process::timeout(60)->idleTimeout(30)->run('bash import.sh');
```

<a name="environment-variables"></a>
#### 環境變數

您可以透過 `env` 方法將環境變數提供給處理程序。被叫用的處理程序也會繼承您系統所定義的所有環境變數：

```php
$result = Process::forever()
    ->env(['IMPORT_PATH' => __DIR__])
    ->run('bash import.sh');
```

如果您想從被叫用的處理程序中移除某個繼承的環境變數，可以為該環境變數提供 `false` 作為值：

```php
$result = Process::forever()
    ->env(['LOAD_PATH' => false])
    ->run('bash import.sh');
```

<a name="tty-mode"></a>
#### TTY 模式

`tty` 方法可用來為您的處理程序啟用 TTY 模式。TTY 模式會將處理程序的輸入與輸出連接到您程式的輸入與輸出，讓您的處理程序可以將 Vim 或 Nano 這類編輯器當作處理程序開啟：

```php
Process::forever()->tty()->run('vim');
```

> [!WARNING]
> TTY 模式不支援 Windows。

<a name="process-output"></a>
### 處理程序輸出

如先前所討論，您可以使用處理程序結果上的 `output`（stdout）與 `errorOutput`（stderr）方法來存取處理程序輸出：

```php
use Illuminate\Support\Facades\Process;

$result = Process::run('ls -la');

echo $result->output();
echo $result->errorOutput();
```

不過，您也可以將閉包作為第二個引數傳遞給 `run` 方法，即時收集輸出。該閉包會接收兩個引數：輸出的「類型」（`stdout` 或 `stderr`）以及輸出字串本身：

```php
$result = Process::run('ls -la', function (string $type, string $output) {
    echo $output;
});
```

Laravel 也提供 `seeInOutput` 與 `seeInErrorOutput` 方法，讓您可以方便地判斷處理程序的輸出中是否包含指定的字串：

```php
if (Process::run('ls -la')->seeInOutput('laravel')) {
    // ...
}
```

<a name="disabling-process-output"></a>
#### 停用處理程序輸出

如果您的處理程序產生大量您不感興趣的輸出，您可以完全停用輸出擷取來節省記憶體。若要達成此目的，請在建構處理程序時叫用 `quietly` 方法：

```php
use Illuminate\Support\Facades\Process;

$result = Process::quietly()->run('bash import.sh');
```

<a name="process-pipelines"></a>
### 管線

有時您可能會想讓一個處理程序的輸出成為另一個處理程序的輸入。這通常被稱為將處理程序的輸出「管線化」到另一個處理程序。`Process` 門面提供的 `pipe` 方法讓這件事變得輕鬆容易。`pipe` 方法會同步執行管線中的處理程序，並傳回管線中最後一個處理程序的處理程序結果：

```php
use Illuminate\Process\Pipe;
use Illuminate\Support\Facades\Process;

$result = Process::pipe(function (Pipe $pipe) {
    $pipe->command('cat example.txt');
    $pipe->command('grep -i "laravel"');
});

if ($result->successful()) {
    // ...
}
```

如果您不需要自訂組成管線的各個處理程序，您可以直接將指令字串的陣列傳遞給 `pipe` 方法：

```php
$result = Process::pipe([
    'cat example.txt',
    'grep -i "laravel"',
]);
```

您可以將閉包作為第二個引數傳遞給 `pipe` 方法，即時收集處理程序輸出。該閉包會接收兩個引數：輸出的「類型」（`stdout` 或 `stderr`）以及輸出字串本身：

```php
$result = Process::pipe(function (Pipe $pipe) {
    $pipe->command('cat example.txt');
    $pipe->command('grep -i "laravel"');
}, function (string $type, string $output) {
    echo $output;
});
```

Laravel 也允許您透過 `as` 方法為管線中的每個處理程序指派字串鍵。此鍵也會傳遞給提供給 `pipe` 方法的輸出閉包，讓您可以判斷輸出屬於哪個處理程序：

```php
$result = Process::pipe(function (Pipe $pipe) {
    $pipe->as('first')->command('cat example.txt');
    $pipe->as('second')->command('grep -i "laravel"');
}, function (string $type, string $output, string $key) {
    // ...
});
```

<a name="asynchronous-processes"></a>
## 非同步處理程序

`run` 方法會同步叫用處理程序，而 `start` 方法則可用來非同步地叫用處理程序。這讓您的應用程式可以在處理程序於背景執行的同時，繼續執行其他任務。處理程序一旦被叫用後，您可以使用 `running` 方法來判斷該處理程序是否仍在執行：

```php
$process = Process::timeout(120)->start('bash import.sh');

while ($process->running()) {
    // ...
}

$result = $process->wait();
```

您可能已經注意到，您可以叫用 `wait` 方法來等待處理程序執行完畢，並取得 `ProcessResult` 執行個體：

```php
$process = Process::timeout(120)->start('bash import.sh');

// ...

$result = $process->wait();
```

<a name="process-ids-and-signals"></a>
### 處理程序 ID 與訊號

`id` 方法可用來取得執行中處理程序由作業系統指派的處理程序 ID：

```php
$process = Process::start('bash import.sh');

return $process->id();
```

您可以使用 `signal` 方法向執行中的處理程序傳送「訊號」。預先定義的訊號常數清單可以在 [PHP 說明文件](https://www.php.net/manual/en/pcntl.constants.php) 中找到：

```php
$process->signal(SIGUSR2);
```

<a name="asynchronous-process-output"></a>
### 非同步處理程序輸出

當非同步處理程序正在執行時，您可以使用 `output` 與 `errorOutput` 方法來存取其目前的全部輸出；不過，您可以使用 `latestOutput` 與 `latestErrorOutput` 來存取自上次取得輸出以來，處理程序所產生的輸出：

```php
$process = Process::timeout(120)->start('bash import.sh');

while ($process->running()) {
    echo $process->latestOutput();
    echo $process->latestErrorOutput();

    sleep(1);
}
```

與 `run` 方法相同，您也可以將閉包作為第二個引數傳遞給 `start` 方法，從非同步處理程序即時收集輸出。該閉包會接收兩個引數：輸出的「類型」（`stdout` 或 `stderr`）以及輸出字串本身：

```php
$process = Process::start('bash import.sh', function (string $type, string $output) {
    echo $output;
});

$result = $process->wait();
```

您不必等到處理程序執行完畢，而是可以使用 `waitUntil` 方法，依據處理程序的輸出來停止等待。當提供給 `waitUntil` 方法的閉包傳回 `true` 時，Laravel 就會停止等待該處理程序完成：

```php
$process = Process::start('bash import.sh');

$process->waitUntil(function (string $type, string $output) {
    return $output === 'Ready...';
});
```

<a name="asynchronous-process-timeouts"></a>
### 非同步處理程序逾時

當非同步處理程序正在執行時，您可以使用 `ensureNotTimedOut` 方法來確認該處理程序尚未逾時。如果處理程序已逾時，此方法會擲出[逾時例外](#timeouts)：

```php
$process = Process::timeout(120)->start('bash import.sh');

while ($process->running()) {
    $process->ensureNotTimedOut();

    // ...

    sleep(1);
}
```

<a name="concurrent-processes"></a>
## 並行處理程序

Laravel 也讓管理由並行、非同步處理程序組成的集區變得輕鬆容易，讓您可以同時執行許多任務。開始使用時，請叫用 `pool` 方法，該方法接受一個閉包，而此閉包會接收 `Illuminate\Process\Pool` 的執行個體。

在此閉包中，您可以定義屬於該集區的處理程序。一旦透過 `start` 方法啟動處理程序集區後，您就可以透過 `running` 方法存取執行中處理程序的[集合](/docs/{{version}}/collections)：

```php
use Illuminate\Process\Pool;
use Illuminate\Support\Facades\Process;

$pool = Process::pool(function (Pool $pool) {
    $pool->path(__DIR__)->command('bash import-1.sh');
    $pool->path(__DIR__)->command('bash import-2.sh');
    $pool->path(__DIR__)->command('bash import-3.sh');
})->start(function (string $type, string $output, int $key) {
    // ...
});

while ($pool->running()->isNotEmpty()) {
    // ...
}

$results = $pool->wait();
```

如您所見，您可以透過 `wait` 方法等待集區中所有處理程序執行完畢，並解析它們的結果。`wait` 方法會傳回一個可像陣列一樣存取的物件，讓您可以依鍵來存取集區中每個處理程序的 `ProcessResult` 執行個體：

```php
$results = $pool->wait();

echo $results[0]->output();
```

或者，為了方便起見，您可以使用 `concurrently` 方法來啟動非同步處理程序集區，並立即等待其結果。當與 PHP 的陣列解構功能結合時，這可以提供特別具表達力的語法：

```php
[$first, $second, $third] = Process::concurrently(function (Pool $pool) {
    $pool->path(__DIR__)->command('ls -la');
    $pool->path(app_path())->command('ls -la');
    $pool->path(storage_path())->command('ls -la');
});

echo $first->output();
```

<a name="naming-pool-processes"></a>
### 為集區處理程序命名

透過數值鍵來存取處理程序集區的結果並不是很具表達力；因此，Laravel 允許您透過 `as` 方法為集區中的每個處理程序指派字串鍵。此鍵也會傳遞給提供給 `start` 方法的閉包，讓您可以判斷輸出屬於哪個處理程序：

```php
$pool = Process::pool(function (Pool $pool) {
    $pool->as('first')->command('bash import-1.sh');
    $pool->as('second')->command('bash import-2.sh');
    $pool->as('third')->command('bash import-3.sh');
})->start(function (string $type, string $output, string $key) {
    // ...
});

$results = $pool->wait();

return $results['first']->output();
```

<a name="pool-process-ids-and-signals"></a>
### 集區處理程序 ID 與訊號

由於處理程序集區的 `running` 方法會提供集區中所有被叫用處理程序的集合，您可以輕鬆存取底層的集區處理程序 ID：

```php
$processIds = $pool->running()->map->id();
```

此外，為了方便起見，您可以在處理程序集區上叫用 `signal` 方法，向集區中的每個處理程序傳送訊號：

```php
$pool->signal(SIGUSR2);
```

<a name="testing"></a>
## 測試

許多 Laravel 服務都提供功能，協助您輕鬆且具表達力地撰寫測試，Laravel 的處理程序服務也不例外。`Process` 門面的 `fake` 方法可讓您指示 Laravel 在叫用處理程序時傳回存根／虛擬結果。

<a name="faking-processes"></a>
### 模擬處理程序

為了探討 Laravel 模擬處理程序的能力，讓我們想像一個會叫用處理程序的路由：

```php
use Illuminate\Support\Facades\Process;
use Illuminate\Support\Facades\Route;

Route::get('/import', function () {
    Process::run('bash import.sh');

    return 'Import complete!';
});
```

在測試此路由時，我們可以呼叫 `Process` 門面上的 `fake` 方法且不傳入任何引數，指示 Laravel 為每個被叫用的處理程序傳回模擬的成功處理程序結果。此外，我們甚至可以[斷言](#available-assertions)指定的處理程序已被「執行」：

```php tab=Pest
<?php

use Illuminate\Contracts\Process\ProcessResult;
use Illuminate\Process\PendingProcess;
use Illuminate\Support\Facades\Process;

test('process is invoked', function () {
    Process::fake();

    $response = $this->get('/import');

    // Simple process assertion...
    Process::assertRan('bash import.sh');

    // Or, inspecting the process configuration...
    Process::assertRan(function (PendingProcess $process, ProcessResult $result) {
        return $process->command === 'bash import.sh' &&
               $process->timeout === 60;
    });
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Contracts\Process\ProcessResult;
use Illuminate\Process\PendingProcess;
use Illuminate\Support\Facades\Process;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_process_is_invoked(): void
    {
        Process::fake();

        $response = $this->get('/import');

        // Simple process assertion...
        Process::assertRan('bash import.sh');

        // Or, inspecting the process configuration...
        Process::assertRan(function (PendingProcess $process, ProcessResult $result) {
            return $process->command === 'bash import.sh' &&
                   $process->timeout === 60;
        });
    }
}
```

如先前所討論，在 `Process` 門面上叫用 `fake` 方法會指示 Laravel 一律傳回沒有輸出的成功處理程序結果。不過，您可以透過 `Process` 門面的 `result` 方法，輕鬆為模擬的處理程序指定輸出與結束代碼：

```php
Process::fake([
    '*' => Process::result(
        output: 'Test output',
        errorOutput: 'Test error output',
        exitCode: 1,
    ),
]);
```

<a name="faking-specific-processes"></a>
### 模擬特定處理程序

您可能已經在先前的範例中注意到，`Process` 門面允許您將陣列傳遞給 `fake` 方法，為每個處理程序指定不同的模擬結果。

陣列的鍵應代表您想模擬的指令模式，而其值則為對應的結果。`*` 字元可用作萬用字元。任何尚未被模擬的處理程序指令都會實際被叫用。您可以使用 `Process` 門面的 `result` 方法，為這些指令建構存根／模擬結果：

```php
Process::fake([
    'cat *' => Process::result(
        output: 'Test "cat" output',
    ),
    'ls *' => Process::result(
        output: 'Test "ls" output',
    ),
]);
```

如果您不需要自訂模擬處理程序的結束代碼或錯誤輸出，您可能會發現直接將模擬的處理程序結果指定為簡單字串更為方便：

```php
Process::fake([
    'cat *' => 'Test "cat" output',
    'ls *' => 'Test "ls" output',
]);
```

<a name="faking-process-sequences"></a>
### 模擬處理程序序列

如果您正在測試的程式碼使用相同指令叫用多個處理程序，您可能希望為每次處理程序叫用指派不同的模擬處理程序結果。您可以透過 `Process` 門面的 `sequence` 方法來達成：

```php
Process::fake([
    'ls *' => Process::sequence()
        ->push(Process::result('First invocation'))
        ->push(Process::result('Second invocation')),
]);
```

<a name="faking-asynchronous-process-lifecycles"></a>
### 模擬非同步處理程序的生命週期

到目前為止，我們主要討論的是模擬使用 `run` 方法同步叫用的處理程序。不過，如果您想要測試與透過 `start` 叫用的非同步處理程序互動的程式碼，您可能需要更精密的方式來描述您模擬的處理程序。

例如，讓我們想像以下這個會與非同步處理程序互動的路由：

```php
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Route;

Route::get('/import', function () {
    $process = Process::start('bash import.sh');

    while ($process->running()) {
        Log::info($process->latestOutput());
        Log::info($process->latestErrorOutput());
    }

    return 'Done';
});
```

為了妥善模擬此處理程序，我們需要能夠描述 `running` 方法應該傳回 `true` 多少次。此外，我們可能還想指定應依序傳回的多行輸出。為了達成此目的，我們可以使用 `Process` 門面的 `describe` 方法：

```php
Process::fake([
    'bash import.sh' => Process::describe()
        ->output('First line of standard output')
        ->errorOutput('First line of error output')
        ->output('Second line of standard output')
        ->exitCode(0)
        ->iterations(3),
]);
```

讓我們深入探討上方的範例。使用 `output` 與 `errorOutput` 方法，我們可以指定依序傳回的多行輸出。`exitCode` 方法可用來指定模擬處理程序的最終結束代碼。最後，`iterations` 方法可用來指定 `running` 方法應該傳回 `true` 的次數。

<a name="available-assertions"></a>
### 可用的斷言

如[先前所討論](#faking-processes)，Laravel 為您的功能測試提供了數個處理程序斷言。我們將在下方討論這些斷言。

<a name="assert-process-ran"></a>
#### assertRan

斷言指定的處理程序已被叫用：

```php
use Illuminate\Support\Facades\Process;

Process::assertRan('ls -la');
```

當處理程序是以引數陣列叫用時，您可以將相同的陣列傳遞給該斷言：

```php
Process::assertRan(['php', 'artisan', 'migrate']);
```

`assertRanTimes` 與 `assertDidntRun` 方法也接受陣列形式的指令。

`assertRan` 方法也接受一個閉包，該閉包會接收處理程序執行個體與處理程序結果，讓您可以檢視處理程序所設定的選項。如果此閉包傳回 `true`，該斷言就會「通過」：

```php
Process::assertRan(fn ($process, $result) =>
    $process->command === 'ls -la' &&
    $process->path === __DIR__ &&
    $process->timeout === 60
);
```

傳遞給 `assertRan` 閉包的 `$process` 是 `Illuminate\Process\PendingProcess` 的執行個體，而 `$result` 則是 `Illuminate\Contracts\Process\ProcessResult` 的執行個體。

<a name="assert-process-didnt-run"></a>
#### assertDidntRun

斷言指定的處理程序未被叫用：

```php
use Illuminate\Support\Facades\Process;

Process::assertDidntRun('ls -la');
```

與 `assertRan` 方法相同，`assertDidntRun` 方法也接受一個閉包，該閉包會接收處理程序執行個體與處理程序結果，讓您可以檢視處理程序所設定的選項。如果此閉包傳回 `true`，該斷言就會「失敗」：

```php
Process::assertDidntRun(fn (PendingProcess $process, ProcessResult $result) =>
    $process->command === 'ls -la'
);
```

<a name="assert-process-ran-times"></a>
#### assertRanTimes

斷言指定的處理程序被叫用了指定的次數：

```php
use Illuminate\Support\Facades\Process;

Process::assertRanTimes('ls -la', times: 3);
```

`assertRanTimes` 方法也接受一個閉包，該閉包會接收 `PendingProcess` 與 `ProcessResult` 執行個體，讓您可以檢視處理程序所設定的選項。如果此閉包傳回 `true`，且處理程序被叫用了指定的次數，該斷言就會「通過」：

```php
Process::assertRanTimes(function (PendingProcess $process, ProcessResult $result) {
    return $process->command === 'ls -la';
}, times: 3);
```

<a name="assert-processes-ran-in-order"></a>
#### assertRanInOrder

斷言處理程序依指定的順序被叫用：

```php
Process::assertRanInOrder([
    'git fetch',
    'composer install',
]);
```

與其他處理程序斷言相同，`assertRanInOrder` 方法接受指令字串、指令引數陣列或閉包。

<a name="preventing-stray-processes"></a>
### 防止未預期的處理程序

如果您想確保在個別測試或整個測試套件中，所有被叫用的處理程序都已被模擬，您可以呼叫 `preventStrayProcesses` 方法。呼叫此方法之後，任何沒有對應模擬結果的處理程序都會擲出例外，而不是啟動實際的處理程序：

```php
use Illuminate\Support\Facades\Process;

Process::preventStrayProcesses();

Process::fake([
    'ls *' => 'Test output...',
]);

// Fake response is returned...
Process::run('ls -la');

// An exception is thrown...
Process::run('bash import.sh');
```
