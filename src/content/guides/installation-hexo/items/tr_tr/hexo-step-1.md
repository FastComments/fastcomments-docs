Hexo, başlatma sırasında sitenin `scripts` klasöründeki her JavaScript dosyasını yükler.

Hexo sitenizin kök klasöründe (`_config.yml` dosyasını içeren klasör), yoksa `scripts` adında bir klasör oluşturun. İçinde, `fastcomments.js` adında bir dosya oluşturun:

[inline-code-attrs-start title = 'Dosya Konumu'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Dosyanın tema güncellendiğinde veya değiştirildiğinde korunması için, tema içindeki bir klasörü değil, sitenin `scripts` klasörünü kullanın.