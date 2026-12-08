FastComments Joomla 擴充套件為 Joomla 文章新增即時留言、即時聊天、協作聊天與圖片聊天。它支援 Joomla 4.4、5 與 6。若您的 Joomla 3 網站需要在 K2 項目上顯示留言，請參閱 [Joomla 3 與 K2](#joomla-3-and-k2)。

此擴充套件是一個單一套件，安裝內容包括：

- **Content - FastComments**：一個外掛，為文章新增留言小工具，並在文章列表中顯示留言數
- **FastComments - Widget**：一個模組，可將留言、即時聊天、協作聊天或圖片聊天放置在任何頁面
- **FastComments - Recent Comments**、**Recent Discussions** 與 **Top Pages** 模組
- 外掛與模組共用的函式庫

<div class="screenshot white-bg">
    <div class="title">Joomla 文章下方的留言</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Joomla 文章下方的留言" />
</div>

## 安裝套件

1. 從[最新版本](https://github.com/FastComments/fastcomments-joomla/releases/latest)下載 `pkg_fastcomments-<version>.zip`。請使用套件 ZIP，而非無法安裝的「Source code」壓縮檔。
2. 在 Joomla 管理後台，前往 `System > Install > Extensions`。
3. 在 `Upload Package File` 分頁中，拖入該 ZIP 檔案。

安裝程式會檢查 Joomla 與 PHP 版本，安裝套件的所有組件，並啟用外掛。確認訊息會連結至外掛設定。

## 更新

此套件會註冊 FastComments 更新伺服器。新版本會顯示在 `System > Update > Extensions` 之下，並可像其他 Joomla 更新一樣安裝。設定會在更新後保留。

<sup>注意！</sup>此擴充套件僅依賴 Joomla 核心，無需安裝其他擴充套件或函式庫。