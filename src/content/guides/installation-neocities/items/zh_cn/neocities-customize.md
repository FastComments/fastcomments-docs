样式和小部件选项在[自定义文档](/guide-customizations-and-configuration.html)中有所描述。

在代码中设置的选项放在传递给 `window.FastCommentsUI` 的对象中。无需代码即可设置的选项可以在[小部件自定义界面](https://fastcomments.com/auth/my-account/customize-widget)中设置。

## 深色背景

小部件会检测页面的深色背景并切换为浅色文字。如果检测结果与网站设计不符，请在代码中设置 `hasDarkBackground`。参见[支持深色背景](/guide-customizations-and-configuration.html#has-dark-background)。

## 自定义 CSS

小部件渲染在 iframe 内部，因此 Neocities 网站的 CSS 文件不会对其生效。请在小部件自定义界面的 `Custom CSS` 下添加小部件的样式，或通过 `customCSS` 选项传递样式。参见[自定义样式](/guide-customizations-and-configuration.html#custom-css)。

要移除小部件的默认样式并从空白基础开始自定义样式，请参见[禁用所有默认样式](/guide-customizations-and-configuration.html#no-styles)。