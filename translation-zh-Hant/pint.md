# Laravel Pint

- [簡介](#introduction)
- [安裝](#installation)
- [執行 Pint](#running-pint)
- [設定 Pint](#configuring-pint)
    - [預設集](#presets)
    - [規則](#rules)
    - [排除檔案／資料夾](#excluding-files-or-folders)
- [持續整合](#continuous-integration)
    - [GitHub Actions](#running-tests-on-github-actions)

<a name="introduction"></a>
## 簡介

[Laravel Pint](https://github.com/laravel/pint) 是一套專為極簡主義者打造、有主見的 PHP 程式碼風格修正工具。Pint 建立於 [PHP CS Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer) 之上，讓您能輕鬆確保程式碼風格保持整潔一致。

所有新的 Laravel 應用程式都會自動安裝 Pint，因此您可以立即開始使用它。根據預設，Pint 不需要任何設定，並會遵循 Laravel 有主見的程式碼風格來修正您程式碼中的風格問題。

<a name="installation"></a>
## 安裝

近期的 Laravel 框架發行版本已包含 Pint，因此通常不需要安裝。不過，對於較舊的應用程式，您可以透過 Composer 安裝 Laravel Pint：

```shell
composer require laravel/pint --dev
```

<a name="running-pint"></a>
## 執行 Pint

您可以透過叫用 `pint` 二進位檔（位於您專案的 `vendor/bin` 目錄中）來指示 Pint 修正程式碼風格問題：

```shell
./vendor/bin/pint
```

如果您希望 Pint 以平行模式（實驗性）執行以提升效能，您可以使用 `--parallel` 選項：

```shell
./vendor/bin/pint --parallel
```

平行模式也允許您透過 `--max-processes` 選項指定要執行的處理程序數量上限。若未提供此選項，Pint 會使用您機器上所有可用的核心：

```shell
./vendor/bin/pint --parallel --max-processes=4
```

您也可以針對特定的檔案或目錄執行 Pint：

```shell
./vendor/bin/pint app/Models

./vendor/bin/pint app/Models/User.php
```

根據預設，Pint 不會格式化 Blade 範本。如果您也希望格式化您的 `.blade.php` 檔案，您可以使用 `--blade` 選項，它會在目前這次執行中啟用 [`Pint/laravel_blade`](#laravel-blade) 規則，而不修改您的 `pint.json` 檔案：

```shell
./vendor/bin/pint --blade
```

Pint 會顯示它所更新之所有檔案的完整清單。您在叫用 Pint 時提供 `-v` 選項，即可檢視關於 Pint 變更的更多詳細資訊：

```shell
./vendor/bin/pint -v
```

如果您希望 Pint 只檢查您的程式碼是否有風格錯誤，而不實際變更檔案，您可以使用 `--test` 選項。如果發現任何程式碼風格錯誤，Pint 會傳回非零的結束代碼：

```shell
./vendor/bin/pint --test
```

如果您希望 Pint 只修改依 Git 判斷與所提供分支不同的檔案，您可以使用 `--diff=[branch]` 選項。這可以在您的 CI 環境（例如 GitHub Actions）中有效運用，只檢查新增或修改的檔案以節省時間：

```shell
./vendor/bin/pint --diff=main
```

如果您希望 Pint 只修改依 Git 判斷具有未提交變更的檔案，您可以使用 `--dirty` 選項：

```shell
./vendor/bin/pint --dirty
```

如果您希望 Pint 修正任何有程式碼風格錯誤的檔案，並在修正了任何錯誤時傳回非零的結束代碼，您可以使用 `--repair` 選項：

```shell
./vendor/bin/pint --repair
```

<a name="configuring-pint"></a>
## 設定 Pint

如前所述，Pint 不需要任何設定。不過，如果您希望自訂預設集、規則或檢查的資料夾，您可以透過在專案的根目錄中建立 `pint.json` 檔案來完成：

```json
{
    "preset": "laravel"
}
```

此外，如果您希望使用位於特定目錄的 `pint.json`，可以在叫用 Pint 時提供 `--config` 選項：

```shell
./vendor/bin/pint --config vendor/my-company/coding-style/pint.json
```

<a name="presets"></a>
### 預設集

預設集定義了一組規則，可用來修正您程式碼中的風格問題。根據預設，Pint 使用 `laravel` 預設集，它會依照 Laravel 有主見的程式碼風格來修正問題。不過，您可以提供 `--preset` 選項給 Pint 來指定不同的預設集：

```shell
./vendor/bin/pint --preset psr12
```

如果您願意，您也可以在專案的 `pint.json` 檔案中設定預設集：

```json
{
    "preset": "psr12"
}
```

Pint 目前支援的預設集為：`laravel`、`per`、`psr12`、`symfony` 與 `empty`。

<a name="rules"></a>
### 規則

規則是風格指南，Pint 會使用它們來修正您程式碼中的風格問題。如前所述，預設集是預先定義好的規則群組，應該最適合大多數 PHP 專案，因此您通常不需要擔心它們所包含的各個規則。

不過，如果您願意，您可以在 `pint.json` 檔案中啟用或停用特定規則，或使用 `empty` 預設集並從頭開始定義規則：

```json
{
    "preset": "laravel",
    "rules": {
        "simplified_null_return": true,
        "array_indentation": false,
        "new_with_parentheses": {
            "anonymous_class": true,
            "named_class": true
        }
    }
}
```

Pint 建立於 [PHP CS Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer) 之上。因此，您可以使用 PHP CS Fixer 的任何規則來修正您專案中的程式碼風格問題：[PHP CS Fixer Configurator](https://mlocati.github.io/php-cs-fixer-configurator)。

<a name="custom-rules"></a>
#### 自訂規則

除了 PHP CS Fixer 的規則之外，Pint 還提供以 `Pint/` 為前置詞的自訂規則。這些規則預設不會啟用，但您可以在 `pint.json` 檔案中啟用它們。

<a name="laravel-blade"></a>
##### `Pint/laravel_blade`

這條規則會格式化您的 Blade 範本，對您的 `.blade.php` 檔案套用一致的縮排、間距與屬性格式。根據預設，Pint 不會格式化 Blade 檔案，因此您必須在 `pint.json` 檔案中啟用這條規則以選擇加入：

```json
{
    "preset": "laravel",
    "rules": {
        "Pint/laravel_blade": true
    }
}
```

啟用之後，Pint 每次執行時都會在您的 PHP 檔案之外，一併格式化您的 Blade 範本：

```shell
./vendor/bin/pint
```

或者，如果您希望在單次執行中啟用這條規則，而不修改您的 `pint.json` 檔案，您可以使用 `--blade` 選項：

```shell
./vendor/bin/pint --blade
```

在底層，這條規則使用 [Prettier](https://prettier.io)，以及 `prettier-plugin-blade` 與 `prettier-plugin-tailwindcss` 外掛，因此您的機器上必須安裝 [Node.js](https://nodejs.org)。第一次在啟用這條規則的情況下執行 Pint 時，Pint 會偵測任何缺少的 Prettier 相依套件，並提示您安裝它們。

> [!NOTE]
> 這條規則會自動略過通常依賴自身格式的檔案，例如 [Laravel Boost](https://github.com/laravel/boost) 指南，以及位於 `resources/views/emails` 與 `resources/views/mail` 目錄中的電子郵件視圖。

<a name="phpdoc-type-annotations-only"></a>
##### `Pint/phpdoc_type_annotations_only`

這條規則會移除您程式碼中的所有註解與 docblock 敘述文字，只保留包含 `@` 註解的行，例如 `@param`、`@return`、`@var`、`@phpstan-type` 等：

```php
/**
 * Get the posts for the user. [tl! remove]
 * [tl! remove]
 * @return HasMany<Post, $this>
 */
public function posts(): HasMany
```

單行註解與不含 `@` 註解的區塊註解會被完全移除。如果您希望保留特定的註解，您可以在其開頭加上 `@note`、`@warning` 或 `@todo`：

```php
// @note This comment will be preserved.
```

若要啟用這條規則，請將它加入您的 `pint.json` 檔案：

```json
{
    "preset": "laravel",
    "rules": {
        "Pint/phpdoc_type_annotations_only": true
    }
}
```

> [!NOTE]
> 這條規則會自動略過 `config` 目錄中的檔案，因為設定檔通常依賴註解作為說明文件。

<a name="excluding-files-or-folders"></a>
### 排除檔案／資料夾

根據預設，Pint 會檢查您專案中所有的 `.php` 檔案，但 `vendor` 目錄中的檔案除外。如果您希望排除更多資料夾，可以使用 `exclude` 設定選項：

```json
{
    "exclude": [
        "my-specific/folder"
    ]
}
```

如果您希望排除所有名稱包含指定模式的檔案，可以使用 `notName` 設定選項：

```json
{
    "notName": [
        "*-my-file.php"
    ]
}
```

如果您希望透過提供檔案的精確路徑來排除檔案，可以使用 `notPath` 設定選項：

```json
{
    "notPath": [
        "path/to/excluded-file.php"
    ]
}
```

<a name="continuous-integration"></a>
## 持續整合

<a name="running-tests-on-github-actions"></a>
### GitHub Actions

若要使用 Laravel Pint 自動檢查專案的程式碼風格，您可以設定 [GitHub Actions](https://github.com/features/actions)，在每次有新程式碼推送至 GitHub 時執行 Pint。首先，請務必在 GitHub 的 **Settings > Actions > General > Workflow permissions** 中為工作流程授予「Read and write permissions」。然後，建立一個 `.github/workflows/lint.yml` 檔案，內容如下：

```yaml
name: Fix Code Style

on: [push]

jobs:
  lint:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: true
      matrix:
        php: [8.4]

    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ matrix.php }}
          tools: pint

      - name: Run Pint
        run: pint

      - name: Commit linted files
        uses: stefanzweifel/git-auto-commit-action@v6
```
