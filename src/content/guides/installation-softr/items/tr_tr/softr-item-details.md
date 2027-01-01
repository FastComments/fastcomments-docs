Bu adımlar Softr Classic uygulamaları için geçerlidir.

Bir Item Details bloğu, her kaydı aynı sayfada görüntüler. Kayıt URL üzerinden seçilir, örneğin `https://yourapp.softr.app/item-details?recordId=XXXXX`. Bu sayfadaki tek bir Custom Code bloğu tüm kayıtlara hizmet verir ve kod, yorum dizisini tanımlamak için kayıt kimliğini kullanır.

1. Softr Studio'da Item Details bloğunu içeren sayfayı açın.
2. Item Details bloğunun altına bir blok ekleyin ve `Static`, ardından `Custom code` seçeneğini seçin.
3. Blok ayarlarını açın ve aşağıdaki kodu yapıştırın:

[inline-code-attrs-start title = 'FastComments Softr Item Details Kodu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URL'leri /r/ ile ve ardından kayıt kimliği ile biter.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Kayıt olmadığında gösterilecek bir yorum dizisi yoktur.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

`demo` yerine, [hesap kodu sayfasında](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen tenant kimliğinizi yazın.

Uygulamayı yayınlayın, ardından listenizden iki kayıt açın. Her kaydın kendi yorum dizisi olacaktır.

#### Kayıt URL'leri

Softr, bir kayıt için iki URL biçimi belgeler: `recordId` sorgu parametresi ve `https://yourdomain.com/page-name/SEO-slug/r/recordID` SEO biçimi. Kod, kayıt kimliğini her iki biçimden de okur.

URL kayıt kimliği içermiyorsa, kod widget'ı görüntülemez.

#### Birden Fazla Item Details Sayfası Kullanma

Yorum dizisi sayfaya göre değil, kayıt kimliğine göre tanımlanır. İki Item Details sayfası aynı kaydı görüntülüyorsa, her ikisi de aynı yorumları gösterir. Yorum dizilerini ayrı tutmak için sayfalardan birindeki `softr-record-` önekini değiştirin. Ayrıntılar için [URL ID](/guide-customizations-and-configuration.html#url-id) sayfasına bakın.