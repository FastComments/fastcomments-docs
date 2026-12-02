Birçok Hexo teması, üçüncü taraf yorum sistemleri için ayarlar içerir. Temanız zaten bir yorum bölümü gösteriyorsa, gönderilerde iki yorum bölümü görünmemesi için tema yapılandırmasında bunu devre dışı bırakın.

Varsayılan tema olan `landscape`, `disqus_shortname` ayarlandığında veya `valine.enable` değeri `true` olduğunda ve Valine `appId` ile `appKey` değerleri tanımlandığında gönderilerde bir yorum bölümü gösterir. Bunları devre dışı bırakmak için, tema yapılandırmasında (site kök dizinindeki `_config.landscape.yml` veya temanın kendi `_config.yml` dosyası) `disqus_shortname` değerini kaldırın ve `valine.enable` değerini `false` olarak ayarlayın.

Diğer temalar için, yorum ayarlarının adını öğrenmek üzere temanın belgelerine başvurun.