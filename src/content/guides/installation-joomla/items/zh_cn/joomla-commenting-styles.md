该插件的**评论样式**设置决定在单篇文章页面显示的组件。Widget 模块可以在任何页面显示不同的样式，包括在插件评论旁边。

### 评论

文章下方的 threaded 评论，支持回复、@提及、投票、通知铃铛和在线状态显示。这是默认样式。

### Live Chat

文章下方的实时聊天室。

### Collab Chat

读者选择文章中的文本，以启动锚定到该文本的讨论。文章下方不显示评论组件。

<div class="screenshot white-bg">
    <div class="title">Joomla 文章上的 Collab Chat</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-collab-chat.webp" alt="Joomla 文章上的 Collab Chat" />
</div>

### Collab Chat + 评论

文章中的文本选择讨论，加上文章下方的评论组件。

### Image Chat

读者点击文章中图片上的某个点，以打开锚定到该点的讨论。

<div class="screenshot white-bg">
    <div class="title">Joomla 文章上的 Image Chat</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-image-chat.webp" alt="Joomla 文章上的 Image Chat" />
</div>

<sup>注意！</sup> Collab Chat 和 Image Chat 附加到文章正文。该插件使用 Joomla 核心布局的文章正文容器，对于更改了该容器的模板，则回退到页面的主要内容区域。在 Widget 模块中，**Content Selector** 设置可显式指定该元素。