1. Bilgi tabanı portalında `Settings` > `Knowledge base site` bölümüne gidin.
2. Sol gezinme bölmesinde `Site customization` seçeneğini açın ve `Custom CSS & JavaScript` öğesine tıklayın.
3. `JavaScript` sekmesini seçin.
4. Aşağıdaki kodu yapıştırın. Editörde zaten kod varsa, mevcut kodun sonrasına yapıştırın.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Bilgi tabanınızın varsayılan dilinin dil kodu.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Bir makaledeki yorumları gizlemek için false döndürün.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Yalnızca makale sayfaları bir d360-article-content öğesi içerir.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. `demo` değerini, [FastComments hesabınızdaki kod parçacığında](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen kiracı kimliğinizle (tenant ID) değiştirin.
6. Bilgi tabanınızın varsayılan dili İngilizce değilse, `en` değerini dil koduyla değiştirin.
7. `Save` öğesine tıklayın.

`JavaScript` sekmesi yalnızca JavaScript kabul eder. Kodun etrafına `<script>` etiketleri eklemeyin.

FastComments hesabınız AB (EU) bölgesindeyse, betiği `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` adresinden yükleyin ve `window.FastCommentsUI` öğesine iletilen nesneye `region: 'eu'` ekleyin.

Kod şu şekilde davranır:

- FastComments betiği bir kez yüklenir. Document360, makale içeriği her güncellendiğinde `articleload` olayını tetikler ve `render` her olayda çalışır.
- Okuyucu başka bir makale açtığında, önceki widget `destroy()` ile kaldırılır ve yeni makale için yeni bir widget oluşturulur.
- Widget, ana içerik alanının sonuna, makalenin, geri bildirim isteminin ve ilgili makalelerin altına yerleştirilir.
- Ana sayfa bir makale içermediği için widget orada görünmez.

`main-content` öğe kimliği ve `d360-article-content` öğe adı, Document360 sitelerinin işaretlemesinden gelir ve Document360'ın dokümantasyonunda açıklanmamıştır. Widget bir Document360 güncellemesinden sonra görünmez hale gelirse, her ikisinin de bir makale sayfasında hâlâ mevcut olduğunu kontrol edin.