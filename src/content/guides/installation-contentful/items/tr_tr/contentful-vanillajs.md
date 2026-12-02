Şablonlardan HTML oluşturan veya FastComments framework kütüphanesi kullanmayan frontend'ler, widget'ı FastComments VanillaJS script'i ile yükleyebilir. Şablon, girdinin `sys.id` değerini widget konteynerindeki `data-entry-id` özniteliğine yazar ve script bunu widget'a `urlId` olarak iletir.

Yorumların görünmesini istediğiniz konuma, girdiyi oluşturan şablona aşağıdakini ekleyin. `ENTRY_ID` yerine, girdinin `sys.id` değerini çıktılayan şablon ifadesini yazın.

[inline-code-attrs-start title = 'Contentful FastComments Kodu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

FastComments'a giriş yaptıysanız, yukarıdaki kod parçası tenant ID'nizi içerir. Aksi takdirde, `demo` yerine kendi tenant ID'nizi yazın.

EU bölgesindeki hesaplar için script'i `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` adresinden yükleyin ve yapılandırma nesnesine `region: 'eu'` ekleyin.

`contentful` kütüphanesi ile tarayıcıda girdileri alan tek sayfa uygulamalarında (SPA), öznitelikten okumak yerine `entry.sys.id` değerini doğrudan `urlId`'ye iletin.

FastComments ayrıca diğer frontend framework'leri için de kütüphanelere sahiptir. Her biri, girdi ID'sini aynı şekilde alan bir `urlId` seçeneği kabul eder:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)