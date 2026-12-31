程式碼片段在每篇文章上都是相同的，而 FastComments 會為每篇文章保留一個獨立的討論串。預設情況下，小工具會以所在頁面的網址來識別討論串。DropInBlog 的文章有自己的網址，例如 `https://example.com/blog/my-first-post` 或 `https://example.com/blog/?p=my-first-post`，因此每篇文章都會顯示自己的留言。

更改文章的 slug、將部落格移至不同的網址，或開啟 DropInBlog 的 SEO Supercharger（它會為文章提供不含 `?p=` 的乾淨網址），都會改變該網址。此時文章會顯示一個新的空白討論串，而現有的留言仍會附在舊網址上。若要將現有的留言移至新網址，請參閱 [遷移頁面](/guide-migrations.html#migrating-pages)；若整個部落格移至新網域，請參閱 [遷移網域](/guide-migrations.html#migrating-domains)。

如需更多關於討論串如何被識別的資訊，以及設定固定 `urlId` 的方法，請參閱 [留言如何與頁面和文章綁定](/guide-customizations-and-configuration.html#url-id)。