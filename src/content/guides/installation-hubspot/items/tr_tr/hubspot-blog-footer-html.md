Blog ayarlarındaki `Templates` sekmesinde `Header HTML` ve `Footer HTML` bölümleri bulunur. HubSpot, Footer HTML'i `standard_footer_includes` HubL değişkeni aracılığıyla çıktı olarak verir; sayfa ve blog şablonlarının bu değişkeni kapanış `</body>` etiketinden önce yerleştirmesi gerekir. Oraya eklenen kod, blog yazısı şablonunu düzenlemeye gerek kalmadan her yazıda çalışır.

1. HubSpot hesabınızda, üst gezinme çubuğundaki ayarlar simgesine tıklayın.
2. Sol kenar çubuğunda `Content` > `Blog` bölümüne gidin.
3. Hesapta birden fazla blog varsa, `Current view` açılır menüsünden blogu seçin.
4. `Templates` sekmesine tıklayın.
5. `Use custom header/footer HTML for blog posts` seçeneğini işaretleyin. Bu seçenek olmadan, Footer HTML blog liste sayfasına da uygulanır ve bu sayfa kendi yorum dizisini gösterir.
6. Aşağıdaki kod parçacığını blog yazılarının footer HTML'ine yapıştırın.
7. Sol alttaki `Save` düğmesine tıklayın.

[inline-code-attrs-start title = 'HubSpot Blog Footer HTML Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Widget, bu seçiciyle eşleşen ilk öğeden sonra eklenir.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

`demo` değerini, [FastComments hesabınızdaki kod parçacığında](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen kiracı kimliğinizle (tenant ID) değiştirin.

Betik, widget'ı sayfadaki ilk `<article>` öğesinden sonra yerleştirir. Blog yazısı şablonunuz yazıyı bir `<article>` öğesine sarmıyorsa, `afterSelector` değerini yorumların hangi öğeyi takip etmesini istediğinizle eşleşen bir CSS seçicisine (örneğin yazı gövdesi kapsayıcısı) ayarlayın. Hiçbir öğe eşleşmezse, widget `<main>` öğesinin sonuna, `<main>` öğesi yoksa sayfanın sonuna eklenir.

Sayfada `fastcomments-widget` kimliğine sahip bir öğe zaten varsa, betik widget'ı o öğenin içine render eder.

`urlId` sayfa yoluna ayarlanır, böylece her yazının kendi yorum dizisi olur ve sorgu parametreleri ya da farklı bir alan adı ayrı bir dizi oluşturmaz. Bir yazının URL slug'ını değiştirmek yolunu değiştirir ve bu yazı için yeni, boş bir dizi başlatır. [Kodlanmış blog yazısı şablonu](#hubspot-blog-post-template) yöntemi ise dizileri yazı kimliğine göre tanımlar.