Birden fazla bölüm aynı düzen şablonunu paylaştığında, widget her giriş şablonuna ayrı ayrı eklemek yerine düzene bir kez eklenebilir. Düzgün, bir girişe ait olmayan şablonlar için de render edildiğinden, kodu `entry` değişkeni kontrolüne sarın:

[inline-code-attrs-start title = 'Craft CMS Düzen Parçacığı'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

Craft, bir girişin URL'si için bir istek render edildiğinde `entry` değişkenini sağlar. Bu, tek (single) olarak oluşturulmuş bir ana sayfa gibi tek bölümlerdeki girişleri de kapsar, dolayısıyla bu sayfalarda da widget görünür. Yorumları belirli bölümlerle sınırlamak için, widget'ı bu bölümlerin şablonlarına [Widget'ı Giriş Şablonuna Ekleme](#craft-cms-add-widget) bölümünde anlatıldığı şekilde ekleyin.

`{% set %}` ile `entry` adında kendi değişkenini atayan bir şablon da bu kontrolü geçer.

Widget'ın aynı sayfada iki kez çıkmaması için bu yöntemden ya da bölüm başına yöntemden yalnızca birini kullanın, ikisini birden değil.