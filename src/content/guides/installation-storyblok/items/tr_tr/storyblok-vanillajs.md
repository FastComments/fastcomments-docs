Şablonlardan HTML oluşturan veya FastComments framework kütüphanesi kullanmayan frontend'ler, widget'ı FastComments VanillaJS script'i ile yükleyebilir. Şablon, hikayenin `uuid` değerini widget konteynerindeki `data-story-uuid` özniteliğine yazar ve script bunu widget'a `urlId` olarak iletir.

Yorumların görünmesini istediğiniz konuma, hikayeyi oluşturan şablona aşağıdakini ekleyin. `STORY_UUID` yerine, hikayenin `uuid` değerini çıktılayan şablon ifadesini yazın.

[inline-code-attrs-start title = 'Storyblok FastComments Kodu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

FastComments'a giriş yaptıysanız, yukarıdaki snippet sizin tenant ID'nizi içerir. Aksi takdirde, `demo` yerine kendi tenant ID'nizi yazın.

EU bölgesindeki hesaplar için script'i `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` adresinden yükleyin ve yapılandırma nesnesine `region: 'eu'` ekleyin.

Hikayeleri tarayıcıda getiren tek sayfa uygulamalarda (SPA), öznitelikten okumak yerine `story.uuid` değerini doğrudan `urlId`'ye iletin. `@storyblok/api-client`, Chrome, Edge, Firefox ve Safari'nin güncel sürümlerini destekler.

FastComments ayrıca diğer frontend framework'leri için de kütüphanelere sahiptir. Her biri, hikaye UUID'sini aynı şekilde kabul eden bir `urlId` seçeneğine sahiptir:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)