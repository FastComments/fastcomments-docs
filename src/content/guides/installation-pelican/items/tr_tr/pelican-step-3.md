Siteyi oluşturun ve projenin kök klasöründen yerel sunucuyu başlatın:

[inline-code-attrs-start title = 'Siteyi Önizle'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

`http://localhost:8000/` adresinden bir makale açın. Widget, makalenin altında görünür.

`--autoreload` seçeneği içeriği, ayarlar dosyasını ve temayı izler. `THEME_TEMPLATES_OVERRIDES` içindeki klasörleri izlemez, bu nedenle `theme_overrides/article.html` dosyasını düzenledikten sonra komutu yeniden başlatın.

#### Geliştirme ve Üretimde SITEURL

`pelican-quickstart` ile oluşturulan bir projenin iki ayar dosyası vardır:

- `pelicanconf.py` yerel geliştirme için kullanılır ve `SITEURL = ""` olarak ayarlanır. Şablon bu durumda `url` değerini atlar ve widget, tarayıcıdaki sayfanın adresini kullanır.
- `publishconf.py` yayınlanan site için kullanılır. Bu dosyada `SITEURL` değerini, `https://` dahil ve sondaki eğik çizgi olmadan sitenin adresi olarak ayarlayın.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py`, ayarları `pelicanconf.py` dosyasından içe aktarır, bu nedenle `THEME_TEMPLATES_OVERRIDES` tekrarlanmak zorunda değildir.

Siteyi `publishconf.py` ile üretim sürümü olarak oluşturun, ardından `output` klasörünü her zamanki iş akışınızla dağıtın:

[inline-code-attrs-start title = 'Üretim Sitesini Oluştur'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

Bir makalenin `urlId` değeri her iki sürümde de aynıdır, bu nedenle yerel önizlemede gönderilen yorumlar yayınlanan makalenin konusuna eklenir.