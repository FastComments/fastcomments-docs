WordPress yönetim panelinde `Plugins > Add Plugin` bölümüne gidin, `FastComments` araması yapın, `Install Now` ve ardından `Activate` seçeneklerine tıklayın. Eklenti ayrıca [wordpress.org](https://wordpress.org/plugins/fastcomments/) adresinden indirilebilir ve `Plugins > Add Plugin > Upload Plugin` ile yüklenebilir.

Etkinleştirmeden sonra, yönetim menüsünde `FastComments` seçeneğine tıklayın. Kurulum, hesabınızın AB'de olup olmadığını sorar, siteyi bir FastComments hesabına bağlar ve sitenin mevcut WordPress yorumlarını yükleyebilir. Yükleme bitene kadar kurulum sayfasını açık tutun. Her kurulum adımının yanı sıra moderasyon, bildirimler ve SSO, [WordPress kılavuzunda](/guide-installation-wordpress.html) açıklanmıştır.

#### Pagely Eklenti Politikaları

FastComments, Pagely'nin [izin verilmeyen eklentiler listesinde](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) yer almamaktadır.

Pagely, [WordPress eklentilerini otomatik olarak günceller](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), böylece FastComments eklentisinin yeni sürümleri manuel güncelleme olmadan yüklenir.

#### Ağ Gereksinimleri

Eklenti ile FastComments arasındaki tüm iletişim, WordPress sunucusundan `fastcomments.com` adresine (AB hesapları için `eu.fastcomments.com`) giden HTTPS üzerinden gerçekleşir. Yorumlar, WordPress sunucusunun FastComments'i yoklamasıyla WordPress'e geri senkronize edilir, bu nedenle FastComments siteye gelen bağlantı açmaz. Pagely, yalnızca [harici sistemlerden gelen bağlantılar](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM) için bir destek talebi ve WAF'ında bir IP izin listesi girişi gerektirir; bu nedenle FastComments için Pagely desteğine bir talep gönderilmesi gerekmez.