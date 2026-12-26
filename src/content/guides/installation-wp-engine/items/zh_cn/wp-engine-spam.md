FastComments 设置完成后，评论不再提交到 WordPress。小部件将访问者浏览器中的每条评论发送到 FastComments，在显示之前会先进行垃圾评论检查。

#### 原生 WordPress 评论端点

该插件阻止了向 WordPress 提交评论的两种原生方式。对 `wp-comments-post.php` 的请求以及通过 WordPress REST API 创建评论的请求都会被拒绝并返回 `403` 响应。直接向这些端点发布评论的机器人不再向 `wp_comments` 表添加行。

过滤原生 WordPress 评论表单的垃圾评论插件（如 Akismet）不会检查通过 FastComments 发布的评论。垃圾评论过滤改由 FastComments 完成。

#### 从 WordPress 导入的评论

设置期间的导入会保留每条评论在 WordPress 中的状态：

- 在 WordPress 中被标记为垃圾的评论会以垃圾状态导入并保持隐藏。
- 待审核的评论会以未批准状态导入并保持隐藏。
- 回收站中的评论不会被导入。

#### 垃圾评论检测

垃圾评论检测默认启用，并在发布评论时运行。被检测为垃圾的评论会保持隐藏，直到版主将其标记为 `Not Spam`。管理员和版主的评论不会被检查。

检测器会从审核操作中学习。将评论标记为 `Spam`，或将已检测出的评论标记为 `Not Spam`，都会对其进行训练。`Spam Filter` 设置用于选择使用哪个检测器：

- `Naïve Bayes (Shared)`：由所有 FastComments 账户共同训练的分类器。
- `Naïve Bayes (Isolated)`：仅由您账户中的审核操作训练的分类器。
- `LLM`：大语言模型。此选项在 Flex 上可用（按使用的 token 计费），在 Unlimited 上也可用（已包含在内）。

FastComments 还会为网站上每位评论者维护一个信任因子，基于诸如评论时间长短、评论数量以及评论是否被置顶等因素。对于信任因子较高的评论者，垃圾评论过滤器的限制较为宽松。

检测器和信任因子在 [垃圾评论检测](/guide-moderation.html#spam-detection) 中有详细说明。

#### 高垃圾评论量场景的设置

以下设置位于 [评论审核设置](https://fastcomments.com/auth/my-account/moderate-comments/settings) 页面：

- `Block Spam` 会拒绝看起来像垃圾评论的内容，并要求评论者修改。该评论不会被保存，也不会进入审核队列。
- `How to Handle Repeat Comments` 允许重复评论、阻止它们，或将它们标记为垃圾并留待审核。
- `Only Auto Approve Verified Comments` 会隐藏未验证电子邮箱地址的评论者的评论，直到版主批准。
- `Automatically Remove Unverified Comments` 会删除在您选择的时间段后仍未验证的评论。版主已批准的未验证评论会被保留。
- `Automatically Send Profane Comments to Spam` 会隐藏匹配黑名单词汇的评论并将其标记为垃圾，而不是遮蔽匹配的词语。

#### 垃圾评论与页面缓存

评论由浏览器中的小部件加载，不属于 WP Engine 缓存的 HTML 的一部分。被标记为垃圾或被删除的评论无需清除缓存即可从页面上消失。