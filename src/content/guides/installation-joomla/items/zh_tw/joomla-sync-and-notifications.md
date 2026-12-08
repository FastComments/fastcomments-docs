外掛的 **Sync and Notifications** 分頁可讓 FastComments 與您的文章保持同步，並在有新留言時寄信通知作者。這兩項功能都需要 API Secret。

<div class="screenshot white-bg">
    <div class="title">同步與通知設定</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="同步與通知設定" />
</div>

## 頁面同步

開啟 **Sync Pages**（預設為開啟）時，儲存文章會更新其在 FastComments 中的標題與網址，因此審核儀表板以及 Recent Discussions 和 Top Pages 模組會顯示最新的標題。刪除文章（從垃圾桶中清空）時，會一併刪除其在 FastComments 中的留言。若某個討論串仍被其他文章透過 Thread Identifier 使用，則不會被刪除。

## 作者通知郵件

開啟 **Email Authors** 時，當文章的新留言被核准後，外掛會寄信通知該文章的作者。它使用 Joomla 的郵件設定。外掛透過 FastComments webhook 接收留言：

1. 在您的 FastComments 帳戶中，前往 [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks)。
2. 為新增與更新的留言新增一個 webhook，並使用此網址，將 `example.com` 替換為您網站的位址：

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

外掛會使用您的 API Secret 驗證每個請求的 HMAC 簽章，並以 HTTP 403 拒絕未簽署的請求。

每則留言最多只會寄送一封郵件。被保留待審核的留言會在核准時寄送郵件，前提是在張貼後一天內核准。垃圾留言以及文章作者本人的留言則不會寄送郵件。