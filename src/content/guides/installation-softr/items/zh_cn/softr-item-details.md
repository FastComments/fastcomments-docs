这些步骤适用于 Softr Classic 应用。

Item Details 区块会在同一页面上显示每条记录。记录由 URL 选择，例如 `https://yourapp.softr.app/item-details?recordId=XXXXX`。该页面上的一个 Custom Code 区块为所有记录提供服务，代码使用记录 ID 来标识评论线程。

1. 在 Softr Studio 中打开包含 Item Details 区块的页面。
2. 在 Item Details 区块下方添加一个区块，选择 `Static`，然后选择 `Custom code`。
3. 打开区块设置并粘贴以下代码：

[inline-code-attrs-start title = 'FastComments Softr Item Details 代码'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URL 以 /r/ 加记录 ID 结尾。
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // 没有记录就没有可显示的线程。
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

将 `demo` 替换为您的租户 ID，该 ID 显示在[账户代码页面](https://fastcomments.com/auth/my-account/get-acct-code)上。

发布应用，然后从列表中打开两条记录。每条记录都有自己独立的评论线程。

#### 记录 URL

Softr 文档中记录有两种 URL 形式：`recordId` 查询参数，以及 SEO 形式 `https://yourdomain.com/page-name/SEO-slug/r/recordID`。代码可以从任一形式读取记录 ID。

如果 URL 中不包含记录 ID，代码将不会渲染组件。

#### 使用多个 Item Details 页面

线程由记录 ID 标识，而不是由页面标识。如果两个 Item Details 页面显示同一条记录，两者将显示相同的评论。为了保持线程独立，请在其中一个页面上更改 `softr-record-` 前缀。详情请参阅 [URL ID](/guide-customizations-and-configuration.html#url-id)。