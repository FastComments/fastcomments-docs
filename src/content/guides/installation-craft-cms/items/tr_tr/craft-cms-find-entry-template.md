Kanal ve yapı bölümleri, girdilerine `Entry URI Format` ayarı üzerinden URL'ler verir. Craft bir isteği bir girdiyle eşleştirdiğinde, bölümün belirlenmiş `Template` dosyasını işler ve bu şablona bir `entry` değişkeni sağlar.

1. Kontrol panelinde `Settings` → `Sections` bölümüne gidin.
2. Girdilerinin yorum almasını istediğiniz bölüme tıklayın, örneğin bir blog kanalı.
3. Bölümün `Template` ayarındaki yolu not edin. Şablon dosyası projenin `templates/` klasöründe bulunur.

Widget'ı bu şablona eklemek, yorumları o bölümdeki girdilerle sınırlar. Birden fazla bölümdeki girdilere yorum eklemek için, bir sonraki adımı her bölümün şablonunda tekrarlayın ya da widget'ı [Widget'ı Paylaşılan Bir Düzene Ekleme](#craft-cms-shared-layout) bölümünde açıklandığı gibi paylaşılan bir düzene ekleyin.