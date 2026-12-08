外掛設定位於 `System > Manage > Plugins > Content - FastComments`。模組會使用外掛的 Tenant ID、地區與 SSO 設定，因此這是唯一需要輸入這些資訊的地方。

<div class="screenshot white-bg">
    <div class="title">外掛設定</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="外掛設定" />
</div>

## Plugin 分頁

| 設定 | 說明 |
|---|---|
| **Tenant ID** | 您的 FastComments Tenant ID，可於 [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) 取得。必填。 |
| **API Secret** | 來自同一頁面。使用安全 SSO、頁面同步與作者電子郵件時需要此項。 |
| **Data Region** | fastcomments.com 的帳戶請選 **United States**，eu.fastcomments.com 的帳戶請選 **European Union**。**Custom** 會顯示 CDN URL 與 Site URL 欄位，適用於專屬部署。 |
| **Commenting Style** | 留言、Live Chat、Collab Chat、Collab Chat + 留言，或 Image Chat。請參閱 Commenting Styles。 |
| **Comment Counts in Listings** | 在分類、部落格、精選與封存檢視中顯示每篇文章的留言數。 |

## Where to Show 分頁

| 設定 | 說明 |
|---|---|
| **Who Sees Comments** | 訪客查看留言與留言數所需的檢視權限等級。預設為 Public。 |
| **Categories** | 所有分類、僅選取的分類，或除選取分類外的所有分類。子分類不會自動包含在內。 |

使用 **Who Sees Comments** 可將留言限制給特定使用者群組。外掛本身的 **Access** 設定（位於右側欄位）必須保持為 Public，因為 FastComments webhooks 是以訪客身分連線到網站。

每篇文章都可以在文章編輯器的 FastComments 分頁中覆寫這些規則。請參閱 Per-Article Settings。

## 討論串識別碼

每篇文章的留言討論串以 `joomla-article-<id>` 識別，使用文章的數字 ID，因此當文章的標題、別名或分類變更時，討論串仍保持不變。隨討論串傳送的頁面 URL 是文章的標準 URL，不含 `utm_source` 等追蹤參數。

<sup>注意！</sup>留言小工具僅會在單篇文章檢視中呈現。當 **Comment Counts in Listings** 開啟時，分類、部落格、精選與封存檢視會顯示留言數。