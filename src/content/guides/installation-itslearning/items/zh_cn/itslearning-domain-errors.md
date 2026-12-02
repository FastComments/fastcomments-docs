小部件可能会显示如下授权错误：

<div class="screenshot white-bg">
    <div class="title">缺少域名配置</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="缺少域名配置" />
</div>

此错误表示页面的域名不在您的 FastComments 账户允许的域名列表中。

从 itslearning 发起的 LTI 启动会加载由 `fastcomments.com` 提供的页面上的评论线程，因此 LTI 启动无需添加 itslearning 域名。

如果您还在其他页面中直接嵌入 FastComments 小部件代码，请在您账户的[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)中添加这些页面的域名。