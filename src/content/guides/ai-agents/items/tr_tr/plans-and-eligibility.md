AI Agent'lar **Flex** ve **Pro** planlarında mevcuttur. Creator planı bunları içermez.

### Plan düzeyinde limitler

Her plan kademesi şunları belirler:

- **Varsayılan günlük ve aylık bütçe üst limitleri.** Bunları ajan başına düşürebilirsiniz; hesap başına üst limiti yükseltmek için daha yüksek tavanlı bir plan gerekir. Bkz. [Bütçelere Genel Bakış](#budgets-overview).

Kesin sayılar [fiyatlandırma sayfasında](https://fastcomments.com/traffic-pricing) ve hesabınızın faturalandırma sayfasında gösterilir. Ayrıca ajan düzenleme formunda satır içinde de gösterilir, böylece üst limitinizi bulmak için formdan ayrılmak zorunda kalmazsınız.

FastComments Pro, aylık 200 $ değerinde AI kullanımı içerir. Flex, milyon token başına 20 $ oranında faturalandırılır. Agent'lar her zaman en son z.ai GLM modelini kullanır.

### Faturalandırma geçerli olmalıdır

AI Agent'lar yalnızca kiracının dosyada **geçerli faturalandırması** olduğunda çalışır. Ödeme yöntemi geçersiz hale gelirse, tüm agent'lar duraklatılır ve AI Agents sayfası, **Billing Admin** rolüne sahip kişiyi faturalandırmayı güncellemeye yönlendiren bir banner gösterir. Faturalandırma geri yüklendiğinde agent'lar kendiliğinden devam eder - kesinti sırasında tetiklenen tetikleyicilerin yeniden oynatılması veya geri yüklenmesi yapılmaz.

Bu katı bir ön koşuldur: token harcaması hesabınıza faturalandırılır, bu nedenle platform çalışan bir ödeme yöntemi olmadan hiçbir LLM çağrısı göndermez.

### Agent'ları kimler yönetebilir

Agent yönetici sayfalarına **Customization Admin** panosu rolü ile erişilebilir. **Comment Moderator Admin'ler** onayları inceleyebilir ve karar verebilir (bkz. [Onay İş Akışı](#approval-workflow)) ancak agent oluşturamaz veya düzenleyemez. **Billing Admin'ler**, agent erişimleri olup olmadığından bağımsız olarak [bütçe uyarı e-postaları](#budget-alerts) alır.