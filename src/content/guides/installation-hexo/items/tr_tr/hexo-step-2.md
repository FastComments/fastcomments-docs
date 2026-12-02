Aşağıdaki kodu `scripts/fastcomments.js` dosyasına kopyalayın:

[inline-code-attrs-start title = 'Hexo FastComments Script'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

FastComments'a giriş yaptıysanız, yukarıdaki snippet sizin kiracı kimliğinizi (tenant ID) içerir. Aksi takdirde, `demo` yerine kendi kiracı kimliğinizi yazın.

Script şu şekilde davranır:

- `hexo.extend.injector.register`, oluşturulan her sayfanın kapanış `</body>` etiketinden önce HTML'i ekler.
- Üçüncü argüman olan `post`, ekleme işlemini yazı sayfalarıyla sınırlar; bu sayfalar, Hexo'nun `is_post()` yardımcısının `true` döndürdüğü sayfalardır. Ana sayfa, arşiv, kategori, etiket ve bağımsız sayfalar widget'ı almaz. Front-matter'ında farklı bir `layout` belirten bir yazı, `post` yerine o düzen adına göre eşleştirilir.
- Widget kapsayıcısı, sayfadaki ilk `<article>` öğesinin sonrasına yerleştirilir. Tema bir `<article>` öğesi kullanmıyorsa, kapsayıcı sayfa gövdesinin sonuna eklenir.
- `urlId`, yazının yoluna ayarlanır; örneğin `/2026/01/15/hello-world/`. Bir yazının yorum dizisi bu yol ile tanımlanır, böylece aynı dizi hem yerel önizleme sunucusunda hem de dağıtılmış sitede yüklenir. Daha sonra `_config.yml` içindeki `permalink` veya `root` ayarını değiştirirseniz, yollar değişir ve mevcut diziler artık yazılarıyla eşleşmez.

Eklenen değerler Hexo başladığında bir kez oluşturulur, bu nedenle kod sayfa yolunu `page.path` gibi şablon değişkenleri kullanmak yerine tarayıcıda `window.location.pathname` ile okur.