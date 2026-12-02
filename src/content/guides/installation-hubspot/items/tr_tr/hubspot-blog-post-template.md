`templateType: blog_post` ile işaretlenmiş bir kodlu blog yazısı şablonu (şablon dosyası), widget'ı HubL ile render edebilir. Bu yöntem `urlId` değerini yazı kimliğine (post ID) ayarlar; bu değer, yazının URL slug'ı değiştiğinde aynı kalır.

Tasarım yöneticisinde şablon oluşturmak ve düzenlemek için HubSpot'ta Design tools izni gerekir.

1. HubSpot hesabınızda `Content` > `Design Manager` bölümüne gidin. Hesabınızda bir `More` menüsü görünüyorsa `More` > `Content` > `Design Manager` yolunu izleyin.
2. Bulucuda (finder), blogunuz tarafından kullanılan blog yazısı şablonuna tıklayın. Şablon kod düzenleyicide gösterilir.
3. HubSpot yorumlar modülünü çıktılayan bloğu bulun. HubSpot'un boilerplate temasında şu şekildedir:

[inline-code-attrs-start title = 'Bir Blog Yazısı Şablonunda HubSpot Yorumlar Modülü'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Bu bloğu aşağıdaki snippet ile değiştirin. Şablonda yorumlar bloğu yoksa, `content.post_body` çıktısını veren öğeden sonra snippet'i ekleyin.

[inline-code-attrs-start title = 'HubSpot Blog Yazısı Şablonu Snippet\'i'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Şablonu kontrol etmek için `Preview` açılır menüsünü kullanın, ardından `Publish changes` düğmesine tıklayın.

`demo` değerini, [FastComments hesabınızdaki kod snippet'inde](https://fastcomments.com/auth/my-account/get-acct-code) gösterilen tenant kimliğinizle değiştirin.

Snippet şu HubL değişkenlerini kullanır:

- `content.id`: blog yazısının benzersiz kimliği. [urlId](/guide-customizations-and-configuration.html#url-id) olarak kullanılır, böylece her yazının kendi konuşma dizisi (thread) olur.
- `content.absolute_url`: yazının tam URL'si. FastComments, bildirim e-postalarından ve moderasyon sayfasından yazıya bağlantı vermek için bunu kullanır.
- `content.name`: yazı başlığı; moderasyon araçlarında kullanılmak üzere konuşma dizisiyle birlikte saklanır.

`escape_js` filtresi, değerleri kaçırır (escape) böylece bir başlık veya URL içindeki tırnak işaretleri JavaScript dizesini bozmaz.

Blog yazısı şablonu, doğrudan düzenlenemeyen bir temaya aitse — örneğin HubSpot marketplace'ten yüklenmiş bir tema — HubSpot'un [child themes dokümantasyonu](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes), bir child theme oluşturmanın ve üst temanın şablonlarını geçersiz kılmanın nasıl yapılacağını açıklar. Bir hesabın sahip olabileceği child theme sayısı, HubSpot aboneliğine bağlıdır.