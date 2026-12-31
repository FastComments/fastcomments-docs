这段代码片段在每个文章页面上都是相同的，FastComments 为每篇文章维护一个独立的评论线程。默认情况下，评论组件通过所在页面的地址来识别线程。DropInBlog 的每篇文章都有自己的地址，例如 `https://example.com/blog/my-first-post` 或 `https://example.com/blog/?p=my-first-post`，因此每篇文章都会显示自己的评论。

更改文章的 slug、将博客迁移到不同的地址，或开启 DropInBlog 的 SEO Supercharger（它会为文章提供不带 `?p=` 的简洁 URL），都会改变该地址。此时文章将显示一个全新的空线程，而现有的评论仍保留在旧地址上。要将现有评论迁移到新地址，请参阅[迁移页面](/guide-migrations.html#migrating-pages)；如果整个博客迁移到新域名，请参阅[迁移域名](/guide-migrations.html#migrating-domains)。

有关线程识别方式的更多信息，以及如何设置固定的 `urlId`，请参阅[评论如何与页面和文章关联](/guide-customizations-and-configuration.html#url-id)。