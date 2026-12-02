Tema kodunda `<data:post.body/>` etiketini bulun. Blogger bu etiketi her yazının içeriğiyle değiştirir. Aşağıdaki kodu doğrudan onun arkasına yapıştırın:

[inline-code-attrs-start title = 'Blogger FastComments Kodu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

FastComments'a giriş yaptığınızda, kod parçacığı `demo` yerine kiracı kimliğinizi (tenant ID) içerir. Hâlâ `tenantId: 'demo'` gösteriyorsa, giriş yapın ve bu sayfayı yeniden yükleyin veya `demo` yerine kiracı kimliğinizi yazın.

Temayı kaydetmek için `Save` düğmesine tıklayın.

Kod şu şekilde çalışır:

- `<b:if cond='data:blog.pageType == "item"'>` widget'ı tek yazı sayfalarıyla sınırlar. Blogger, yazı sayfaları için `item`, ana sayfa için `index` ve arşiv sayfaları için `archive` sayfa türü bildirir; böylece widget, birden fazla yazı listeleyen sayfalarda görüntülenmez.
- `expr:` öznitelikleri, yazı kimliğini, kalıcı bağlantıyı (permalink) ve başlığı kapsayıcı öğeye yazar. `data:post.id`, sayısal yazı kimliğidir ve `urlId` olarak kullanılır; böylece yazının kalıcı bağlantısı değişse bile yorum dizisi yazıya bağlı kalır. `data:post.url`, bildirimlerde ve moderasyon araçlarında yazıya giden bağlantı olarak saklanır.
- Blogger temaları XML belgeleridir. `//<![CDATA[` ve `//]]>` satırları, betiği karakter verisi olarak işaretler; böylece tema ayrıştırıcısı onu işaretleme (markup) olarak okumaya çalışmaz.

Tema `<data:post.body/>` etiketini birden fazla kez içeriyorsa, kodu yalnızca birinin arkasına ekleyin. Widget, sayfadaki `fastcomments-widget` kimliğine sahip ilk öğenin içine görüntülenir.

Yorum widget'ının yazı içeriğinin altında göründüğünü doğrulamak için yayınlanmış herhangi bir yazıyı açın.