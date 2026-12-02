itslearning uygulamaları bir dersin **Ekle** menüsünü genişletir ve bir uygulamayla oluşturulan kaynaklar bir plana eklenebilir.

#### Bir Plana FastComments Ekleme

1. Dersi açın ve planın başlığına tıklayın. Plan dersin ön sayfasında değilse, **Planlar** sekmesi altında bulun.
2. **Kaynaklar ve etkinlikler** bölümünde **Ekle**'ye tıklayın.
3. Size sunulan tüm kaynak türlerini listelemek için **Tümünü göster**'e tıklayın.
4. **FastComments**'i seçin.
5. Planın **Görünürlük** ayarında ve kaynağın ayarlarında **Öğrenciler için görünür** seçeneğini açın.

Bir plandan yerine dersin **Kaynaklar** sekmesinden eklenen kaynaklar bir plana eklenmez.

#### Yorum Dizisi Kimliği

Her FastComments kaynağının, LTI kaynak bağlantı kimliğine göre anahtarlanan kendi yorum dizisi vardır.
#### Genel Erişimi Kilitleme (Önerilir)

Varsayılan olarak, FastComments yorum verileri herkese açık şekilde okunabilir. Bir yorum dizisinin URL'sini veya API uç noktasını tahmin edebilen herkes, yorumları itslearning dışından bile görüntüleyebilir. Ders tartışmaları için görüntülemeyi, FastComments'i itslearning üzerinden başlatan kullanıcılarla sınırlayın.

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget özelleştirme sayfanızı</a> açın ve **Require SSO To View Comments** seçeneği etkinleştirilmiş bir kural oluşturun, ardından güvenlik düzeyini **Secure SSO** olarak ayarlayın, böylece yorum dizileri yalnızca imzalı LTI başlatma yoluyla yüklenebilir.

Kuralın tek bir alan adına veya sayfaya nasıl kapsamlandırılacağı dahil, tam adım adım rehber için [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) sayfasına bakın.