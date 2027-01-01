评论线程由 Wagtail 页面 ID 标识，因此线程跟随页面记录。

- 移动页面或更改其 slug 会保留其 ID。页面保留其评论。
- 复制页面会创建一个具有新 ID 的新页面。副本以空线程开始，原页面保留其评论。
- 页面的别名是一个具有自己 ID 的独立页面。它拥有自己的线程。

#### 已翻译的页面

在 Wagtail 中，页面的每个翻译都是一个具有自己 ID 的独立页面。因此，默认情况下，每个翻译都有自己的评论线程。

同一页面的翻译共享相同的 `translation_key` 值（一个 UUID）。Wagtail 的 `simple_translation` 模块在将页面复制到另一种语言时会保留此值。要在页面的所有翻译上显示同一个评论线程，请将该翻译键用作 `includes/fastcomments.html` 中的 `urlId`：

[inline-code-attrs-start title = '所有翻译共用一个线程'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

在页面资源管理器中复制页面时，Wagtail 会为该页面分配一个新的 `translation_key`，因此副本仍然拥有自己的线程。

在网站有评论之前选择好该值。在已上线的网站上更改 `urlId` 会使每个页面加载不同的线程，现有线程中的评论将不再显示。