AI Agent'lar **Flex**, **Plus**, **Business** ve **Pro** planlarında mevcuttur. Mini ve Creators planları bunları içermez.

### Plan düzeyinde limitler

Her plan kademesi şunları belirler:

- **Varsayılan günlük ve aylık bütçe üst limitleri.** Bunları ajan başına düşürebilirsiniz; hesap başına üst limiti yükseltmek için daha yüksek tavanlı bir plan gerekir. Bkz. [Bütçelere Genel Bakış](#budgets-overview).

Kesin sayılar [fiyatlandırma sayfasında](https://fastcomments.com/traffic-pricing) ve hesabınızın faturalandırma sayfasında gösterilir. Ayrıca ajan düzenleme formunda satır içinde de gösterilir, böylece üst limitinizi bulmak için formdan ayrılmak zorunda kalmazsınız.

FastComments Plus, aylık 50 $ değerinde AI kullanımı içerir; FastComments Business ve FastComments Pro ise aylık 200 $ içerir. Flex, milyon token başına 20 $ oranında faturalandırılır. Ajanlar, seçtiğiniz en son z.ai GLM veya DeepSeek modelini aynı oranla kullanır.

### Faturalandırma geçerli olmalıdır

AI Agent'lar yalnızca kiracının (tenant) dosyada **geçerli faturalandırması** olduğunda çalışır. Ödeme yöntemi geçersiz hale gelirse, tüm ajanlar duraklatılır ve AI Agents sayfası, **Billing Admin** rolüne sahip kişiyi faturalandırmayı güncellemeye yönlendiren bir banner gösterir. Faturalandırma geri yüklendiğinde ajanlar kendiliğinden devam eder - kesinti sırasında tetiklenen tetikleyicilerin yeniden oynatılması veya geriye dönük doldurulması yapılmaz.

Bu katı bir ön koşuldur: token harcaması hesabınıza faturalandırılır, bu nedenle platform çalışan bir ödeme yöntemi olmadan hiçbir LLM çağrısı göndermez.

### Ajanları kimler yönetebilir

Ajan yönetim sayfalarına **Customization Admin** panel rolü ile erişilebilir. **Comment Moderator Admin'ler** onayları inceleyip karar verebilir (bkz. [Onay İş Akışı](#approval-workflow)) ancak ajan oluşturamaz veya düzenleyemez. **Billing Admin'ler**, ajan erişimleri olup olmadığından bağımsız olarak [bütçe uyarı e-postaları](#budget-alerts) alır.