Akıllı Snippet, DropInBlog'u JS gömme yöntemiyle ekleyen, yani DropInBlog içindeki `Code & Layout` bölümünden `Blog Script` ve `Blog Container` kullanan sitelerde çalışır. Bu, önerilen yöntemdir; çünkü DropInBlog yorum bölümünü doğrudan yazı içeriğinin ardına yerleştirir.

JS gömmeyi kullanan bir site, FastComments kodunu bunun yerine kendi sayfasına, DropInBlog kodunun yanına ekleyebilir. Bunu, yorum bölümünün blog kapsayıcısının dışında, örneğin DropInBlog'un oluşturmadığı bir sayfa düzeni bölümünde gösterilmesi gerektiğinde kullanın. Her iki yöntemi de kullanmayın, aksi halde yorum bölümü iki kez eklenir.

DropInBlog, yazı listesini ve her yazıyı aynı sayfada gösterir ve bir yazıyı, adresin sonuna `?p=` ve yazının slug'ını ekleyerek açar. Aşağıdaki kod, yorum bölümünü yalnızca adres `?p=` içerdiğinde yükler; böylece yazı listesi ve kategori sayfalarında yorum bölümü görünmez. Blog, temiz yazı URL'leri için DropInBlog'un SEO Supercharger özelliğini kullanıyorsa adresler `?p=` içermez; bu durumda bunun yerine Akıllı Snippet'i kullanın.

Kodu, blog sayfasının HTML'ine, doğrudan `Blog Container` öğesinin ardına yapıştırın:

[inline-code-attrs-start title = 'FastComments ile DropInBlog JS Gömmesi'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

İlk satır, sayfada zaten bulunan `Blog Container` öğesidir. DropInBlog'un `Blog Script` kodunu olduğu yerde bırakın.

Bu yöntemle yorum bölümü, `Back to Blog` bağlantısı ve ilgili yazılar dahil olmak üzere DropInBlog'un yazı için oluşturduğu her şeyin altında görünür. Doğrudan yazı içeriğinin ardında gösterilmesini istiyorsanız Akıllı Snippet'i kullanın.