Aşağıdaki kod parçacığını kopyalayın. `tenantId` değeri `demo` ise, FastComments hesabınıza giriş yapın ve kod parçacığının kiracı kimliğinizi (tenant ID) içermesi için bu sayfayı yeniden yükleyin.

[inline-code-attrs-start title = 'FastComments LearnWorlds Sayfa Kod Parçacığı'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Ardından:

1. Kod parçacığını yan formdaki `Embeddable script` kutusuna yapıştırın.
2. `Update` düğmesine tıklayın.
3. Sayfayı kaydetmek için `Save` düğmesine tıklayın.

LearnWorlds, gömülü içerikleri yalnızca sayfa güncellendikten sonra veya önizleme sırasında görüntüler, bu nedenle yorum alanı o ana kadar editörde görünmeyebilir.

Kod parçacığı, `urlId` olarak sayfa yolunu kullanır; böylece aynı kod parçacığı birden fazla sayfaya yapıştırılabilir ve her sayfa kendi yorum dizisine sahip olur.