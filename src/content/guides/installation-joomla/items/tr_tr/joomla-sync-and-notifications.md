Eklentinin **Sync and Notifications** sekmesi, FastComments'u makalelerinizle güncel tutar ve yazarlara yeni yorumlar hakkında e-posta gönderir. Her iki özellik de API Secret gerektirir.

<div class="screenshot white-bg">
    <div class="title">Sync and Notifications Ayarları</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Sync and Notifications Ayarları" />
</div>

## Sayfa senkronizasyonu

**Sync Pages** açıkken (varsayılan), bir makaleyi kaydetmek başlığını ve URL'sini FastComments'ta günceller; böylece moderasyon panosu ile Recent Discussions ve Top Pages modülleri güncel başlığı gösterir. Bir makaleyi çöpten tamamen boşaltarak silmek, yorumlarını da FastComments'ta siler. Başka bir makalenin bir Thread Identifier aracılığıyla hâlâ kullandığı bir thread silinmez.

## Yazar e-postaları

**Email Authors** açıkken, eklenti bir makaleye yapılan yeni bir yorum onaylandığında makalenin yazarına e-posta gönderir. Joomla'nın e-posta ayarlarını kullanır. Eklenti yorumları bir FastComments webhook'u aracılığıyla alır:

1. FastComments hesabınızda [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks) sayfasına gidin.
2. Yeni ve güncellenen yorumlar için şu URL ile bir webhook ekleyin; `example.com` yerine sitenizin adresini yazın:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Eklenti her isteğin HMAC imzasını API Secret'ınızla doğrular ve imzasız istekleri HTTP 403 ile reddeder.

Her yorum en fazla bir e-posta gönderir. Moderasyona alınmış bir yorum, gönderiminden bir gün içinde onaylanırsa e-postasını onaylandığında gönderir. Spam ve makalenin yazarının yorumları için e-posta gönderilmez.