Astro, Nuxt veya sunucu tarafında render edilen şablonlar gibi React kullanmayan frontend'ler, widget'ı FastComments script'i ile yükleyebilir. Entry'yi render eden şablon, entry'nin `documentId` değerini bir `data-entry-id` özniteliğine yazar ve script bunu widget'a `urlId` olarak iletir:

[inline-code-attrs-start title = 'Strapi FastComments Kodu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-entry-id="ENTRY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

FastComments'a giriş yaptıysanız, yukarıdaki snippet sizin tenant ID'nizi içerir. Aksi takdirde, `demo` yerine kendi tenant ID'nizi yazın.

`ENTRY_DOCUMENT_ID` yerine entry'nin `documentId` değeri için şablon ifadesini yazın. Örneğin, bir Astro bileşeninde öznitelik `data-entry-id={article.documentId}` olarak, bir Vue şablonunda ise `:data-entry-id="article.documentId"` olarak yazılır.

FastComments hesabınız EU bölgesindeyse, script'i `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` adresinden yükleyin ve `window.FastCommentsUI` fonksiyonuna geçirilen nesneye `region: 'eu'` ekleyin.

FastComments ayrıca [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) ve [Svelte](/guide-lib-svelte.html) dahil diğer framework'ler için de bileşen kütüphaneleri sunar. Bu kütüphanelerde, `documentId` değerini yorum widget'ının `urlId` seçeneği olarak iletin.