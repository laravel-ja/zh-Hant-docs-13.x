# 任務排程

- [簡介](#introduction)
- [定義排程](#defining-schedules)
    - [排程 Artisan 指令](#scheduling-artisan-commands)
    - [排程佇列任務](#scheduling-queued-jobs)
    - [排程 Shell 指令](#scheduling-shell-commands)
    - [排程頻率選項](#schedule-frequency-options)
    - [時區](#timezones)
    - [避免任務重疊](#preventing-task-overlaps)
    - [在單一伺服器上執行任務](#running-tasks-on-one-server)
    - [背景任務](#background-tasks)
    - [維護模式](#maintenance-mode)
    - [暫停排程任務](#pausing-scheduled-tasks)
    - [排程群組](#schedule-groups)
- [執行排程器](#running-the-scheduler)
    - [分鐘內排程任務](#sub-minute-scheduled-tasks)
    - [在本機執行排程器](#running-the-scheduler-locally)
- [任務輸出](#task-output)
- [任務 Hook](#task-hooks)
- [事件](#events)

<a name="introduction"></a>
## 簡介

在過去，您可能會為需要在伺服器上排程的每個任務撰寫一個 cron 設定項目。然而，這很快就會變得棘手，因為您的任務排程不再納入版本控制，而且您必須透過 SSH 連線到伺服器才能檢視現有的 cron 項目或新增額外的項目。

Laravel 的指令排程器提供了一個全新的方式來管理伺服器上的排程任務。排程器讓您能夠以流暢且富表達力的方式，在 Laravel 應用程式內部定義您的指令排程。使用排程器時，您的伺服器上只需要一個 cron 項目。您的任務排程通常定義在應用程式的 `routes/console.php` 檔案中。

<a name="defining-schedules"></a>
## 定義排程

您可以在應用程式的 `routes/console.php` 檔案中定義所有排程任務。首先，讓我們來看一個範例。在這個範例中，我們會排程一個閉包，讓它每天午夜執行。在閉包內，我們會執行資料庫查詢來清除一張資料表：

```php
<?php

use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schedule;

Schedule::call(function () {
    DB::table('recent_users')->delete();
})->daily();
```

除了使用閉包排程之外，您也可以排程[可叫用的物件](https://secure.php.net/manual/en/language.oop5.magic.php#object.invoke)。可叫用的物件是包含 `__invoke` 方法的簡單 PHP 類別：

```php
Schedule::call(new DeleteRecentUsers)->daily();
```

如果您偏好將 `routes/console.php` 檔案只保留給指令定義，您可以使用應用程式 `bootstrap/app.php` 檔案中的 `withSchedule` 方法來定義排程任務。此方法接受一個閉包，該閉包會接收排程器的執行個體：

```php
use Illuminate\Console\Scheduling\Schedule;

->withSchedule(function (Schedule $schedule) {
    $schedule->call(new DeleteRecentUsers)->daily();
})
```

如果您想檢視排程任務的概覽以及下次排定的執行時間，您可以使用 `schedule:list` Artisan 指令：

```shell
php artisan schedule:list
```

<a name="scheduling-artisan-commands"></a>
### 排程 Artisan 指令

除了排程閉包之外，您也可以排程 [Artisan 指令](/docs/{{version}}/artisan)與系統指令。例如，您可以使用 `command` 方法，以指令的名稱或類別來排程 Artisan 指令。

使用指令的類別名稱排程 Artisan 指令時，您可以傳入一個陣列，包含在叫用指令時應提供給指令的額外命令列引數：

```php
use App\Console\Commands\SendEmailsCommand;
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send Taylor --force')->daily();

Schedule::command(SendEmailsCommand::class, ['Taylor', '--force'])->daily();
```

<a name="scheduling-artisan-closure-commands"></a>
#### 排程 Artisan 閉包指令

如果您想排程由閉包定義的 Artisan 指令，您可以在指令定義之後串接與排程相關的方法：

```php
Artisan::command('delete:recent-users', function () {
    DB::table('recent_users')->delete();
})->purpose('Delete recent users')->daily();
```

如果您需要傳遞引數給閉包指令，您可以將其提供給 `schedule` 方法：

```php
Artisan::command('emails:send {user} {--force}', function ($user) {
    // ...
})->purpose('Send emails to the specified user')->schedule(['Taylor', '--force'])->daily();
```

<a name="scheduling-queued-jobs"></a>
### 排程佇列任務

`job` 方法可用於排程[佇列任務](/docs/{{version}}/queues)。此方法提供了一種便利的方式來排程佇列任務，而不需要使用 `call` 方法定義閉包來將任務排入佇列：

```php
use App\Jobs\Heartbeat;
use Illuminate\Support\Facades\Schedule;

Schedule::job(new Heartbeat)->everyFiveMinutes();
```

您可以提供選用的第二個與第三個引數給 `job` 方法，用來指定排入佇列任務時應使用的佇列名稱與佇列連線：

```php
use App\Jobs\Heartbeat;
use Illuminate\Support\Facades\Schedule;

// Dispatch the job to the "heartbeats" queue on the "sqs" connection...
Schedule::job(new Heartbeat, 'heartbeats', 'sqs')->everyFiveMinutes();
```

<a name="scheduling-shell-commands"></a>
### 排程 Shell 指令

`exec` 方法可用於向作業系統發出指令：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::exec('node /home/forge/script.js')->daily();
```

<a name="schedule-frequency-options"></a>
### 排程頻率選項

我們已經看過幾個範例，說明如何設定任務以指定的間隔執行。不過，還有更多任務排程頻率可以指派給任務：

<div class="overflow-auto">

| 方法                               | 說明                                                     |
| ---------------------------------- | -------------------------------------------------------- |
| `->cron('* * * * *');`             | 以自訂的 cron 排程執行任務。                             |
| `->everySecond();`                 | 每秒執行任務。                                           |
| `->everyTwoSeconds();`             | 每兩秒執行任務。                                         |
| `->everyFiveSeconds();`            | 每五秒執行任務。                                         |
| `->everyTenSeconds();`             | 每十秒執行任務。                                         |
| `->everyFifteenSeconds();`         | 每十五秒執行任務。                                       |
| `->everyTwentySeconds();`          | 每二十秒執行任務。                                       |
| `->everyThirtySeconds();`          | 每三十秒執行任務。                                       |
| `->everyMinute();`                 | 每分鐘執行任務。                                         |
| `->everyTwoMinutes();`             | 每兩分鐘執行任務。                                       |
| `->everyThreeMinutes();`           | 每三分鐘執行任務。                                       |
| `->everyFourMinutes();`            | 每四分鐘執行任務。                                       |
| `->everyFiveMinutes();`            | 每五分鐘執行任務。                                       |
| `->everyTenMinutes();`             | 每十分鐘執行任務。                                       |
| `->everyFifteenMinutes();`         | 每十五分鐘執行任務。                                     |
| `->everyThirtyMinutes();`          | 每三十分鐘執行任務。                                     |
| `->hourly();`                      | 每小時執行任務。                                         |
| `->hourlyAt(17);`                  | 每小時的第 17 分鐘執行任務。                             |
| `->everyOddHour($minutes = 0);`    | 每個奇數小時執行任務。                                   |
| `->everyTwoHours($minutes = 0);`   | 每兩小時執行任務。                                       |
| `->everyThreeHours($minutes = 0);` | 每三小時執行任務。                                       |
| `->everyFourHours($minutes = 0);`  | 每四小時執行任務。                                       |
| `->everySixHours($minutes = 0);`   | 每六小時執行任務。                                       |
| `->daily();`                       | 每天午夜執行任務。                                       |
| `->dailyAt('13:00');`              | 每天 13:00 執行任務。                                    |
| `->twiceDaily(1, 13);`             | 每天 1:00 與 13:00 執行任務。                            |
| `->twiceDailyAt(1, 13, 15);`       | 每天 1:15 與 13:15 執行任務。                            |
| `->daysOfMonth([1, 10, 20]);`      | 在每月的特定日期執行任務。                               |
| `->weekly();`                      | 每週日 00:00 執行任務。                                  |
| `->weeklyOn(1, '8:00');`           | 每週一 8:00 執行任務。                                   |
| `->monthly();`                     | 每月第一天 00:00 執行任務。                              |
| `->monthlyOn(4, '15:00');`         | 每月 4 日 15:00 執行任務。                               |
| `->twiceMonthly(1, 16, '13:00');`  | 每月 1 日與 16 日 13:00 執行任務。                       |
| `->lastDayOfMonth('15:00');`       | 在每月最後一天 15:00 執行任務。                          |
| `->quarterly();`                   | 每季第一天 00:00 執行任務。                              |
| `->quarterlyOn(4, '14:00');`       | 每季 4 日 14:00 執行任務。                               |
| `->yearly();`                      | 每年第一天 00:00 執行任務。                              |
| `->yearlyOn(6, 1, '17:00');`       | 每年 6 月 1 日 17:00 執行任務。                          |
| `->timezone('America/New_York');`  | 設定任務的時區。                                         |

</div>

這些方法可以與額外的條件約束組合，建立更精細調整的排程，使其只在每週的特定日期執行。例如，您可以排程指令每週一執行：

```php
use Illuminate\Support\Facades\Schedule;

// Run once per week on Monday at 1 PM...
Schedule::call(function () {
    // ...
})->weekly()->mondays()->at('13:00');

// Run hourly from 8 AM to 5 PM on weekdays...
Schedule::command('foo')
    ->weekdays()
    ->hourly()
    ->timezone('America/Chicago')
    ->between('8:00', '17:00');
```

其他排程條件約束的清單如下：

<div class="overflow-auto">

| 方法                                     | 說明                                                   |
| ---------------------------------------- | ------------------------------------------------------ |
| `->weekdays();`                          | 將任務限制在平日執行。                                 |
| `->weekends();`                          | 將任務限制在週末執行。                                 |
| `->sundays();`                           | 將任務限制在週日執行。                                 |
| `->mondays();`                           | 將任務限制在週一執行。                                 |
| `->tuesdays();`                          | 將任務限制在週二執行。                                 |
| `->wednesdays();`                        | 將任務限制在週三執行。                                 |
| `->thursdays();`                         | 將任務限制在週四執行。                                 |
| `->fridays();`                           | 將任務限制在週五執行。                                 |
| `->saturdays();`                         | 將任務限制在週六執行。                                 |
| `->days(array\|mixed);`                  | 將任務限制在特定的日子。                               |
| `->between($startTime, $endTime);`       | 將任務限制在開始與結束時間之間執行。                   |
| `->unlessBetween($startTime, $endTime);` | 將任務限制為不在開始與結束時間之間執行。               |
| `->when(Closure);`                       | 根據真值測試限制任務。                                 |
| `->environments($env);`                  | 將任務限制在特定環境執行。                             |

</div>

<a name="day-constraints"></a>
#### 星期條件約束

`days` 方法可用於將任務的執行限制在每週的特定日子。例如，您可以排程指令在每週日與週三每小時執行：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->hourly()
    ->days([0, 3]);
```

或者，您可以在定義任務應執行的日子時，使用 `Illuminate\Console\Scheduling\Schedule` 類別上可用的常數：

```php
use Illuminate\Support\Facades;
use Illuminate\Console\Scheduling\Schedule;

Facades\Schedule::command('emails:send')
    ->hourly()
    ->days([Schedule::SUNDAY, Schedule::WEDNESDAY]);
```

<a name="between-time-constraints"></a>
#### 時間範圍條件約束

`between` 方法可用於根據一天中的時間來限制任務的執行：

```php
Schedule::command('emails:send')
    ->hourly()
    ->between('7:00', '22:00');
```

同樣地，`unlessBetween` 方法可用於排除任務在某段時間內的執行：

```php
Schedule::command('emails:send')
    ->hourly()
    ->unlessBetween('23:00', '4:00');
```

<a name="truth-test-constraints"></a>
#### 真值測試條件約束

`when` 方法可用於根據指定真值測試的結果來限制任務的執行。換句話說，如果指定的閉包傳回 `true`，只要沒有其他條件約束阻止任務執行，該任務就會執行：

```php
Schedule::command('emails:send')->daily()->when(function () {
    return true;
});
```

`skip` 方法可視為 `when` 的反面。如果 `skip` 方法傳回 `true`，排程任務就不會被執行：

```php
Schedule::command('emails:send')->daily()->skip(function () {
    return true;
});
```

當串接多個 `when` 方法時，排程指令只有在所有 `when` 條件都傳回 `true` 時才會執行。

<a name="environment-constraints"></a>
#### 環境條件約束

`environments` 方法可用於只在指定的環境（由 `APP_ENV` [環境變數](/docs/{{version}}/configuration#environment-configuration)定義）執行任務：

```php
Schedule::command('emails:send')
    ->daily()
    ->environments(['staging', 'production']);
```

<a name="timezones"></a>
### 時區

使用 `timezone` 方法，您可以指定排程任務的時間應在指定的時區內解讀：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('report:generate')
    ->timezone('America/New_York')
    ->at('2:00');
```

如果您反覆地為所有排程任務指派相同的時區，您可以在應用程式的 `app` 設定檔中定義 `schedule_timezone` 選項，來指定應指派給所有排程的時區：

```php
'timezone' => 'UTC',

'schedule_timezone' => 'America/Chicago',
```

> [!WARNING]
> 請記住，部分時區會使用日光節約時間。當日光節約時間發生變更時，您的排程任務可能會執行兩次，甚至完全不會執行。因此，我們建議盡可能避免使用時區排程。

<a name="preventing-task-overlaps"></a>
### 避免任務重疊

依預設，即使前一個任務執行個體仍在執行，排程任務仍會被執行。為了避免這種情況，您可以使用 `withoutOverlapping` 方法：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')->withoutOverlapping();
```

在這個範例中，`emails:send` [Artisan 指令](/docs/{{version}}/artisan)若尚未在執行，會每分鐘執行一次。如果您有執行時間差異極大的任務，使得您無法準確預測特定任務需要多久時間，`withoutOverlapping` 方法就特別有用。

如有需要，您可以指定必須經過多少分鐘後，「避免重疊」的鎖定才會到期。依預設，鎖定會在 24 小時後到期：

```php
Schedule::command('emails:send')->withoutOverlapping(10);
```

在幕後，`withoutOverlapping` 方法會利用應用程式的[快取](/docs/{{version}}/cache)來取得鎖定。如有必要，您可以使用 `schedule:clear-cache` Artisan 指令清除這些快取鎖定。這通常只有在任務因未預期的伺服器問題而卡住時才需要。

<a name="running-tasks-on-one-server"></a>
### 在單一伺服器上執行任務

> [!WARNING]
> 若要使用此功能，您的應用程式必須使用 `database`、`memcached`、`dynamodb` 或 `redis` 快取驅動程式作為應用程式的預設快取驅動程式。此外，所有伺服器都必須與同一個中央快取伺服器通訊。

如果應用程式的排程器在多個伺服器上執行，您可以將排程的任務限制為只在單一伺服器上執行。例如，假設您有一個排程任務，會在每週五晚上產生新報表。如果任務排程器在三部工作者伺服器上執行，該排程任務會在三部伺服器上執行，並產生三次報表。這可不妙！

若要指出任務應只在一部伺服器上執行，請在定義排程任務時使用 `onOneServer` 方法。最先取得任務的伺服器會在該任務上取得原子鎖定，以防止其他伺服器同時執行相同任務：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('report:generate')
    ->fridays()
    ->at('17:00')
    ->onOneServer();
```

若要將 `onOneServer` 套用至所有排程任務，您可以在應用程式的 `AppServiceProvider` 的 `boot` 方法中呼叫 `alwaysOnOneServer` 方法：

```php
use Illuminate\Support\Facades\Schedule;

public function boot(): void
{
    Schedule::alwaysOnOneServer();
}
```

未指定[名稱](#naming-unique-jobs)的排程閉包會被排除，並會繼續在每部伺服器上執行。

您可以使用 `useCache` 方法來自訂排程器用來取得單一伺服器任務所需原子鎖定的快取存放區：

```php
Schedule::useCache('database');
```

<a name="naming-unique-jobs"></a>
#### 命名單一伺服器任務

有時您可能需要排程相同的任務，使其以不同的參數派送，同時仍指示 Laravel 將任務的每種排列組合都在單一伺服器上執行。為了達成此目的，您可以透過 `name` 方法為每個排程定義指派唯一的名稱：

```php
Schedule::job(new CheckUptime('https://laravel.com'))
    ->name('check_uptime:laravel.com')
    ->everyFiveMinutes()
    ->onOneServer();

Schedule::job(new CheckUptime('https://vapor.laravel.com'))
    ->name('check_uptime:vapor.laravel.com')
    ->everyFiveMinutes()
    ->onOneServer();
```

同樣地，如果排程閉包打算在單一伺服器上執行，就必須指派名稱：

```php
Schedule::call(fn () => User::resetApiRequestCount())
    ->name('reset-api-request-count')
    ->daily()
    ->onOneServer();
```

<a name="background-tasks"></a>
### 背景任務

依預設，排定在同一時間的多個任務，會依據它們在 `schedule` 方法中定義的順序依序執行。如果您有長時間執行的任務，這可能會導致後續任務比預期晚很多才開始。如果您想要在背景執行任務，讓它們可以全部同時執行，您可以使用 `runInBackground` 方法：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('analytics:report')
    ->daily()
    ->runInBackground();
```

> [!WARNING]
> `runInBackground` 方法只能在透過 `command` 與 `exec` 方法排程任務時使用。

<a name="maintenance-mode"></a>
### 維護模式

當應用程式處於[維護模式](/docs/{{version}}/configuration#maintenance-mode)時，應用程式的排程任務不會執行，因為我們不希望您的任務干擾您在伺服器上可能正在進行的任何維護作業。不過，如果您想要強制任務即使在維護模式下也執行，您可以在定義任務時呼叫 `evenInMaintenanceMode` 方法：

```php
Schedule::command('emails:send')->evenInMaintenanceMode();
```

<a name="pausing-scheduled-tasks"></a>
### 暫停排程任務

您可以使用 `schedule:pause` Artisan 指令，在不變更已部署程式碼的情況下，暫時暫停排程任務的處理：

```shell
php artisan schedule:pause
```

排程器暫停期間，不會執行任何排程任務。您可以使用 `schedule:continue` 指令恢復排程任務的處理：

```shell
php artisan schedule:continue
```

如果某個任務在排程器暫停期間仍應執行，您可以使用 `evenWhenPaused` 方法來標記它：

```php
Schedule::command('emails:send')->evenWhenPaused();
```

<a name="schedule-groups"></a>
### 排程群組

當定義多個具有類似設定的排程任務時，您可以使用 Laravel 的任務群組功能，避免為每個任務重複相同的設定。將任務分組可簡化您的程式碼，並確保相關任務之間的一致性。

若要建立一組排程任務，請叫用所需的任務設定方法，接著呼叫 `group` 方法。`group` 方法接受一個閉包，該閉包負責定義共用指定設定的任務：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::daily()
    ->onOneServer()
    ->timezone('America/New_York')
    ->group(function () {
        Schedule::command('emails:send --force');
        Schedule::command('emails:prune');
    });
```

<a name="running-the-scheduler"></a>
## 執行排程器

現在我們已經學會如何定義排程任務，接下來讓我們討論如何在伺服器上實際執行它們。`schedule:run` Artisan 指令會評估您所有的排程任務，並根據伺服器目前的時間判斷它們是否需要執行。

因此，使用 Laravel 的排程器時，我們只需要在伺服器上加入一個 cron 設定項目，每分鐘執行 `schedule:run` 指令即可。如果您不知道如何在伺服器上加入 cron 項目，可以考慮使用像是 [Laravel Cloud](https://cloud.laravel.com) 這類的託管平台，它可以為您管理排程任務的執行：

```shell
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

<a name="sub-minute-scheduled-tasks"></a>
### 分鐘內排程任務

在大多數作業系統上，cron 任務最多只能每分鐘執行一次。不過，Laravel 的排程器允許您排程任務以更頻繁的間隔執行，甚至每秒執行一次：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::call(function () {
    DB::table('recent_users')->delete();
})->everySecond();
```

當您的應用程式中定義了分鐘內任務時，`schedule:run` 指令會繼續執行直到目前分鐘結束，而不是立即結束。這讓該指令可以在整分鐘內叫用所有必要的分鐘內任務。

由於執行時間比預期更久的分鐘內任務可能會延遲後續分鐘內任務的執行，因此建議所有分鐘內任務都派送佇列任務或背景指令來處理實際的任務執行作業：

```php
use App\Jobs\DeleteRecentUsers;

Schedule::job(new DeleteRecentUsers)->everyTenSeconds();

Schedule::command('users:delete')->everyTenSeconds()->runInBackground();
```

<a name="interrupting-sub-minute-tasks"></a>
#### 中斷分鐘內任務

當定義了分鐘內任務時，`schedule:run` 指令會在叫用後執行完整整分鐘，因此您在部署應用程式時有時需要中斷該指令。否則，已在執行中的 `schedule:run` 指令執行個體會繼續使用您應用程式先前部署的程式碼，直到目前分鐘結束。

若要中斷進行中的 `schedule:run` 叫用，您可以將 `schedule:interrupt` 指令加入應用程式的部署指令碼。此指令應在應用程式完成部署之後叫用：

```shell
php artisan schedule:interrupt
```

<a name="running-the-scheduler-locally"></a>
### 在本機執行排程器

通常，您不會在本機開發機器上加入排程器的 cron 項目。取而代之的是，您可以使用 `schedule:work` Artisan 指令。此指令會在前景執行，並每分鐘叫用排程器，直到您終止該指令為止。當定義了分鐘內任務時，排程器會在每一分鐘內繼續執行以處理這些任務：

```shell
php artisan schedule:work
```

<a name="task-output"></a>
## 任務輸出

Laravel 排程器提供了幾個便利的方法來處理排程任務產生的輸出。首先，使用 `sendOutputTo` 方法，您可以將輸出傳送到檔案以便稍後檢視：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->daily()
    ->sendOutputTo($filePath);
```

如果您想將輸出附加到指定的檔案，您可以使用 `appendOutputTo` 方法：

```php
Schedule::command('emails:send')
    ->daily()
    ->appendOutputTo($filePath);
```

使用 `emailOutputTo` 方法，您可以將輸出以電子郵件寄送到您選擇的電子郵件地址。在將任務的輸出以電子郵件寄送之前，您應該設定 Laravel 的[電子郵件服務](/docs/{{version}}/mail)：

```php
Schedule::command('report:generate')
    ->daily()
    ->sendOutputTo($filePath)
    ->emailOutputTo('taylor@example.com');
```

如果您只想在排程的 Artisan 或系統指令以非零結束代碼終止時才將輸出以電子郵件寄送，請使用 `emailOutputOnFailure` 方法：

```php
Schedule::command('report:generate')
    ->daily()
    ->emailOutputOnFailure('taylor@example.com');
```

> [!WARNING]
> `emailOutputTo`、`emailOutputOnFailure`、`sendOutputTo` 與 `appendOutputTo` 方法僅限用於 `command` 與 `exec` 方法。

<a name="task-hooks"></a>
## 任務 Hook

使用 `before` 與 `after` 方法，您可以指定在排程任務執行之前與之後要執行的程式碼：

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->daily()
    ->before(function () {
        // The task is about to execute...
    })
    ->after(function () {
        // The task has executed...
    });
```

`onSuccess` 與 `onFailure` 方法讓您可以指定在排程任務成功或失敗時要執行的程式碼。失敗表示排程的 Artisan 或系統指令以非零結束代碼終止：

```php
Schedule::command('emails:send')
    ->daily()
    ->onSuccess(function () {
        // The task succeeded...
    })
    ->onFailure(function () {
        // The task failed...
    });
```

如果您的指令有可用的輸出，您可以在 `after`、`onSuccess` 或 `onFailure` Hook 中，透過在 Hook 閉包定義的 `$output` 引數上型別提示 `Illuminate\Support\Stringable` 執行個體來存取它：

```php
use Illuminate\Support\Stringable;

Schedule::command('emails:send')
    ->daily()
    ->onSuccess(function (Stringable $output) {
        // The task succeeded...
    })
    ->onFailure(function (Stringable $output) {
        // The task failed...
    });
```

<a name="pinging-urls"></a>
#### 對 URL 執行 Ping

使用 `pingBefore` 與 `thenPing` 方法，排程器可以在任務執行之前或之後自動對指定的 URL 執行 ping。此方法適用於通知外部服務（例如 [Envoyer](https://envoyer.io)）您的排程任務即將開始或已經完成執行：

```php
Schedule::command('emails:send')
    ->daily()
    ->pingBefore($url)
    ->thenPing($url);
```

`pingOnSuccess` 與 `pingOnFailure` 方法可用於只在任務成功或失敗時對指定的 URL 執行 ping。失敗表示排程的 Artisan 或系統指令以非零結束代碼終止：

```php
Schedule::command('emails:send')
    ->daily()
    ->pingOnSuccess($successUrl)
    ->pingOnFailure($failureUrl);
```

`pingBeforeIf`、`thenPingIf`、`pingOnSuccessIf` 與 `pingOnFailureIf` 方法可用於只在指定條件為 `true` 時對指定的 URL 執行 ping：

```php
Schedule::command('emails:send')
    ->daily()
    ->pingBeforeIf($condition, $url)
    ->thenPingIf($condition, $url);

Schedule::command('emails:send')
    ->daily()
    ->pingOnSuccessIf($condition, $successUrl)
    ->pingOnFailureIf($condition, $failureUrl);
```

<a name="events"></a>
## 事件

Laravel 在排程過程中會派送各種[事件](/docs/{{version}}/events)。您可以為下列任何事件[定義監聽器](/docs/{{version}}/events)：

<div class="overflow-auto">

| 事件名稱                                                    |
| ----------------------------------------------------------- |
| `Illuminate\Console\Events\ScheduledTaskStarting`           |
| `Illuminate\Console\Events\ScheduledTaskFinished`           |
| `Illuminate\Console\Events\ScheduledBackgroundTaskFinished` |
| `Illuminate\Console\Events\ScheduledTaskSkipped`            |
| `Illuminate\Console\Events\ScheduledTaskFailed`             |

</div>
