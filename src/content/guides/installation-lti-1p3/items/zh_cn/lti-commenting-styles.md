每当讲师通过 LMS 编辑器或内容选择器（LTI Deep Linking 放置）添加 FastComments 时，FastComments 会询问使用哪种评论样式。这些样式与我们的 Moodle、Open LMS、Chamilo 和 Open edX 插件中的三种样式相同。

<div class="screenshot white-bg">
    <div class="title">评论样式选择器</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="FastComments 评论样式选择器，包含 Comments、Collab Chat 和 Collab Chat + Comments 选项" />
</div>

#### Comments（评论）

一个线程化的讨论。用户可以发表评论、回复、投票和使用提及。默认选中 **Comments**，它会添加与早期版本集成相同的评论线程。

不经过选择器的启动（例如从 Moodle 的活动选择器添加的 FastComments 活动）始终使用此样式。

#### Collab Chat（协作聊天）

用于对阅读材料进行社交批注。讲师为阅读材料指定标题并粘贴其文本。标题、列表、链接、表格和格式都会保留，当图片通过 `https` 加载时也会保留。

学生在 LMS 中打开阅读材料，高亮任意段落，并在紧邻该段落打开的聊天中讨论该段落。课程中的每个人都能看到高亮的段落，并可以加入每个讨论。学生通过 LTI 启动登录，与评论功能相同。

#### Collab Chat + Comments（协作聊天 + 评论）

带有内嵌讨论的相同阅读材料，外加其下方的线程化评论区，用于对阅读材料整体进行讨论。

#### 关于阅读材料的说明

- **每个放置都有其自己的讨论。** 复制到另一门课程或下学期课程中的阅读材料，在那里会以全新的讨论开始。阅读材料的文本是共享的。
- **如需更改，请添加新的阅读材料。** 高亮锚定于阅读材料的确切文本。一旦学生开始讨论它，请为修订版本添加新的阅读材料。
- **粘贴的内容会被清理。** 脚本、样式、嵌入框架以及其他任何非纯文档格式的内容在保存阅读材料时都会被移除。清理后阅读材料的文本最多约为 500 KB。
- **图片从其原始主机加载。** 粘贴到阅读材料中的图片从其托管位置加载，不会发送 LMS 页面地址，但该主机可以看到学生的 IP 地址。