itslearning 已通过 1EdTech 认证，成为 LTI Advantage Complete 平台。该认证涵盖 LTI 1.3、Deep Linking 2.0、Names and Role Provisioning Services 2.0 以及 Assignment and Grade Services 2.0。请参阅 [1EdTech 对 itslearning 的认证列表](https://site.imsglobal.org/certifications?query=itslearning)。

itslearning 未提供 LTI Dynamic Registration 的文档，因此在 FastComments <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">LTI 1.3 配置页面</a>生成的注册 URL 不适用于 itslearning。连接是通过手动交换配置值来建立的：

1. 您向 itslearning 支持团队申请注册，并向他们提供 FastComments 的端点。
2. itslearning 返回一个 Client ID、一个 Deployment ID 以及其平台端点。
3. FastComments 支持团队将这些值注册到您的 FastComments 账户中。
4. 系统管理员在 **Administration** > **Manage apps** 下添加 FastComments 应用。
5. 教师将 FastComments 添加到课程计划中。

课程中的每个 FastComments 项目都有其自己的评论线程，以 LTI resource link ID 作为键。