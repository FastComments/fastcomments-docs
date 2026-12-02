Aşağıdaki kodu `Custom Code` açılır penceresine kopyalayın:

[inline-code-attrs-start title = 'FastComments Teachable Ders Parçacığı'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Her derste farklı bir değer kullanın.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // Cross-origin bir frame üst sayfayı okuyamaz; frame'in değerlerini koruyun.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Parçacık `tenantId: 'demo'` içeriyorsa, FastComments'e giriş yapmamışsınız demektir. Giriş yapın ve parçacığı tekrar kopyalayın veya `demo` yerine kendi tenant ID'nizi yazın.

### Ders ID'sini Ayarlama

`my-course-lesson-1` değerini ders için benzersiz bir değerle değiştirin; örneğin ders adı ve ardından ders numarası. Aynı değeri kullanan her ders aynı yorum dizisini gösterir.

Parçacık, `urlId` değerini sayfa adresinden türetmek yerine açıkça ayarlar. Bu, Teachable Custom Code bloğunu doğrudan ders sayfasında da bir frame içinde de görüntülese, her dersin yorum dizisinin ayrı kalmasını sağlar. Yorumları bildirim e-postalarında ve moderasyon araçlarında derse geri bağlamak için kullanılan `url` ve `pageTitle` değerleri, tarayıcı izin verdiğinde ders sayfasından okunur.

Kodu yapıştırdıktan sonra `Save` düğmesine tıklayın.