透過 SSO(單一登入),已登入您 Joomla 網站的使用者會以他們的 Joomla 帳號發表留言。無需建立獨立帳號,也無需執行使用者同步。相關設定位於外掛的 **Single Sign-On** 分頁。

<div class="screenshot white-bg">
    <div class="title">單一登入設定</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="單一登入設定" />
</div>

## SSO 模式

### 無(None)

預設值。訪客以訪客身分或使用 FastComments 帳號發表留言。

### 安全(Secure)

使用您的 API Secret 透過 [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC) 簽署每位使用者的身分,讓 FastComments 能夠驗證。這是唯一能防止訪客冒充其他使用者發文的模式,也是在設定 API Secret 後建議使用的模式。在輸入 API Secret 之前,Secure 模式的運作方式與 None 相同,因此小工具不會要求已登入的使用者重新登入。

### 簡易(Simple)

將使用者的名稱、電子郵件和頭像傳遞給 FastComments,但不進行簽署。不需要 API Secret。

## 其他設定

| 設定 | 說明 |
|---|---|
| **Commenter Name** | 在留言上顯示 Joomla 的 **Name** 或 **Username**。 |
| **Gravatar Avatars** | 使用每位使用者的 Gravatar 作為頭像。Gravatar URL 包含使用者電子郵件地址的雜湊值。 |

Joomla 超級使用者(Super Users)會以管理員身分傳遞給 FastComments,因此他們可以直接在留言小工具中進行審核。小工具的登入與登出連結會導向 Joomla 的登入頁面與登出任務,並將使用者導回文章。

<sup>(選用)</sup> 將您的管理員加入 [Users & Administrators](https://fastcomments.com/auth/my-account/users),並將審核員加入 [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators),以便為他們啟用統計追蹤。

## 變更使用者資料

在使用者資料被簽署之前,外掛會觸發 `onFastCommentsUserData` 事件。外掛可以修改這些資料,例如為使用者群組新增 `displayLabel` 或設定 `isModerator`。該事件的參數為 `subject`(Joomla 使用者)、`userData` 和 `mode`(`secure` 或 `simple`)。[README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) 中有一個範例外掛。

有關 SSO 的一般運作方式,請參閱自訂文件中的 [SSO 章節](/guide-customizations-and-configuration.html#sso)。