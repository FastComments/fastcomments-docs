Material for MkDocs, sayfa içeriğinin sonunda `partials/comments.html` şablonunu içerir. Temanın kendi versiyonu bu dosya boştur.

Aşağıdaki kodu `overrides/partials/comments.html` dosyasına kopyalayın:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

Şablon, tema tarafından site diline çevrilen bir başlık ve boş bir kapsayıcı çıktısı verir. Kapsayıcının `data-page` özniteliği, geçerli sayfanın değerlerini tutar:

- `urlId`, sayfanın yorum dizisini tanımlar. Bu, site içindeki sayfanın yoludur; örneğin `/guide/install/` veya ana sayfa için `/`. Bir sayfa, [Sayfaları Taşıma veya Yeniden Adlandırma](#mkdocs-moving-pages) bölümünde açıklandığı gibi `comments_id` ile farklı bir değer ayarlayabilir.
- `url`, sayfanın tam URL'sidir ve `site_url` üzerinden oluşturulur.
- `pageTitle`, moderasyon araçlarında sayfa için gösterilen başlıktır.

`tojson` filtresi değerleri kaçış karakterine dönüştürür, böylece bir başlıktaki tırnak işaretleri işaretlemeyi bozmaz. JSON çift tırnak işaretleri içerdiğinden, `data-page` değeri etrafındaki tek tırnak işaretlerini koruyun.

`page.url`, `site_url` içinde ayarlanan yolu içermez. Aynı FastComments hesabıyla belgelerin birkaç kopyasını yayınlıyorsanız (örneğin sürüm başına bir klasör), aynı yola sahip sayfalar bir diziyi paylaşır. Bunları ayırmak için değere bir önek ekleyin, örneğin `"/v2/" ~ page.url`.