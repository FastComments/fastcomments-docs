Widget şu şekilde bir yetkilendirme hatası gösterebilir:

<div class="screenshot white-bg">
    <div class="title">Alan Adı Yapılandırması Eksik</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Alan Adı Yapılandırması Eksik" />
</div>

Bu hata, sayfanın alan adının FastComments hesabınız için izin verilen alan adları listesinde olmadığı anlamına gelir.

Wagtail sitenizin yayınlandığı alan adını hesabınızın [alan adı yapılandırma sayfasına](https://fastcomments.com/auth/my-account/configure-domains) ekleyin. Projenin `Settings` → `Sites` altında birden fazla sitesi varsa veya ayrı bir staging alan adı varsa, yorumların yüklenmesi gereken her alan adını ekleyin.

Widget, alan adı olarak eklenmesine gerek olmadan `localhost` üzerinde çalışır.