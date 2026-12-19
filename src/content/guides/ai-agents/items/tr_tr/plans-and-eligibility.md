AI Agent'lar **Flex** ve **Pro** planlarında, ayrıca bunlara sahip olan hesaplar için **Plus** ve **Business** planlarında mevcuttur. Creators ve Mini planları bunları içermez.

### Plan düzeyinde sınırlar

Her plan kademesi şunları belirler:

- **Varsayılan günlük ve aylık bütçe üst sınırları.** Bunları ajan başına düşürebilirsiniz; hesap başına üst sınırı yükseltmek daha yüksek tavana sahip bir plan gerektirir. [Bütçelere Genel Bakış](#budgets-overview) bölümüne bakın.

Kesin sayılar [fiyatlandırma sayfasında](https://fastcomments.com/traffic-pricing) ve hesabınızın faturalandırma sayfasında gösterilir. Ayrıca ajan düzenleme formunda satır içinde de gösterilir, böylece üst sınırınızı bulmak için formdan ayrılmak zorunda kalmazsınız.

FastComments Pro ve FastComments Business, aylık 200 $ değerinde AI kullanımı içerir; FastComments Plus ise aylık 50 $ içerir. Flex, milyon token başına 20 $ oranında faturalandırılır. Ajanlar, seçtiğiniz en son z.ai GLM veya DeepSeek modelini aynı oranla kullanır.

### Faturalandırma geçerli olmalıdır

AI Agent'lar yalnızca kiracıda **geçerli bir faturalandırma kaydı** olduğunda çalışır. Ödeme yöntemi geçersiz hale gelirse, tüm ajanlar duraklatılır ve AI Agents sayfası, **Billing Admin** rolüne sahip olan kişiyi faturalandırmayı güncellemeye yönlendiren bir banner gösterir. Faturalandırma geri yüklendiğinde ajanlar kendiliğinden devam eder - kesinti sırasında tetiklenen tetikleyicilerin yeniden oynatılması veya geri doldurulması yapılmaz.

Bu katı bir ön koşuldur: token harcaması hesabınıza faturalandırılır, bu nedenle platform çalışan bir ödeme yöntemi olmadan hiçbir LLM çağrısı göndermez.

### Ajanları kimler yönetebilir

Ajan yönetim sayfalarına erişim, **Customization Admin** panel rolüyle sınırlıdır. **Comment Moderator Admin'ler** onayları inceleyebilir ve karar verebilir (bkz. [Onay İş Akışı](#approval-workflow)) ancak ajan oluşturamaz veya düzenleyemez. **Billing Admin'ler**, ajan erişimleri olup olmadığına bakılmaksızın [bütçe uyarı e-postaları](#budget-alerts) alır.