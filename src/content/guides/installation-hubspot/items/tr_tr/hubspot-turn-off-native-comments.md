HubSpot blog yorumları, blog ayarlarında blog başına etkinleştirilir veya devre dışı bırakılır. FastComments eklemadan önce bunları kapatın, böylece gönderilerde iki yorum formu görünmesin.

1. HubSpot hesabınızda, üst gezinme çubuğundaki ayarlar simgesine tıklayın.
2. Sol kenar çubuğunda `Content` > `Blog` bölümüne gidin.
3. Hesapta birden fazla blog varsa, `Current view` açılır menüsünden blogu seçin.
4. `Comments` sekmesine tıklayın.
5. `Turn on commenting` anahtarını kapatın.
6. `Save` düğmesine tıklayın.

Blog ayarlarını düzenlemek, HubSpot'ta Website settings iznini gerektirir.

HubSpot blog gönderisi şablonları, yerel yorum modülünü bir `{% if group.allow_comments %}` bloğu içinde çıktılar, böylece blog için yorumlar kapatıldığında yerel yorum formu artık görüntülenmez.