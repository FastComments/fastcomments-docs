Document360, bilgi tabanı sitesinin hangi harici kaynakları yükleyebileceğini sınırlayan isteğe bağlı bir İçerik Güvenlik Politikası (CSP) ayarına sahiptir. Bu ayar etkinleştirilmişse, politikaya FastComments alan adlarını ekleyin. Etkinleştirilmemişse herhangi bir değişiklik gerekmez.

1. Bilgi tabanı portalında `Settings` > `Knowledge base site` > `Security` bölümüne gidin.
2. `Script source` alanına `https://cdn.fastcomments.com` adresini ekleyin.
3. `Frame source` alanına `https://fastcomments.com` adresini ekleyin.
4. `Save` düğmesine tıklayın.

Bir alandaki birden fazla alan adını virgülle ayırın.

AB bölgesindeki FastComments hesapları için `https://cdn-eu.fastcomments.com` ve `https://eu.fastcomments.com` adreslerini kullanın.

Widget görünmüyorsa, bir makale sayfasında tarayıcı geliştirici konsolunu açın ve `Content-Security-Policy` belirten mesajları kontrol edin.