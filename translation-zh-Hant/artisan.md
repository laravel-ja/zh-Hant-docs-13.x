# Artisan 主控台

- [簡介](#introduction)
    - [Tinker（REPL）](#tinker)
- [撰寫指令](#writing-commands)
    - [產生指令](#generating-commands)
    - [指令結構](#command-structure)
    - [閉包指令](#closure-commands)
    - [可隔離指令](#isolatable-commands)
- [定義預期輸入](#defining-input-expectations)
    - [引數](#arguments)
    - [選項](#options)
    - [輸入陣列](#input-arrays)
    - [輸入說明](#input-descriptions)
    - [提示缺少的輸入](#prompting-for-missing-input)
- [指令 I/O](#command-io)
    - [擷取輸入](#retrieving-input)
    - [提示輸入](#prompting-for-input)
    - [寫入輸出](#writing-output)
- [註冊指令](#registering-commands)
- [以程式設計方式執行指令](#programmatically-executing-commands)
    - [從其他指令呼叫指令](#calling-commands-from-other-commands)
- [訊號處理](#signal-handling)
- [dev 指令](#the-dev-command)
    - [自訂 dev 處理程序](#customizing-dev-processes)
    - [篩選 dev 處理程序](#filtering-dev-processes)
- [自訂存根](#stub-customization)
- [事件](#events)

<a name="introduction"></a>
## 簡介

Artisan 是 Laravel 內附的命令列介面。Artisan 以 `artisan` 指令碼的形式存在於您應用程式的根目錄，並提供許多實用的指令，供您在建置應用程式時使用。若要檢視所有可用的 Artisan 指令清單，您可以使用 `list` 指令：

```shell
php artisan list
```

每個指令也都包含一個「說明」畫面，用來顯示並描述該指令可用的引數與選項。若要檢視說明畫面，請在指令名稱前加上 `help`：

```shell
php artisan help migrate
```

<a name="laravel-sail"></a>
#### Laravel Sail

如果您使用 [Laravel Sail](/docs/{{version}}/sail) 作為您的本地開發環境，請記得使用 `sail` 命令列來叫用 Artisan 指令。Sail 會在您應用程式的 Docker 容器內執行您的 Artisan 指令：

```shell
./vendor/bin/sail artisan list
```

<a name="tinker"></a>
### Tinker（REPL）

[Laravel Tinker](https://github.com/laravel/tinker) 是 Laravel 框架的強大 REPL，由 [PsySH](https://github.com/bobthecow/psysh) 套件提供支援。

<a name="installation"></a>
#### 安裝

所有 Laravel 應用程式預設都內含 Tinker。不過，如果您先前已將其從應用程式中移除，您可以使用 Composer 重新安裝 Tinker：

```shell
composer require laravel/tinker
```

> [!NOTE]
> 想要在與您的 Laravel 應用程式互動時享有熱重新載入、多行程式碼編輯與自動補全嗎？請查看 [Tinkerwell](https://tinkerwell.app)！

<a name="usage"></a>
#### 用法

Tinker 可讓您在命令列上與整個 Laravel 應用程式互動，包括您的 Eloquent 模型、任務、事件等。若要進入 Tinker 環境，請執行 `tinker` Artisan 指令：

```shell
php artisan tinker
```

您可以使用 `vendor:publish` 指令來發佈 Tinker 的設定檔：

```shell
php artisan vendor:publish --provider="Laravel\Tinker\TinkerServiceProvider"
```

> [!WARNING]
> `dispatch` 輔助函式與 `Dispatchable` 類別上的 `dispatch` 方法依賴垃圾回收來將任務放入佇列。因此，在使用 Tinker 時，您應該使用 `Bus::dispatch` 或 `Queue::push` 來派送任務。

<a name="command-allow-list"></a>
#### 指令允許清單

Tinker 使用「允許」清單來決定哪些 Artisan 指令可以在其 shell 中執行。根據預設，您可以執行 `clear-compiled`、`down`、`env`、`inspire`、`migrate`、`migrate:install`、`up` 與 `optimize` 指令。如果您想允許更多指令，可以將它們加入 `tinker.php` 設定檔中的 `commands` 陣列：

```php
'commands' => [
    // App\Console\Commands\ExampleCommand::class,
],
```

<a name="classes-that-should-not-be-aliased"></a>
#### 不應設定別名的類別

通常，Tinker 會在您於 Tinker 中與類別互動時自動為它們設定別名。不過，您可能希望某些類別永遠不要設定別名。您可以將這些類別列出在 `tinker.php` 設定檔的 `dont_alias` 陣列中來達成：

```php
'dont_alias' => [
    App\Models\User::class,
],
```

<a name="writing-commands"></a>
## 撰寫指令

除了 Artisan 內附的指令之外，您也可以建立自己的自訂指令。指令通常存放在 `app/Console/Commands` 目錄中；不過，只要您指示 Laravel [掃描其他目錄以尋找 Artisan 指令](#registering-commands)，您就可以自由選擇自己的存放位置。

<a name="generating-commands"></a>
### 產生指令

若要建立新指令，您可以使用 `make:command` Artisan 指令。此指令會在 `app/Console/Commands` 目錄中建立新的指令類別。如果您的應用程式中沒有這個目錄，請別擔心——您第一次執行 `make:command` Artisan 指令時就會建立它：

```shell
php artisan make:command SendEmails
```

<a name="command-structure"></a>
### 指令結構

產生指令後，您應該使用 `Signature` 與 `Description` 屬性來定義指令的簽章與說明。`Signature` 屬性也可讓您定義[指令的預期輸入](#defining-input-expectations)。當您的指令被執行時，會呼叫 `handle` 方法。您可以將指令的邏輯放在這個方法中。

以下是一個指令的範例。我們可以透過指令的 `handle` 方法要求任何需要的相依性。Laravel [服務容器](/docs/{{version}}/container) 會自動注入在此方法簽章中以型別提示的所有相依性：

```php
<?php

namespace App\Console\Commands;

use App\Models\User;
use App\Support\DripEmailer;
use Illuminate\Console\Attributes\Description;
use Illuminate\Console\Attributes\Signature;
use Illuminate\Console\Command;

#[Signature('mail:send {user}')]
#[Description('Send a marketing email to a user')]
class SendEmails extends Command
{
    /**
     * Execute the console command.
     */
    public function handle(DripEmailer $drip): void
    {
        $drip->send(User::find($this->argument('user')));
    }
}
```

> [!NOTE]
> 為了提高程式碼的重用性，建議讓主控台指令保持簡潔，並讓它們交由應用程式服務來完成任務。在上面的範例中，請注意我們注入了一個服務類別，來執行寄送電子郵件的「繁重工作」。

<a name="exit-codes"></a>
#### 結束代碼

如果 `handle` 方法沒有傳回任何內容且指令執行成功，指令會以結束代碼 `0` 結束，表示成功。不過，`handle` 方法可以選擇性地傳回一個整數，以手動指定指令的結束代碼：

```php
$this->error('Something went wrong.');

return 1;
```

如果您想從指令內的任何方法「讓指令失敗」，您可以使用 `fail` 方法。`fail` 方法會立即中止指令的執行並傳回結束代碼 `1`：

```php
$this->fail('Something went wrong.');
```

<a name="closure-commands"></a>
### 閉包指令

以閉包為基礎的指令提供了將主控台指令定義為類別的另一種方式。就如同路由閉包是控制器的替代方案，您可以將指令閉包視為指令類別的替代方案。

儘管 `routes/console.php` 檔案並未定義 HTTP 路由，它定義了您應用程式的主控台進入點（路由）。在這個檔案中，您可以使用 `Artisan::command` 方法定義所有以閉包為基礎的主控台指令。`command` 方法接受兩個引數：[指令簽章](#defining-input-expectations) 以及一個接收指令引數與選項的閉包：

```php
Artisan::command('mail:send {user}', function (string $user) {
    $this->info("Sending email to: {$user}!");
});
```

此閉包會繫結至底層的指令執行個體，因此您可以完整存取您在一般完整指令類別上所能使用的所有輔助方法。

<a name="type-hinting-dependencies"></a>
#### 以型別提示相依性

除了接收指令的引數與選項之外，指令閉包也可以透過型別提示宣告想從[服務容器](/docs/{{version}}/container)解析的額外相依性：

```php
use App\Models\User;
use App\Support\DripEmailer;
use Illuminate\Support\Facades\Artisan;

Artisan::command('mail:send {user}', function (DripEmailer $drip, string $user) {
    $drip->send(User::find($user));
});
```

<a name="closure-command-descriptions"></a>
#### 閉包指令說明

定義以閉包為基礎的指令時，您可以使用 `purpose` 方法為指令加上說明。當您執行 `php artisan list` 或 `php artisan help` 指令時，就會顯示這段說明：

```php
Artisan::command('mail:send {user}', function (string $user) {
    // ...
})->purpose('Send a marketing email to a user');
```

<a name="isolatable-commands"></a>
### 可隔離指令

> [!WARNING]
> 若要使用此功能，您的應用程式必須使用 `memcached`、`redis`、`dynamodb`、`database`、`file` 或 `array` 快取驅動程式作為應用程式的預設快取驅動程式。此外，所有伺服器都必須與同一個中央快取伺服器通訊。

有時您可能希望確保同一個指令一次只能有一個執行個體在執行。若要達成這一點，您可以在指令類別上實作 `Illuminate\Contracts\Console\Isolatable` 介面：

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Contracts\Console\Isolatable;

class SendEmails extends Command implements Isolatable
{
    // ...
}
```

當您將指令標記為 `Isolatable` 時，Laravel 會自動讓 `--isolated` 選項可供該指令使用，而不需要在指令的選項中明確宣告。當指令以該選項叫用時，Laravel 會確保該指令沒有其他執行個體正在執行。Laravel 的作法是使用應用程式的預設快取驅動程式嘗試取得原子鎖定。如果該指令的其他執行個體正在執行，指令將不會執行；不過，指令仍會以成功的結束狀態碼結束：

```shell
php artisan mail:send 1 --isolated
```

如果您想指定指令在無法執行時應傳回的結束狀態碼，您可以透過 `isolated` 選項提供所需的狀態碼：

```shell
php artisan mail:send 1 --isolated=12
```

<a name="lock-id"></a>
#### 鎖定 ID

根據預設，Laravel 會使用指令的名稱來產生字串鍵，用於在您應用程式的快取中取得原子鎖定。不過，您可以定義 Artisan 指令類別上的 `isolatableId` 方法來自訂此鍵，讓您可以將指令的引數或選項整合進鍵中：

```php
/**
 * Get the isolatable ID for the command.
 */
public function isolatableId(): string
{
    return $this->argument('user');
}
```

<a name="lock-expiration-time"></a>
#### 鎖定到期時間

根據預設，隔離鎖定會在指令執行完成後到期。或者，如果指令被中斷而無法完成，鎖定會在一小時後到期。不過，您可以定義指令上的 `isolationLockExpiresAt` 方法來調整鎖定的到期時間：

```php
use DateTimeInterface;
use DateInterval;

/**
 * Determine when an isolation lock expires for the command.
 */
public function isolationLockExpiresAt(): DateTimeInterface|DateInterval
{
    return now()->plus(minutes: 5);
}
```

<a name="defining-input-expectations"></a>
## 定義預期輸入

撰寫主控台指令時，通常會透過引數或選項來收集使用者的輸入。Laravel 讓您可以使用指令上的 `signature` 屬性，非常方便地定義您預期從使用者取得的輸入。`signature` 屬性讓您以單一、具表達力且類似路由的語法，定義指令的名稱、引數與選項。

<a name="arguments"></a>
### 引數

所有由使用者提供的引數與選項都以大括號包覆。在以下範例中，指令定義了一個必要的引數 `user`：

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send {user}';
```

您也可以讓引數成為選用的，或為引數定義預設值：

```php
// Optional argument...
'mail:send {user?}'

// Optional argument with default value...
'mail:send {user=foo}'
```

<a name="options"></a>
### 選項

選項與引數一樣，是另一種形式的使用者輸入。當選項透過命令列提供時，會以兩個連字號（`--`）為前綴。選項有兩種：接受值的選項與不接受值的選項。不接受值的選項可作為布林「開關」。讓我們看一個這類選項的範例：

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send {user} {--queue}';
```

在此範例中，叫用 Artisan 指令時可以指定 `--queue` 開關。如果傳入 `--queue` 開關，該選項的值會是 `true`。否則，值會是 `false`：

```shell
php artisan mail:send 1 --queue
```

<a name="options-with-values"></a>
#### 帶值的選項

接下來，讓我們看一個需要值的選項。如果使用者必須為選項指定值，您應該在選項名稱後面加上 `=` 符號：

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send {user} {--queue=}';
```

在此範例中，使用者可以像這樣為選項傳入值。如果叫用指令時未指定該選項，其值會是 `null`：

```shell
php artisan mail:send 1 --queue=default
```

您可以在選項名稱後面指定預設值，來為選項指派預設值。如果使用者沒有傳入選項值，就會使用預設值：

```php
'mail:send {user} {--queue=default}'
```

<a name="option-shortcuts"></a>
#### 選項捷徑

定義選項時若要指派捷徑，您可以在選項名稱前指定捷徑，並使用 `|` 字元作為分隔符號，將捷徑與完整選項名稱分開：

```php
'mail:send {user} {--Q|queue=}'
```

在終端機上叫用指令時，選項捷徑應以單一連字號為前綴，且為選項指定值時不應包含 `=` 字元：

```shell
php artisan mail:send 1 -Qdefault
```

<a name="input-arrays"></a>
### 輸入陣列

如果您想定義可接受多個輸入值的引數或選項，您可以使用 `*` 字元。首先，讓我們看一個指定這類引數的範例：

```php
'mail:send {user*}'
```

執行此指令時，`user` 引數可以依序傳遞到命令列。例如，下列指令會將 `user` 的值設定為以 `1` 與 `2` 為其值的陣列：

```shell
php artisan mail:send 1 2
```

此 `*` 字元可以與選用引數定義合併使用，以允許零個或多個引數執行個體：

```php
'mail:send {user?*}'
```

<a name="option-arrays"></a>
#### 選項陣列

定義可接受多個輸入值的選項時，傳遞給指令的每個選項值都應以選項名稱作為前綴：

```php
'mail:send {--id=*}'
```

這類指令可以透過傳入多個 `--id` 引數來叫用：

```shell
php artisan mail:send --id=1 --id=2
```

<a name="input-descriptions"></a>
### 輸入說明

您可以使用冒號將引數名稱與說明分開，來為輸入引數與選項指派說明。如果您需要多一點空間來定義指令，可以隨意將定義分散到多行：

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send
                        {user : The ID of the user}
                        {--queue : Whether the job should be queued}';
```

<a name="prompting-for-missing-input"></a>
### 提示缺少的輸入

如果您的指令包含必要的引數，而使用者未提供這些引數，使用者會收到錯誤訊息。或者，您可以透過實作 `PromptsForMissingInput` 介面，將指令設定為在缺少必要引數時自動提示使用者：

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Contracts\Console\PromptsForMissingInput;

class SendEmails extends Command implements PromptsForMissingInput
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'mail:send {user}';

    // ...
}
```

如果 Laravel 需要向使用者收集必要的引數，它會根據引數名稱或說明巧妙地措辭問題，自動向使用者詢問該引數。如果您想自訂用來收集必要引數的問題，您可以實作 `promptForMissingArgumentsUsing` 方法，傳回以引數名稱為鍵的問題陣列：

```php
/**
 * Prompt for missing input arguments using the returned questions.
 *
 * @return array<string, string>
 */
protected function promptForMissingArgumentsUsing(): array
{
    return [
        'user' => 'Which user ID should receive the mail?',
    ];
}
```

您也可以使用包含問題與預留位置文字的元組來提供預留位置文字：

```php
return [
    'user' => ['Which user ID should receive the mail?', 'E.g. 123'],
];
```

如果您想完全控制提示，您可以提供一個閉包，用來提示使用者並傳回他們的回答：

```php
use App\Models\User;
use function Laravel\Prompts\search;

// ...

return [
    'user' => fn () => search(
        label: 'Search for a user:',
        placeholder: 'E.g. Taylor Otwell',
        options: fn ($value) => strlen($value) > 0
            ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
            : []
    ),
];
```

> [!NOTE]
完整的 [Laravel Prompts](/docs/{{version}}/prompts) 說明文件包含關於可用提示及其用法的額外資訊。

如果您想提示使用者選取或輸入[選項](#options)，您可以在指令的 `handle` 方法中包含提示。不過，如果您只想在使用者已因缺少引數而自動被提示時才提示他們，您可以實作 `afterPromptingForMissingArguments` 方法：

```php
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;
use function Laravel\Prompts\confirm;

// ...

/**
 * Perform actions after the user was prompted for missing arguments.
 */
protected function afterPromptingForMissingArguments(InputInterface $input, OutputInterface $output): void
{
    $input->setOption('queue', confirm(
        label: 'Would you like to queue the mail?',
        default: $this->option('queue')
    ));
}
```

<a name="command-io"></a>
## 指令 I/O

<a name="retrieving-input"></a>
### 擷取輸入

在指令執行期間，您可能需要存取指令所接受的引數與選項的值。若要這麼做，您可以使用 `argument` 與 `option` 方法。如果引數或選項不存在，將傳回 `null`：

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $userId = $this->argument('user');
}
```

如果您需要以 `array` 擷取所有引數，請呼叫 `arguments` 方法：

```php
$arguments = $this->arguments();
```

擷取選項就跟擷取引數一樣容易，只要使用 `option` 方法即可。若要將所有選項擷取為陣列，請呼叫 `options` 方法：

```php
// Retrieve a specific option...
$queueName = $this->option('queue');

// Retrieve all options as an array...
$options = $this->options();
```

您可以使用 `input` 方法，將指令的引數與選項擷取為 `Illuminate\Console\CommandInput` 執行個體，它提供與 HTTP 請求及其他資料容器相同的具型別存取器：

```php
use App\Enums\ReportType;

/**
 * Execute the console command.
 */
public function handle(): void
{
    $input = $this->input()->date('from');

    // ...
}
```

`input` 方法也可以用來從引數或選項中擷取單一輸入值：

```php
$queue = $this->input('queue', 'default');
```

<a name="prompting-for-input"></a>
### 提示輸入

> [!NOTE]
> [Laravel Prompts](/docs/{{version}}/prompts) 是一個 PHP 套件，用於為您的命令列應用程式加入美觀且易於使用的表單，並具備類似瀏覽器的功能，包括預留位置文字與驗證。

除了顯示輸出之外，您也可以在指令執行期間要求使用者提供輸入。`ask` 方法會以指定的問題提示使用者，接受他們的輸入，然後將使用者的輸入傳回您的指令：

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $name = $this->ask('What is your name?');

    // ...
}
```

`ask` 方法也接受一個選用的第二個引數，用來指定在未提供使用者輸入時應傳回的預設值：

```php
$name = $this->ask('What is your name?', 'Taylor');
```

`secret` 方法與 `ask` 類似，但使用者在主控台中輸入時看不到自己輸入的內容。當您要詢問密碼等敏感資訊時，這個方法很有用：

```php
$password = $this->secret('What is the password?');
```

<a name="asking-for-confirmation"></a>
#### 要求確認

如果您需要向使用者詢問簡單的「是或否」確認，您可以使用 `confirm` 方法。根據預設，此方法會傳回 `false`。不過，如果使用者在提示後輸入 `y` 或 `yes`，方法會傳回 `true`。

```php
if ($this->confirm('Do you wish to continue?')) {
    // ...
}
```

如有必要，您可以將 `true` 作為第二個引數傳遞給 `confirm` 方法，指定確認提示預設應傳回 `true`：

```php
if ($this->confirm('Do you wish to continue?', true)) {
    // ...
}
```

<a name="auto-completion"></a>
#### 自動補全

`anticipate` 方法可用於為可能的選擇提供自動補全。無論自動補全的提示為何，使用者仍然可以提供任何回答：

```php
$name = $this->anticipate('What is your name?', ['Taylor', 'Dayle']);
```

或者，您可以將閉包作為第二個引數傳遞給 `anticipate` 方法。每當使用者輸入一個字元時，就會呼叫該閉包。閉包應接受一個包含使用者目前為止輸入內容的字串參數，並傳回可供自動補全的選項陣列：

```php
use App\Models\Address;

$name = $this->anticipate('What is your address?', function (string $input) {
    return Address::whereLike('name', "{$input}%")
        ->limit(5)
        ->pluck('name')
        ->all();
});
```

<a name="multiple-choice-questions"></a>
#### 多選題

如果您在提問時需要提供一組預先定義的選項給使用者，您可以使用 `choice` 方法。您可以將索引作為第三個引數傳遞給方法，來設定未選擇任何選項時應傳回之預設值的陣列索引：

```php
$name = $this->choice(
    'What is your name?',
    ['Taylor', 'Dayle'],
    $defaultIndex
);
```

此外，`choice` 方法接受選用的第四與第五個引數，用來決定選取有效回應的最大嘗試次數，以及是否允許多重選取：

```php
$name = $this->choice(
    'What is your name?',
    ['Taylor', 'Dayle'],
    $defaultIndex,
    $maxAttempts = null,
    $allowMultipleSelections = false
);
```

<a name="writing-output"></a>
### 寫入輸出

若要將輸出傳送到主控台，您可以使用 `line`、`newLine`、`info`、`comment`、`question`、`warn`、`alert` 與 `error` 方法。這些方法都會依其用途使用適當的 ANSI 色彩。例如，讓我們向使用者顯示一些一般資訊。通常，`info` 方法會在主控台中以綠色文字顯示：

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    // ...

    $this->info('The command was successful!');
}
```

若要顯示錯誤訊息，請使用 `error` 方法。錯誤訊息文字通常以紅色顯示：

```php
$this->error('Something went wrong!');
```

您可以使用 `line` 方法來顯示純文字、無色彩的內容：

```php
$this->line('Display this on the screen');
```

您可以使用 `newLine` 方法來顯示空白行：

```php
// Write a single blank line...
$this->newLine();

// Write three blank lines...
$this->newLine(3);
```

<a name="tables"></a>
#### 表格

`table` 方法讓您可以輕鬆地正確格式化多個資料列 / 欄位的資料。您只需要提供資料表的欄位名稱與資料，Laravel 就會自動為您計算出表格適當的寬度與高度：

```php
use App\Models\User;

$this->table(
    ['Name', 'Email'],
    User::all(['name', 'email'])->toArray()
);
```

<a name="progress-bars"></a>
#### 進度條

對於長時間執行的任務，顯示一個告知使用者任務完成程度的進度條可能會很有幫助。使用 `withProgressBar` 方法，Laravel 會顯示進度條，並在對指定的可迭代值進行每次迭代時推進其進度：

```php
use App\Models\User;

$users = $this->withProgressBar(User::all(), function (User $user) {
    $this->performTask($user);
});
```

有時，您可能需要以更手動的方式控制進度條的推進。首先，定義處理程序將迭代的總步數。然後，在處理完每個項目之後推進進度條：

```php
$users = App\Models\User::all();

$bar = $this->output->createProgressBar(count($users));

$bar->start();

foreach ($users as $user) {
    $this->performTask($user);

    $bar->advance();
}

$bar->finish();
```

> [!NOTE]
> 如需更多進階選項，請查看 [Symfony 進度條元件說明文件](https://symfony.com/doc/current/components/console/helpers/progressbar.html)。

<a name="registering-commands"></a>
## 註冊指令

根據預設，Laravel 會自動註冊 `app/Console/Commands` 目錄中的所有指令。不過，您可以使用應用程式 `bootstrap/app.php` 檔案中的 `withCommands` 方法，指示 Laravel 掃描其他目錄以尋找 Artisan 指令：

```php
->withCommands([
    __DIR__.'/../app/Domain/Orders/Commands',
])
```

如有必要，您也可以將指令的類別名稱提供給 `withCommands` 方法，手動註冊指令：

```php
use App\Domain\Orders\Commands\SendEmails;

->withCommands([
    SendEmails::class,
])
```

當 Artisan 啟動時，您應用程式中的所有指令都會由[服務容器](/docs/{{version}}/container)解析，並註冊到 Artisan。

<a name="programmatically-executing-commands"></a>
## 以程式設計方式執行指令

有時您可能希望在 CLI 之外執行 Artisan 指令。例如，您可能希望從路由或控制器執行 Artisan 指令。您可以透過 `Artisan` 門面上的 `call` 方法來達成。`call` 方法接受指令的簽章名稱或類別名稱作為第一個引數，以及指令參數的陣列作為第二個引數。此方法會傳回結束代碼：

```php
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;

Route::post('/user/{user}/mail', function (string $user) {
    $exitCode = Artisan::call('mail:send', [
        'user' => $user, '--queue' => 'default'
    ]);

    // ...
});
```

或者，您可以將整個 Artisan 指令作為字串傳遞給 `call` 方法：

```php
Artisan::call('mail:send 1 --queue=default');
```

<a name="passing-array-values"></a>
#### 傳遞陣列值

如果您的指令定義了可接受陣列的選項，您可以將值陣列傳遞給該選項：

```php
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;

Route::post('/mail', function () {
    $exitCode = Artisan::call('mail:send', [
        '--id' => [5, 13]
    ]);
});
```

<a name="passing-boolean-values"></a>
#### 傳遞布林值

如果您需要為不接受字串值的選項指定值，例如 `migrate:refresh` 指令上的 `--force` 旗標，您應該傳遞 `true` 或 `false` 作為該選項的值：

```php
$exitCode = Artisan::call('migrate:refresh', [
    '--force' => true,
]);
```

<a name="queueing-artisan-commands"></a>
#### 將 Artisan 指令排入佇列

使用 `Artisan` 門面上的 `queue` 方法，您甚至可以將 Artisan 指令排入佇列，讓它們由您的[佇列工作者](/docs/{{version}}/queues)在背景處理。在使用此方法之前，請確認您已設定佇列並正在執行佇列監聽器：

```php
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;

Route::post('/user/{user}/mail', function (string $user) {
    Artisan::queue('mail:send', [
        'user' => $user, '--queue' => 'default'
    ]);

    // ...
});
```

使用 `onConnection` 與 `onQueue` 方法，您可以指定 Artisan 指令應派送至哪個連線或佇列：

```php
Artisan::queue('mail:send', [
    'user' => 1, '--queue' => 'default'
])->onConnection('redis')->onQueue('commands');
```

<a name="calling-commands-from-other-commands"></a>
### 從其他指令呼叫指令

有時您可能希望從既有的 Artisan 指令呼叫其他指令。您可以使用 `call` 方法來這麼做。這個 `call` 方法接受指令名稱以及指令引數 / 選項的陣列：

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $this->call('mail:send', [
        'user' => 1, '--queue' => 'default'
    ]);

    // ...
}
```

如果您想呼叫另一個主控台指令並抑制其所有輸出，您可以使用 `callSilently` 方法。`callSilently` 方法具有與 `call` 方法相同的簽章：

```php
$this->callSilently('mail:send', [
    'user' => 1, '--queue' => 'default'
]);
```

<a name="signal-handling"></a>
## 訊號處理

您可能知道，作業系統允許將訊號傳送給執行中的處理程序。例如，`SIGTERM` 訊號是作業系統要求程式優雅地終止的方式。如果您想在您的 Artisan 主控台指令中監聽訊號，並在訊號發生時執行程式碼，您可以使用 `trap` 方法：

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $this->trap(SIGTERM, fn () => $this->shouldKeepRunning = false);

    while ($this->shouldKeepRunning) {
        // ...
    }
}
```

若要同時監聽多個訊號，您可以將訊號陣列提供給 `trap` 方法：

```php
$this->trap([SIGTERM, SIGQUIT], function (int $signal) {
    $this->shouldKeepRunning = false;

    dump($signal); // SIGTERM / SIGQUIT
});
```

<a name="the-dev-command"></a>
## dev 指令

`dev` Artisan 指令會在單一終端機視窗中啟動本地開發所需的所有處理程序。根據預設，它會同時執行 PHP 開發伺服器、佇列工作者、透過 [Pail](/docs/{{version}}/logging#tailing-log-messages-using-pail) 進行的日誌追蹤，以及 Vite 資源編譯：

```shell
php artisan dev
```

在底層，`dev` 指令使用 `@laravel/multiplex` npm 套件來管理這些處理程序，為每個處理程序提供自己的分頁，並具備可搜尋、可捲動的輸出。每個處理程序都有標籤與色彩編碼，讓您可以輕鬆區分各處理程序。如果處理程序當機，它會自動重新啟動，而當您結束時，所有輸出都會寫回您的終端機，因此不會遺失任何內容。

> [!NOTE]
> `dev` 指令需要 Node 22.13 或更新版本。在 Windows 上，它會改為使用 `concurrently` npm 套件，且無法使用分頁介面。

預設的處理程序如下：

| 名稱 | 指令 |
| --- | --- |
| `server` | `php artisan serve` |
| `queue` | `php artisan queue:listen --tries=1 --timeout=0` |
| `logs` | `php artisan pail --timeout=0` |
| `vite` | `npm run dev` |

> [!NOTE]
> `vite` 處理程序會自動偵測您的 Node 套件管理員（npm、pnpm、Yarn 或 Bun），並使用適當的執行指令。

<a name="customizing-dev-processes"></a>
### 自訂 dev 處理程序

您可以使用 `DevCommands` 類別來自訂 `dev` 指令所執行的處理程序，通常是在您應用程式 `AppServiceProvider` 的 `boot` 方法中。`register` 方法接受指令字串與一個選用的名稱：

```php
use Illuminate\Foundation\DevCommands;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    DevCommands::register('some-command --flag', 'my-process');
}
```

註冊 Artisan 指令時，您可以使用 `artisan` 方法，它會自動在指令前面加上 `php artisan`：

```php
DevCommands::artisan('horizon', 'horizon');
```

同樣地，`node` 方法會在指令前面加上偵測到的套件管理員的執行指令（例如 `npm run`），而 `nodeExec` 方法會在指令前面加上套件管理員的 exec 指令（例如 `npx`）：

```php
DevCommands::node('storybook', 'storybook');

DevCommands::nodeExec('tailwindcss -i resources/css/app.css -o public/css/app.css --watch', 'tailwind');
```

如果您註冊的處理程序與預設處理程序同名，您的處理程序將會取代預設的處理程序。例如，您可以自訂伺服器處理程序以使用不同的連接埠：

```php
DevCommands::artisan('serve --host=localhost --port=9000', 'server');
```

您也可以在終端機中自訂處理程序標籤的色彩。可用的色彩方法有 `blue`、`purple`、`pink`、`orange`、`green` 與 `yellow`。您也可以將自訂的十六進位色彩傳遞給 `color` 方法：

```php
DevCommands::register('my-command', 'my-process')->green();

DevCommands::register('my-command', 'my-process')->color('#ff6347');
```

若要在不啟動處理程序的情況下查看所有已註冊的 dev 處理程序，請使用 `dev:list` 指令：

```shell
php artisan dev:list
```

<a name="restarting-failed-processes"></a>
#### 重新啟動失敗的處理程序

如果處理程序當機，Laravel 會在短暫延遲後重新啟動該處理程序，最多五次，之後才將其標記為失敗。在啟動後一秒內就停止的處理程序不會重新啟動，因為它很可能從一開始就沒有成功啟動。使用 `r` 手動重新啟動處理程序會重設計數器。

您可以使用 `--no-restart` 選項，在單次執行中停用此行為：

```shell
php artisan dev --no-restart
```

或者，您可以使用 `disableAutoRestart` 方法為整個應用程式停用此行為：

```php
DevCommands::disableAutoRestart();
```

<a name="filtering-dev-processes"></a>
### 篩選 dev 處理程序

您可以使用 `only` 方法，指示 `dev` 指令在被叫用時只執行特定處理程序。同樣地，您可以使用 `except` 方法排除特定處理程序：

```php
// Only run the server and vite processes...
DevCommands::only('server', 'vite');

// Run all processes except the queue worker...
DevCommands::except('queue');
```

您可以使用 `withoutVendorCommands` 與 `withoutDefaultCommands` 方法，排除由套件註冊的指令或 Laravel 的預設指令：

```php
DevCommands::withoutVendorCommands();

DevCommands::withoutDefaultCommands();
```

<a name="stub-customization"></a>
## 自訂存根

Artisan 主控台的 `make` 指令用於建立各種類別，例如控制器、任務、遷移與測試。這些類別是使用「存根」檔案產生的，其中的值會根據您的輸入填入。不過，您可能想對 Artisan 產生的檔案做一些小幅變更。若要達成這一點，您可以使用 `stub:publish` 指令，將最常用的存根發佈到您的應用程式，以便您自訂它們：

```shell
php artisan stub:publish
```

發佈的存根會位於您應用程式根目錄中的 `stubs` 目錄內。當您使用 Artisan 的 `make` 指令產生對應的類別時，您對這些存根所做的任何變更都會反映出來。

<a name="events"></a>
## 事件

Artisan 在執行指令時會派送三個事件：`Illuminate\Console\Events\ArtisanStarting`、`Illuminate\Console\Events\CommandStarting` 與 `Illuminate\Console\Events\CommandFinished`。`ArtisanStarting` 事件會在 Artisan 開始執行時立即派送。接著，`CommandStarting` 事件會在指令執行前立即派送。最後，`CommandFinished` 事件會在指令執行完成後派送。
