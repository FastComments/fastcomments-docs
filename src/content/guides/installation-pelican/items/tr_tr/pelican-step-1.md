Projenizin kök klasöründe (`pelicanconf.py` dosyasını içeren klasör), `theme_overrides` adında bir klasör oluşturun. Bunun içinde, `article.html` adında bir dosya oluşturun:

[inline-code-attrs-start title = 'Dosya Konumları'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Klasörü `pelicanconf.py` dosyasına ekleyin:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Değer bir liste olmalıdır. Pelican, temanın `templates` klasörünü aramadan önce listelenen klasörlerde şablonları arar.

Göreli bir yol, `pelican` komutunun çalıştırıldığı klasörden çözümlenir, bu nedenle komutu projenin kök klasöründen çalıştırın.