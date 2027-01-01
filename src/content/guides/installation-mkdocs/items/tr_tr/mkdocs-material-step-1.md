Projenizin kök klasöründe (`mkdocs.yml` dosyasını içeren klasör) aşağıdaki klasörleri ve boş dosyaları oluşturun:

[inline-code-attrs-start title = 'Dosya Konumları'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

Aşağıdaki ayarları `mkdocs.yml` dosyasına ekleyin:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Bu ayarları dosyada zaten bulunanlarla birleştirin. `custom_dir` zaten ayarlanmışsa, `overrides` yerine mevcut klasörü kullanın.

- `site_url`, sitenin yayınlandığı adrestir. MkDocs, her sayfanın tam URL'sini oluşturmak için bunu kullanır; FastComments ise bunu bildirim e-postalarındaki ve moderasyon sayfasındaki bağlantılar için kullanır. Anında yükleme (`navigation.instant`) de bunu gerektirir.
- `custom_dir`, şablon geçersiz kılmalarını içeren klasördür. İçindeki dosyalar, aynı yola sahip tema dosyalarının yerine geçer.
- `extra_javascript` yolları, `docs` klasörüne göredir.