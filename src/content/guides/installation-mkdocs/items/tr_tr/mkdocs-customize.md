Widget için stil ve yapılandırma seçenekleri [Özelleştirme Dokümantasyonu](/guide-customizations-and-configuration.html) sayfasında açıklanmıştır.

Material for MkDocs ile yapılandırma seçenekleri `docs/javascripts/fastcomments.js` dosyasındaki `config` nesnesine eklenir. `mkdocs` ve `readthedocs` temaları ile bu seçenekler `overrides/main.html` dosyasında `window.FastCommentsUI`'a geçirilen nesneye eklenir.

Her iki dosyadan birini değiştirdikten sonra siteyi yeniden derleyin ve dağıtın.