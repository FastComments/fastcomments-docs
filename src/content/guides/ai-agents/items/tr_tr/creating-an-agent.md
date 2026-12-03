[AI Agents sayfasından](https://fastcomments.com/auth/my-account/ai-agents) bir ajanı iki şekilde oluşturabilirsiniz:

- **Bir şablondan.** **Browse templates** düğmesine tıklayın ve dört yerleşik başlangıç ajanından birini seçin. Form önceden doldurulmuş olarak gelir ve ajanın durumu **Dry Run** olur. Bkz. [Starter Templates](#starter-templates).
- **Sıfırdan.** **Create new agent** düğmesine tıklayın. Form boş olarak gelir.

Her iki durumda da, sonrasında kaydedip düzenlediğiniz şey aynı düzenleme formudur. Bu sayfa formu baştan sona anlatır.

### Temel Bilgiler

- **Internal name.** Yalnızca yönetici panolarında (çalıştırma geçmişi, analitik, denetim günlükleri) kullanılan kısa bir tanımlayıcı. Alt çizgili küçük harf iyi çalışır: `moderator`, `welcome_greeter`. Bir şablonun internal name'i zaten alınmışsa, form otomatik olarak sonek ekler (`tos_enforcer_2`, vb.).
- **Display name.** Ajan bir yorum gönderdiğinde herkese açık olarak gösterilir. Okuyucularınızın gördüğü budur.
- **Status.** Disabled, Dry Run veya Enabled. Yeni ajanlar her zaman varsayılan olarak Dry Run olur. Bkz. [Status States](#status-states).

### Model

Ajanlar her zaman en güncel z.ai GLM modelinde çalışır. Bkz. [Choosing a Model](#choosing-a-model).

### Bütçe

Hesap para biriminizde isteğe bağlı günlük ve aylık sınırlar, ayrıca bir **Alert thresholds** kontrol listesi (varsayılan %80 ve %100). Bkz. [Budgets Overview](#budgets-overview) ve [Budget Alerts](#budget-alerts).

### Kişilik

**Initial prompt**, tonu, rolü ve karar kurallarını tanımlayan sistem istemidir. Düz metin, şablon sözdizimi yoktur. Bkz. [Personality and the Initial Prompt](#personality-prompt).

### Bağlam

Context alan kümesinde üç onay kutusu, bir yönergeler metin alanı ve kapsam girdileri bulunur:

- Aynı iş parçacığındaki üst yorumu ve önceki yanıtları dahil et.
- Yorum yapan kişinin güven faktörünü, hesap yaşını, yasak geçmişini ve son yorumlarını dahil et.
- Sayfa başlığını, alt başlığını, açıklamasını ve meta etiketlerini dahil et.
- Her istemin başına eklenen isteğe bağlı bir **Community guidelines** metin bloğu.
- **Restrict to specific pages** - URL desenine dayalı izin listesi (her satıra bir tane). Boş olması tüm kiracı (tenant) anlamına gelir.
- **Restrict to specific locales** - çift liste seçici aracılığıyla yerel ayar izin listesi. Boş olması her yerel ayar anlamına gelir.

Daha fazla bağlam daha iyi kararlar üretir ancak çalıştırma başına token maliyetini artırır. Bkz. [Context Options](#context-options), [Community Guidelines](#community-guidelines) ve [Scope: URL and Locale Filters](#scope-url-locale).

### Tetikleyiciler

Listeden en az bir olay seçin. Oy eşiği ve bayrak eşiği tetikleyicileri için eşiği de ayarlamanız gerekir. İsteğe bağlı **Delay before running** alanı, bir tetikleyici ateşlendikten sonra yürütmeyi erteler (oyların hâlâ oturduğu bayrak eşikleri için kullanışlıdır). Bkz. [Trigger Events Overview](#triggers-overview) ve [Deferred Triggers](#trigger-deferred-delay).

### İzin verilen araç çağrıları

Tüm araç paletini açığa çıkarmak için **Allow any tool calls** seçeneğini işaretleyin. Aksi takdirde, ajanın kullanmasına izin verilen belirli araçları işaretleyin - izin verilmeyen araçlar modelin paletinden çıkarılır ve gönderim sırasında reddedilir. **Ban options** alt bölümü, yıkıcı yasaklama varyantlarını (delete-all-comments, ban-by-IP) açık onayların arkasına koyar. Bkz. [Allowed Tool Calls Overview](#tools-overview) ve [Tool: ban_user](#tool-ban-user).

### Onaylar

Ajan yürütmeden önce bir insan tarafından onaylanması gereken eylemleri işaretleyin. Onaylar yalnızca ajanın çağırmasına izin verilen araçlar için geçerlidir; izin verilmeyen araçlar tamamen reddedilir. AB bölgesinde, **ban_user**, Dijital Hizmetler Yasası'nın 17. Maddesi gereği kilitli olarak açıktır. Bkz. [Approval Workflow](#approval-workflow) ve [EU DSA Article 17 Compliance](#eu-dsa-compliance).

### Onay bildirimleri

Onaylar etkinse, kime e-posta gönderileceğini seçin:

- **All admins and moderators** - hesap sahipleri, süper yöneticiler ve yorum moderatörü yöneticileri.
- **Specific users** - çift liste seçiciden elle seçilir.

Her inceleyicinin bireysel teslim sıklığı (anında, saatlik özet, günlük özet) kendi profilinden ayarlanır. Bkz. [Approval Notifications](#approval-notifications).

### İstatistikler

Salt okunur. Toplam çalıştırma sayısı, son çalıştırma zaman damgası ve ajanın yazdığı en son yorumun kimliği (varsa).

### Kaydetme

**Save agent** düğmesine tıklayın. Sayfa ajan listesine geri yönlendirir. Yeni ajanlar, dry-run modunda tetikleyicileri almaya hemen uygundur.

### Sonradan düzenleme

Ajan listesi sayfasındaki her satır, ajana özgü eylemleri sunar: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** ve **Delete**. Bir ajanı düzenlemek, halihazırda kaydedilmiş çalıştırmaları geriye dönük olarak etkilemez - geçmiş korunur. Replay anlık görüntüleri ayrıca ajanın yapılandırmasını, replay başlatıldığı andaki haliyle dondurur; böylece kaydedilmiş bir replay'in sonuçları, istemi düzenledikten sonra bile yeniden üretilebilir kalır.