FastComments Joomla eklentisi, Joomla makalelerine gerçek zamanlı yorumlar, canlı sohbet, iş birlikli sohbet ve görsel sohbet ekler. Joomla 4.4, 5 ve 6 ile çalışır. K2 öğelerindeki yorumlar dahil Joomla 3 siteleri için bkz. [Joomla 3 ve K2](#joomla-3-and-k2).

Eklenti, şunları yükleyen tek bir pakettir:

- **Content - FastComments**, makalelere yorum widget'ını ve makale listelerine yorum sayılarını ekleyen bir eklenti
- **FastComments - Widget**, herhangi bir sayfaya yorum, canlı sohbet, iş birlikli sohbet veya görsel sohbet yerleştiren bir modül
- **FastComments - Recent Comments**, **Recent Discussions** ve **Top Pages** modülleri
- eklentinin ve modüllerin kullandığı paylaşılan bir kütüphane

<div class="screenshot white-bg">
    <div class="title">Bir Joomla Makalesinin Altındaki Yorumlar</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Bir Joomla Makalesinin Altındaki Yorumlar" />
</div>

## Paketi yükleme

1. `pkg_fastcomments-<version>.zip` dosyasını [en son sürümden](https://github.com/FastComments/fastcomments-joomla/releases/latest) indirin. Paket ZIP dosyasını kullanın; "Source code" arşivleri yüklenebilir değildir.
2. Joomla yönetim panelinde `System > Install > Extensions` bölümüne gidin.
3. `Upload Package File` sekmesinde ZIP dosyasını yükleyin.

Yükleyici Joomla ve PHP sürümlerini kontrol eder, paketin tüm bölümlerini yükler ve eklentiyi etkinleştirir. Onay mesajı, eklenti ayarlarına bağlantı verir.

## Güncellemeler

Paket, FastComments güncelleme sunucusunu kaydeder. Yeni sürümler `System > Update > Extensions` altında görünür ve diğer herhangi bir Joomla güncellemesi gibi yüklenir. Ayarlar güncellemeler boyunca korunur.

<sup>Not!</sup> Eklenti yalnızca Joomla çekirdeğine bağlıdır. Yüklenecek başka eklenti veya kütüphane yoktur.