Bu kılavuz, FastComments canlı yorumlama widget'ını, sitenin özel JavaScript ayarını kullanarak bir Document360 bilgi tabanı sitesinin makalelerine ekler.

Bir Document360 bilgi tabanı sitesi tek sayfalık bir uygulamadır. Bir okuyucu başka bir makale açtığında yalnızca makale içeriği değiştirilir ve sayfa yeniden yüklenmez. Bu kılavuzdaki kod, Document360'ın `articleload` olayı üzerinde çalışır, böylece her makale kendi yorum dizisini gösterir.

Özel JavaScript eklemek, Knowledge base portalına yönetici düzeyinde erişimi olan bir kullanıcı hesabı gerektirir.

Document360, Disqus ve Commento yorum sistemleri için yerleşik entegrasyonlara sahiptir. Bunlardan biri etkinse, [Adım 1](#document360-turn-off-existing-comments) bölümünde açıklandığı gibi kapatın.

Bu kılavuz bir FastComments hesabı gerektirir. [Buradan bir hesap oluşturabilirsiniz.](https://fastcomments.com/auth/tenant-signup?packageId=flex)