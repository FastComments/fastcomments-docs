Her iki oluşturucuda ve yorumların görüntülenmesi gereken her sayfada aynı kod kullanılır:

[inline-code-attrs-start title = 'FastComments beehiiv Kodu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

`demo` değerini, [hesap kodu sayfasında](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen kiracı kimliğiniz (tenant ID) ile değiştirin.

#### Yorum Konuları

Kod, yorum konusunu (thread) tanımlayan `urlId` olarak sayfa yolunu kullanır; örneğin `/community`. Sorgu parametreleri yolun bir parçası değildir. `utm_source` gibi parametreler içeren bir e-postadaki bağlantıyı takip eden bir okuyucu, sayfayı doğrudan açan bir okuyucu ile aynı konuyu görür.

Bir sayfanın slug'ı değişirse, yolu da değişir ve yeni bir konu kullanılır.

Tek bir FastComments hesabı birden fazla beehiiv web sitesi için kullanılıyorsa, her web sitesi için farklı bir önek ekleyin; örneğin `urlId: 'my-newsletter' + path`. Aksi takdirde, her iki web sitesinde aynı yola sahip sayfalar bir konuyu paylaşır. Ayrıntılar için [URL ID](/guide-customizations-and-configuration.html#url-id) bölümüne bakın.

#### Sayfa Yeniden Yüklemeden Gezinme

beehiiv'in dokümantasyonu, yayınlanan bir web sitesinin her sayfa için yeni bir belge yükleyip yüklemediğini veya bir ziyaretçi sayfalar arasında geçiş yaparken betiklerin yeniden çalışıp çalışmadığını belirtmemektedir. Kod, sayfa yolunu saniyede iki kez kontrol eder. Yol değiştiğinde, widget'ı kaldırır ve yeni yol için konuyu yükler.