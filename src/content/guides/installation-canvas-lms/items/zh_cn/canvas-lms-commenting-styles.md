每次讲师将 FastComments 添加到页面、测验、公告或模块时，FastComments 都会询问使用哪种评论样式。这些样式与我们的 Moodle、Open LMS、Chamilo 和 Open edX 插件中的三种样式相同。

<div class="screenshot white-bg">
    <div class="title">在 Canvas 中选择评论样式</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Canvas 链接资源（外部工具）对话框中的 FastComments 评论样式选择器" />
</div>

#### Comments（评论）

一种线程式讨论。用户可以发表评论、回复、投票并使用提及功能。默认选择 **Comments**，它会添加与早期版本集成相同的评论线程，因此只需要评论功能的讲师点击 **Add** 即可完成。

作业下方的评论（**Assignment View** 位置）始终使用此样式，不会进行询问。

#### Collab Chat（协作聊天）

用于对阅读材料进行社交批注。讲师为阅读材料命名并粘贴其文本（来自文档、网页或其他任何地方）。标题、列表、链接、表格和格式都会保留。当图片通过 `https` 加载时也会被保留。

学生在 Canvas 中打开阅读材料，高亮任意段落，并在紧邻该段落打开的聊天中讨论该段落。课程中的每个人都能看到高亮的段落，并可以加入每个讨论。阅读材料上方的一个栏会显示有多少个讨论以及谁在线。

<div class="screenshot white-bg">
    <div class="title">Canvas 模块中的 Collab Chat 阅读材料</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-reading.png" alt="Canvas 中的一篇阅读材料，包含高亮段落以及显示一个讨论的 Collab Chat 栏" />
</div>

#### Collab Chat + Comments（协作聊天 + 评论）

同样的阅读材料，带有内嵌讨论，并在下方提供一个线程式评论区，用于对阅读材料整体进行讨论。

#### 关于阅读材料的说明

- **每个位置都有自己独立的讨论。** 添加到两个课程中的阅读材料，或复制到下学期课程中的阅读材料，在每个课程中都以全新的讨论开始。阅读材料的文本是共享的。
- **修改时请添加新的阅读材料。** 高亮标记锚定在阅读材料的确切文本上。一旦学生开始讨论，请为修订版本添加新的阅读材料，而不要期望旧的讨论会迁移过去。
- **粘贴的内容会被清理。** 脚本、样式、嵌入框架以及任何非纯文档格式的内容在保存阅读材料时都会被移除。清理后，阅读材料的文本大小最多约为 500 KB。
- **图片从其原始主机加载。** 粘贴到阅读材料中的图片从其托管位置加载，不会发送 Canvas 页面地址，但该主机会看到学生的 IP 地址。请使用您所在机构信任的主机上的图片。