Widget şu şekilde bir yetkilendirme hatası gösterebilir:

<div class="screenshot white-bg">
    <div class="title">Alan Adı Yapılandırması Eksik</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Alan Adı Yapılandırması Eksik" />
</div>

Bu hata, sayfanın alan adının FastComments hesabınız için izin verilen alan adları listesinde olmadığı anlamına gelir.

Yorumların yüklenmesi gereken her alan adını hesabınızın [alan adı yapılandırma sayfasına](https://fastcomments.com/auth/my-account/configure-domains) ekleyin:

- `your-app.lovable.app` biçiminde olan yayınlanmış adres. Business ve Enterprise planlarındaki çalışma alanları `app-name.workspace-subdomain.lovable.app` biçiminde adresler kullanabilir.
- Uygulamanın varsa özel alan adınız. Lovable, ücretli planlarda özel alan adları sunar. Özel bir alan adı birincil alan adı olarak ayarlandığında, `lovable.app` adresi ve uygulamanın diğer alan adları ona yönlendirilir.
- Widget'ın orada da yüklenmesi gerekiyorsa önizleme. Önizlemenin kendi adresi vardır. Önizlemeyi yeni bir sekmede açın ve ana makine adını tarayıcının adres çubuğundan kopyalayın.

`lovable.app` öncesindeki kısım dahil tam ana makine adını ekleyin. Yalnızca `lovable.app` eklemeyin, çünkü diğer Lovable kullanıcılarının uygulamaları da aynı alan adında yayınlanır.

Lovable proje ayarlarında URL alt alan adını değiştirirseniz, yayınlanan uygulama yeni bir `lovable.app` adresine taşınır. Yeni adresi FastComments hesabınıza ekleyin.