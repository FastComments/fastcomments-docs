`notmyidea` 主題在同時設定了 `DISQUS_SITENAME` 與 `SITEURL` 時，會在文章上顯示 Disqus 留言區。由於開發時 `SITEURL` 通常是空的，因此 Disqus 留言區可能不會出現在本機預覽中，但會出現在已發佈的網站上。

若只想顯示 FastComments，請從 `pelicanconf.py` 與 `publishconf.py` 中移除 `DISQUS_SITENAME` 這一行，然後重新產生網站。這也會一併移除主題的 Disqus 留言數腳本以及文章列表上的留言連結。

`simple` 主題不包含留言區。

其他主題可能有自己的留言設定。請參閱該主題的文件以了解其名稱，並將其停用，以免文章顯示兩個留言區。