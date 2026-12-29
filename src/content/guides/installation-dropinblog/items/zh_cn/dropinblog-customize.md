样式和小部件选项在[自定义文档](/guide-customizations-and-configuration.html)中有描述。

在代码中设置的选项放在 Smart Snippet 中 `window.fcConfigs` 的对象内，位于 `tenantId` 旁边。不需要代码的选项可以在[小部件自定义界面](https://fastcomments.com/auth/my-account/customize-widget)中设置，无需编辑代码片段。

## 深色背景

小部件会检测页面的深色背景并切换为浅色文字。如果检测结果与博客的设计不匹配，请在代码中设置 `hasDarkBackground`。参见[支持深色背景](/guide-customizations-and-configuration.html#has-dark-background)。

## 自定义 CSS

小部件在 iframe 内渲染，因此 DropInBlog 中的博客设计设置以及您网站的 CSS 不会对其生效。请在小部件自定义界面的 `Custom CSS` 下添加小部件的样式，或通过 `customCSS` 选项传入。参见[自定义样式](/guide-customizations-and-configuration.html#custom-css)。