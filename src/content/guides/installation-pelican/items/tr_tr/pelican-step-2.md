Aşağıdaki kodu `theme_overrides/article.html` dosyasına kopyalayın:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

`demo` değerini, [FastComments hesabınızdaki kod parçacığında](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen kiracı (tenant) kimliğinizle değiştirin.

Hesabınız AB bölgesindeyse, betik adresini `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` olarak değiştirin ve yapılandırma nesnesine `region: 'eu'` ekleyin.

Şablon şu şekilde çalışır:

- `{% extends "!theme/article.html" %}`, etkin temanın makale şablonunu genişletir. `{{ super() }}` temanın orijinal makalesini çıktılar ve widget ondan sonra yerleştirilir.
- `{% if %}` koşulu, taslakları ve [yorumları kapatılmış](#pelican-disable-per-article) makaleleri dışarıda bırakır.
- `urlId`, makalenin yorum dizisini tanımlar. Makalenin slug'ına ayarlanır. [Slugs and Translations](#pelican-slugs-and-translations) bölümüne bakın.
- `url`, makalenin tam URL'sidir; FastComments bunu bildirim e-postalarındaki ve moderasyon sayfasındaki bağlantılar için kullanır. Yalnızca `SITEURL` tam bir adres olduğunda dahil edilir.
- `tojson` filtresi her değeri tırnak içine alınmış ve kaçış karakterli bir JavaScript dizesi olarak çıktılar, bu yüzden etrafına tırnak eklemeyin.
- `body` sınıfı, widget'a `notmyidea` temasındaki içerik sütununun genişliğini verir.

#### Farklı Bir Yapıya Sahip Temalar

Kod, temanın `article.html` dosyasının `content` adında bir blok tanımlamasını gerektirir; dahil edilen `notmyidea` ve `simple` temalarının yaptığı gibi. Widget görünmüyorsa, temanın `article.html` dosyasını açın ve makaleyi içeren bloğun adını kullanın.

Temanın kendi `article.html` dosyası yoksa, Pelican `simple` temasındakini kullanır. Bu durumda ilk satırı `{% extends "!simple/article.html" %}` olarak değiştirin.