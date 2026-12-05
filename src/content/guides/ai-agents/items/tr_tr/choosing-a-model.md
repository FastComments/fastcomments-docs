Düzenleme formunun **Model** bölümünden modeli seçin:

- **z.ai GLM (latest)**, varsayılan seçenek, en güncel z.ai GLM modelinde çalışır.
- **DeepSeek (latest)**, en güncel DeepSeek Flash modelinde çalışır. Genellikle daha hızlıdır ve moderasyon kararları yaptığımız testlerde GLM kadar iyi performans gösterdi.

İkisi de verileriniz üzerinde eğitim yapmayan DeepInfra tarafından barındırılır. Güncel tutmanız gereken bir şey yoktur.

### Yeni modeller nasıl devreye alınır

FastComments her gün yeni GLM ve DeepSeek sürümlerini kontrol eder. Yeni bir sürüm önce test edilir; spam kararları ve araç çağrıları dahil olmak üzere test edilir ve ajanlar ancak testi geçtikten sonra geçer. Promptlarınız, araçlarınız ve bütçeleriniz aynı kalır.

Model aşırı yüklenirse, bir çalışma başarısız olmak yerine başka bir modele geçebilir: GLM ajanları için önceki GLM sürümü, DeepSeek ajanları için ise en güncel GLM.

### Maliyet

Token başına ücret, model sürümüne değil planınıza bağlıdır. Ajanın [bütçe limitleri](#budgets-overview) hesap para biriminiz cinsindendir ve [Run History](#run-history) sayfası, bir çalışma tamamlandığında çalışma başına maliyeti gösterir.

### Çalışma başına token sayısı

Modelin yanıt token kullanımı her tetiklemede **tokensUsed** olarak kaydedilir. `trigger.succeeded` ve `trigger.failed` webhook yüklerine dahil edilir (bkz. [Webhook Payloads](#webhook-payloads)) ve [Run Detail View](#run-detail-view) içinde gösterilir. Miktar şunlara bağlıdır:

- Ne kadar [Context](#context-options) dahil ettiğinize - konu bağlamı, kullanıcı geçmişi ve sayfa meta verilerinin tümü token ekler.
- [Initial prompt](#personality-prompt) ve [Community guidelines](#community-guidelines) metinlerinizin ne kadar uzun olduğuna.
- Ajanın tek bir çalışmada kaç araç çağırdığına (her araç çağrısı ve sonucu model üzerinden gidiş-dönüş yapar).

**Max Tokens Per Trigger** (varsayılan 20.000), çalışma başına üst sınırdır ve ajan başına ayarlanır.

Çalışma geçmişi ve analitik, çalışma sırasında kaydedilen token ve maliyet değerlerini korur; böylece yeni bir model devreye alındığında bu değerler değişmez.