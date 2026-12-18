Bir eğitmen, FastComments'i LMS düzenleyicisi veya içerik seçicisi aracılığıyla eklediğinde (bir LTI Deep Linking yerleşimi), FastComments hangi yorumlama stilinin kullanılacağını sorar. Bunlar, Moodle, Open LMS, Chamilo ve Open edX eklentilerimizdeki üç stilin aynısıdır.

<div class="screenshot white-bg">
    <div class="title">Yorumlama Stili Seçici</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Comments, Collab Chat ve Collab Chat + Comments seçenekleriyle FastComments yorumlama stili seçici" />
</div>

#### Comments

Konulu bir tartışma. Kullanıcılar yorum gönderir, yanıt verir, oy kullanır ve bahsetme (mention) özelliğini kullanır. **Comments** varsayılan olarak seçilidir ve entegrasyonun önceki sürümleriyle aynı yorum dizisini ekler.

Seçiciden geçmeyen başlatmalar, örneğin Moodle'ın etkinlik seçicisinden eklenen bir FastComments etkinliği, her zaman bu stili kullanır.

#### Collab Chat

Bir okuma materyalinin sosyal anotasyonu içindir. Eğitmen okumaya bir başlık verir ve metnini yapıştırır. Başlıklar, listeler, bağlantılar, tablolar ve biçimlendirmeler korunur; `https` üzerinden yüklendiklerinde görseller de korunur.

Öğrenciler okumayı LMS içinde açar, herhangi bir bölümü vurgular ve tam yanında açılan bir sohbette o bölümü tartışır. Kurstaki herkes vurgulanan bölümleri görür ve her tartışmaya katılabilir. Öğrenciler, yorumlarda olduğu gibi LTI başlatması üzerinden oturum açar.

#### Collab Chat + Comments

Satır içi tartışmalı aynı okuma materyali, ayrıca altında okumanın bütününü tartışmak için konulu bir yorum bölümü.

#### Okumalar Hakkında Notlar

- **Her yerleşimin kendi tartışmaları vardır.** Başka bir kursa veya gelecek dönem kursuna kopyalanan bir okuma, orada yeni tartışmalarla başlar. Okumanın metni paylaşılır.
- **Değişiklikler için yeni bir okuma ekleyin.** Vurgular, okumanın tam metnine sabitlenir. Öğrenciler tartışmaya başladıktan sonra, revize edilmiş bir sürüm için yeni bir okuma ekleyin.
- **Yapıştırılan içerik temizlenir.** Betikler, stiller, gömülü çerçeveler ve düz belge biçimlendirmesi olmayan diğer her şey, okuma kaydedilirken kaldırılır. Okumalar temizleme sonrasında yaklaşık 500 KB'a kadar metin içerebilir.
- **Görseller orijinal sunucularından yüklenir.** Bir okumaya yapıştırılan görsel, LMS sayfa adresi gönderilmeden barındırıldığı yerden yüklenir; ancak o sunucu öğrencinin IP adresini görür.