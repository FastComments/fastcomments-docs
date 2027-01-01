`notmyidea` 主题在同时设置了 `DISQUS_SITENAME` 和 `SITEURL` 时，会在文章上显示 Disqus 评论区域。由于开发过程中 `SITEURL` 通常为空，因此 Disqus 区域可能不会出现在本地预览中，但会出现在已发布的网站上。

若要只显示 FastComments，请从 `pelicanconf.py` 和 `publishconf.py` 中删除 `DISQUS_SITENAME` 这一行，然后重新生成站点。这也会移除主题的 Disqus 评论计数脚本以及文章列表上的评论链接。

`simple` 主题不包含评论区域。

其他主题可能有自己的评论设置。请参阅相应主题的文档了解其名称，并将其禁用，以免文章显示两个评论区域。