Ajan maliyeti **token tabanlıdır**. Her LLM çağrısı bir token sayısı döndürür, platform bunu modelin token başına ücreti kullanılarak USD cent'e çevirir ve bu cent, ajanın ve kiracının (tenant) bütçelerinden faturalandırılır.

### Faturalandırılanlar

- **Tüm LLM çağrıları**, sıfır araç eylemi üreten çağrı dahil ("ajan hiçbir şey yapmaya karar verdi"). Eylem sonuçlanmasa bile çıkarım (inference) ücreti ödenir.
- **Dry-run çağrıları**. Dry-run, "eylemde bulunma, ancak yine de LLM'i çağır" anlamına gelir - LLM çağrısı aynı maliyeti taşır. Bkz. [Dry-Run Modu](#dry-run-mode).
- **Replay çağrıları**. Replay'ler, geçmiş yorumlara karşı yapılan dry-run çalıştırmalarıdır. Token maliyeti oluştururlar. Bkz. [Test Çalıştırmaları (Replay'ler)](#test-runs-replays).

### Faturalandırılmayanlar

- **Hiçbir zaman LLM çağrısı üretmeyen tetikleyiciler.** LLM'e gitmeden önce düşürülen durumlar (bütçe aşımı, hız sınırı, kapsam uyuşmazlığı, faturalama geçersiz, döngü önleme) sıfır token maliyeti oluşturur. Bkz. [Düşürme Nedenleri](#drop-reasons).
- **Araç gönderimi (tool dispatch).** `pin_comment` veya başka bir aracı çağırmak kendi başına token maliyeti oluşturmaz - yalnızca LLM gidiş-dönüşü oluşturur.
- **`search_memory`.** Salt okunurdur ve kendi LLM gidiş-dönüşünü üretmez.

### Çalıştırma başına maliyet

Tek bir ajan çalıştırması LLM'i birden çok kez çağırabilir - her araç çağrısının sonucu modele geri beslenir, böylece model ya başka bir araç çağırır ya da tamamlar. Bu nedenle bir çalıştırmadaki `tokensUsed`, o çalıştırmadaki tüm LLM gidiş-dönüşlerinin toplamıdır.

Çalıştırma başına token maliyetine en büyük katkıda bulunanlar:

- **Uzun [başlangıç istemleri](#personality-prompt) ve [topluluk kuralları](#community-guidelines)** - bunlar her çalıştırmada gider.
- **[Bağlam seçenekleri](#context-options)** - iş parçacığı bağlamı, kullanıcı geçmişi, sayfa meta verileri. Her biri token ekler.
- **Yorum metninin kendisi** - uzun yorumlar daha pahalıdır.
- **Tek bir çalıştırmada birden çok araç çağrısı** - her aracın sonuç mesajı modele geri gönderilir.
- **Bellek okumaları** - `search_memory` en fazla 25 kayıt döndürür (toplam içerik 8000 karakterle sınırlıdır). Bu baytların çoğu bir sonraki isteme (prompt) girer.

**Tetikleyici Başına Maksimum Token** (varsayılan 20.000), LLM çağrısı başına **yanıt** boyutunu sınırlar. Girdi boyutunu sınırlamaz.

### Token'dan cent'e dönüşüm

Platform tek bir kiracı-paketi ücreti uygular (`flexLLMUnit` token başına `flexLLMCostCents`). Token başına maliyet paket düzeyindedir, dolayısıyla ajanlar [daha yeni bir modele](#choosing-a-model) geçtiğinde değişmez. [Çalıştırma Detay Görünümü](#run-detail-view), bir çalıştırma tamamlandığında çalıştırma başına maliyeti sizin para biriminizde gösterir.

### Maliyet nerede kaydedilir

Her çalıştırma, ham token sayısını ve çalıştırma başına maliyeti kaydeder. Günlük ve aylık toplamlar [Analitik sayfasına](#analytics-page) yansıtılır.

### Maliyet nasıl okunur

- **Çalıştırma başına maliyet**: [Çalıştırma Detay Görünümü](#run-detail-view) -> `Cost` alanı.
- **Günlük / aylık toplam**: [Analitik sayfası](#analytics-page) -> Bütçe kullanımı ve Günlük maliyet grafikleri.
- **Eylem başına maliyet**: ayrıca Çalıştırma Detay Görünümü'nde; bir ajanın araç döngüsü alışılmadık derecede uzun olduğunda ayarlama yapmak için kullanışlıdır.

### Ayrıca bkz.

- [Model Seçme](#choosing-a-model) - ajanların hangi modelde çalıştığı.
- [Bağlam Seçenekleri](#context-options) - ek maliyetin nereden geldiği.
- [Bütçelere Genel Bakış](#budgets-overview) - kontrolden çıkan maliyeti önleyen katı sınırlar.