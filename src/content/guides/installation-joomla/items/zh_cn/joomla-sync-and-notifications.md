插件的 **同步与通知** 标签页使 FastComments 与您的文章保持同步，并在有新评论时通过邮件通知作者。这两个功能都需要 API Secret。

<div class="screenshot white-bg">
    <div class="title">同步与通知设置</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="同步与通知设置" />
</div>

## 页面同步

开启 **同步页面**（默认开启）后，保存文章会更新其在 FastComments 中的标题和 URL，因此审核仪表板以及最近讨论和热门页面模块会显示当前标题。删除文章（从回收站中清空）会删除其在 FastComments 中的评论。如果某个线程仍被其他文章通过 Thread Identifier 使用，则不会被删除。

## 作者邮件通知

开启 **邮件通知作者** 后，当文章的新评论获得批准时，插件会通过邮件通知该文章的作者。它使用 Joomla 的邮件设置。插件通过 FastComments webhook 接收评论：

1. 在您的 FastComments 账户中，前往 [设置 > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks)。
2. 为新评论和更新的评论添加一个 webhook，使用以下 URL，并将 `example.com` 替换为您网站的地址：

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

插件会使用您的 API Secret 验证每个请求的 HMAC 签名，并以 HTTP 403 拒绝未签名的请求。

每条评论最多发送一封邮件。被暂存待审核的评论，如果在发布后一天内获得批准，则会在批准时发送邮件。垃圾评论以及文章作者自己的评论不会发送邮件。