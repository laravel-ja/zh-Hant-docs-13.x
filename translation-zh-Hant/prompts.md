# 提示

- [簡介](#introduction)
- [安裝](#installation)
- [可用的提示](#available-prompts)
    - [文字](#text)
    - [多行文字](#textarea)
    - [數字](#number)
    - [密碼](#password)
    - [確認](#confirm)
    - [選取](#select)
    - [多重選取](#multiselect)
    - [建議](#suggest)
    - [搜尋](#search)
    - [多重搜尋](#multisearch)
    - [暫停](#pause)
    - [自動完成](#autocomplete)
- [在驗證前轉換輸入](#transforming-input-before-validation)
- [表單](#forms)
- [資訊訊息](#informational-messages)
- [標註框](#callouts)
- [表格](#tables)
- [旋轉指示器](#spin)
- [進度條](#progress)
- [任務](#task)
- [串流](#stream)
- [終端機標題](#terminal-title)
- [清除終端機](#clear)
- [終端機注意事項](#terminal-considerations)
- [不支援的環境與備援](#fallbacks)
- [測試](#testing)

<a name="introduction"></a>
## 簡介

[Laravel Prompts](https://github.com/laravel/prompts) 是一個 PHP 套件，可為您的命令列應用程式加入美觀且易於使用的表單，並具備類似瀏覽器的功能，包括預留位置文字與驗證。

<img src="https://laravel.com/img/docs/prompts-example.png">

Laravel Prompts 非常適合在您的 [Artisan 主控台指令](/docs/{{version}}/artisan#writing-commands)中接收使用者輸入，但它也可以用於任何命令列 PHP 專案。

> [!NOTE]
> Laravel Prompts 支援 macOS、Linux，以及搭配 WSL 的 Windows。如需更多資訊，請參閱我們關於[不支援的環境與備援](#fallbacks)的說明文件。

<a name="installation"></a>
## 安裝

最新版本的 Laravel 已內含 Laravel Prompts。

您也可以使用 Composer 套件管理員，將 Laravel Prompts 安裝到其他 PHP 專案中：

```shell
composer require laravel/prompts
```

<a name="available-prompts"></a>
## 可用的提示

<a name="text"></a>
### 文字

`text` 函式會以指定的問題提示使用者、接收其輸入，然後將其傳回：

```php
use function Laravel\Prompts\text;

$name = text('What is your name?');
```

您也可以加入預留位置文字、預設值以及資訊提示：

```php
$name = text(
    label: 'What is your name?',
    placeholder: 'E.g. Taylor Otwell',
    default: $user?->name,
    hint: 'This will be displayed on your profile.'
);
```

<a name="text-required"></a>
#### 必填值

如果您要求必須輸入值，可以傳入 `required` 引數：

```php
$name = text(
    label: 'What is your name?',
    required: true
);
```

如果您想自訂驗證訊息，也可以傳入字串：

```php
$name = text(
    label: 'What is your name?',
    required: 'Your name is required.'
);
```

<a name="text-validation"></a>
#### 額外驗證

最後，如果您想執行額外的驗證邏輯，可以將閉包傳入 `validate` 引數：

```php
$name = text(
    label: 'What is your name?',
    validate: fn (string $value) => match (true) {
        strlen($value) < 3 => 'The name must be at least 3 characters.',
        strlen($value) > 255 => 'The name must not exceed 255 characters.',
        default => null
    }
);
```

閉包會收到已輸入的值，並可傳回錯誤訊息，若驗證通過則傳回 `null`。

或者，您也可以運用 Laravel [驗證器](/docs/{{version}}/validation)的強大功能。做法是將包含屬性名稱與所需驗證規則的陣列提供給 `validate` 引數：

```php
$name = text(
    label: 'What is your name?',
    validate: ['name' => 'required|max:255|unique:users']
);
```

<a name="textarea"></a>
### 多行文字

`textarea` 函式會以指定的問題提示使用者、透過多行文字區域接收其輸入，然後將其傳回：

```php
use function Laravel\Prompts\textarea;

$story = textarea('Tell me a story.');
```

您也可以加入預留位置文字、預設值以及資訊提示：

```php
$story = textarea(
    label: 'Tell me a story.',
    placeholder: 'This is a story about...',
    hint: 'This will be displayed on your profile.'
);
```

<a name="textarea-required"></a>
#### 必填值

如果您要求必須輸入值，可以傳入 `required` 引數：

```php
$story = textarea(
    label: 'Tell me a story.',
    required: true
);
```

如果您想自訂驗證訊息，也可以傳入字串：

```php
$story = textarea(
    label: 'Tell me a story.',
    required: 'A story is required.'
);
```

<a name="textarea-validation"></a>
#### 額外驗證

最後，如果您想執行額外的驗證邏輯，可以將閉包傳入 `validate` 引數：

```php
$story = textarea(
    label: 'Tell me a story.',
    validate: fn (string $value) => match (true) {
        strlen($value) < 250 => 'The story must be at least 250 characters.',
        strlen($value) > 10000 => 'The story must not exceed 10,000 characters.',
        default => null
    }
);
```

閉包會收到已輸入的值，並可傳回錯誤訊息，若驗證通過則傳回 `null`。

或者，您也可以運用 Laravel [驗證器](/docs/{{version}}/validation)的強大功能。做法是將包含屬性名稱與所需驗證規則的陣列提供給 `validate` 引數：

```php
$story = textarea(
    label: 'Tell me a story.',
    validate: ['story' => 'required|max:10000']
);
```

<a name="number"></a>
### 數字

`number` 函式會以指定的問題提示使用者、接收其數字輸入，然後將其傳回。`number` 函式允許使用者使用上下方向鍵來調整數字：

```php
use function Laravel\Prompts\number;

$number = number('How many copies would you like?');
```

您也可以加入預留位置文字、預設值以及資訊提示：

```php
$name = number(
    label: 'How many copies would you like?',
    placeholder: '5',
    default: 1,
    hint: 'This will be determine how many copies to create.'
);
```

<a name="number-required"></a>
#### 必填值

如果您要求必須輸入值，可以傳入 `required` 引數：

```php
$copies = number(
    label: 'How many copies would you like?',
    required: true
);
```

如果您想自訂驗證訊息，也可以傳入字串：

```php
$copies = number(
    label: 'How many copies would you like?',
    required: 'A number of copies is required.'
);
```

<a name="number-validation"></a>
#### 額外驗證

最後，如果您想執行額外的驗證邏輯，可以將閉包傳入 `validate` 引數：

```php
$copies = number(
    label: 'How many copies would you like?',
    validate: fn (?int $value) => match (true) {
        $value < 1 => 'At least one copy is required.',
        $value > 100 => 'You may not create more than 100 copies.',
        default => null
    }
);
```

閉包會收到已輸入的值，並可傳回錯誤訊息，若驗證通過則傳回 `null`。

或者，您也可以運用 Laravel [驗證器](/docs/{{version}}/validation)的強大功能。做法是將包含屬性名稱與所需驗證規則的陣列提供給 `validate` 引數：

```php
$copies = number(
    label: 'How many copies would you like?',
    validate: ['copies' => 'required|integer|min:1|max:100']
);
```

<a name="password"></a>
### 密碼

`password` 函式與 `text` 函式類似，但使用者在主控台輸入時，輸入內容會以遮罩顯示。這在詢問密碼等敏感資訊時非常有用：

```php
use function Laravel\Prompts\password;

$password = password('What is your password?');
```

您也可以加入預留位置文字與資訊提示：

```php
$password = password(
    label: 'What is your password?',
    placeholder: 'password',
    hint: 'Minimum 8 characters.'
);
```

<a name="password-required"></a>
#### 必填值

如果您要求必須輸入值，可以傳入 `required` 引數：

```php
$password = password(
    label: 'What is your password?',
    required: true
);
```

如果您想自訂驗證訊息，也可以傳入字串：

```php
$password = password(
    label: 'What is your password?',
    required: 'The password is required.'
);
```

<a name="password-validation"></a>
#### 額外驗證

最後，如果您想執行額外的驗證邏輯，可以將閉包傳入 `validate` 引數：

```php
$password = password(
    label: 'What is your password?',
    validate: fn (string $value) => match (true) {
        strlen($value) < 8 => 'The password must be at least 8 characters.',
        default => null
    }
);
```

閉包會收到已輸入的值，並可傳回錯誤訊息，若驗證通過則傳回 `null`。

或者，您也可以運用 Laravel [驗證器](/docs/{{version}}/validation)的強大功能。做法是將包含屬性名稱與所需驗證規則的陣列提供給 `validate` 引數：

```php
$password = password(
    label: 'What is your password?',
    validate: ['password' => 'min:8']
);
```

<a name="confirm"></a>
### 確認

如果您需要請使用者進行「是或否」的確認，可以使用 `confirm` 函式。使用者可以使用方向鍵，或按下 `y` 或 `n` 來選取回應。此函式會傳回 `true` 或 `false`。

```php
use function Laravel\Prompts\confirm;

$confirmed = confirm('Do you accept the terms?');
```

您也可以加入預設值、自訂「Yes」與「No」標籤的文字，以及資訊提示：

```php
$confirmed = confirm(
    label: 'Do you accept the terms?',
    default: false,
    yes: 'I accept',
    no: 'I decline',
    hint: 'The terms must be accepted to continue.'
);
```

<a name="confirm-required"></a>
#### 要求選擇「Yes」

如有必要，您可以傳入 `required` 引數，要求使用者選擇「Yes」：

```php
$confirmed = confirm(
    label: 'Do you accept the terms?',
    required: true
);
```

如果您想自訂驗證訊息，也可以傳入字串：

```php
$confirmed = confirm(
    label: 'Do you accept the terms?',
    required: 'You must accept the terms to continue.'
);
```

<a name="select"></a>
### 選取

如果您需要讓使用者從預先定義的一組選項中選取，可以使用 `select` 函式：

```php
use function Laravel\Prompts\select;

$role = select(
    label: 'What role should the user have?',
    options: ['Member', 'Contributor', 'Owner']
);
```

您也可以指定預設選項與資訊提示：

```php
$role = select(
    label: 'What role should the user have?',
    options: ['Member', 'Contributor', 'Owner'],
    default: 'Owner',
    hint: 'The role may be changed at any time.'
);
```

您也可以將關聯式陣列傳入 `options` 引數，讓選取項目的鍵而非其值被傳回：

```php
$role = select(
    label: 'What role should the user have?',
    options: [
        'member' => 'Member',
        'contributor' => 'Contributor',
        'owner' => 'Owner',
    ],
    default: 'owner'
);
```

清單開始捲動前最多會顯示五個選項。您可以透過傳入 `scroll` 引數來自訂此設定：

```php
$role = select(
    label: 'Which category would you like to assign?',
    options: Category::pluck('name', 'id'),
    scroll: 10
);
```

<a name="select-info"></a>
#### 次要資訊

`info` 引數可用來顯示目前反白選項的額外資訊。當傳入閉包時，它會收到目前反白選項的值，並應傳回字串或 `null`：

```php
$role = select(
    label: 'What role should the user have?',
    options: [
        'member' => 'Member',
        'contributor' => 'Contributor',
        'owner' => 'Owner',
    ],
    info: fn (string $value) => match ($value) {
        'member' => 'Can view and comment.',
        'contributor' => 'Can view, comment, and edit.',
        'owner' => 'Full access to all resources.',
        default => null,
    }
);
```

如果資訊不取決於反白的選項，您也可以將靜態字串傳入 `info` 引數：

```php
$role = select(
    label: 'What role should the user have?',
    options: ['Member', 'Contributor', 'Owner'],
    info: 'The role may be changed at any time.'
);
```

<a name="select-validation"></a>
#### 額外驗證

與其他提示函式不同，`select` 函式不接受 `required` 引數，因為不可能完全不選任何項目。不過，若您需要顯示某個選項但禁止選取它，可以將閉包傳入 `validate` 引數：

```php
$role = select(
    label: 'What role should the user have?',
    options: [
        'member' => 'Member',
        'contributor' => 'Contributor',
        'owner' => 'Owner',
    ],
    validate: fn (string $value) =>
        $value === 'owner' && User::where('role', 'owner')->exists()
            ? 'An owner already exists.'
            : null
);
```

如果 `options` 引數是關聯式陣列，則閉包會收到選取的鍵，否則會收到選取的值。閉包可以傳回錯誤訊息，若驗證通過則傳回 `null`。

<a name="multiselect"></a>
### 多重選取

如果您需要讓使用者選取多個選項，可以使用 `multiselect` 函式：

```php
use function Laravel\Prompts\multiselect;

$permissions = multiselect(
    label: 'What permissions should be assigned?',
    options: ['Read', 'Create', 'Update', 'Delete']
);
```

您也可以指定預設選項與資訊提示：

```php
use function Laravel\Prompts\multiselect;

$permissions = multiselect(
    label: 'What permissions should be assigned?',
    options: ['Read', 'Create', 'Update', 'Delete'],
    default: ['Read', 'Create'],
    hint: 'Permissions may be updated at any time.'
);
```

您也可以將關聯式陣列傳入 `options` 引數，以傳回所選選項的鍵而非其值：

```php
$permissions = multiselect(
    label: 'What permissions should be assigned?',
    options: [
        'read' => 'Read',
        'create' => 'Create',
        'update' => 'Update',
        'delete' => 'Delete',
    ],
    default: ['read', 'create']
);
```

清單開始捲動前最多會顯示五個選項。您可以透過傳入 `scroll` 引數來自訂此設定：

```php
$categories = multiselect(
    label: 'What categories should be assigned?',
    options: Category::pluck('name', 'id'),
    scroll: 10
);
```

<a name="multiselect-info"></a>
#### 次要資訊

`info` 引數可用來顯示目前反白選項的額外資訊。當傳入閉包時，它會收到目前反白選項的值，並應傳回字串或 `null`：

```php
$permissions = multiselect(
    label: 'What permissions should be assigned?',
    options: [
        'read' => 'Read',
        'create' => 'Create',
        'update' => 'Update',
        'delete' => 'Delete',
    ],
    info: fn (string $value) => match ($value) {
        'read' => 'View resources and their properties.',
        'create' => 'Create new resources.',
        'update' => 'Modify existing resources.',
        'delete' => 'Permanently remove resources.',
        default => null,
    }
);
```

<a name="multiselect-required"></a>
#### 要求必填值

預設情況下，使用者可以選取零個或多個選項。您可以傳入 `required` 引數，改為強制至少選取一個選項：

```php
$categories = multiselect(
    label: 'What categories should be assigned?',
    options: Category::pluck('name', 'id'),
    required: true
);
```

如果您想自訂驗證訊息，可以提供字串給 `required` 引數：

```php
$categories = multiselect(
    label: 'What categories should be assigned?',
    options: Category::pluck('name', 'id'),
    required: 'You must select at least one category'
);
```

<a name="multiselect-validation"></a>
#### 額外驗證

若您需要顯示某個選項但禁止選取它，可以將閉包傳入 `validate` 引數：

```php
$permissions = multiselect(
    label: 'What permissions should the user have?',
    options: [
        'read' => 'Read',
        'create' => 'Create',
        'update' => 'Update',
        'delete' => 'Delete',
    ],
    validate: fn (array $values) => ! in_array('read', $values)
        ? 'All users require the read permission.'
        : null
);
```

如果 `options` 引數是關聯式陣列，則閉包會收到選取的鍵，否則會收到選取的值。閉包可以傳回錯誤訊息，若驗證通過則傳回 `null`。

<a name="suggest"></a>
### 建議

`suggest` 函式可用來為可能的選項提供自動完成。無論自動完成提示為何，使用者仍然可以輸入任何答案：

```php
use function Laravel\Prompts\suggest;

$name = suggest('What is your name?', ['Taylor', 'Dayle']);
```

或者，您可以將閉包作為第二個引數傳入 `suggest` 函式。使用者每輸入一個字元時都會呼叫該閉包。閉包應接受包含截至目前為止使用者輸入內容的字串參數，並傳回可用於自動完成的選項陣列：

```php
$name = suggest(
    label: 'What is your name?',
    options: fn ($value) => collect(['Taylor', 'Dayle'])
        ->filter(fn ($name) => Str::contains($name, $value, ignoreCase: true))
);
```

您也可以加入預留位置文字、預設值以及資訊提示：

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    placeholder: 'E.g. Taylor',
    default: $user?->name,
    hint: 'This will be displayed on your profile.'
);
```

<a name="suggest-info"></a>
#### 次要資訊

`info` 引數可用來顯示目前反白選項的額外資訊。當傳入閉包時，它會收到目前反白選項的值，並應傳回字串或 `null`：

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    info: fn (string $value) => match ($value) {
        'Taylor' => 'Administrator',
        'Dayle' => 'Contributor',
        default => null,
    }
);
```

<a name="suggest-required"></a>
#### 必填值

如果您要求必須輸入值，可以傳入 `required` 引數：

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    required: true
);
```

如果您想自訂驗證訊息，也可以傳入字串：

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    required: 'Your name is required.'
);
```

<a name="suggest-validation"></a>
#### 額外驗證

最後，如果您想執行額外的驗證邏輯，可以將閉包傳入 `validate` 引數：

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    validate: fn (string $value) => match (true) {
        strlen($value) < 3 => 'The name must be at least 3 characters.',
        strlen($value) > 255 => 'The name must not exceed 255 characters.',
        default => null
    }
);
```

閉包會收到已輸入的值，並可傳回錯誤訊息，若驗證通過則傳回 `null`。

或者，您也可以運用 Laravel [驗證器](/docs/{{version}}/validation)的強大功能。做法是將包含屬性名稱與所需驗證規則的陣列提供給 `validate` 引數：

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    validate: ['name' => 'required|min:3|max:255']
);
```

<a name="search"></a>
### 搜尋

如果您有許多選項可供使用者選取，`search` 函式可讓使用者輸入搜尋查詢以篩選結果，然後使用方向鍵選取選項：

```php
use function Laravel\Prompts\search;

$id = search(
    label: 'Search for the user that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : []
);
```

閉包會收到使用者截至目前為止輸入的文字，且必須傳回選項陣列。如果您傳回關聯式陣列，則會傳回所選選項的鍵；否則會傳回其值。

當您篩選陣列且打算傳回其值時，應使用 `array_values` 函式或 Collection 的 `values` 方法，以確保陣列不會變成關聯式陣列：

```php
$names = collect(['Taylor', 'Abigail']);

$selected = search(
    label: 'Search for the user that should receive the mail',
    options: fn (string $value) => $names
        ->filter(fn ($name) => Str::contains($name, $value, ignoreCase: true))
        ->values()
        ->all(),
);
```

您也可以加入預留位置文字與資訊提示：

```php
$id = search(
    label: 'Search for the user that should receive the mail',
    placeholder: 'E.g. Taylor Otwell',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    hint: 'The user will receive an email immediately.'
);
```

清單開始捲動前最多會顯示五個選項。您可以透過傳入 `scroll` 引數來自訂此設定：

```php
$id = search(
    label: 'Search for the user that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    scroll: 10
);
```

<a name="search-info"></a>
#### 次要資訊

`info` 引數可用來顯示目前反白選項的額外資訊。當傳入閉包時，它會收到目前反白選項的值，並應傳回字串或 `null`：

```php
$id = search(
    label: 'Search for the user that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    info: fn (int $userId) => User::find($userId)?->email
);
```

<a name="search-validation"></a>
#### 額外驗證

如果您想執行額外的驗證邏輯，可以將閉包傳入 `validate` 引數：

```php
$id = search(
    label: 'Search for the user that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    validate: function (int|string $value) {
        $user = User::findOrFail($value);

        if ($user->opted_out) {
            return 'This user has opted-out of receiving mail.';
        }
    }
);
```

如果 `options` 閉包傳回關聯式陣列，則閉包會收到選取的鍵，否則會收到選取的值。閉包可以傳回錯誤訊息，若驗證通過則傳回 `null`。

<a name="multisearch"></a>
### 多重搜尋

如果您有許多可搜尋的選項，且需要讓使用者選取多個項目，`multisearch` 函式可讓使用者輸入搜尋查詢以篩選結果，然後使用方向鍵與空白鍵選取選項：

```php
use function Laravel\Prompts\multisearch;

$ids = multisearch(
    'Search for users who should receive the mail',
    fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : []
);
```

閉包會收到使用者截至目前為止輸入的文字，且必須傳回選項陣列。如果您傳回關聯式陣列，則會傳回所選選項的鍵；否則會傳回其值。

當您篩選陣列且打算傳回其值時，應使用 `array_values` 函式或 Collection 的 `values` 方法，以確保陣列不會變成關聯式陣列：

```php
$names = collect(['Taylor', 'Abigail']);

$selected = multisearch(
    label: 'Search for users who should receive the mail',
    options: fn (string $value) => $names
        ->filter(fn ($name) => Str::contains($name, $value, ignoreCase: true))
        ->values()
        ->all(),
);
```

您也可以加入預留位置文字與資訊提示：

```php
$ids = multisearch(
    label: 'Search for users who should receive the mail',
    placeholder: 'E.g. Taylor Otwell',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    hint: 'The user will receive an email immediately.'
);
```

清單開始捲動前最多會顯示五個選項。您可以透過提供 `scroll` 引數來自訂此設定：

```php
$ids = multisearch(
    label: 'Search for the users that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    scroll: 10
);
```

<a name="multisearch-info"></a>
#### 次要資訊

`info` 引數可用來顯示目前反白選項的額外資訊。當傳入閉包時，它會收到目前反白選項的值，並應傳回字串或 `null`：

```php
$ids = multisearch(
    label: 'Search for the users that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    info: fn (int $userId) => User::find($userId)?->email
);
```

<a name="multisearch-required"></a>
#### 要求必填值

預設情況下，使用者可以選取零個或多個選項。您可以傳入 `required` 引數，改為強制至少選取一個選項：

```php
$ids = multisearch(
    label: 'Search for the users that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    required: true
);
```

如果您想自訂驗證訊息，可以提供字串給 `required` 引數：

```php
$ids = multisearch(
    label: 'Search for the users that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    required: 'You must select at least one user.'
);
```

<a name="multisearch-validation"></a>
#### 額外驗證

如果您想執行額外的驗證邏輯，可以將閉包傳入 `validate` 引數：

```php
$ids = multisearch(
    label: 'Search for the users that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    validate: function (array $values) {
        $optedOut = User::whereLike('name', '%a%')->findMany($values);

        if ($optedOut->isNotEmpty()) {
            return $optedOut->pluck('name')->join(', ', ', and ').' have opted out.';
        }
    }
);
```

如果 `options` 閉包傳回關聯式陣列，則閉包會收到選取的鍵；否則會收到選取的值。閉包可以傳回錯誤訊息，若驗證通過則傳回 `null`。

<a name="pause"></a>
### 暫停

`pause` 函式可用來向使用者顯示資訊文字，並等待他們按下 Enter / Return 鍵確認是否要繼續：

```php
use function Laravel\Prompts\pause;

pause('Press ENTER to continue.');
```

<a name="autocomplete"></a>
### 自動完成

`autocomplete` 函式可用來為可能的選項提供行內自動完成。使用者輸入時，符合其輸入內容的建議會以幽靈文字（ghost text）顯示，按下 `Tab` 或右方向鍵即可接受：

```php
use function Laravel\Prompts\autocomplete;

$name = autocomplete(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle', 'Jess', 'Nuno', 'Tim']
);
```

您也可以加入預留位置文字、預設值以及資訊提示：

```php
$name = autocomplete(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle', 'Jess', 'Nuno', 'Tim'],
    placeholder: 'E.g. Taylor',
    default: $user?->name,
    hint: 'Use tab to accept, up/down to cycle.'
);
```

<a name="autocomplete-closure"></a>
#### 動態選項

您也可以傳入閉包，依據使用者的輸入動態產生選項。使用者每輸入一個字元時都會呼叫該閉包，且其應傳回可用於自動完成的選項陣列：

```php
$file = autocomplete(
    label: 'Which file?',
    options: fn (string $value) => collect($files)
        ->filter(fn ($file) => str_starts_with(strtolower($file), strtolower($value)))
        ->values()
        ->all(),
);
```

<a name="autocomplete-required"></a>
#### 必填值

如果您要求必須輸入值，可以傳入 `required` 引數：

```php
$name = autocomplete(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle', 'Jess', 'Nuno', 'Tim'],
    required: true
);
```

如果您想自訂驗證訊息，也可以傳入字串：

```php
$name = autocomplete(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle', 'Jess', 'Nuno', 'Tim'],
    required: 'Your name is required.'
);
```

<a name="autocomplete-validation"></a>
#### 額外驗證

最後，如果您想執行額外的驗證邏輯，可以將閉包傳入 `validate` 引數：

```php
$name = autocomplete(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle', 'Jess', 'Nuno', 'Tim'],
    validate: fn (string $value) => match (true) {
        strlen($value) < 3 => 'The name must be at least 3 characters.',
        strlen($value) > 255 => 'The name must not exceed 255 characters.',
        default => null
    }
);
```

閉包會收到已輸入的值，並可傳回錯誤訊息，若驗證通過則傳回 `null`。

<a name="transforming-input-before-validation"></a>
## 在驗證前轉換輸入

有時您可能想在驗證進行之前轉換提示的輸入。例如，您可能想移除所提供字串中的空白字元。若要達成此目的，許多提示函式都提供了 `transform` 引數，其接受閉包：

```php
$name = text(
    label: 'What is your name?',
    transform: fn (string $value) => trim($value),
    validate: fn (string $value) => match (true) {
        strlen($value) < 3 => 'The name must be at least 3 characters.',
        strlen($value) > 255 => 'The name must not exceed 255 characters.',
        default => null
    }
);
```

<a name="forms"></a>
## 表單

您經常會有一系列依序顯示的提示，用來在執行其他動作之前收集資訊。您可以使用 `form` 函式建立分組的提示，供使用者填寫：

```php
use function Laravel\Prompts\form;

$responses = form()
    ->text('What is your name?', required: true)
    ->password('What is your password?', validate: ['password' => 'min:8'])
    ->confirm('Do you accept the terms?')
    ->submit();
```

`submit` 方法會傳回以數字索引的陣列，其中包含表單各提示的所有回應。不過，您可以透過 `name` 引數為每個提示提供名稱。當提供了名稱時，即可透過該名稱存取具名提示的回應：

```php
use App\Models\User;
use function Laravel\Prompts\form;

$responses = form()
    ->text('What is your name?', required: true, name: 'name')
    ->password(
        label: 'What is your password?',
        validate: ['password' => 'min:8'],
        name: 'password'
    )
    ->confirm('Do you accept the terms?')
    ->submit();

User::create([
    'name' => $responses['name'],
    'password' => $responses['password'],
]);
```

使用 `form` 函式的主要好處，是使用者可以透過 `CTRL + U` 返回表單中先前的提示。這讓使用者可以修正錯誤或變更選取項目，而無需取消並重新填寫整個表單。

如果您需要對表單中的提示進行更細緻的控制，可以呼叫 `add` 方法，而不是直接呼叫某個提示函式。`add` 方法會收到使用者先前提供的所有回應：

```php
use function Laravel\Prompts\form;
use function Laravel\Prompts\outro;
use function Laravel\Prompts\text;

$responses = form()
    ->text('What is your name?', required: true, name: 'name')
    ->add(function ($responses) {
        return text("How old are you, {$responses['name']}?");
    }, name: 'age')
    ->submit();

outro("Your name is {$responses['name']} and you are {$responses['age']} years old.");
```

<a name="informational-messages"></a>
## 資訊訊息

`note`、`info`、`warning`、`error` 與 `alert` 函式可用來顯示資訊訊息：

```php
use function Laravel\Prompts\info;

info('Package installed successfully.');
```

<a name="callouts"></a>
## 標註框

`callout` 函式會顯示帶有標籤與內容的方框訊息。標註框適合用來顯示應該醒目呈現的重要資訊，例如部署摘要、錯誤詳細資料或狀態更新：

```php
use function Laravel\Prompts\callout;

callout(
    label: 'Environment Configured',
    content: 'Your application is running in production mode with 4 workers.',
);
```

您可以傳入 `warning` 或 `error` 作為 `type` 引數，以變更標註框的視覺樣式：

```php
callout(
    label: 'Deprecation Notice',
    content: 'The `--prefer-stable` flag will be removed in v4.0. Use `--stability=stable` instead.',
    type: 'warning',
);

callout(
    label: 'Database Connection Failed',
    content: 'Could not connect to MySQL on 127.0.0.1:3306.',
    type: 'error',
);
```

`info` 引數會為標註框加上頁尾行，適合用來顯示 ID 或時間戳記等中繼資料：

```php
callout(
    label: 'Deployment Summary',
    content: 'Your application was deployed to production.',
    info: 'deploy-id: d4f8a2c',
);
```

<a name="callout-rich-content"></a>
#### 豐富內容

除了傳入字串之外，您也可以傳入由字串與元素組成的陣列，以建構豐富且具結構的標註框。`Element` 類別提供工廠方法，用來建立標題、項目符號清單、編號清單、鍵值清單與連結：

```php
use Laravel\Prompts\Elements\Element;

use function Laravel\Prompts\callout;

callout('Deployment Summary', [
    'Your application was deployed to production at 2024-03-15 14:32 UTC.',
    Element::heading('What Changed'),
    Element::bulletedList([
        'Migrated 3 pending database migrations',
        'Cleared and rebuilt route cache',
        'Restarted 4 queue workers',
    ]),
    Element::heading('Next Steps'),
    Element::numberedList([
        'Verify the health check endpoint at /up',
        'Monitor error rates for the next 15 minutes',
        'Confirm background jobs are processing',
    ]),
]);
```

您也可以使用 `Element::keyValueList` 來顯示加上標籤的資料：

```php
callout('Database Connection Failed', [
    'Could not connect to the database server.',
    Element::keyValueList([
        'Host' => '127.0.0.1',
        'Port' => '3306',
        'Database' => 'forge',
        'Status' => 'Connection refused',
    ]),
], type: 'error');
```

`Element::link` 方法會在支援 [OSC 8](https://gist.github.com/egmontkob/eb114294efbcd5adb1944c9f3cb5feda) 的終端機中建立可點擊的超連結。您可以只提供 URL，或提供 URL 搭配自訂標籤：

```php
callout('Server Health Check', [
    'Multiple services are reporting degraded performance.',
    Element::heading('Affected Services'),
    'Look here: '.Element::link('https://example.com/health', 'Health Dashboard'),
    Element::link('https://example.com/health'),
]);
```

如果未提供標籤，則 URL 本身會顯示為連結文字。

<a name="tables"></a>
## 表格

`table` 函式讓顯示多個資料列與多個欄位的資料變得容易。您只需要提供欄位名稱與表格的資料：

```php
use function Laravel\Prompts\table;

table(
    headers: ['Name', 'Email'],
    rows: User::all(['name', 'email'])->toArray()
);
```

<a name="spin"></a>
## 旋轉指示器

`spin` 函式會在執行指定回呼時顯示旋轉指示器與選用訊息。它用來表示程式正在執行中，並在完成時傳回回呼的結果：

```php
use function Laravel\Prompts\spin;

$response = spin(
    callback: fn () => Http::get('http://example.com'),
    message: 'Fetching response...'
);
```

> [!WARNING]
> `spin` 函式需要 [PCNTL](https://www.php.net/manual/en/book.pcntl.php) PHP 擴充功能才能讓旋轉指示器產生動畫。當此擴充功能無法使用時，會改為顯示靜態版本的旋轉指示器。

<a name="progress"></a>
## 進度條

對於長時間執行的任務，顯示進度條讓使用者了解任務的完成程度會很有幫助。使用 `progress` 函式時，Laravel 會顯示進度條，並在逐一迭代指定的可迭代值時推進其進度：

```php
use function Laravel\Prompts\progress;

$users = progress(
    label: 'Updating users',
    steps: User::all(),
    callback: fn ($user) => $this->performTask($user)
);
```

`progress` 函式的行為類似 map 函式，會傳回一個陣列，其中包含回呼每次迭代的傳回值。

回呼也可以接受 `Laravel\Prompts\Progress` 執行個體，讓您在每次迭代時修改標籤與提示文字：

```php
$users = progress(
    label: 'Updating users',
    steps: User::all(),
    callback: function ($user, $progress) {
        $progress
            ->label("Updating {$user->name}")
            ->hint("Created on {$user->created_at}");

        return $this->performTask($user);
    },
    hint: 'This may take some time.'
);
```

有時，您可能需要以更手動的方式控制進度條的推進。首先，定義處理程序將迭代的總步數。然後，在處理每個項目後透過 `advance` 方法推進進度條：

```php
$progress = progress(label: 'Updating users', steps: 10);

$users = User::all();

$progress->start();

foreach ($users as $user) {
    $this->performTask($user);

    $progress->advance();
}

$progress->finish();
```

<a name="task"></a>
## 任務

`task` 函式會在執行指定回呼時，顯示帶有標籤的任務、旋轉指示器以及可捲動的即時輸出區域。它非常適合用來包裝長時間執行的處理程序，例如相依套件安裝或部署指令碼，讓您即時掌握正在發生的情況：

```php
use function Laravel\Prompts\task;

task(
    label: 'Installing dependencies',
    callback: function ($logger) {
        // Long-running process...
    }
);
```

回呼會收到 `Logger` 執行個體，您可以用它在任務的輸出區域中顯示日誌行、狀態訊息與串流文字。

> [!WARNING]
> `task` 函式需要 [PCNTL](https://www.php.net/manual/en/book.pcntl.php) PHP 擴充功能才能讓旋轉指示器產生動畫。當此擴充功能無法使用時，會改為顯示靜態版本的任務。

<a name="task-logging"></a>
#### 日誌行

`line` 方法會將單筆日誌行寫入任務的可捲動輸出區域：

```php
task(
    label: 'Installing dependencies',
    callback: function ($logger) {
        $logger->line('Resolving packages...');
        // ...
        $logger->line('Downloading laravel/framework');
        // ...
    }
);
```

<a name="task-status-messages"></a>
#### 狀態訊息

您可以使用 `success`、`warning` 與 `error` 方法來顯示狀態訊息。這些訊息會固定且醒目地顯示在可捲動日誌區域的上方：

```php
task(
    label: 'Deploying application',
    callback: function ($logger) {
        $logger->line('Pulling latest changes...');
        // ...
        $logger->success('Changes pulled!');

        $logger->line('Running migrations...');
        // ...
        $logger->warning('No new migrations to run.');

        $logger->line('Clearing cache...');
        // ...
        $logger->success('Cache cleared!');
    }
);
```

<a name="task-label"></a>
#### 更新標籤

`label` 方法可讓您在任務執行期間更新其標籤：

```php
task(
    label: 'Starting deployment...',
    callback: function ($logger) {
        $logger->label('Pulling latest changes...');
        // ...
        $logger->label('Running migrations...');
        // ...
        $logger->label('Clearing cache...');
        // ...
    }
);
```

<a name="task-sub-label"></a>
#### 顯示子標籤

`subLabel` 方法會以較暗的字色在任務主標籤下方顯示一行，適合用來傳達暫時性的狀態，例如目前進行中的步驟。傳入空字串即可清除子標籤：

```php
task(
    label: 'Deploying',
    callback: function ($logger) {
        $logger->subLabel('Building assets...');
        // ...
        $logger->subLabel('Running migrations...');
        // ...
        $logger->subLabel('');
    }
);
```

您也可以透過 `subLabel` 引數提供初始子標籤：

```php
task(
    label: 'Deploying',
    callback: function ($logger) {
        // ...
    },
    subLabel: 'Preparing...'
);
```

<a name="task-streaming"></a>
#### 串流文字

對於會逐步產生輸出的處理程序，例如 AI 產生的回應，`partial` 方法可讓您以逐字或逐區塊的方式串流文字。串流完成後，請呼叫 `commitPartial` 以完成輸出：

```php
task(
    label: 'Generating response...',
    callback: function ($logger) {
        foreach ($words as $word) {
            $logger->partial($word . ' ');
        }

        $logger->commitPartial();
    }
);
```

<a name="task-limit"></a>
#### 自訂輸出上限

預設情況下，任務最多會顯示 10 行可捲動輸出。您可以透過 `limit` 引數自訂此設定：

```php
task(
    label: 'Installing dependencies',
    callback: function ($logger) {
        // ...
    },
    limit: 20
);
```

<a name="task-keep-summary"></a>
#### 保留摘要

預設情況下，回呼結束後任務的輸出會被清除。如果您想在任務完成後將狀態訊息保留在畫面上，可以傳入 `keepSummary` 引數：

```php
task(
    label: 'Deploying',
    callback: function ($logger) {
        $logger->success('Assets built');
        // ...
        $logger->success('Migrations complete');
    },
    keepSummary: true,
);
```

<a name="stream"></a>
## 串流

`stream` 函式會顯示串流進入終端機的文字，非常適合用來顯示 AI 產生的內容，或任何逐步抵達的文字：

```php
use function Laravel\Prompts\stream;

$stream = stream();

foreach ($words as $word) {
    $stream->append($word . ' ');
    usleep(25_000); // Simulate delay between chunks...
}

$stream->close();
```

`append` 方法會將文字加入串流，並以漸進的淡入效果呈現。當所有內容都串流完畢後，請呼叫 `close` 方法以完成輸出並還原游標。

<a name="terminal-title"></a>
## 終端機標題

`title` 函式會更新使用者終端機視窗或索引標籤的標題：

```php
use function Laravel\Prompts\title;

title('Installing Dependencies');
```

若要將終端機標題重設為預設值，請傳入空字串：

```php
title('');
```

<a name="clear"></a>
## 清除終端機

`clear` 函式可用來清除使用者的終端機：

```php
use function Laravel\Prompts\clear;

clear();
```

<a name="terminal-considerations"></a>
## 終端機注意事項

<a name="terminal-width"></a>
#### 終端機寬度

如果任何標籤、選項或驗證訊息的長度超過使用者終端機的「欄」數，它會自動被截斷以符合寬度。如果您的使用者可能使用較窄的終端機，請考慮盡量縮短這些字串。一般來說，為支援 80 字元的終端機，安全的最大長度為 74 個字元。

<a name="terminal-height"></a>
#### 終端機高度

對於任何接受 `scroll` 引數的提示，所設定的值會自動縮減以符合使用者終端機的高度，並包含驗證訊息所需的空間。

<a name="fallbacks"></a>
## 不支援的環境與備援

Laravel Prompts 支援 macOS、Linux，以及搭配 WSL 的 Windows。由於 Windows 版 PHP 的限制，目前無法在 WSL 之外的 Windows 上使用 Laravel Prompts。

因此，Laravel Prompts 支援備援，可改用其他替代實作，例如 [Symfony Console Question Helper](https://symfony.com/doc/current/components/console/helpers/questionhelper.html)。

> [!NOTE]
> 當搭配 Laravel 框架使用 Laravel Prompts 時，每個提示的備援機制都已為您設定好，並會在不受支援的環境中自動啟用。

<a name="fallback-conditions"></a>
#### 備援條件

如果您未使用 Laravel，或需要自訂何時使用備援行為，可以將布林值傳入 `Prompt` 類別的 `fallbackWhen` 靜態方法：

```php
use Laravel\Prompts\Prompt;

Prompt::fallbackWhen(
    ! $input->isInteractive() || windows_os() || app()->runningUnitTests()
);
```

<a name="fallback-behavior"></a>
#### 備援行為

如果您未使用 Laravel，或需要自訂備援行為，可以將閉包傳入各提示類別的 `fallbackUsing` 靜態方法：

```php
use Laravel\Prompts\TextPrompt;
use Symfony\Component\Console\Question\Question;
use Symfony\Component\Console\Style\SymfonyStyle;

TextPrompt::fallbackUsing(function (TextPrompt $prompt) use ($input, $output) {
    $question = (new Question($prompt->label, $prompt->default ?: null))
        ->setValidator(function ($answer) use ($prompt) {
            if ($prompt->required && $answer === null) {
                throw new \RuntimeException(
                    is_string($prompt->required) ? $prompt->required : 'Required.'
                );
            }

            if ($prompt->validate) {
                $error = ($prompt->validate)($answer ?? '');

                if ($error) {
                    throw new \RuntimeException($error);
                }
            }

            return $answer;
        });

    return (new SymfonyStyle($input, $output))
        ->askQuestion($question);
});
```

備援機制必須為每個提示類別個別設定。閉包會收到該提示類別的執行個體，且必須傳回適合該提示的型別。

<a name="testing"></a>
## 測試

Laravel 提供了多種方法，用來測試您的指令是否顯示預期的提示訊息：

```php tab=Pest
test('report generation', function () {
    $this->artisan('report:generate')
        ->expectsPromptsInfo('Welcome to the application!')
        ->expectsPromptsWarning('This action cannot be undone')
        ->expectsPromptsError('Something went wrong')
        ->expectsPromptsAlert('Important notice!')
        ->expectsPromptsIntro('Starting process...')
        ->expectsPromptsOutro('Process completed!')
        ->expectsPromptsTable(
            headers: ['Name', 'Email'],
            rows: [
                ['Taylor Otwell', 'taylor@example.com'],
                ['Jason Beggs', 'jason@example.com'],
            ]
        )
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
public function test_report_generation(): void
{
    $this->artisan('report:generate')
        ->expectsPromptsInfo('Welcome to the application!')
        ->expectsPromptsWarning('This action cannot be undone')
        ->expectsPromptsError('Something went wrong')
        ->expectsPromptsAlert('Important notice!')
        ->expectsPromptsIntro('Starting process...')
        ->expectsPromptsOutro('Process completed!')
        ->expectsPromptsTable(
            headers: ['Name', 'Email'],
            rows: [
                ['Taylor Otwell', 'taylor@example.com'],
                ['Jason Beggs', 'jason@example.com'],
            ]
        )
        ->assertExitCode(0);
}
```
