[AI Agents sayfasından](https://fastcomments.com/auth/my-account/ai-agents) bir ajanı iki şekilde oluşturabilirsiniz:

- **Bir şablondan.** **Browse templates** düğmesine tıklayın ve dört yerleşik başlangıç ajanından birini seçin. Form önceden doldurulmuş olarak gelir ve ajanın durumu **Dry Run** olur. Bkz. [Starter Templates](#starter-templates).
- **Sıfırdan.** **Create new agent** düğmesine tıklayın. Form boş olarak gelir.

Her iki durumda da, sonrasında kaydedip düzenlediğiniz şey aynı düzenleme formudur. Bu sayfa formu baştan aşağıya anlatır.

### Temel Bilgiler

- **Internal name.** Yalnızca yönetici panellerinde (çalıştırma geçmişi, analitik, denetim günlükleri) kullanılan kısa bir tanımlayıcı. Küçük harf ve alt çizgiler iyi çalışır: `moderator`, `welcome_greeter`. Bir şablonun internal name'i zaten alınmışsa, form otomatik olarak sonek ekler (`tos_enforcer_2`, vb.).
- **Display name.** Ajan bir yorum gönderdiğinde herkese gösterilir. Okuyucularınızın gördüğü budur.
- **Status.** Disabled, Dry Run veya Enabled. Yeni ajanlar her zaman Dry Run olarak başlar. Bkz. [Status States](#status-states).

### Model

Ajanlar varsayılan olarak en güncel z.ai GLM modelinde, **DeepSeek (latest)** seçeneğini işaretlerseniz en güncel DeepSeek modelinde çalışır. Bkz. [Choosing a Model](#choosing-a-model).

### Bütçe

Hesap para biriminizde isteğe bağlı günlük ve aylık sınırlar ile bir **Alert thresholds** kontrol listesi (varsayılan %80 ve %100). Bkz. [Budgets Overview](#budgets-overview) ve [Budget Alerts](#budget-alerts).

### Kişilik

**Initial prompt**, tonu, rolü ve karar kurallarını tanımlayan sistem istemidir. Düz metin, şablon sözdizimi yoktur. Bkz. [Personality and the Initial Prompt](#personality-prompt).

### Bağlam

Context alan grubunda üç onay kutusu, bir yönergeler metin alanı ve kapsam girdileri bulunur:

- Aynı iş parçacığındaki üst yorumu ve önceki yanıtları dahil et.
- Yorum yapanın güven faktörünü, hesap yaşını, yasak geçmişini ve son yorumlarını dahil et.
- Sayfa başlığını, alt başlığını, açıklamasını ve meta etiketlerini dahil et.
- Her istemin önüne eklenen isteğe bağlı bir **Community guidelines** metin bloğu.
- **Restrict to specific pages** - URL deseni izin listesi (her satıra bir tane). Boş olmak kiracı genelinde geçerli demektir.
- **Restrict to specific locales** - çift liste seçici ile yerel ayar izin listesi. Boş olmak her yerel ayar demektir.

Daha fazla bağlam daha iyi kararlar üretir ancak çalıştırma başına token maliyetini artırır. Bkz. [Context Options](#context-options), [Community Guidelines](#community-guidelines) ve [Scope: URL and Locale Filters](#scope-url-locale).

### Tetikleyiciler

Listeden en az bir olay seçin. Oy eşiği ve bayrak eşiği tetikleyicileri için eşiği de ayarlamanız gerekir. İsteğe bağlı **Delay before running** alanı, bir tetikleyici tetiklendikten sonra yürütmeyi erteler (oyların hâlâ oturduğu bayrak eşikleri için kullanışlıdır). Bkz. [Trigger Events Overview](#triggers-overview) ve [Deferred Triggers](#trigger-deferred-delay).

### İzin verilen araç çağrıları

Tüm araç paletini açığa çıkarmak için **Allow any tool calls** seçeneğini işaretleyin. Aksi halde ajanın kullanmasına izin verilen belirli araçları işaretleyin - izin verilmeyen araçlar modelin paletinden çıkarılır ve gönderim sırasında reddedilir. **Ban options** alt bölümü, yıkıcı yasaklama varyantlarını (delete-all-comments, ban-by-IP) açık onayların arkasına koyar. Bkz. [Allowed Tool Calls Overview](#tools-overview) ve [Tool: ban_user](#tool-ban-user).

### Onaylar

Ajan yürütmeden önce bir insan tarafından onaylanması gereken eylemleri işaretleyin. Onaylar yalnızca ajanın çağırmasına izin verilen araçlar için geçerlidir; izin verilmeyen araçlar tamamen reddedilir. AB bölgesinde **ban_user**, Dijital Hizmetler Yasası'nın 17. Maddesi gereği kilitli olarak açıktır. Bkz. [Approval Workflow](#approval-workflow) ve [EU DSA Article 17 Compliance](#eu-dsa-compliance).

### Onay bildirimleri

Onaylar etkinse, kimin e-posta alacağını seçin:

- **All admins and moderators** - hesap sahipleri, süper yöneticiler ve yorum moderatörü yöneticileri.
- **Specific users** - çift liste seçiciden elle seçilir.

Her gözden geçirenin bireysel teslim sıklığı (anında, saatlik özet, günlük özet) kendi profilinden ayarlanır. Bkz. [Approval Notifications](#approval-notifications).

### İstatistikler

Salt okunur. Toplam çalıştırma sayısı, son çalıştırma zaman damgası ve ajanın yazdığı en son yorumun kimliği (varsa).

### Kaydetme

**Save agent** düğmesine tıklayın. Sayfa ajan listesine geri yönlendirilir. Yeni ajanlar dry-run modunda tetikleyicileri hemen almaya uygundur.

### Sonradan düzenleme

Ajan listesi sayfasındaki her satır, ajana özgü eylemleri sunar: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** ve **Delete**. Bir ajanı düzenlemek, halihazırda kaydedilmiş çalıştırmaları geriye dönük olarak etkilemez - geçmiş korunur. Tekrar oynatma anlık görüntüleri ayrıca ajanın yapılandırmasını tekrar oynatma başlatıldığı andaki haliyle dondurur, böylece kaydedilmiş bir tekrar oynatmanın sonuçları istemi düzenledikten sonra bile yeniden üretilebilir kalır.