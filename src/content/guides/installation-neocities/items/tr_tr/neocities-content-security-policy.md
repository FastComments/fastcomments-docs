Neocities her sayfayla birlikte bir `Content-Security-Policy` başlığı gönderir. Bu başlık, bir sayfanın hangi harici kaynakları yükleyebileceğini ve iletişim kurabileceğini sınırlar.

31 Ekim 2026'ya kadar, ücretsiz hesaplar için politika; betiklerin diğer web sitelerinden veri talep etmesini ve formların diğer web sitelerine gönderim yapmasını engelliyordu. Bunlardan birine dayanan yorum widget'ları ücretsiz hesaplarda çalışmıyordu.

Bu tarihten itibaren, ücretsiz hesaplar daha esnek bir politika kullanıyor:

[inline-code-attrs-start title = 'Ücretsiz Hesaplar için Neocities Content-Security-Policy'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

FastComments kodu, `cdn.fastcomments.com` adresinden bir betik yükler ve yorum bölümünü `fastcomments.com` tarafından sunulan bir iframe içinde görüntüler. Bu politika her ikisine de izin verir. Supporter planına gerek yoktur ve sitede herhangi bir değişiklik yapılması gerekmez.

Yorum bölümü görünmüyorsa, sayfada tarayıcı geliştirici konsolunu açın ve `Content-Security-Policy` bahseden mesajları kontrol edin.