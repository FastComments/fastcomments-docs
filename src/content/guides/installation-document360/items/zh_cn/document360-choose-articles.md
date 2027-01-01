自定义 JavaScript 适用于整个项目，包括所有工作区和语言。如果只想在部分文章上显示评论，请替换 [步骤 2](#document360-add-javascript) 代码中的 `shouldShowComments` 函数。该函数接收文章的路径，返回 `true` 表示显示评论，返回 `false` 表示隐藏评论。

文章的 slug 是其 URL 的最后一段。例如，`docs.example.com/docs/set-up-billing` 的 slug 是 `set-up-billing`。

#### 排除文章

[inline-code-attrs-start title = '在选定文章上隐藏评论'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### 仅包含选定文章

[inline-code-attrs-start title = '仅在选定文章上显示评论'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### 将评论限制在一个工作区

在拥有多个工作区的项目中，文章 URL 可以包含工作区的 slug，例如 `docs.example.com/v1/docs/set-up-billing`。请将 `/v1/` 替换为您工作区的路径段：

[inline-code-attrs-start title = '在一个工作区中显示评论'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

`Connections` > `Integrations` 中的 `Code inclusion/exclusion conditions` 适用于集成，不适用于 `JavaScript` 标签页中的代码。