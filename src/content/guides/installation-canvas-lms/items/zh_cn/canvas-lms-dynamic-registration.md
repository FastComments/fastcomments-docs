FastComments 还支持 Canvas 中的 LTI 1.3 动态注册。无需手动创建 Developer Key 并复制 Client ID，Canvas 会自动为您注册 FastComments，而注册码则将其与您的 FastComments 账户关联起来。

#### 获取注册码

1. 前往 <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">您的 FastComments LTI 1.3 配置页面</a>。
2. 将 **Platform** 保持为 **Auto-detect**，然后点击 **Generate URL**。
3. 保存生成的 URL。注册码就是 URL 的最后一部分。它会在生成 30 分钟后过期，且只能使用一次。

#### 在 Canvas 中注册 FastComments

1. 以管理员身份登录 Canvas，前往 **Admin** > 您的账户 > **Apps** > **Manage**。
2. 点击 **Install a New App**，选择 **Dynamic Registration**，并输入以下 **Dynamic Registration URL**：

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas 会打开一个 FastComments 页面，要求输入注册码。粘贴上一步的 URL（或仅粘贴其末尾的注册码），然后点击 **Connect**。
4. 在 Canvas 中查看该应用并完成安装。FastComments 请求 **Assignment View**、**Rich Content Editor** 和 **Link Selection**（模块条目）放置位置以及 **Public** 隐私级别，因此姓名、电子邮件和头像将用于登录学生和教师。

新配置会显示在 <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">您的 FastComments Canvas LTI 页面</a> 上，其启动方式与使用 Developer Key 创建的配置相同。请继续阅读 [添加到课程](#canvas-lms-add-to-course)。

如果注册码页面提示未找到该注册码，说明它已过期或已被使用。请生成新的 URL 并重试。