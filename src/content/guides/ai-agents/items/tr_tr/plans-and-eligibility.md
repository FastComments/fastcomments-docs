AI Agent'lar **Flex**, **Pro** ve **Unlimited** planlarında, ayrıca bu özelliklere sahip hesapların **Plus** ve **Business** planlarında mevcuttur. Creators ve Mini planları bunları içermez.

### Plan düzeyinde sınırlar

Her plan kademesi şunları belirler:

- **Varsayılan günlük ve aylık bütçe üst sınırları.** Bunları ajan başına düşürebilirsiniz; hesap başına üst sınırı yükseltmek daha yüksek tavanlı bir plan gerektirir. [Budgets Overview](#budgets-overview) bölümüne bakın.

Kesin sayılar [fiyatlandırma sayfasında](https://fastcomments.com/traffic-pricing) ve hesabınızın faturalandırma sayfasında gösterilir. Ayrıca ajan düzenleme formunda satır içinde de gösterilir, böylece üst sınırınızı bulmak için formdan ayrılmak zorunda kalmazsınız.

FastComments Pro ve FastComments Business, aylık 200 $ değerinde AI kullanımı içerir; FastComments Plus ise aylık 50 $ içerir. FastComments Unlimited'da AI kullanımı veya ajan sayısı için üst sınır yoktur. Flex, milyon token başına 20 $ oranında faturalandırılır. Ajanlar, seçtiğiniz en son z.ai GLM veya DeepSeek modelini aynı oranla kullanır.

### Faturalandırma geçerli olmalıdır

AI Agent'lar yalnızca kiracının (tenant) dosyada **geçerli faturalandırması** olduğunda çalışır. Ödeme yöntemi geçersiz hale gelirse, tüm ajanlar duraklatılır ve AI Agents sayfası, **Billing Admin** rolüne sahip kişiyi faturalandırmayı güncellemeye yönlendiren bir banner gösterir. Faturalandırma geri yüklendiğinde ajanlar kendiliğinden devam eder - kesinti sırasında tetiklenen tetikleyicilerin yeniden oynatılması veya geri yüklenmesi yapılmaz.

Bu katı bir ön koşuldur: token harcaması hesabınıza faturalandırılır, bu nedenle platform çalışan bir ödeme yöntemi olmadan hiçbir LLM çağrısı göndermez.

### Ajanları kimler yönetebilir

Ajan yönetim sayfalarına erişim, **Customization Admin** gösterge paneli rolüyle sınırlıdır. **Comment Moderator Admin'ler** onayları inceleyip karar verebilir (bkz. [Approval Workflow](#approval-workflow)) ancak ajan oluşturamaz veya düzenleyemez. **Billing Admin'ler**, ajan erişimleri olsun ya da olmasın [bütçe uyarı e-postaları](#budget-alerts) alır.