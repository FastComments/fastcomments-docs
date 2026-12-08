插件设置位于 `System > Manage > Plugins > Content - FastComments`。这些模块使用插件的 Tenant ID、区域和 SSO 设置，因此这是唯一需要输入这些信息的地方。

<div class="screenshot white-bg">
    <div class="title">插件设置</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="插件设置" />
</div>

## Plugin 选项卡

| 设置 | 说明 |
|---|---|
| **Tenant ID** | 您的 FastComments Tenant ID，来自 [Settings > API/SSO](https://fastcomments.com/auth/my-account/api)。必填。 |
| **API Secret** | 来自同一页面。安全 SSO、页面同步和作者电子邮件需要用到。 |
| **Data Region** | fastcomments.com 的账户选择 **United States**，eu.fastcomments.com 的账户选择 **European Union**。**Custom** 会显示用于专用部署的 CDN URL 和 Site URL 字段。 |
| **Commenting Style** | Comments、Live Chat、Collab Chat、Collab Chat + Comments 或 Image Chat。请参阅评论样式。 |
| **Comment Counts in Listings** | 在分类、博客、推荐和归档视图中显示每篇文章的评论数。 |

## Where to Show 选项卡

| 设置 | 说明 |
|---|---|
| **Who Sees Comments** | 访客查看评论和评论数所需的访问级别。默认为 Public。 |
| **Categories** | 所有分类、仅所选分类，或除所选分类之外的所有分类。子分类不会自动包含。 |

使用 **Who Sees Comments** 将评论限制到某个用户组。插件自身在右侧栏中的 **Access** 设置必须保持为 Public，因为 FastComments 的 webhook 是以访客身份访问网站的。

每篇文章都可以在文章编辑器的 FastComments 选项卡中覆盖这些规则。请参阅单篇文章设置。

## 评论线程标识符

每篇文章的评论线程由 `joomla-article-<id>` 标识，使用文章的数字 ID，因此当文章的标题、别名或分类发生变化时，线程保持不变。随线程一起发送的页面 URL 是文章的规范 URL，不包含诸如 `utm_source` 之类的跟踪参数。

<sup>注意！</sup> 评论组件仅在单篇文章视图中渲染。当 **Comment Counts in Listings** 开启时，分类、博客、推荐和归档视图会显示评论数。