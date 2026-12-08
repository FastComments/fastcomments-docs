仍在執行 Joomla 3.9 或 3.10 的網站需使用另一個套件：FastComments for Joomla 3。它與 Joomla 4.4 及更新版本所用的套件具有相同的功能、設定與討論串識別碼，並且同樣會取代 K2 項目上 K2 自帶的留言功能。

它需要 Joomla 3.9 或 3.10 以及 PHP 5.6 或更新版本。K2 為選用。

## 安裝 Joomla 3 套件

1. 從[最新的 Joomla 3 發布版本](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest)下載 `pkg_fastcomments-joomla3-<version>.zip`。
2. 在 Joomla 管理後台，前往 `Extensions > Manage > Install` 並上傳該 ZIP 檔。
3. 依照確認訊息中的連結前往 **Content - FastComments** 的設定，輸入您的 Tenant ID，然後儲存。

此套件會安裝 **Content - FastComments** 外掛、一個 **K2 - FastComments** 外掛，以及相同的四個模組。兩個外掛在安裝時即已啟用。新版本會顯示在 `Extensions > Manage > Update` 之下。

## K2 項目

安裝 K2 後，FastComments 會取代 K2 自帶的留言功能顯示在每個 K2 項目上，且留言數會顯示在 K2 列表中。K2 外掛使用 **Content - FastComments** 的設定，並遵循 K2 針對每個分類與項目自身的 **Comments** 選項：留言功能被關閉的項目將不會顯示小工具，也不會顯示留言數。頁面同步與作者電子郵件對 K2 項目的作用與對文章的作用相同。

**Content - FastComments** 的 **K2** 分頁可設定每個項目的討論串識別碼。預設值 **Item ID** 會以單純的 K2 項目 ID 命名討論串，例如 `9263`。Disqus 與 JComments 的 K2 外掛使用相同的識別碼。**k2-item-ID** 則會將其命名為 `k2-item-9263`。

## 將 K2 留言從 Disqus 遷移

如果您的 K2 項目曾使用 Disqus 外掛，請將 **K2 Thread Identifier** 保持為 **Item ID**。然後在您的 FastComments 帳戶中的 [Import](https://fastcomments.com/auth/my-account/manage-data/import) 匯入您的 Disqus 匯出檔，並勾選 **Use Disqus Identifiers instead of page URLs**。之後每個 K2 項目就會顯示其原有的 Disqus 留言。

## 升級至 Joomla 4.4 或更新版本

在網站核心升級至 Joomla 4.4 之後，Joomla 3 套件仍可繼續運作，且 Joomla 會在 `System > Update > Extensions` 下提供適用於 Joomla 4.4 及更新版本的套件。您也可以[下載該套件](https://github.com/FastComments/fastcomments-joomla/releases/latest)並直接安裝在 Joomla 3 套件之上。它會保留外掛設定，文章也會保留其討論串識別碼與留言。

<sup>注意！</sup>K2 僅能在 Joomla 3 上執行，因此在升級之前，K2 項目需要新的歸宿，例如 Joomla 文章。若要在搬移項目後保留其留言，請將新文章的 **Thread Identifier** 設為該項目原本的識別碼。

原始碼與發布版本位於 [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy)。