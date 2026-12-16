默认情况下，组件会在访客发表第一条评论前要求其提供电子邮件地址。对于留言板，可以关闭此功能，让访客只需填写名字即可签名。

1. 打开 [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) 并创建一条自定义规则。
2. 在 `URL ID` 字段中输入 `guestbook`。该规则随后仅适用于 `urlId` 为 `guestbook` 的组件。将此字段留空可将规则应用于所有页面。
3. 在 `Anonymization` 下，启用 `Allow Anonymous Comments`。电子邮件字段将变为可选。
4. 若要移除电子邮件字段，还需启用 `Hide Email Inputs`。
5. 保存规则。

这些设置存储在 FastComments 账户中，不属于页面代码的一部分。

相关设置在 [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon)、[Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) 和 [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label) 中有说明。