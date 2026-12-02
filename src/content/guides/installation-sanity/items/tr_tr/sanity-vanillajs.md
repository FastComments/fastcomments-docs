React kullanmayan ön uçlar, örneğin Astro, Nuxt veya sunucu tarafında render edilen şablonlar, widget'ı FastComments script'i ile yükleyebilir. Gönderiyi render eden şablon, dokümanın `_id` değerini bir `data-document-id` özniteliğine yazar ve script bunu widget'a `urlId` olarak iletir:

[inline-code-attrs-start title = 'Sanity FastComments Kodu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-document-id="SANITY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-document-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

FastComments'a giriş yaptıysanız, yukarıdaki kod parçacığı tenant ID'nizi içerir. Aksi takdirde, `demo` yerine kendi tenant ID'nizi yazın.

`SANITY_DOCUMENT_ID` yerine, dokümanın yayınlanmış `_id` değeri için şablon ifadesini yazın. Örneğin, bir Astro bileşeninde öznitelik `data-document-id={post._id}` olarak, bir Vue şablonunda ise `:data-document-id="post._id"` olarak yazılır.

FastComments hesabınız EU bölgesindeyse, script'i `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` adresinden yükleyin ve `window.FastCommentsUI` fonksiyonuna geçirilen nesneye `region: 'eu'` ekleyin.

FastComments ayrıca [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) ve [Svelte](/guide-lib-svelte.html) dahil olmak üzere diğer framework'ler için bileşen kütüphaneleri sunar. Bu kütüphanelerde, `_id` değerini yorum widget'ının `urlId` seçeneği olarak iletin.