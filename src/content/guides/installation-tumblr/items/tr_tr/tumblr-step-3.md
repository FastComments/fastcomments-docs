Tema HTML'inde, kapanış `{/block:Posts}` etiketini bulun. Tumblr, `{block:Posts}` ve `{/block:Posts}` arasındaki her şeyi her gönderi için bir kez render eder. Aşağıdaki kodu doğrudan `{/block:Posts}` etiketinden önce yapıştırın:

[inline-code-attrs-start title = 'Tumblr FastComments Kodu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

FastComments'a giriş yaptığınızda, snippet `demo` yerine kiracı (tenant) kimliğinizi içerir. Hâlâ `tenantId: 'demo'` gösteriyorsa, giriş yapın ve bu sayfayı yeniden yükleyin veya `demo` yerine kiracı kimliğinizi yazın.

Sonucu kontrol etmek için `Update Preview` düğmesine tıklayın. İşiniz bittiğinde geri okuna tıklayın, ardından `Save` düğmesine tıklayın.

Kod şu şekilde çalışır:

- `{block:PermalinkPage}` içeriğini yalnızca gönderi kalıcı bağlantı (permalink) sayfalarında render eder, böylece widget birden fazla gönderi listeleyen sayfalara eklenmez.
- `{PostID}` gönderinin sayısal kimliğidir ve `urlId` olarak kullanılır. Kalıcı bağlantı değişirse bile yorum dizisi gönderiye bağlı kalır.
- `{JSPermalink}` gönderinin kalıcı bağlantısını, tırnak işaretleri dahil olmak üzere bir JavaScript dizesi olarak çıktılar. Bildirimlerde ve moderasyon araçlarında gönderinin bağlantısı olarak saklanır.

Widget'ı kalıcı bağlantı sayfasında başka bir konuma yerleştirmek için, kodu `{block:Posts}` bloğu içindeki başka bir konuma taşıyın.