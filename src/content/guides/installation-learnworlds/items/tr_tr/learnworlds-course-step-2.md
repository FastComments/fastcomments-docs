Aşağıdaki kod parçacığını kopyalayın. Eğer `tenantId` değeri `demo` ise, FastComments hesabınıza giriş yapın ve kod parçacığının sizin tenant ID'nizi içermesi için bu sayfayı yeniden yükleyin.

[inline-code-attrs-start title = 'FastComments LearnWorlds Kurs Kod Parçacığı'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Bu değeri her Embed etkinliği için değiştirin. Her değer ayrı bir yorum dizisidir.
        var threadId = 'my-course-activity-1';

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
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Yapıştırmadan önce `threadId` değerini değiştirin. `threadId` değeri, widget'a `urlId` olarak iletilir ve yorum dizisini tanımlar. Her Embed etkinliği için farklı bir değer kullanın, örneğin `intro-course-lesson-1`. Aynı değere sahip iki etkinlik aynı yorumları gösterir. Ayrıntılar için [URL ID](/guide-customizations-and-configuration.html#url-id) sayfasına bakın.

Kod parçacığını Embed öğrenme etkinliğinin kod alanına yapıştırın ve `Save` düğmesine tıklayın.

Kod parçacığı, mümkün olduğunda sayfa adresini ve başlığını en üst düzey tarayıcı penceresinden, aksi takdirde kendi penceresinden okur. Bu değerler her yorumla birlikte saklanır ve bildirimlerdeki bağlantılar ile moderasyon paneli için kullanılır.