# 入門套件

- [簡介](#introduction)
- [使用入門套件建立應用程式](#creating-an-application)
- [可用的入門套件](#available-starter-kits)
    - [React](#react)
    - [Svelte](#svelte)
    - [Vue](#vue)
    - [Livewire](#livewire)
    - [Agent Kit](#agent-kit)
- [入門套件自訂](#starter-kit-customization)
    - [React](#react-customization)
    - [Svelte](#svelte-customization)
    - [Vue](#vue-customization)
    - [Livewire](#livewire-customization)
- [身分驗證](#authentication)
    - [啟用與停用功能](#enabling-and-disabling-features)
    - [自訂使用者建立與密碼重設](#customizing-actions)
    - [雙因素驗證](#two-factor-authentication)
    - [通行密鑰](#passkeys)
    - [速率限制](#rate-limiting)
- [團隊](#teams)
- [WorkOS AuthKit 身分驗證](#workos)
    - [設定您的 WorkOS 入門套件](#configuring-your-workos-starter-kit)
- [Inertia SSR](#inertia-ssr)
- [社群維護的入門套件](#community-maintained-starter-kits)
- [常見問題](#faqs)

<a name="introduction"></a>
## 簡介

為了讓您在建置新的 Laravel 應用程式時能有好的開始，我們很樂意提供[應用程式入門套件](https://laravel.com/starter-kits)。這些入門套件讓您在建置下一個 Laravel 應用程式時能有好的開始，並包含註冊應用程式使用者與進行身分驗證所需的路由、控制器與視圖。入門套件使用 [Laravel Fortify](/docs/{{version}}/fortify) 來提供身分驗證。

雖然歡迎您使用這些入門套件，但它們並非必要。您可以只安裝一份全新的 Laravel，從頭開始建置自己的應用程式。無論選擇哪一種方式，我們都知道您會打造出很棒的成果！

<a name="creating-an-application"></a>
## 使用入門套件建立應用程式

若要使用我們的其中一個入門套件建立新的 Laravel 應用程式，您應該先[安裝 PHP 與 Laravel CLI](/docs/{{version}}/installation#installing-php)。如果您已經安裝 PHP 與 Composer，則可以直接安裝 Laravel CLI：

```shell tab=macOS / Linux
curl -fsSL https://laravel.com/install.sh | sh
```

```powershell tab=Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

然後，使用 Laravel CLI 建立新的 Laravel 應用程式。CLI 會提示您選擇語言與偏好的入門套件：

```shell
laravel new my-app
```

建立 Laravel 應用程式之後，您只需要透過 NPM 安裝其前端相依套件，並啟動 Laravel 開發伺服器：

```shell
cd my-app
npm install && npm run build
composer run dev
```

啟動 Laravel 開發伺服器之後，您的應用程式便可透過網頁瀏覽器在 [http://localhost:8000](http://localhost:8000) 存取。

<a name="available-starter-kits"></a>
## 可用的入門套件

<a name="react"></a>
### React

我們的 React 入門套件提供穩健、現代的起點，用於建置搭配 React 前端的 Laravel 應用程式，並使用 [Inertia](https://inertiajs.com)。

Inertia 可讓您使用傳統的伺服器端路由與控制器，建置現代的單頁 React 應用程式。這讓您能同時享受 React 的前端威力、Laravel 令人難以置信的後端生產力，以及快如閃電的 Vite 編譯。

React 入門套件採用 React 19、TypeScript、Tailwind 與 [shadcn/ui](https://ui.shadcn.com) 元件庫。

<a name="svelte"></a>
### Svelte

我們的 Svelte 入門套件提供穩健、現代的起點，用於建置搭配 Svelte 前端的 Laravel 應用程式，並使用 [Inertia](https://inertiajs.com)。

Inertia 可讓您使用傳統的伺服器端路由與控制器，建置現代的單頁 Svelte 應用程式。這讓您能同時享受 Svelte 的前端威力、Laravel 令人難以置信的後端生產力，以及快如閃電的 Vite 編譯。

Svelte 入門套件採用 Svelte 5、TypeScript、Tailwind 與 [shadcn-svelte](https://www.shadcn-svelte.com/) 元件庫。

<a name="vue"></a>
### Vue

我們的 Vue 入門套件提供絕佳的起點，用於建置搭配 Vue 前端的 Laravel 應用程式，並使用 [Inertia](https://inertiajs.com)。

Inertia 可讓您使用傳統的伺服器端路由與控制器，建置現代的單頁 Vue 應用程式。這讓您能同時享受 Vue 的前端威力、Laravel 令人難以置信的後端生產力，以及快如閃電的 Vite 編譯。

Vue 入門套件採用 Vue Composition API、TypeScript、Tailwind 與 [shadcn-vue](https://www.shadcn-vue.com/) 元件庫。

<a name="livewire"></a>
### Livewire

我們的 Livewire 入門套件提供完美的起點，用於建置搭配 [Laravel Livewire](https://livewire.laravel.com) 前端的 Laravel 應用程式。

Livewire 是一種使用純 PHP 建置動態、響應式前端 UI 的強大方式。它非常適合主要使用 Blade 範本，並正在尋找像是 React、Svelte 與 Vue 等 JavaScript 驅動 SPA 框架之更簡單替代方案的團隊。

Livewire 入門套件採用 Livewire、Tailwind 與 [Flux UI](https://fluxui.dev) 元件庫。

<a name="agent-kit"></a>
### Agent Kit

[Agent Kit](/docs/{{version}}/agent-kit) 是用於建置可在 Slack、Telegram 與 GitHub 中運作的 AI 代理的入門套件。與其他入門套件不同，它不包含網頁前端或使用者身分驗證。您可以使用 Composer 建立 Agent Kit 應用程式：

```shell
composer create-project laravel/agent-kit my-agent
```

<a name="starter-kit-customization"></a>
## 入門套件自訂

<a name="react-customization"></a>
### React

我們的 React 入門套件使用 Inertia 3、React 19、Tailwind 4 與 [shadcn/ui](https://ui.shadcn.com) 建置。如同我們所有的入門套件，所有後端與前端程式碼都存在於您的應用程式中，以允許完整自訂。

大部分的前端程式碼位於 `resources/js` 目錄中。您可以自由修改任何程式碼，以自訂應用程式的外觀與行為：

```text
resources/js/
├── components/    # Reusable React components
├── hooks/         # React hooks
├── layouts/       # Application layouts
├── lib/           # Utility functions and configuration
├── pages/         # Page components
└── types/         # TypeScript definitions
```

若要發佈其他 shadcn 元件，請先[找到您想要發佈的元件](https://ui.shadcn.com)。然後，使用 `npx` 發佈該元件：

```shell
npx shadcn@latest add switch
```

在此範例中，該指令會將 Switch 元件發佈至 `resources/js/components/ui/switch.tsx`。元件發佈之後，您就可以在任何頁面中使用它：

```jsx
import { Switch } from "@/components/ui/switch"

const MyPage = () => {
  return (
    <div>
      <Switch />
    </div>
  );
};

export default MyPage;
```

<a name="react-available-layouts"></a>
#### 可用的版面配置

React 入門套件包含兩種不同的主要版面配置供您選擇：「側邊欄」版面配置與「標頭」版面配置。側邊欄版面配置是預設值，但您可以藉由修改應用程式 `resources/js/layouts/app-layout.tsx` 檔案頂端匯入的版面配置，切換至標頭版面配置：

```js
import AppLayoutTemplate from '@/layouts/app/app-sidebar-layout'; // [tl! remove]
import AppLayoutTemplate from '@/layouts/app/app-header-layout'; // [tl! add]
```

<a name="react-sidebar-variants"></a>
#### 側邊欄變體

側邊欄版面配置包含三種不同的變體：預設側邊欄變體、「inset」變體與「floating」變體。您可以藉由修改 `resources/js/components/app-sidebar.tsx` 元件，選擇您最喜歡的變體：

```text
<Sidebar collapsible="icon" variant="sidebar"> [tl! remove]
<Sidebar collapsible="icon" variant="inset"> [tl! add]
```

<a name="react-authentication-page-layout-variants"></a>
#### 身分驗證頁面版面配置變體

React 入門套件隨附的身分驗證頁面（例如登入頁面與註冊頁面）也提供三種不同的版面配置變體：「simple」、「card」與「split」。

若要變更身分驗證版面配置，請修改應用程式 `resources/js/layouts/auth-layout.tsx` 檔案頂端匯入的版面配置：

```js
import AuthLayoutTemplate from '@/layouts/auth/auth-simple-layout'; // [tl! remove]
import AuthLayoutTemplate from '@/layouts/auth/auth-split-layout'; // [tl! add]
```

<a name="svelte-customization"></a>
### Svelte

我們的 Svelte 入門套件使用 Inertia 3、Svelte 5、Tailwind 與 [shadcn-svelte](https://www.shadcn-svelte.com/) 建置。如同我們所有的入門套件，所有後端與前端程式碼都存在於您的應用程式中，以允許完整自訂。

大部分的前端程式碼位於 `resources/js` 目錄中。您可以自由修改任何程式碼，以自訂應用程式的外觀與行為：

```text
resources/js/
├── components/    # Reusable Svelte components
├── layouts/       # Application layouts
├── lib/           # Utility functions and configuration and Svelte rune modules
├── pages/         # Page components
└── types/         # TypeScript definitions
```

若要發佈其他 shadcn-svelte 元件，請先[找到您想要發佈的元件](https://www.shadcn-svelte.com)。然後，使用 `npx` 發佈該元件：

```shell
npx shadcn-svelte@latest add switch
```

在此範例中，該命令會將 Switch 元件發佈至 `resources/js/components/ui/switch/switch.svelte`。元件發佈之後，您就可以在任何頁面中使用它：

```svelte
<script lang="ts">
    import { Switch } from '@/components/ui/switch'
</script>

<div>
    <Switch />
</div>
```

<a name="svelte-available-layouts"></a>
#### 可用的版面配置

Svelte 入門套件包含兩種不同的主要版面配置供您選擇：「側邊欄」版面配置與「標頭」版面配置。側邊欄版面配置是預設值，但您可以藉由修改應用程式 `resources/js/layouts/AppLayout.svelte` 檔案頂端匯入的版面配置，切換至標頭版面配置：

```js
import AppLayout from '@/layouts/app/AppSidebarLayout.svelte'; // [tl! remove]
import AppLayout from '@/layouts/app/AppHeaderLayout.svelte'; // [tl! add]
```

<a name="svelte-sidebar-variants"></a>
#### 側邊欄變體

側邊欄版面配置包含三種不同的變體：預設側邊欄變體、「inset」變體與「floating」變體。您可以藉由修改 `resources/js/components/AppSidebar.svelte` 元件，選擇您最喜歡的變體：

```text
<Sidebar collapsible="icon" variant="sidebar"> [tl! remove]
<Sidebar collapsible="icon" variant="inset"> [tl! add]
```

<a name="svelte-authentication-page-layout-variants"></a>
#### 身分驗證頁面版面配置變體

Svelte 入門套件隨附的身分驗證頁面（例如登入頁面與註冊頁面）也提供三種不同的版面配置變體：「simple」、「card」與「split」。

若要變更身分驗證版面配置，請修改應用程式 `resources/js/layouts/AuthLayout.svelte` 檔案頂端匯入的版面配置：

```js
import AuthLayout from '@/layouts/auth/AuthSimpleLayout.svelte'; // [tl! remove]
import AuthLayout from '@/layouts/auth/AuthSplitLayout.svelte'; // [tl! add]
```

<a name="vue-customization"></a>
### Vue

我們的 Vue 入門套件使用 Inertia 3、Vue 3 Composition API、Tailwind 與 [shadcn-vue](https://www.shadcn-vue.com/) 建置。如同我們所有的入門套件，所有後端與前端程式碼都存在於您的應用程式中，以允許完整自訂。

大部分的前端程式碼位於 `resources/js` 目錄中。您可以自由修改任何程式碼，以自訂應用程式的外觀與行為：

```text
resources/js/
├── components/    # Reusable Vue components
├── composables/   # Vue composables / hooks
├── layouts/       # Application layouts
├── lib/           # Utility functions and configuration
├── pages/         # Page components
└── types/         # TypeScript definitions
```

若要發佈其他 shadcn-vue 元件，請先[找到您想要發佈的元件](https://www.shadcn-vue.com)。然後，使用 `npx` 發佈該元件：

```shell
npx shadcn-vue@latest add switch
```

在此範例中，該命令會將 Switch 元件發佈至 `resources/js/components/ui/Switch.vue`。元件發佈之後，您就可以在任何頁面中使用它：

```vue
<script setup lang="ts">
import { Switch } from '@/components/ui/switch'
</script>

<template>
    <div>
        <Switch />
    </div>
</template>
```

<a name="vue-available-layouts"></a>
#### 可用的版面配置

Vue 入門套件包含兩種不同的主要版面配置供您選擇：「側邊欄」版面配置與「標頭」版面配置。側邊欄版面配置是預設值，但您可以藉由修改應用程式 `resources/js/layouts/AppLayout.vue` 檔案頂端匯入的版面配置，切換至標頭版面配置：

```js
import AppLayout from '@/layouts/app/AppSidebarLayout.vue'; // [tl! remove]
import AppLayout from '@/layouts/app/AppHeaderLayout.vue'; // [tl! add]
```

<a name="vue-sidebar-variants"></a>
#### 側邊欄變體

側邊欄版面配置包含三種不同的變體：預設側邊欄變體、「inset」變體與「floating」變體。您可以藉由修改 `resources/js/components/AppSidebar.vue` 元件，選擇您最喜歡的變體：

```text
<Sidebar collapsible="icon" variant="sidebar"> [tl! remove]
<Sidebar collapsible="icon" variant="inset"> [tl! add]
```

<a name="vue-authentication-page-layout-variants"></a>
#### 身分驗證頁面版面配置變體

Vue 入門套件隨附的身分驗證頁面（例如登入頁面與註冊頁面）也提供三種不同的版面配置變體：「simple」、「card」與「split」。

若要變更身分驗證版面配置，請修改應用程式 `resources/js/layouts/AuthLayout.vue` 檔案頂端匯入的版面配置：

```js
import AuthLayout from '@/layouts/auth/AuthSimpleLayout.vue'; // [tl! remove]
import AuthLayout from '@/layouts/auth/AuthSplitLayout.vue'; // [tl! add]
```

<a name="livewire-customization"></a>
### Livewire

我們的 Livewire 入門套件使用 Livewire 4、Tailwind 與 [Flux UI](https://fluxui.dev/) 建置。如同我們所有的入門套件，所有後端與前端程式碼都存在於您的應用程式中，以允許完整自訂。

大部分的前端程式碼位於 `resources/views` 目錄中。您可以自由修改任何程式碼，以自訂應用程式的外觀與行為：

```text
resources/views
├── components            # Reusable components
├── flux                  # Customized Flux components
├── layouts               # Application layouts
├── pages                 # Livewire pages
├── partials              # Reusable Blade partials
├── dashboard.blade.php   # Authenticated user dashboard
├── welcome.blade.php     # Guest user welcome page
```

<a name="livewire-available-layouts"></a>
#### 可用的版面配置

Livewire 入門套件包含兩種不同的主要版面配置供您選擇：「側邊欄」版面配置與「標頭」版面配置。側邊欄版面配置是預設值，但您可以藉由修改應用程式 `resources/views/layouts/app.blade.php` 檔案所使用的版面配置，切換至標頭版面配置。此外，您應該將 `container` 屬性加入至主要的 Flux 元件：

```blade
<x-layouts::app.header>
    <flux:main container>
        {{ $slot }}
    </flux:main>
</x-layouts::app.header>
```

<a name="livewire-authentication-page-layout-variants"></a>
#### 身分驗證頁面版面配置變體

Livewire 入門套件隨附的身分驗證頁面（例如登入頁面與註冊頁面）也提供三種不同的版面配置變體：「simple」、「card」與「split」。

若要變更身分驗證版面配置，請修改應用程式 `resources/views/layouts/auth.blade.php` 檔案所使用的版面配置：

```blade
<x-layouts::auth.split>
    {{ $slot }}
</x-layouts::auth.split>
```

<a name="authentication"></a>
## 身分驗證

所有入門套件都使用 [Laravel Fortify](/docs/{{version}}/fortify) 來處理身分驗證。Fortify 提供登入、註冊、密碼重設、電子郵件驗證等功能的相關路由、控制器與邏輯。

Fortify 會根據應用程式 `config/fortify.php` 設定檔中啟用的功能，自動註冊下列身分驗證路由：

<div class="overflow-auto">

| 路由                               | 方法   | 說明                                |
| ---------------------------------- | ------ | ----------------------------------- |
| `/login`                           | `GET`  | 顯示登入表單                        |
| `/login`                           | `POST` | 驗證使用者身分                      |
| `/logout`                          | `POST` | 登出使用者                          |
| `/register`                        | `GET`  | 顯示註冊表單                        |
| `/register`                        | `POST` | 建立新使用者                        |
| `/forgot-password`                 | `GET`  | 顯示密碼重設請求表單                |
| `/forgot-password`                 | `POST` | 傳送密碼重設連結                    |
| `/reset-password/{token}`          | `GET`  | 顯示密碼重設表單                    |
| `/reset-password`                  | `POST` | 更新密碼                            |
| `/email/verify`                    | `GET`  | 顯示電子郵件驗證通知                |
| `/email/verify/{id}/{hash}`        | `GET`  | 驗證電子郵件地址                    |
| `/email/verification-notification` | `POST` | 重新傳送驗證電子郵件                |
| `/user/confirm-password`           | `GET`  | 顯示密碼確認表單                    |
| `/user/confirm-password`           | `POST` | 確認密碼                            |
| `/two-factor-challenge`            | `GET`  | 顯示 2FA 挑戰表單                   |
| `/two-factor-challenge`            | `POST` | 驗證 2FA 代碼                       |

</div>

您可以使用 `php artisan route:list` Artisan 指令來顯示應用程式中的所有路由。

<a name="enabling-and-disabling-features"></a>
### 啟用與停用功能

您可以在應用程式 `config/fortify.php` 設定檔中控制要啟用哪些 Fortify 功能：

```php
use Laravel\Fortify\Features;

'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),
    Features::twoFactorAuthentication([
        'confirm' => true,
        'confirmPassword' => true,
    ]),
    Features::passkeys([
        'confirmPassword' => true,
    ]),
],
```

若要停用某項功能，請將該功能項目從 `features` 陣列中註解掉或移除。例如，移除 `Features::registration()` 即可停用公開註冊。

當使用 [React](#react)、[Svelte](#svelte) 或 [Vue](#vue) 入門套件時，您還需要移除前端程式碼中對已停用功能路由的任何參照。例如，如果您停用了電子郵件驗證，就應該移除 React、Svelte 或 Vue 元件中對 `verification` 路由的匯入與參照。這是必要的，因為這些入門套件使用 Wayfinder 來進行型別安全的路由，它會在建置時產生路由定義。如果您參照了已不存在的路由，您的應用程式將會建置失敗。

<a name="customizing-actions"></a>
### 自訂使用者建立與密碼重設

當使用者註冊或重設密碼時，Fortify 會叫用位於應用程式 `app/Actions/Fortify` 目錄中的動作類別：

<div class="overflow-auto">

| 檔案                          | 說明                                  |
| ----------------------------- | ------------------------------------- |
| `CreateNewUser.php`           | 驗證並建立新使用者                    |
| `ResetUserPassword.php`       | 驗證並更新使用者密碼                  |
| `PasswordValidationRules.php` | 定義密碼驗證規則                      |

</div>

例如，若要自訂應用程式的註冊邏輯，您應該編輯 `CreateNewUser` 動作：

```php
public function create(array $input): User
{
    Validator::make($input, [
        'name' => ['required', 'string', 'max:255'],
        'email' => ['required', 'email', 'max:255', 'unique:users'],
        'phone' => ['required', 'string', 'max:20'], // [tl! add]
        'password' => $this->passwordRules(),
    ])->validate();

    return User::create([
        'name' => $input['name'],
        'email' => $input['email'],
        'phone' => $input['phone'], // [tl! add]
        'password' => Hash::make($input['password']),
    ]);
}
```

<a name="two-factor-authentication"></a>
### 雙因素驗證

入門套件內建雙因素驗證 (2FA)，讓使用者可以使用任何相容於 TOTP 的驗證器應用程式來保護其帳戶。2FA 預設會透過應用程式 `config/fortify.php` 設定檔中的 `Features::twoFactorAuthentication()` 啟用。

`confirm` 選項要求使用者在 2FA 完全啟用之前先驗證一組驗證碼，而 `confirmPassword` 則要求在啟用或停用 2FA 之前先確認密碼。如需更多詳細資訊，請參閱 [Fortify 的雙因素驗證說明文件](/docs/{{version}}/fortify#two-factor-authentication)。

<a name="passkeys"></a>
### 通行密鑰

入門套件內建通行密鑰支援，讓使用者可以使用 Face ID、Touch ID、Windows Hello 或硬體安全金鑰取代密碼來登入。通行密鑰預設會透過應用程式 `config/fortify.php` 設定檔中的 `Features::passkeys()` 啟用。

`confirmPassword` 選項要求使用者必須先確認密碼，才能註冊或刪除通行密鑰。如需更多詳細資訊，請參閱 [Fortify 的通行密鑰說明文件](/docs/{{version}}/fortify#passkeys)。

<a name="rate-limiting"></a>
### 速率限制

速率限制可防止暴力破解與重複的登入嘗試淹沒您的身分驗證端點。您可以在應用程式的 `FortifyServiceProvider` 中自訂 Fortify 的速率限制行為：

```php
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Cache\RateLimiting\Limit;

RateLimiter::for('login', function ($request) {
    return Limit::perMinute(5)->by($request->email.$request->ip());
});
```

<a name="teams"></a>
## 團隊

React、Svelte、Vue 與 Livewire 入門套件也可以在產生時加入團隊支援。啟用團隊功能後，每位使用者會屬於一個或多個團隊，並擁有目前的團隊。在註冊期間，新使用者會自動獲得一個個人團隊。入門套件也包含團隊管理畫面，可用來建立團隊、在團隊之間切換、邀請成員以及更新團隊詳細資料。

當路由的範圍限定於目前的團隊時，目前團隊的 slug 會包含在 URL 中。例如，儀表板路由會變成 `/{current_team}/dashboard`，而團隊管理頁面則使用像是 `settings/teams/{team}` 的路由。使用 `{current_team}` 與 `{team}` 路由參數時，入門套件會在允許存取路由之前，自動確認通過身分驗證的使用者屬於所請求的團隊。

為了讓產生包含團隊資訊的 URL 更加方便，入門套件會為已驗證使用者目前的團隊註冊 URL 預設值。這可讓像是 `route('dashboard')` 這類輔助函式的呼叫自動包含目前團隊的 slug。當使用者登入、註冊或切換團隊時，入門套件會更新目前的團隊並重新整理這些 URL 預設值，讓產生的連結持續使用正確的團隊情境。

在建立或重新命名團隊時，入門套件也會防止使用者選擇可能產生不安全或衝突路由區段的保留名稱。例如，可能會與 `settings`、`login` 或 `dashboard` 等路由前綴衝突的名稱不得使用。

<a name="workos"></a>
## WorkOS AuthKit 身分驗證

根據預設，React、Svelte、Vue 與 Livewire 入門套件都使用 Laravel 內建的身分驗證系統來提供登入、註冊、密碼重設、電子郵件驗證等功能。此外，我們也為每個入門套件提供一個由 [WorkOS AuthKit](https://authkit.com) 驅動的變體，提供：

<div class="content-list" markdown="1">

- 社群身分驗證（Google、Microsoft、GitHub 與 Apple）
- 通行密鑰身分驗證
- 以電子郵件為基礎的「Magic Auth」
- SSO

</div>

使用 WorkOS 作為您的身分驗證服務提供者[需要一個 WorkOS 帳戶](https://workos.com)。WorkOS 為每月活躍使用者高達 100 萬的應用程式提供免費的身分驗證。

若要使用 WorkOS AuthKit 作為應用程式的身分驗證服務提供者，請在透過 `laravel new` 建立新的入門套件應用程式時選擇 WorkOS 選項。

<a name="configuring-your-workos-starter-kit"></a>
### 設定您的 WorkOS 入門套件

使用由 WorkOS 驅動的入門套件建立新應用程式之後，您應該在應用程式的 `.env` 檔案中設定 `WORKOS_CLIENT_ID`、`WORKOS_API_KEY` 與 `WORKOS_REDIRECT_URL` 環境變數。這些變數應與 WorkOS 儀表板中為您的應用程式提供的值相符：

```ini
WORKOS_CLIENT_ID=your-client-id
WORKOS_API_KEY=your-api-key
WORKOS_REDIRECT_URL="${APP_URL}/authenticate"
```

此外，您應該在 WorkOS 儀表板中設定應用程式的首頁 URL。使用者登出應用程式後，將會重新導向至此 URL。

<a name="configuring-authkit-authentication-methods"></a>
#### 設定 AuthKit 身分驗證方法

使用由 WorkOS 驅動的入門套件時，我們建議您在應用程式的 WorkOS AuthKit 設定中停用「Email + Password」身分驗證，讓使用者只能透過社群身分驗證服務提供者、通行密鑰、「Magic Auth」與 SSO 進行身分驗證。這可讓您的應用程式完全避免處理使用者密碼。

<a name="configuring-authkit-session-timeouts"></a>
#### 設定 AuthKit 工作階段逾時

此外，我們建議您設定 WorkOS AuthKit 的工作階段閒置逾時，使其符合 Laravel 應用程式所設定的工作階段逾時臨界值，通常為兩小時。

<a name="inertia-ssr"></a>
### Inertia SSR

React、Svelte 與 Vue 入門套件相容於 Inertia 的[伺服器端渲染](https://inertiajs.com/server-side-rendering)功能。若要為應用程式建置相容於 Inertia SSR 的綑綁，請執行 `build:ssr` 指令：

```shell
npm run build:ssr
```

為了方便起見，也提供了 `composer dev:ssr` 指令。此指令會先為您的應用程式建置相容於 SSR 的綑綁，然後啟動 Laravel 開發伺服器與 Inertia SSR 伺服器，讓您可以在本機上使用 Inertia 的伺服器端渲染引擎來測試應用程式：

```shell
composer dev:ssr
```

<a name="community-maintained-starter-kits"></a>
### 社群維護的入門套件

使用 Laravel 安裝程式建立新的 Laravel 應用程式時，您可以透過 `--using` 旗標指定 Packagist 上任何可用的社群維護入門套件：

```shell
laravel new my-app --using=example/starter-kit
```

<a name="creating-starter-kits"></a>
#### 建立入門套件

為了確保您的入門套件可供其他人使用，您需要將其發佈至 [Packagist](https://packagist.org)。您的入門套件應在其 `.env.example` 檔案中定義所需的環境變數，而任何必要的安裝後指令則應列在入門套件 `composer.json` 檔案的 `post-create-project-cmd` 陣列中。

<a name="faqs"></a>
### 常見問題

<a name="faq-upgrade"></a>
#### 我要如何升級？

每個入門套件都為您的下一個應用程式提供了穩固的起點。由於您完全擁有程式碼，您可以依照自己的想像調整、自訂並建置應用程式。不過，您不需要更新入門套件本身。

<a name="faq-enable-email-verification"></a>
#### 我要如何啟用電子郵件驗證？

您可以將 `App/Models/User.php` 模型中 `MustVerifyEmail` 的匯入取消註解，並確保該模型實作了 `MustVerifyEmail` 介面，即可新增電子郵件驗證：

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
// ...

class User extends Authenticatable implements MustVerifyEmail
{
    // ...
}
```

註冊之後，使用者將會收到一封驗證電子郵件。若要在使用者的電子郵件地址完成驗證之前限制對特定路由的存取，請將 `verified` 中介層加入至路由：

```php
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('dashboard', function () {
        return Inertia::render('dashboard');
    })->name('dashboard');
});
```

> [!NOTE]
> 使用入門套件的 [WorkOS](#workos) 變體時，不需要進行電子郵件驗證。

<a name="faq-modify-email-template"></a>
#### 我要如何修改預設的電子郵件範本？

您可能想要自訂預設的電子郵件範本來更符合應用程式的品牌形象。若要修改此範本，您應該使用下列指令將電子郵件視圖發佈至您的應用程式：

```shell
php artisan vendor:publish --tag=laravel-mail
```

這會在 `resources/views/vendor/mail` 中產生數個檔案。您可以修改這些檔案中的任何一個，以及 `resources/views/vendor/mail/themes/default.css` 檔案，來變更預設電子郵件範本的外觀與樣式。
