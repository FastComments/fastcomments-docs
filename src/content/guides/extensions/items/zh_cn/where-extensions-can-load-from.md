评论组件只有在扩展脚本的来源属于您的账户允许的位置时才会加载该扩展。否则该扩展将被跳过，组件的其余部分正常加载。

当扩展的 `path` 属于以下情况之一时，扩展会被加载：

- 位于为您的账户配置的域名上，即在 <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a> 页面上配置的域名。
- 您添加到允许脚本中的脚本。
- 位于您添加到允许域名中的域名或其子域名上。
- 位于 `localhost` 上，用于开发。

#### 允许脚本和域名

如果您将扩展托管在您自己网站之外的其他地方，例如 CDN 上，请在该位置添加到 <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a> 页面。此页面不在仪表板菜单中。您也可以通过在仪表板顶部的搜索框中输入 `extension` 来找到它。您必须是账户管理员才能打开它。

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Extension Sources 页面，包含允许脚本列表和允许域名列表，每个列表都有一个用于添加新条目的输入框'; title='Extension Sources' app-screenshot-end]

有两个列表：

- **Allowed Scripts** 允许通过完整的 `https` 地址添加单个脚本，例如 `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`。
  查询字符串会被忽略，因此您仍然可以在 `path` 中添加类似 `?v=2` 的内容以绕过缓存。
- **Allowed Domains** 允许某个域名及其子域名上的所有脚本，例如 `static.example.com`。

每个列表最多可包含 100 个条目。它们不计入域名费用，并且除非它们也在 My Domains 下配置，否则评论组件不能在这些域名上使用。

更改可能需要最多一分钟才能生效。

#### 公共 CDN

扩展可以读取和修改评论组件中的所有内容，因此只允许您信任的位置。

公共 CDN 和文件托管服务（如 `cdn.jsdelivr.net`、`unpkg.com` 和 `raw.githubusercontent.com`）不能作为域名添加，因为任何人都可以在那里发布脚本。请改为将您的脚本地址添加到 Allowed Scripts 中，如果 CDN 支持版本控制，请在地址中包含版本号。

#### 使用 API

这两个列表都是 `Tenant` 对象的一部分，分别为 `allowedExtensionScripts` 和 `allowedExtensionDomains`。您可以在<a href="/guide-api.html#tenant-post">创建</a>或<a href="/guide-api.html#tenant-patch">更新</a>租户时设置它们。

#### 我的扩展无法加载

请检查：

- `path` 是否以 `https://` 开头。
- `path` 中的域名是否已为您的账户配置，或者该脚本或其域名是否已列在 Extension Sources 页面上。
- 组件配置中的 `tenantId` 是否是您添加该脚本的账户。
- Allowed Scripts 中的地址是否与您使用的路径相同，包括大小写字母。