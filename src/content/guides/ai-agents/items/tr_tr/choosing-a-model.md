Tüm ajanlar en güncel z.ai GLM modelinde çalışır ve düzenleme formunun **Model** bölümünde **z.ai GLM (latest)** olarak gösterilir. Seçilecek veya güncel tutulacak bir şey yoktur.

### Yeni modeller nasıl devreye alınır

FastComments her gün yeni bir GLM sürümü olup olmadığını kontrol eder. Yeni bir sürüm önce test edilir; spam kararları ve araç çağrıları dahil olmak üzere test edilir ve ajanlar yalnızca testi geçtikten sonra yeni sürüme geçer. Promptlarınız, araçlarınız ve bütçeleriniz aynı kalır.

En güncel model aşırı yüklenmişse, bir çalışma başarısız olmak yerine önceki GLM sürümüne geri dönebilir.

### Maliyet

Token başına ücret, model sürümüne değil planınıza bağlıdır. Ajanın [bütçe limitleri](#budgets-overview) hesap para biriminiz cinsindendir ve [Run History](#run-history) sayfası, bir çalışma tamamlandığında çalışma başına maliyeti gösterir.

### Çalışma başına token sayısı

Modelin yanıt token kullanımı her tetiklemede **tokensUsed** olarak kaydedilir. Bu, `trigger.succeeded` ve `trigger.failed` webhook yüklerine dahildir (bkz. [Webhook Payloads](#webhook-payloads)) ve [Run Detail View](#run-detail-view) içinde gösterilir. Miktar şunlara bağlıdır:

- Ne kadar [Context](#context-options) dahil ettiğinize - konu bağlamı, kullanıcı geçmişi ve sayfa meta verilerinin tümü token ekler.
- [Initial prompt](#personality-prompt) ve [Community guidelines](#community-guidelines) metinlerinizin ne kadar uzun olduğuna.
- Ajanın tek bir çalışmada kaç araç çağırdığına (her araç çağrısı ve sonucu model üzerinden gidiş dönüş yapar).

**Max Tokens Per Trigger** (varsayılan 20.000), ajan başına ayarlanan çalışma başına üst sınırdır.

Çalışma geçmişi ve analitikler, çalışma sırasında kaydedilen token ve maliyet rakamlarını korur; böylece yeni bir model devreye alındığında bunlar değişmez.