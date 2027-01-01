代码将 `urlId`（用于标识评论线程）设置为文章的路径。例如，位于 `https://docs.example.com/docs/set-up-billing` 的文章的 `urlId` 为 `/docs/set-up-billing`。查询参数、URL 哈希和域名不包含在该值中。

- 更改文章的 slug 会改变其路径，该文章随后会显示一个新的空线程。Document360 中的重定向规则不会移动评论。仅更改标题不会改变 slug。
- 默认语言的文章在 URL 中可以带或不带语言代码访问，例如 `/docs/en/set-up-billing` 和 `/docs/set-up-billing`。代码会从路径中移除默认语言代码，以便两个 URL 显示相同的线程。
- 其他语言的翻译在路径中保留其语言代码，因此每个翻译都有自己的线程。

在已有评论之后更改 `DEFAULT_LANGUAGE` 会改变某些文章的 `urlId`，这些文章随后会显示不同的线程。

更多信息请参阅 [urlId 文档](/guide-customizations-and-configuration.html#url-id)。