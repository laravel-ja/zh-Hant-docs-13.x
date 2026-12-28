# Blade 範本

- [簡介](#introduction)
    - [使用 Livewire 強化 Blade](#supercharging-blade-with-livewire)
- [顯示資料](#displaying-data)
    - [HTML 實體編碼](#html-entity-encoding)
    - [Blade 與 JavaScript 框架](#blade-and-javascript-frameworks)
- [Blade 指令](#blade-directives)
    - [If 陳述式](#if-statements)
    - [Switch 陳述式](#switch-statements)
    - [迴圈](#loops)
    - [迴圈變數](#the-loop-variable)
    - [條件式類別](#conditional-classes)
    - [其他屬性](#additional-attributes)
    - [包含子視圖](#including-subviews)
    - [`@once` 指令](#the-once-directive)
    - [原生 PHP](#raw-php)
    - [字型](#fonts)
    - [註解](#comments)
- [元件](#components)
    - [渲染元件](#rendering-components)
    - [索引元件](#index-components)
    - [傳遞資料給元件](#passing-data-to-components)
    - [元件屬性](#component-attributes)
    - [保留關鍵字](#reserved-keywords)
    - [插槽](#slots)
    - [內嵌元件視圖](#inline-component-views)
    - [動態元件](#dynamic-components)
    - [手動註冊元件](#manually-registering-components)
- [匿名元件](#anonymous-components)
    - [匿名索引元件](#anonymous-index-components)
    - [資料屬性／屬性](#data-properties-attributes)
    - [存取父層資料](#accessing-parent-data)
    - [匿名元件路徑](#anonymous-component-paths)
- [建立版面配置](#building-layouts)
    - [使用元件的版面配置](#layouts-using-components)
    - [使用範本繼承的版面配置](#layouts-using-template-inheritance)
- [表單](#forms)
    - [CSRF 欄位](#csrf-field)
    - [Method 欄位](#method-field)
    - [驗證錯誤](#validation-errors)
- [堆疊](#stacks)
- [服務注入](#service-injection)
- [渲染內嵌 Blade 範本](#rendering-inline-blade-templates)
- [渲染 Blade 片段](#rendering-blade-fragments)
- [擴充 Blade](#extending-blade)
    - [自訂 Echo 處理常式](#custom-echo-handlers)
    - [自訂 If 陳述式](#custom-if-statements)

<a name="introduction"></a>
## 簡介

Blade 是 Laravel 內建的簡單但強大的範本引擎。與某些 PHP 範本引擎不同，Blade 不限制您在範本中使用純 PHP 程式碼。事實上，所有 Blade 範本都會被編譯成純 PHP 程式碼並快取，直到範本被修改為止，這表示 Blade 幾乎不會為您的應用程式增加任何額外負擔。Blade 範本檔案的副檔名為 `.blade.php`，通常儲存在 `resources/views` 目錄中。

Blade 視圖可以透過全域 `view` 輔助函式從路由或控制器傳回。當然，如同[視圖](/docs/{{version}}/views)說明文件所述，您可以透過 `view` 輔助函式的第二個引數將資料傳遞給 Blade 視圖：

```php
Route::get('/', function () {
    return view('greeting', ['name' => 'Finn']);
});
```

<a name="supercharging-blade-with-livewire"></a>
### 使用 Livewire 強化 Blade

想要將您的 Blade 範本提升到另一個層次，並輕鬆建立動態介面嗎？請查看 [Laravel Livewire](https://livewire.laravel.com)。Livewire 讓您能夠撰寫 Blade 元件，並為其增添動態功能，而這通常只能透過 React、Svelte 或 Vue 等前端框架才能實現；它提供了一個絕佳的方式，讓您建構現代化、反應式的前端，同時不必承受許多 JavaScript 框架的複雜度、用戶端渲染或建置步驟。

<a name="displaying-data"></a>
## 顯示資料

您可以將變數包在大括號中，以顯示傳遞給 Blade 視圖的資料。例如，給定以下路由：

```php
Route::get('/', function () {
    return view('welcome', ['name' => 'Samantha']);
});
```

您可以像這樣顯示 `name` 變數的內容：

```blade
Hello, {{ $name }}.
```

> [!NOTE]
> Blade 的 `{{ }}` 輸出語句會自動經過 PHP 的 `htmlspecialchars` 函式處理，以防止 XSS 攻擊。

您可以顯示的不僅止於傳遞給視圖的變數內容。您也可以輸出任何 PHP 函式的結果。事實上，您可以在 Blade 輸出語句中放入任何您想要的 PHP 程式碼：

```blade
The current UNIX timestamp is {{ time() }}.
```

<a name="html-entity-encoding"></a>
### HTML 實體編碼

預設情況下，Blade（以及 Laravel 的 `e` 函式）會對 HTML 實體進行雙重編碼。如果您想停用雙重編碼，請在 `AppServiceProvider` 的 `boot` 方法中呼叫 `Blade::withoutDoubleEncoding` 方法：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Blade;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Blade::withoutDoubleEncoding();
    }
}
```

<a name="displaying-unescaped-data"></a>
#### 顯示未跳脫的資料

預設情況下，Blade 的 `{{ }}` 語句會自動經過 PHP 的 `htmlspecialchars` 函式處理，以防止 XSS 攻擊。如果您不希望資料被跳脫，可以使用以下語法：

```blade
Hello, {!! $name !!}.
```

或者，您可以將字串包在 `Illuminate\Support\HtmlString` 執行個體中。即使使用 `{{ }}` 語句顯示，Blade 也不會跳脫這些執行個體：

```php
use Illuminate\Support\HtmlString;

$name = new HtmlString('<strong>Taylor</strong>');
```

```blade
Hello, {{ $name }}.
```

> [!WARNING]
> 當輸出應用程式使用者所提供的內容時，請務必非常小心。顯示使用者提供的資料時，通常應使用會跳脫內容的雙大括號語法，以防止 XSS 攻擊。

<a name="blade-and-javascript-frameworks"></a>
### Blade 與 JavaScript 框架

由於許多 JavaScript 框架也使用「大括號」來表示應在瀏覽器中顯示的特定運算式，您可以使用 `@` 符號告知 Blade 渲染引擎某個運算式應保持原封不動。例如：

```blade
<h1>Laravel</h1>

Hello, @{{ name }}.
```

在這個範例中，`@` 符號會被 Blade 移除；不過，`{{ name }}` 運算式會保持原樣，不受 Blade 引擎影響，讓您的 JavaScript 框架能夠渲染它。

`@` 符號也可以用來跳脫 Blade 指令：

```blade
{{-- Blade template --}}
@@if()

<!-- HTML output -->
@if()
```

<a name="rendering-json"></a>
#### 渲染 JSON

有時您可能會想將陣列傳遞給視圖，以便將其渲染為 JSON，藉此初始化 JavaScript 變數。例如：

```blade
<script>
    var app = <?php echo json_encode($array); ?>;
</script>
```

不過，您不必手動呼叫 `json_encode`，而可以使用 `Illuminate\Support\Js::from` 方法。`from` 方法接受與 PHP 的 `json_encode` 函式相同的引數；不過，它會確保產生的 JSON 已正確跳脫，以便包含在 HTML 引號中。`from` 方法會傳回一段 `JSON.parse` JavaScript 語句的字串，將給定的物件或陣列轉換為有效的 JavaScript 物件：

```blade
<script>
    var app = {{ Illuminate\Support\Js::from($array) }};
</script>
```

最新版本的 Laravel 應用程式骨架包含 `Js` 門面，讓您能夠在 Blade 範本中方便地使用這項功能：

```blade
<script>
    var app = {{ Js::from($array) }};
</script>
```

> [!WARNING]
> 您應該只使用 `Js::from` 方法將現有變數渲染為 JSON。Blade 範本是以正規表示式為基礎，嘗試將複雜的運算式傳遞給該指令可能會導致非預期的失敗。

<a name="the-at-verbatim-directive"></a>
#### `@verbatim` 指令

如果您在範本的大部分區域中顯示 JavaScript 變數，可以將 HTML 包在 `@verbatim` 指令中，這樣就不必為每個 Blade 輸出語句加上 `@` 符號：

```blade
@verbatim
    <div class="container">
        Hello, {{ name }}.
    </div>
@endverbatim
```

<a name="blade-directives"></a>
## Blade 指令

除了範本繼承和顯示資料之外，Blade 還為常見的 PHP 控制結構（例如條件陳述式和迴圈）提供了便利的捷徑。這些捷徑提供了非常簡潔、精簡的方式來使用 PHP 控制結構，同時也保留了與其 PHP 對應結構的相似性。

<a name="if-statements"></a>
### If 陳述式

您可以使用 `@if`、`@elseif`、`@else` 和 `@endif` 指令來建構 `if` 陳述式。這些指令的功能與其 PHP 對應結構完全相同：

```blade
@if (count($records) === 1)
    I have one record!
@elseif (count($records) > 1)
    I have multiple records!
@else
    I don't have any records!
@endif
```

為了方便起見，Blade 也提供了 `@unless` 指令：

```blade
@unless (Auth::check())
    You are not signed in.
@endunless
```

除了上述的條件指令之外，`@isset` 和 `@empty` 指令也可以作為各自 PHP 函式的便利捷徑：

```blade
@isset($records)
    // $records is defined and is not null...
@endisset

@empty($records)
    // $records is "empty"...
@endempty
```

<a name="authentication-directives"></a>
#### 身分驗證指令

`@auth` 和 `@guest` 指令可用於快速判斷目前使用者是否已[通過身分驗證](/docs/{{version}}/authentication)或為訪客：

```blade
@auth
    // The user is authenticated...
@endauth

@guest
    // The user is not authenticated...
@endguest
```

如有需要，您可以在使用 `@auth` 和 `@guest` 指令時指定要檢查的身分驗證守衛：

```blade
@auth('admin')
    // The user is authenticated...
@endauth

@guest('admin')
    // The user is not authenticated...
@endguest
```

<a name="environment-directives"></a>
#### 環境指令

您可以使用 `@production` 指令檢查應用程式是否在正式環境中執行：

```blade
@production
    // Production specific content...
@endproduction
```

或者，您可以使用 `@env` 指令判斷應用程式是否在特定環境中執行：

```blade
@env('staging')
    // The application is running in "staging"...
@endenv

@env(['staging', 'production'])
    // The application is running in "staging" or "production"...
@endenv
```

<a name="section-directives"></a>
#### 區段指令

您可以使用 `@hasSection` 指令判斷範本繼承區段是否有內容：

```blade
@hasSection('navigation')
    <div class="pull-right">
        @yield('navigation')
    </div>

    <div class="clearfix"></div>
@endif
```

您可以使用 `sectionMissing` 指令判斷區段是否沒有內容：

```blade
@sectionMissing('navigation')
    <div class="pull-right">
        @include('default-navigation')
    </div>
@endif
```

<a name="session-directives"></a>
#### 工作階段指令

`@session` 指令可用於判斷是否存在[工作階段](/docs/{{version}}/session)值。如果工作階段值存在，就會評估 `@session` 與 `@endsession` 指令內的範本內容。在 `@session` 指令的內容中，您可以輸出 `$value` 變數來顯示工作階段值：

```blade
@session('status')
    <div class="p-4 bg-green-100">
        {{ $value }}
    </div>
@endsession
```

<a name="context-directives"></a>
#### 情境指令

`@context` 指令可用於判斷是否存在[情境](/docs/{{version}}/context)值。如果情境值存在，就會評估 `@context` 與 `@endcontext` 指令內的範本內容。在 `@context` 指令的內容中，您可以輸出 `$value` 變數來顯示情境值：

```blade
@context('canonical')
    <link href="{{ $value }}" rel="canonical">
@endcontext
```

<a name="switch-statements"></a>
### Switch 陳述式

Switch 陳述式可以使用 `@switch`、`@case`、`@break`、`@default` 和 `@endswitch` 指令來建構：

```blade
@switch($i)
    @case(1)
        First case...
        @break

    @case(2)
        Second case...
        @break

    @default
        Default case...
@endswitch
```

<a name="loops"></a>
### 迴圈

除了條件陳述式之外，Blade 還提供了處理 PHP 迴圈結構的簡單指令。同樣地，這些指令的功能與其 PHP 對應結構完全相同：

```blade
@for ($i = 0; $i < 10; $i++)
    The current value is {{ $i }}
@endfor

@foreach ($users as $user)
    <p>This is user {{ $user->id }}</p>
@endforeach

@forelse ($users as $user)
    <li>{{ $user->name }}</li>
@empty
    <p>No users</p>
@endforelse

@while (true)
    <p>I'm looping forever.</p>
@endwhile
```

> [!NOTE]
> 在透過 `foreach` 迴圈迭代時，您可以使用[迴圈變數](#the-loop-variable)來取得有關迴圈的重要資訊，例如您目前是否處於迴圈的第一個或最後一個迭代。

使用迴圈時，您也可以使用 `@continue` 和 `@break` 指令略過目前迭代或結束迴圈：

```blade
@foreach ($users as $user)
    @if ($user->type == 1)
        @continue
    @endif

    <li>{{ $user->name }}</li>

    @if ($user->number == 5)
        @break
    @endif
@endforeach
```

您也可以將繼續或中斷的條件直接包含在指令宣告中：

```blade
@foreach ($users as $user)
    @continue($user->type == 1)

    <li>{{ $user->name }}</li>

    @break($user->number == 5)
@endforeach
```

<a name="the-loop-variable"></a>
### 迴圈變數

在透過 `foreach` 迴圈迭代時，迴圈內部會提供 `$loop` 變數。此變數可讓您存取一些有用的資訊，例如目前的迴圈索引，以及目前是否為迴圈的第一個或最後一個迭代：

```blade
@foreach ($users as $user)
    @if ($loop->first)
        This is the first iteration.
    @endif

    @if ($loop->last)
        This is the last iteration.
    @endif

    <p>This is user {{ $user->id }}</p>
@endforeach
```

如果您處於巢狀迴圈中，可以透過 `parent` 屬性存取父層迴圈的 `$loop` 變數：

```blade
@foreach ($users as $user)
    @foreach ($user->posts as $post)
        @if ($loop->parent->first)
            This is the first iteration of the parent loop.
        @endif
    @endforeach
@endforeach
```

`$loop` 變數還包含各種其他有用的屬性：

<div class="overflow-auto">

| 屬性               | 說明                                                   |
| ------------------ | ------------------------------------------------------ |
| `$loop->index`     | 目前迴圈迭代的索引（從 0 開始）。                      |
| `$loop->iteration` | 目前的迴圈迭代次數（從 1 開始）。                      |
| `$loop->remaining` | 迴圈中剩餘的迭代次數。                                |
| `$loop->count`     | 被迭代陣列中的項目總數。                              |
| `$loop->first`     | 目前是否為迴圈的第一個迭代。                          |
| `$loop->last`      | 目前是否為迴圈的最後一個迭代。                        |
| `$loop->even`      | 目前是否為迴圈的偶數次迭代。                          |
| `$loop->odd`       | 目前是否為迴圈的奇數次迭代。                          |
| `$loop->depth`     | 目前迴圈的巢狀層級。                                  |
| `$loop->parent`    | 處於巢狀迴圈時，父層的迴圈變數。                      |

</div>

<a name="conditional-classes"></a>
### 條件式類別與樣式

`@class` 指令會依條件編譯 CSS 類別字串。此指令接受一個類別陣列，其中陣列鍵包含您想加入的類別，而值為布林運算式。如果陣列元素具有數字鍵，它一定會包含在渲染後的類別清單中：

```blade
@php
    $isActive = false;
    $hasError = true;
@endphp

<span @class([
    'p-4',
    'font-bold' => $isActive,
    'text-gray-500' => ! $isActive,
    'bg-red' => $hasError,
])></span>

<span class="p-4 text-gray-500 bg-red"></span>
```

同樣地，`@style` 指令可用於依條件為 HTML 元素加入行內 CSS 樣式：

```blade
@php
    $isActive = true;
@endphp

<span @style([
    'background-color: red',
    'font-weight: bold' => $isActive,
])></span>

<span style="background-color: red; font-weight: bold;"></span>
```

<a name="additional-attributes"></a>
### 其他屬性

為了方便起見，您可以使用 `@checked` 指令輕鬆表示給定的 HTML 核取方塊輸入是否為「已勾選」。如果提供的條件評估為 `true`，此指令會輸出 `checked`：

```blade
<input
    type="checkbox"
    name="active"
    value="active"
    @checked(old('active', $user->active))
/>
```

同樣地，`@selected` 指令可用於表示給定的選取選項是否應為「已選取」：

```blade
<select name="version">
    @foreach ($product->versions as $version)
        <option value="{{ $version }}" @selected(old('version') == $version)>
            {{ $version }}
        </option>
    @endforeach
</select>
```

此外，`@disabled` 指令可用於表示給定的元素是否應為「已停用」：

```blade
<button type="submit" @disabled($errors->isNotEmpty())>Submit</button>
```

再者，`@readonly` 指令可用於表示給定的元素是否應為「唯讀」：

```blade
<input
    type="email"
    name="email"
    value="email@laravel.com"
    @readonly($user->isNotAdmin())
/>
```

另外，`@required` 指令可用於表示給定的元素是否應為「必填」：

```blade
<input
    type="text"
    name="title"
    value="title"
    @required($user->isAdmin())
/>
```

<a name="including-subviews"></a>
### 包含子視圖

> [!NOTE]
> 雖然您可以自由使用 `@include` 指令，但 Blade [元件](#components)提供類似的功能，並相較於 `@include` 指令具備多項優點，例如資料與屬性的繫結。

Blade 的 `@include` 指令可讓您在另一個視圖中納入一個 Blade 視圖。所有可供父視圖使用的變數，也都會提供給被納入的視圖：

```blade
<div>
    @include('shared.errors')

    <form>
        <!-- Form Contents -->
    </form>
</div>
```

儘管被納入的視圖會繼承父視圖中所有可用的資料，您仍可傳遞額外資料的陣列，使其可供被納入的視圖使用：

```blade
@include('view.name', ['status' => 'complete'])
```

如果您嘗試 `@include` 一個不存在的視圖，Laravel 會擲出錯誤。如果您想納入一個可能存在也可能不存在的視圖，您應該使用 `@includeIf` 指令：

```blade
@includeIf('view.name', ['status' => 'complete'])
```

如果您想在某個布林運算式評估為 `true` 或 `false` 時才 `@include` 視圖，可以使用 `@includeWhen` 和 `@includeUnless` 指令：

```blade
@includeWhen($boolean, 'view.name', ['status' => 'complete'])

@includeUnless($boolean, 'view.name', ['status' => 'complete'])
```

若要從給定的視圖陣列中納入第一個存在的視圖，您可以使用 `includeFirst` 指令：

```blade
@includeFirst(['custom.admin', 'admin'], ['status' => 'complete'])
```

如果您想納入視圖，但不從父視圖繼承任何變數，可以使用 `@includeIsolated` 指令。被納入的視圖只能存取您明確傳入的變數：

```blade
@includeIsolated('view.name', ['user' => $user])
```

> [!WARNING]
> 您應該避免在 Blade 視圖中使用 `__DIR__` 和 `__FILE__` 常數，因為它們會指向已快取、已編譯視圖的位置。

<a name="rendering-views-for-collections"></a>
#### 為集合渲染視圖

您可以使用 Blade 的 `@each` 指令，將迴圈和納入合併成一行：

```blade
@each('view.name', $jobs, 'job')
```

`@each` 指令的第一個引數是針對陣列或集合中每個元素要渲染的視圖。第二個引數是您想迭代的陣列或集合，而第三個引數是將在視圖中指派給目前迭代的變數名稱。因此，舉例來說，如果您正在迭代一個 `jobs` 陣列，通常您會想在視圖中以 `job` 變數存取每個任務。目前迭代的陣列鍵將會以 `key` 變數供視圖使用。

您也可以傳遞第四個引數給 `@each` 指令。此引數會決定當給定陣列為空時要渲染的視圖。

```blade
@each('view.name', $jobs, 'job', 'view.empty')
```

> [!WARNING]
> 透過 `@each` 渲染的視圖不會繼承父視圖的變數。如果子視圖需要這些變數，您應該改用 `@foreach` 和 `@include` 指令。

<a name="the-once-directive"></a>
### `@once` 指令

`@once` 指令可讓您定義範本中在每個渲染週期只會評估一次的部分。這對於使用[堆疊](#stacks)將特定 JavaScript 推送到頁面標頭可能很有用。例如，如果您在迴圈中渲染特定的[元件](#components)，您可能希望只在元件第一次渲染時將 JavaScript 推送到標頭：

```blade
@once
    @push('scripts')
        <script>
            // Your custom JavaScript...
        </script>
    @endpush
@endonce
```

由於 `@once` 指令經常與 `@push` 或 `@prepend` 指令搭配使用，因此也提供了 `@pushOnce` 和 `@prependOnce` 指令，方便您使用：

```blade
@pushOnce('scripts')
    <script>
        // Your custom JavaScript...
    </script>
@endPushOnce
```

如果您從兩個不同的 Blade 範本推送重複的內容，您應該提供唯一識別碼作為 `@pushOnce` 指令的第二個引數，以確保內容只會被渲染一次：

```blade
<!-- pie-chart.blade.php -->
@pushOnce('scripts', 'chart.js')
    <script src="/chart.js"></script>
@endPushOnce

<!-- line-chart.blade.php -->
@pushOnce('scripts', 'chart.js')
    <script src="/chart.js"></script>
@endPushOnce
```

<a name="raw-php"></a>
### 原生 PHP

在某些情況下，將 PHP 程式碼嵌入視圖中會很有用。您可以使用 Blade 的 `@php` 指令在範本中執行一段純 PHP：

```blade
@php
    $counter = 1;
@endphp
```

或者，如果您只需要使用 PHP 匯入類別，可以使用 `@use` 指令：

```blade
@use('App\Models\Flight')
```

可以提供第二個引數給 `@use` 指令，為匯入的類別設定別名：

```blade
@use('App\Models\Flight', 'FlightModel')
```

如果您在相同命名空間中有多個類別，您可以將這些類別的匯入分組：

```blade
@use('App\Models\{Flight, Airport}')
```

`@use` 指令也支援匯入 PHP 函式與常數，只需在匯入路徑前加上 `function` 或 `const` 修飾詞：

```blade
@use(function App\Helpers\format_currency)
@use(const App\Constants\MAX_ATTEMPTS)
```

就像類別匯入一樣，函式和常數也支援別名：

```blade
@use(function App\Helpers\format_currency, 'formatMoney')
@use(const App\Constants\MAX_ATTEMPTS, 'MAX_TRIES')
```

分組匯入同時支援 function 與 const 修飾詞，讓您可以在單一指令中從相同命名空間匯入多個符號：

```blade
@use(function App\Helpers\{format_currency, format_date})
@use(const App\Constants\{MAX_ATTEMPTS, DEFAULT_TIMEOUT})
```

<a name="fonts"></a>
### 字型

使用 [Laravel 的 Vite 字型最佳化](/docs/{{version}}/vite#working-with-fonts)時，您可以使用 `@fonts` 指令在應用程式的版面配置中渲染已設定的字型預先載入連結與內嵌字型 CSS：

```blade
<!doctype html>
<head>
    {{-- ... --}}

    @fonts
    @vite('resources/js/app.js')
</head>
```

`@fonts` 指令會渲染您在 `vite.config.js` 檔案中設定的所有字型家族。此指令通常應放在應用程式根版面配置的 `<head>` 中，並位於任何使用這些字型的內容之前。

如果頁面只需要您設定的部分字型，您可以傳遞一個或多個字型別名給該指令：

```blade
{{-- Load a single font alias... --}}
@fonts('sans')

{{-- Load multiple font aliases... --}}
@fonts(['sans', 'mono'])
```

字型別名是在 Vite 設定中定義字型時，使用 `alias` 選項設定的。`@fonts` 指令會呼叫 `Vite` 門面提供的 `fonts` 方法，該方法也可以直接呼叫：

```blade
{{ Vite::fonts(['sans', 'mono']) }}
```

<a name="comments"></a>
### 註解

Blade 也允許您在視圖中定義註解。不過，與 HTML 註解不同，Blade 註解不會包含在應用程式傳回的 HTML 中：

```blade
{{-- This comment will not be present in the rendered HTML --}}
```

<a name="components"></a>
## 元件

元件與插槽提供與區段、版面配置和包含類似的優點；不過，有些人可能會覺得元件與插槽的心智模型更容易理解。撰寫元件有兩種方式：以類別為基礎的元件和匿名元件。

若要建立以類別為基礎的元件，您可以使用 `make:component` Artisan 指令。為了示範如何使用元件，我們將建立一個簡單的 `Alert` 元件。`make:component` 指令會將元件放在 `app/View/Components` 目錄中：

```shell
php artisan make:component Alert
```

`make:component` 指令也會為元件建立一個視圖範本。該視圖會放在 `resources/views/components` 目錄中。為您自己的應用程式撰寫元件時，系統會自動探索 `app/View/Components` 目錄和 `resources/views/components` 目錄中的元件，因此通常不需要再進行任何元件註冊。

您也可以在子目錄中建立元件：

```shell
php artisan make:component Forms/Input
```

上述指令會在 `app/View/Components/Forms` 目錄中建立一個 `Input` 元件，並將視圖放在 `resources/views/components/forms` 目錄中。

<a name="manually-registering-package-components"></a>
#### 手動註冊套件元件

為您自己的應用程式撰寫元件時，系統會自動探索 `app/View/Components` 目錄和 `resources/views/components` 目錄中的元件。

不過，如果您要建置使用 Blade 元件的套件，您需要手動註冊您的元件類別及其 HTML 標籤別名。您通常應該在套件服務提供者的 `boot` 方法中註冊元件：

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::component('package-alert', Alert::class);
}
```

元件註冊完成後，就可以使用其標籤別名來渲染：

```blade
<x-package-alert/>
```

或者，您可以使用 `componentNamespace` 方法，依慣例自動載入元件類別。例如，`Nightshade` 套件可能有 `Calendar` 和 `ColorPicker` 元件，位於 `Nightshade\Views\Components` 命名空間中：

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');
}
```

這麼一來，您就能透過廠商命名空間，以 `package-name::` 語法使用套件元件：

```blade
<x-nightshade::calendar />
<x-nightshade::color-picker />
```

Blade 會將元件名稱轉為帕斯卡命名法（pascal-casing），以自動偵測與此元件連結的類別。子目錄也支援使用「點記法」。

<a name="rendering-components"></a>
### 渲染元件

若要顯示元件，您可以在其中一個 Blade 範本中使用 Blade 元件標籤。Blade 元件標籤以字串 `x-` 開頭，後接元件類別的烤肉串命名法（kebab-case）名稱：

```blade
<x-alert/>

<x-user-profile/>
```

如果元件類別巢狀在 `app/View/Components` 目錄中更深處，您可以使用 `.` 字元來表示目錄巢狀結構。例如，假設元件位於 `app/View/Components/Inputs/Button.php`，我們可以像這樣渲染它：

```blade
<x-inputs.button/>
```

如果您想依條件渲染元件，可以在元件類別上定義 `shouldRender` 方法。如果 `shouldRender` 方法傳回 `false`，元件將不會被渲染：

```php
use Illuminate\Support\Str;

/**
 * Whether the component should be rendered
 */
public function shouldRender(): bool
{
    return Str::length($this->message) > 0;
}
```

<a name="index-components"></a>
### 索引元件

有時元件屬於某個元件群組，而您可能想將相關的元件分組在單一目錄中。例如，想像一個具有以下類別結構的「卡片」元件：

```text
App\View\Components\Card\Card
App\View\Components\Card\Header
App\View\Components\Card\Body
```

由於根 `Card` 元件巢狀在 `Card` 目錄中，您可能會預期需要透過 `<x-card.card>` 來渲染元件。不過，當元件的檔案名稱與元件目錄名稱相符時，Laravel 會自動假設該元件是「根」元件，並允許您渲染元件時不重複目錄名稱：

```blade
<x-card>
    <x-card.header>...</x-card.header>
    <x-card.body>...</x-card.body>
</x-card>
```

<a name="passing-data-to-components"></a>
### 傳遞資料給元件

您可以使用 HTML 屬性將資料傳遞給 Blade 元件。硬編碼的基本型別值可以使用簡單的 HTML 屬性字串傳遞給元件。PHP 運算式和變數則應透過以 `:` 字元為前置詞的屬性傳遞給元件：

```blade
<x-alert type="error" :message="$message"/>
```

您應該在元件的類別建構函式中定義其所有資料屬性。元件上的所有公用屬性都會自動提供給元件的視圖使用。不需要從元件的 `render` 方法將資料傳遞給視圖：

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;
use Illuminate\View\View;

class Alert extends Component
{
    /**
     * Create the component instance.
     */
    public function __construct(
        public string $type,
        public string $message,
    ) {}

    /**
     * Get the view / contents that represent the component.
     */
    public function render(): View
    {
        return view('components.alert');
    }
}
```

當您的元件被渲染時，您可以依變數名稱輸出元件公用變數的內容來顯示它們：

```blade
<div class="alert alert-{{ $type }}">
    {{ $message }}
</div>
```

<a name="casing"></a>
#### 大小寫命名

元件建構函式的引數應使用 `camelCase` 指定，而在 HTML 屬性中參照引數名稱時，則應使用烤肉串命名法（`kebab-case`）。例如，給定以下元件建構函式：

```php
/**
 * Create the component instance.
 */
public function __construct(
    public string $alertType,
) {}
```

`$alertType` 引數可以像這樣提供給元件：

```blade
<x-alert alert-type="danger" />
```

<a name="short-attribute-syntax"></a>
#### 簡短屬性語法

將屬性傳遞給元件時，您也可以使用「簡短屬性」語法。這通常很方便，因為屬性名稱經常與其對應的變數名稱相符：

```blade
{{-- Short attribute syntax... --}}
<x-profile :$userId :$name />

{{-- Is equivalent to... --}}
<x-profile :user-id="$userId" :name="$name" />
```

<a name="escaping-attribute-rendering"></a>
#### 跳脫屬性渲染

由於某些 JavaScript 框架（例如 Alpine.js）也使用以冒號為前置詞的屬性，您可以使用雙冒號（`::`）前置詞告知 Blade 該屬性不是 PHP 運算式。例如，給定以下元件：

```blade
<x-button ::class="{ danger: isDeleting }">
    Submit
</x-button>
```

Blade 將渲染以下 HTML：

```blade
<button :class="{ danger: isDeleting }">
    Submit
</button>
```

<a name="component-methods"></a>
#### 元件方法

除了公用變數可供元件範本使用之外，元件上的任何公用方法也可以被呼叫。例如，想像一個具有 `isSelected` 方法的元件：

```php
/**
 * Determine if the given option is the currently selected option.
 */
public function isSelected(string $option): bool
{
    return $option === $this->selected;
}
```

您可以透過呼叫與方法名稱相符的變數，從元件範本中執行此方法：

```blade
<option {{ $isSelected($value) ? 'selected' : '' }} value="{{ $value }}">
    {{ $label }}
</option>
```

<a name="additional-dependencies"></a>
#### 其他相依性

如果您的元件需要 Laravel [服務容器](/docs/{{version}}/container)中的相依性，您可以將它們列在元件的任何資料屬性之前，容器會自動注入它們：

```php
use App\Services\AlertCreator;

/**
 * Create the component instance.
 */
public function __construct(
    public AlertCreator $creator,
    public string $type,
    public string $message,
) {}
```

<a name="hiding-attributes-and-methods"></a>
#### 隱藏屬性／方法

如果您想避免某些公用方法或屬性被公開為元件範本中的變數，您可以將它們加入元件上的 `$except` 陣列屬性中：

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;

class Alert extends Component
{
    /**
     * The properties / methods that should not be exposed to the component template.
     *
     * @var array
     */
    protected $except = ['type'];

    /**
     * Create the component instance.
     */
    public function __construct(
        public string $type,
    ) {}
}
```

<a name="component-attributes"></a>
### 元件屬性

我們已經檢視過如何將資料屬性傳遞給元件；不過，有時您可能需要指定額外的 HTML 屬性（例如 `class`），而這些屬性並不屬於元件運作所需的資料。通常，您會想將這些額外屬性傳遞到元件範本的根元素。例如，想像我們想渲染一個 `alert` 元件如下：

```blade
<x-alert type="error" :message="$message" class="mt-4"/>
```

所有不屬於元件建構函式的屬性都會自動加入元件的「屬性袋」。此屬性袋會透過 `$attributes` 變數自動提供給元件使用。您可以輸出此變數，在元件內渲染所有屬性：

```blade
<div {{ $attributes }}>
    <!-- Component content -->
</div>
```

> [!WARNING]
> 目前不支援在元件標籤內使用 `@env` 這類指令。例如，`<x-alert :live="@env('production')"/>` 將不會被編譯。

<a name="default-merged-attributes"></a>
#### 預設／合併屬性

有時您可能需要為屬性指定預設值，或將額外的值合併到元件的某些屬性中。若要完成這項工作，您可以使用屬性袋的 `merge` 方法。此方法特別適用於定義一組應一律套用至元件的預設 CSS 類別：

```blade
<div {{ $attributes->merge(['class' => 'alert alert-'.$type]) }}>
    {{ $message }}
</div>
```

如果我們假設此元件的使用方式如下：

```blade
<x-alert type="error" :message="$message" class="mb-4"/>
```

元件最終渲染後的 HTML 會如下所示：

```blade
<div class="alert alert-error mb-4">
    <!-- Contents of the $message variable -->
</div>
```

<a name="conditionally-merge-classes"></a>
#### 條件式合併類別

有時您可能想在給定條件為 `true` 時合併類別。您可以透過 `class` 方法完成這項工作，此方法接受一個類別陣列，其中陣列鍵包含您想加入的類別，而值為布林運算式。如果陣列元素具有數字鍵，它一定會包含在渲染後的類別清單中：

```blade
<div {{ $attributes->class(['p-4', 'bg-red' => $hasError]) }}>
    {{ $message }}
</div>
```

如果您需要將其他屬性合併到元件上，可以將 `merge` 方法串接到 `class` 方法之後：

```blade
<button {{ $attributes->class(['p-4'])->merge(['type' => 'button']) }}>
    {{ $slot }}
</button>
```

> [!NOTE]
> 如果您需要在其他不應接收合併屬性的 HTML 元素上依條件編譯類別，可以使用 [@class 指令](#conditional-classes)。

<a name="non-class-attribute-merging"></a>
#### 非類別屬性合併

當合併非 `class` 屬性時，提供給 `merge` 方法的值會被視為屬性的「預設」值。不過，與 `class` 屬性不同，這些屬性不會與注入的屬性值合併，而是會被覆寫。例如，`button` 元件的實作可能如下所示：

```blade
<button {{ $attributes->merge(['type' => 'button']) }}>
    {{ $slot }}
</button>
```

若要使用自訂的 `type` 渲染按鈕元件，可以在取用元件時指定。如果未指定類型，則會使用 `button` 類型：

```blade
<x-button type="submit">
    Submit
</x-button>
```

此範例中 `button` 元件渲染後的 HTML 會是：

```blade
<button type="submit">
    Submit
</button>
```

如果您希望非 `class` 的屬性將其預設值與注入的值串接在一起，可以使用 `prepends` 方法。在此範例中，`data-controller` 屬性一律會以 `profile-controller` 開頭，任何額外注入的 `data-controller` 值都會放在此預設值之後：

```blade
<div {{ $attributes->merge(['data-controller' => $attributes->prepends('profile-controller')]) }}>
    {{ $slot }}
</div>
```

<a name="filtering-attributes"></a>
#### 擷取與篩選屬性

您可以使用 `filter` 方法篩選屬性。此方法接受一個閉包，若您希望在屬性袋中保留該屬性，閉包應傳回 `true`：

```blade
{{ $attributes->filter(fn (string $value, string $key) => $key == 'foo') }}
```

為了方便起見，您可以使用 `whereStartsWith` 方法擷取所有鍵以指定字串開頭的屬性：

```blade
{{ $attributes->whereStartsWith('wire:model') }}
```

相反地，`whereDoesntStartWith` 方法可用於排除所有鍵以指定字串開頭的屬性：

```blade
{{ $attributes->whereDoesntStartWith('wire:model') }}
```

使用 `first` 方法，您可以渲染指定屬性袋中的第一個屬性：

```blade
{{ $attributes->whereStartsWith('wire:model')->first() }}
```

如果您想檢查元件上是否存在某個屬性，可以使用 `has` 方法。此方法接受屬性名稱作為其唯一引數，並傳回布林值，指出該屬性是否存在：

```blade
@if ($attributes->has('class'))
    <div>Class attribute is present</div>
@endif
```

如果將陣列傳遞給 `has` 方法，該方法會判斷元件上是否存在所有指定的屬性：

```blade
@if ($attributes->has(['name', 'class']))
    <div>All of the attributes are present</div>
@endif
```

`hasAny` 方法可用於判斷元件上是否存在任何指定的屬性：

```blade
@if ($attributes->hasAny(['href', ':href', 'v-bind:href']))
    <div>One of the attributes is present</div>
@endif
```

您可以使用 `get` 方法擷取特定屬性的值：

```blade
{{ $attributes->get('class') }}
```

`only` 方法可用於只擷取具有指定鍵的屬性：

```blade
{{ $attributes->only(['class']) }}
```

`except` 方法可用於擷取所有不具有指定鍵的屬性：

```blade
{{ $attributes->except(['class']) }}
```

<a name="reserved-keywords"></a>
### 保留關鍵字

預設情況下，某些關鍵字保留給 Blade 內部使用，以便渲染元件。以下關鍵字無法在您的元件中定義為公用屬性或方法名稱：

<div class="content-list" markdown="1">

- `data`
- `render`
- `resolve`
- `resolveView`
- `shouldRender`
- `view`
- `withAttributes`
- `withName`

</div>

<a name="slots"></a>
### 插槽

您經常需要透過「插槽」將額外的內容傳遞給元件。元件插槽是透過輸出 `$slot` 變數來渲染的。為了說明這個概念，讓我們想像一個 `alert` 元件具有以下標記：

```blade
<!-- /resources/views/components/alert.blade.php -->

<div class="alert alert-danger">
    {{ $slot }}
</div>
```

我們可以透過將內容注入元件，將內容傳遞給 `slot`：

```blade
<x-alert>
    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

有時元件可能需要在元件內不同位置渲染多個不同的插槽。讓我們修改 alert 元件，以允許注入「標題」插槽：

```blade
<!-- /resources/views/components/alert.blade.php -->

<span class="alert-title">{{ $title }}</span>

<div class="alert alert-danger">
    {{ $slot }}
</div>
```

您可以使用 `x-slot` 標籤定義具名插槽的內容。任何不在明確的 `x-slot` 標籤內的內容都會以 `$slot` 變數傳遞給元件：

```xml
<x-alert>
    <x-slot:title>
        Server Error
    </x-slot>

    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

您可以呼叫插槽的 `isEmpty` 方法來判斷插槽是否包含內容：

```blade
<span class="alert-title">{{ $title }}</span>

<div class="alert alert-danger">
    @if ($slot->isEmpty())
        This is default content if the slot is empty.
    @else
        {{ $slot }}
    @endif
</div>
```

此外，`hasActualContent` 方法可用於判斷插槽是否包含任何不是 HTML 註解的「實際」內容：

```blade
@if ($slot->hasActualContent())
    The scope has non-comment content.
@endif
```

<a name="scoped-slots"></a>
#### 限定範圍插槽

如果您使用過 Vue 這類 JavaScript 框架，您可能熟悉「限定範圍插槽」，它可讓您在插槽內存取元件的資料或方法。您可以透過在元件上定義公用方法或屬性，並在插槽內透過 `$component` 變數存取元件，在 Laravel 中達成類似的行為。在此範例中，我們將假設 `x-alert` 元件的元件類別上定義了一個公用 `formatAlert` 方法：

```blade
<x-alert>
    <x-slot:title>
        {{ $component->formatAlert('Server Error') }}
    </x-slot>

    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

<a name="slot-attributes"></a>
#### 插槽屬性

與 Blade 元件一樣，您可以為插槽指派額外[屬性](#component-attributes)，例如 CSS 類別名稱：

```xml
<x-card class="shadow-sm">
    <x-slot:heading class="font-bold">
        Heading
    </x-slot>

    Content

    <x-slot:footer class="text-sm">
        Footer
    </x-slot>
</x-card>
```

若要與插槽屬性互動，您可以存取插槽變數的 `attributes` 屬性。如需有關如何與屬性互動的詳細資訊，請參閱[元件屬性](#component-attributes)的說明文件：

```blade
@props([
    'heading',
    'footer',
])

<div {{ $attributes->class(['border']) }}>
    <h1 {{ $heading->attributes->class(['text-lg']) }}>
        {{ $heading }}
    </h1>

    {{ $slot }}

    <footer {{ $footer->attributes->class(['text-gray-700']) }}>
        {{ $footer }}
    </footer>
</div>
```

<a name="inline-component-views"></a>
### 內嵌元件視圖

對於非常小的元件，同時管理元件類別和元件的視圖範本可能會讓人覺得麻煩。因此，您可以將元件標記包在 `Illuminate\View\RawTemplate` 執行個體中，直接從 `render` 方法傳回：

```php
use Illuminate\View\RawTemplate;

/**
 * Get the view / contents that represent the component.
 */
public function render(): RawTemplate
{
    return new RawTemplate(<<<'blade'
        <div class="alert alert-danger">
            {{ $slot }}
        </div>
    blade);
}
```

> [!WARNING]
> `RawTemplate` 會以 Blade 編譯並執行，因此注入的內容可能導致遠端程式碼執行。切勿從不受信任的資料建構範本。請改為將資料傳遞給元件，並使用 Blade 會跳脫內容的 `{{ }}` 語法顯示。

<a name="generating-inline-view-components"></a>
#### 產生內嵌視圖元件

若要建立會渲染內嵌視圖的元件，您可以在執行 `make:component` 指令時使用 `inline` 選項：

```shell
php artisan make:component Alert --inline
```

<a name="using-attributes-slots-within-component-class"></a>
#### 在內嵌視圖中存取屬性與插槽

如果您需要在類別的 `render` 方法內取得元件名稱、屬性（attributes）或插槽（slot），您可以改為傳回閉包。閉包會接收 `$data` 陣列作為其唯一引數：

```php
use Closure;
use Illuminate\View\RawTemplate;

/**
 * Get the view / contents that represent the component.
 */
public function render(): Closure
{
    return function (array $data) {
        // $data['componentName'];
        // $data['attributes'];
        // $data['slot'];

        if ($data['slot']->isEmpty()) {
            return new RawTemplate('<div {{ $attributes }}>No content provided.</div>');
        }

        return new RawTemplate('<div {{ $attributes }}>{{ $slot }}</div>');
    };
}
```

`componentName` 等於 HTML 標籤中 `x-` 前置詞之後所使用的名稱。因此 `<x-alert />` 的 `componentName` 會是 `alert`。`attributes` 元素會包含 HTML 標籤上所有存在的屬性。`slot` 元素是 `Illuminate\View\ComponentSlot` 執行個體，其中包含元件插槽的內容。

閉包應傳回視圖名稱或 `RawTemplate` 執行個體。

> [!WARNING]
> `$data` 陣列中的元素應被視為不受信任，因為它們包含傳遞給元件的屬性和插槽內容。切勿將它們嵌入您的閉包傳回的範本中，因為這麼做可能導致遠端程式碼執行。

<a name="dynamic-components"></a>
### 動態元件

有時您可能需要渲染元件，但直到執行階段才知道要渲染哪個元件。在這種情況下，您可以使用 Laravel 內建的 `dynamic-component` 元件，根據執行階段的值或變數來渲染元件：

```blade
// $componentName = "secondary-button";

<x-dynamic-component :component="$componentName" class="mt-4" />
```

<a name="manually-registering-components"></a>
### 手動註冊元件

> [!NOTE]
> 以下有關手動註冊元件的說明文件，主要適用於撰寫包含視圖元件的 Laravel 套件的人員。如果您不是在撰寫套件，本節元件說明文件可能與您無關。

為您自己的應用程式撰寫元件時，元件會在 `app/View/Components` 目錄和 `resources/views/components` 目錄中自動被探索出來。

不過，如果您要建置使用 Blade 元件的套件，或將元件放在非慣例的目錄中，您將需要手動註冊您的元件類別及其 HTML 標籤別名，讓 Laravel 知道在哪裡找到該元件。您通常應該在套件服務提供者的 `boot` 方法中註冊元件：

```php
use Illuminate\Support\Facades\Blade;
use VendorPackage\View\Components\AlertComponent;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::component('package-alert', AlertComponent::class);
}
```

元件註冊完成後，就可以使用其標籤別名來渲染：

```blade
<x-package-alert/>
```

#### 自動載入套件元件

或者，您可以使用 `componentNamespace` 方法，依慣例自動載入元件類別。例如，`Nightshade` 套件可能有 `Calendar` 和 `ColorPicker` 元件，位於 `Nightshade\Views\Components` 命名空間中：

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');
}
```

這將允許使用 `package-name::` 語法，透過廠商命名空間來使用套件元件：

```blade
<x-nightshade::calendar />
<x-nightshade::color-picker />
```

Blade 會將元件名稱轉為帕斯卡命名法（pascal-casing），以自動偵測與此元件連結的類別。子目錄也支援使用「點」記法。

<a name="anonymous-components"></a>
## 匿名元件

與內嵌元件類似，匿名元件提供了一種透過單一檔案管理元件的機制。不過，匿名元件使用單一視圖檔案，且沒有關聯的類別。若要定義匿名元件，您只需要將一個 Blade 範本放在 `resources/views/components` 目錄中。例如，假設您在 `resources/views/components/alert.blade.php` 定義了一個元件，您可以直接像這樣渲染它：

```blade
<x-alert/>
```

您可以使用 `.` 字元來表示元件是否巢狀在 `components` 目錄中更深處。例如，假設元件定義在 `resources/views/components/inputs/button.blade.php`，您可以像這樣渲染它：

```blade
<x-inputs.button/>
```

若要透過 Artisan 建立匿名元件，您可以在呼叫 `make:component` 指令時使用 `--view` 選項：

```shell
php artisan make:component forms.input --view
```

上述指令會在 `resources/views/components/forms/input.blade.php` 建立一個 Blade 檔案，可透過 `<x-forms.input />` 作為元件渲染。

<a name="anonymous-index-components"></a>
### 匿名索引元件

有時，當元件由許多 Blade 範本組成時，您可能想將該元件的範本分組在單一目錄中。例如，想像一個具有以下目錄結構的「手風琴」元件：

```text
/resources/views/components/accordion.blade.php
/resources/views/components/accordion/item.blade.php
```

此目錄結構可讓您像這樣渲染手風琴元件及其項目：

```blade
<x-accordion>
    <x-accordion.item>
        ...
    </x-accordion.item>
</x-accordion>
```

不過，若要透過 `x-accordion` 渲染手風琴元件，我們被迫將「索引」手風琴元件範本放在 `resources/views/components` 目錄中，而不是將它與其他手風琴相關範本一起巢狀在 `accordion` 目錄中。

幸運的是，Blade 允許您將與元件目錄名稱相符的檔案放在元件目錄本身之內。當此範本存在時，即使它巢狀在目錄中，也可以作為元件的「根」元素來渲染。因此，我們可以繼續使用上述範例中的相同 Blade 語法；不過，我們將像這樣調整目錄結構：

```text
/resources/views/components/accordion/accordion.blade.php
/resources/views/components/accordion/item.blade.php
```

<a name="data-properties-attributes"></a>
### 資料屬性／屬性

由於匿名元件沒有任何關聯的類別，您可能會想知道如何區分哪些資料應以變數傳遞給元件，以及哪些屬性應放在元件的[屬性袋](#component-attributes)中。

您可以使用元件 Blade 範本頂端的 `@props` 指令，指定哪些屬性應被視為資料變數。元件上的所有其他屬性都會透過元件的屬性袋提供使用。如果您想為資料變數提供預設值，您可以將變數名稱指定為陣列鍵，並將預設值指定為陣列值：

```blade
<!-- /resources/views/components/alert.blade.php -->

@props(['type' => 'info', 'message'])

<div {{ $attributes->merge(['class' => 'alert alert-'.$type]) }}>
    {{ $message }}
</div>
```

給定上述元件定義，我們可以像這樣渲染元件：

```blade
<x-alert type="error" :message="$message" class="mb-4"/>
```

<a name="accessing-parent-data"></a>
### 存取父層資料

有時您可能想在子元件內存取父元件的資料。在這些情況下，您可以使用 `@aware` 指令。例如，想像我們正在建置一個複雜的選單元件，由父元件 `<x-menu>` 和子元件 `<x-menu.item>` 組成：

```blade
<x-menu color="purple">
    <x-menu.item>...</x-menu.item>
    <x-menu.item>...</x-menu.item>
</x-menu>
```

`<x-menu>` 元件的實作可能如下所示：

```blade
<!-- /resources/views/components/menu/index.blade.php -->

@props(['color' => 'gray'])

<ul {{ $attributes->merge(['class' => 'bg-'.$color.'-200']) }}>
    {{ $slot }}
</ul>
```

因為 `color` prop 只傳遞給父元件（`<x-menu>`），所以在 `<x-menu.item>` 內無法使用。不過，如果我們使用 `@aware` 指令，我們也可以讓它在 `<x-menu.item>` 內使用：

```blade
<!-- /resources/views/components/menu/item.blade.php -->

@aware(['color' => 'gray'])

<li {{ $attributes->merge(['class' => 'text-'.$color.'-800']) }}>
    {{ $slot }}
</li>
```

> [!WARNING]
> `@aware` 指令無法存取未透過 HTML 屬性明確傳遞給父元件的父層資料。未明確傳遞給父元件的 `@props` 預設值無法由 `@aware` 指令存取。

<a name="anonymous-component-paths"></a>
### 匿名元件路徑

如先前所述，匿名元件通常是透過將 Blade 範本放在 `resources/views/components` 目錄中來定義。不過，您有時可能會想在 Laravel 中註冊其他匿名元件路徑，作為預設路徑之外的補充。

`anonymousComponentPath` 方法接受匿名元件位置的「路徑」作為其第一個引數，以及元件應置於其下的選用「命名空間」作為其第二個引數。通常，此方法應從應用程式的某個[服務提供者](/docs/{{version}}/providers)的 `boot` 方法中呼叫：

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Blade::anonymousComponentPath(__DIR__.'/../components');
}
```

當元件路徑在註冊時未指定前置詞，如上述範例所示，它們也可以在您的 Blade 元件中渲染，而不需要對應的前置詞。例如，如果上述註冊的路徑中存在一個 `panel.blade.php` 元件，它可以像這樣渲染：

```blade
<x-panel />
```

前置詞「命名空間」可以作為第二個引數提供給 `anonymousComponentPath` 方法：

```php
Blade::anonymousComponentPath(__DIR__.'/../components', 'dashboard');
```

當提供前置詞時，該「命名空間」內的元件可以在渲染時，於元件名稱前加上對應的前置詞：

```blade
<x-dashboard::panel />
```

<a name="building-layouts"></a>
## 建立版面配置

<a name="layouts-using-components"></a>
### 使用元件的版面配置

大多數網頁應用程式會在各種頁面中維持相同的一般版面配置。如果我們必須在建立的每個視圖中重複整個版面配置 HTML，我們的應用程式將會變得非常麻煩且難以維護。幸運的是，我們可以將此版面配置定義為單一 [Blade 元件](#components)，然後在整個應用程式中使用它，這非常方便。

<a name="defining-the-layout-component"></a>
#### 定義版面配置元件

例如，想像我們正在建置一個「待辦事項」清單應用程式。我們可能會定義一個 `layout` 元件，如下所示：

```blade
<!-- resources/views/components/layout.blade.php -->

<html>
    <head>
        <title>{{ $title ?? 'Todo Manager' }}</title>
    </head>
    <body>
        <h1>Todos</h1>
        <hr/>
        {{ $slot }}
    </body>
</html>
```

<a name="applying-the-layout-component"></a>
#### 套用版面配置元件

定義好 `layout` 元件後，我們可以建立一個使用該元件的 Blade 視圖。在此範例中，我們將定義一個簡單的視圖來顯示我們的任務清單：

```blade
<!-- resources/views/tasks.blade.php -->

<x-layout>
    @foreach ($tasks as $task)
        <div>{{ $task }}</div>
    @endforeach
</x-layout>
```

請記住，注入元件的內容會提供給 `layout` 元件內的預設 `$slot` 變數。正如您可能注意到的，我們的 `layout` 也會在提供 `$title` 插槽時使用它；否則，會顯示預設標題。我們可以使用[元件說明文件](#components)中討論的標準插槽語法，從任務清單視圖注入自訂標題：

```blade
<!-- resources/views/tasks.blade.php -->

<x-layout>
    <x-slot:title>
        Custom Title
    </x-slot>

    @foreach ($tasks as $task)
        <div>{{ $task }}</div>
    @endforeach
</x-layout>
```

現在我們已經定義了版面配置和任務清單視圖，我們只需要從路由傳回 `task` 視圖：

```php
use App\Models\Task;

Route::get('/tasks', function () {
    return view('tasks', ['tasks' => Task::all()]);
});
```

<a name="layouts-using-template-inheritance"></a>
### 使用範本繼承的版面配置

<a name="defining-a-layout"></a>
#### 定義版面配置

版面配置也可以透過「範本繼承」來建立。在[元件](#components)推出之前，這是建置應用程式的主要方式。

首先，讓我們看一個簡單的範例。我們先來檢視頁面的版面配置。由於大多數網頁應用程式會在各種頁面中維持相同的一般版面配置，因此將此版面配置定義為單一 Blade 視圖非常方便：

```blade
<!-- resources/views/layouts/app.blade.php -->

<html>
    <head>
        <title>App Name - @yield('title')</title>
    </head>
    <body>
        @section('sidebar')
            This is the master sidebar.
        @show

        <div class="container">
            @yield('content')
        </div>
    </body>
</html>
```

如您所見，此檔案包含典型的 HTML 標記。不過，請注意 `@section` 和 `@yield` 指令。`@section` 指令，如其名稱所示，定義一個內容區段，而 `@yield` 指令則用於顯示指定區段的內容。

現在我們已經為應用程式定義了版面配置，讓我們定義一個繼承該版面配置的子頁面。

<a name="extending-a-layout"></a>
#### 擴充版面配置

定義子視圖時，請使用 `@extends` Blade 指令指定子視圖要「繼承」哪個版面配置。擴充 Blade 版面配置的視圖可以使用 `@section` 指令將內容注入版面配置的區段中。請記住，如上述範例所示，這些區段的內容會使用 `@yield` 顯示在版面配置中：

```blade
<!-- resources/views/child.blade.php -->

@extends('layouts.app')

@section('title', 'Page Title')

@section('sidebar')
    @@parent

    <p>This is appended to the master sidebar.</p>
@endsection

@section('content')
    <p>This is my body content.</p>
@endsection
```

在此範例中，`sidebar` 區段使用 `@@parent` 指令將內容附加（而不是覆寫）到版面配置的側邊欄。當視圖被渲染時，`@@parent` 指令會由版面配置的內容取代。

> [!NOTE]
> 與前一個範例相反，此 `sidebar` 區段以 `@endsection` 結束，而不是 `@show`。`@endsection` 指令只會定義區段，而 `@show` 則會定義並**立即輸出**該區段。

`@yield` 指令也接受預設值作為其第二個參數。如果要輸出的區段未定義，則會渲染此值：

```blade
@yield('content', 'Default content')
```

<a name="forms"></a>
## 表單

<a name="csrf-field"></a>
### CSRF 欄位

每當您在應用程式中定義 HTML 表單時，都應該在表單中包含一個隱藏的 CSRF 權杖欄位，以便[CSRF 保護](/docs/{{version}}/csrf)中介層可以驗證請求。您可以使用 `@csrf` Blade 指令來產生權杖欄位：

```blade
<form method="POST" action="/profile">
    @csrf

    ...
</form>
```

<a name="method-field"></a>
### Method 欄位

由於 HTML 表單無法發出 `PUT`、`PATCH` 或 `DELETE` 請求，您將需要加入一個隱藏的 `_method` 欄位來偽造這些 HTTP 動詞。`@method` Blade 指令可以為您建立此欄位：

```blade
<form action="/foo/bar" method="POST">
    @method('PUT')

    ...
</form>
```

<a name="validation-errors"></a>
### 驗證錯誤

`@error` 指令可用於快速檢查指定屬性是否存在[驗證錯誤訊息](/docs/{{version}}/validation#quick-displaying-the-validation-errors)。在 `@error` 指令內，您可以輸出 `$message` 變數來顯示錯誤訊息：

```blade
<!-- /resources/views/post/create.blade.php -->

<label for="title">Post Title</label>

<input
    id="title"
    type="text"
    class="@error('title') is-invalid @enderror"
/>

@error('title')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

由於 `@error` 指令會編譯為「if」陳述式，您可以使用 `@else` 指令在屬性沒有錯誤時渲染內容：

```blade
<!-- /resources/views/auth.blade.php -->

<label for="email">Email address</label>

<input
    id="email"
    type="email"
    class="@error('email') is-invalid @else is-valid @enderror"
/>
```

您可以將[特定錯誤袋的名稱](/docs/{{version}}/validation#named-error-bags)作為第二個參數傳遞給 `@error` 指令，以在包含多個表單的頁面上擷取驗證錯誤訊息：

```blade
<!-- /resources/views/auth.blade.php -->

<label for="email">Email address</label>

<input
    id="email"
    type="email"
    class="@error('email', 'login') is-invalid @enderror"
/>

@error('email', 'login')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

<a name="stacks"></a>
## 堆疊

Blade 可讓您推送到具名堆疊，這些堆疊可以在另一個視圖或版面配置中的其他位置渲染。這對於指定子視圖所需的任何 JavaScript 程式庫特別有用：

```blade
@push('scripts')
    <script src="/example.js"></script>
@endpush
```

如果您想在給定布林運算式評估為 `true` 時 `@push` 內容，可以使用 `@pushIf` 指令：

```blade
@pushIf($shouldPush, 'scripts')
    <script src="/example.js"></script>
@endPushIf
```

您可以依需要多次推送到堆疊。若要渲染完整的堆疊內容，請將堆疊名稱傳遞給 `@stack` 指令：

```blade
<head>
    <!-- Head Contents -->

    @stack('scripts')
</head>
```

`@stack` 指令會在執行到它的當下，渲染已推送的內容。之後才推送的內容（例如在同一版面配置元件中，渲染於 `@stack` 指令下方的元件所推送的內容）將不會包含在內。如果您需要從這類元件推送，請將 `@stack` 指令放在它們之後，例如放在 `<body>` 標籤的結尾。

如果您想將內容前置到堆疊的開頭，您應該使用 `@prepend` 指令：

```blade
@push('scripts')
    This will be second...
@endpush

// Later...

@prepend('scripts')
    This will be first...
@endprepend
```

`@hasstack` 指令可用於判斷堆疊是否為空：

```blade
@hasstack('list')
    <ul>
        @stack('list')
    </ul>
@endif
```

<a name="service-injection"></a>
## 服務注入

`@inject` 指令可用於從 Laravel [服務容器](/docs/{{version}}/container)擷取服務。傳遞給 `@inject` 的第一個引數是服務將放入的變數名稱，而第二個引數是您想解析的服務類別或介面名稱：

```blade
@inject('metrics', 'App\Services\MetricsService')

<div>
    Monthly Revenue: {{ $metrics->monthlyRevenue() }}.
</div>
```

<a name="rendering-inline-blade-templates"></a>
## 渲染內嵌 Blade 範本

有時您可能需要將原始的 Blade 範本字串轉換為有效的 HTML。您可以使用 `Blade` 門面提供的 `render` 方法來完成這項工作。`render` 方法接受 Blade 範本字串，以及一個選用的資料陣列以提供給範本：

```php
use Illuminate\Support\Facades\Blade;

return Blade::render('Hello, {{ $name }}', ['name' => 'Julian Bashir']);
```

Laravel 會將內嵌 Blade 範本寫入 `storage/framework/views` 目錄來進行渲染。如果您想讓 Laravel 在渲染 Blade 範本後移除這些暫存檔案，您可以將 `deleteCachedView` 引數提供給該方法：

```php
return Blade::render(
    'Hello, {{ $name }}',
    ['name' => 'Julian Bashir'],
    deleteCachedView: true
);
```

> [!WARNING]
> 傳遞給 `render` 方法的範本字串會以 Blade 編譯並執行，因此注入的內容可能導致遠端程式碼執行。切勿從不受信任的資料建構範本。而是使用該方法的第二個引數傳遞資料，並使用 Blade 會跳脫內容的 `{{ }}` 語法顯示。

<a name="rendering-blade-fragments"></a>
## 渲染 Blade 片段

使用 [Turbo](https://turbo.hotwired.dev/) 和 [htmx](https://htmx.org/) 這類前端框架時，您有時可能需要在 HTTP 回應中只傳回 Blade 範本的一部分。Blade「片段」可讓您做到這一點。首先，請將 Blade 範本的一部分放在 `@fragment` 與 `@endfragment` 指令中：

```blade
@fragment('user-list')
    <ul>
        @foreach ($users as $user)
            <li>{{ $user->name }}</li>
        @endforeach
    </ul>
@endfragment
```

然後，在渲染使用此範本的視圖時，您可以呼叫 `fragment` 方法，指定僅將指定的片段包含在傳出的 HTTP 回應中：

```php
return view('dashboard', ['users' => $users])->fragment('user-list');
```

`fragmentIf` 方法可讓您根據給定條件，有條件地傳回視圖的片段。否則，將傳回整個視圖：

```php
return view('dashboard', ['users' => $users])
    ->fragmentIf($request->hasHeader('HX-Request'), 'user-list');
```

`fragments` 和 `fragmentsIf` 方法可讓您在回應中傳回多個視圖片段。這些片段會串接在一起：

```php
view('dashboard', ['users' => $users])
    ->fragments(['user-list', 'comment-list']);

view('dashboard', ['users' => $users])
    ->fragmentsIf(
        $request->hasHeader('HX-Request'),
        ['user-list', 'comment-list']
    );
```

<a name="extending-blade"></a>
## 擴充 Blade

Blade 可讓您使用 `directive` 方法定義自己的自訂指令。當 Blade 編譯器遇到自訂指令時，它會呼叫提供的回呼，並傳入該指令包含的運算式。

以下範例會建立一個 `@datetime($var)` 指令，用於格式化給定的 `$var`，該變數應為 `DateTime` 的執行個體：

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Blade;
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
        Blade::directive('datetime', function (string $expression) {
            return "<?php echo ($expression)->format('m/d/Y H:i'); ?>";
        });
    }
}
```

如您所見，我們會將 `format` 方法串接到傳遞給該指令的任何運算式上。因此，在此範例中，此指令產生的最終 PHP 會是：

```php
<?php echo ($var)->format('m/d/Y H:i'); ?>
```

> [!WARNING]
> 更新 Blade 指令的邏輯後，您將需要刪除所有已快取的 Blade 視圖。已快取的 Blade 視圖可以使用 `view:clear` Artisan 指令移除。

<a name="custom-echo-handlers"></a>
### 自訂 Echo 處理常式

如果您嘗試使用 Blade「echo」一個物件，物件的 `__toString` 方法會被呼叫。[__toString](https://www.php.net/manual/en/language.oop5.magic.php#object.tostring) 方法是 PHP 內建的「魔術方法」之一。不過，有時您可能無法控制給定類別的 `__toString` 方法，例如當您互動的類別屬於第三方程式庫時。

在這些情況下，Blade 允許您針對該特定類型的物件註冊自訂 echo 處理常式。若要完成這項工作，您應該呼叫 Blade 的 `stringable` 方法。`stringable` 方法接受一個閉包。此閉包應為其負責渲染的物件類型提供型別提示。通常，`stringable` 方法應在應用程式的 `AppServiceProvider` 類別的 `boot` 方法中呼叫：

```php
use Illuminate\Support\Facades\Blade;
use Money\Money;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Blade::stringable(function (Money $money) {
        return $money->formatTo('en_GB');
    });
}
```

定義好自訂 echo 處理常式後，您可以直接在 Blade 範本中輸出該物件：

```blade
Cost: {{ $money }}
```

<a name="custom-if-statements"></a>
### 自訂 If 陳述式

在定義簡單的自訂條件陳述式時，撰寫自訂指令有時會比必要的更複雜。因此，Blade 提供了 `Blade::if` 方法，可讓您使用閉包快速定義自訂條件指令。例如，讓我們定義一個自訂條件，用於檢查應用程式所設定的預設「磁碟」。我們可以在我們的 `AppServiceProvider` 的 `boot` 方法中這麼做：

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Blade::if('disk', function (string $value) {
        return config('filesystems.default') === $value;
    });
}
```

定義好自訂條件後，您可以在範本中使用它：

```blade
@disk('local')
    <!-- The application is using the local disk... -->
@elsedisk('s3')
    <!-- The application is using the s3 disk... -->
@else
    <!-- The application is using some other disk... -->
@enddisk

@unlessdisk('local')
    <!-- The application is not using the local disk... -->
@enddisk
```
