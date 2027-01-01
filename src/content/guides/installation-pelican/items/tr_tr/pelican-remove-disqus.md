`notmyidea` teması, hem `DISQUS_SITENAME` hem de `SITEURL` ayarlandığında makalelerde bir Disqus yorum bölümü gösterir. Geliştirme sırasında `SITEURL` genellikle boş olduğundan, Disqus bölümü yerel önizlemede görünmeyebilir ancak yayınlanan sitede bulunabilir.

Yalnızca FastComments'i göstermek için, `DISQUS_SITENAME` satırını hem `pelicanconf.py` hem de `publishconf.py` dosyalarından kaldırın ve siteyi yeniden oluşturun. Bu, temanın Disqus yorum sayacı betiğini ve makale listelerindeki yorum bağlantılarını da kaldırır.

`simple` teması bir yorum bölümü içermez.

Diğer temaların kendi yorum ayarları olabilir. Adları için temanın belgelerine başvurun ve makalelerde iki yorum bölümü görünmemesi için bunları devre dışı bırakın.