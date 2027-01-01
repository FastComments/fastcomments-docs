Bu kılavuz, FastComments canlı yorumlama widget'ını bir Wagtail sitesine ekler. Widget kodu, sayfa şablonlarının dahil ettiği bir Django şablonuna yerleştirilir, böylece her Wagtail sayfası kendi yorum dizisine sahip olur.

Wagtail ile birlikte gelen yorum özelliği, yönetim panelinde çalışan editörler içindir ve herkese açık siteye yorum eklemez. Bkz. [Wagtail Admin Comments](#wagtail-admin-comments).

Kurulum, projenin şablonlarına erişim gerektirir. İsteğe bağlı sayfa başına ayarı ayrıca sayfa modelinde bir değişiklik ve bir veritabanı geçişi (migration) gerektirir.

Bu kılavuz bir FastComments hesabı gerektirir. [Buradan bir hesap oluşturabilirsiniz.](https://fastcomments.com/auth/tenant-signup?packageId=flex)