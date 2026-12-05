AI Agent'lar **Flex** ve **Pro** planlarında mevcuttur. Creator planı bunları içermez.

### Plan düzeyinde sınırlar

Her plan kademesi şunları belirler:

- **Varsayılan günlük ve aylık bütçe üst sınırları.** Bunları ajan başına düşürebilirsiniz; hesap başına üst sınırı yükseltmek daha yüksek tavanlı bir plan gerektirir. [Bütçelere Genel Bakış](#budgets-overview) sayfasına bakın.

Kesin sayılar [fiyatlandırma sayfasında](https://fastcomments.com/traffic-pricing) ve hesabınızın faturalandırma sayfasında gösterilir. Ayrıca ajan düzenleme formunda satır içinde de gösterilir, böylece üst sınırınızı bulmak için formdan ayrılmak zorunda kalmazsınız.

FastComments Pro, aylık 200 $ değerinde AI kullanımı içerir. Flex, milyon token başına 20 $ oranında faturalandırılır. Ajanlar, seçtiğiniz en son z.ai GLM veya DeepSeek modelini aynı oranla kullanır.

### Faturalandırma geçerli olmalıdır

AI Agent'lar yalnızca kiracının dosyada **geçerli faturalandırması** olduğunda çalışır. Ödeme yöntemi geçersiz hale gelirse, tüm ajanlar duraklatılır ve AI Agents sayfası, **Billing Admin** rolüne sahip kişiyi faturalandırmayı güncellemeye yönlendiren bir banner gösterir. Faturalandırma geri yüklendiğinde ajanlar kendiliğinden devam eder - kesinti sırasında tetiklenen tetikleyicilerin yeniden oynatılması veya geri yüklenmesi yapılmaz.

Bu katı bir ön koşuldur: token harcaması hesabınıza faturalandırılır, bu nedenle platform çalışan bir ödeme yöntemi olmadan hiçbir LLM çağrısı göndermez.

### Ajanları kim yönetebilir

Ajan yönetim sayfaları **Customization Admin** panel rolüyle koruma altındadır. **Comment Moderator Admins** onayları inceleyebilir ve karar verebilir (bkz. [Onay İş Akışı](#approval-workflow)) ancak ajan oluşturamaz veya düzenleyemez. **Billing Admins**, ajan erişimleri olup olmadığından bağımsız olarak [bütçe uyarı e-postaları](#budget-alerts) alır.