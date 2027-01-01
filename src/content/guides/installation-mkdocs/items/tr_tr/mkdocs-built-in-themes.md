`mkdocs` ve `readthedocs` temalarının yorumlar için bir şablonu yoktur. Widget, `main.html` içindeki `content` bloğu genişletilerek eklenir.

Projenizin kök klasöründe (`mkdocs.yml` dosyasını içeren klasör), `overrides` adında bir klasör oluşturun. Bunu `mkdocs.yml` içindeki temanın `custom_dir` değeri olarak ayarlayın:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Read the Docs teması için `name: readthedocs` kullanın. FastComments her sayfanın tam URL'sini alabilmesi için `site_url` değerini sitenin yayınlandığı adres olarak ayarlayın.

Aşağıdaki içerikle `overrides/main.html` dosyasını oluşturun:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

`demo` değerini, [FastComments hesabınızdaki kod parçacığında](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen tenant ID'nizle değiştirin.

`{{ super() }}` temanın orijinal sayfa içeriğini çıktı olarak verir ve widget bundan sonra yerleştirilir. `col-md-9 offset-md-3` sınıfları widget'ı `mkdocs` temasının içerik sütunuyla hizalar. `readthedocs` temasında bu sınıfların bir etkisi yoktur.

`overrides/main.html` zaten mevcutsa, `content` bloğunu mevcut dosyaya ekleyin.

#### Sayfaları Seçin

Widget, front matter'larında `comments: true` ayarlayan sayfalarda görünür:

[inline-code-attrs-start title = 'Sayfa Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

`comments: false` ayarlayanlar dışındaki her sayfada yorumları göstermek için `main.html` içindeki koşulu değiştirin:

[inline-code-attrs-start title = 'Tüm Sayfalar İçin Koşul'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Karanlık Mod

Widget, sayfa yüklendiğinde karanlık bir sayfa arka planını algılar. `mkdocs` temasında `user_color_mode_toggle` etkinse ve bir ziyaretçi renk modunu değiştirirse, widget bir sonraki sayfa yüklemesinde değişir. Hemen değiştirmek için [Karanlık Modu Değiştirme](/guide-customizations-and-configuration.html#has-dark-background-toggle) bölümünde açıklandığı gibi widget'ın `update` fonksiyonunu çağırın.