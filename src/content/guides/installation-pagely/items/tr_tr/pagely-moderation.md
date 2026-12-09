Yorumlar, WordPress yönetim panelindeki `Comments` ekranı yerine FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) sayfasında moderasyona tabi tutulur. WordPress yönetim panelindeki FastComments eklenti sayfası bu sayfaya bağlantı verir. Tam referans için [Moderasyon rehberine](/guide-moderation.html) bakın.

#### Ne Kadarının İnceleneceğini Seçme

İnceleme gerektiren yorum sayısı, [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) sayfasındaki onay ayarlarına bağlıdır:

- `Automatically Approve Comments`, spam olarak algılanmadıkları sürece yorumları yayınlandıkları anda gösterir. Bu ayar kapalıyken, her yorum bir moderatör onaylayana kadar gizlenir.
- `Only Auto Approve For Approved Users`, yalnızca bir yorumcunun ilk yorumunun onaylanmasını gerektirir. Yorumlarından biri onaylandıktan sonra, sonraki yorumları inceleme gerektirmeden gösterilir.
- `Only Auto Approve Verified Comments`, yalnızca e-posta adreslerini doğrulamamış yorumcuların yorumlarının onaylanmasını gerektirir.
- `Automatically Un-Approve Flagged Comments`, bir yorum belirttiğiniz sayıda okuyucu tarafından işaretlendiğinde gizler; böylece okuyucular, bir moderatör yorumu görmeden önce onu kaldırabilir.

Bu ayarlar [How Approvals Work](/guide-moderation.html#moderation-approvals) ve [Flagging](/guide-moderation.html#flagging) bölümlerinde açıklanmıştır.

#### Kuyrukla Çalışma

- Toplu işlemler, seçili tüm yorumları onaylar, siler, spam olarak işaretler veya incelendi olarak işaretler. `Select All`, yalnızca geçerli sayfadaki yorumları değil, geçerli filtreyle eşleşen tüm yorumları kapsayacak şekilde genişletilebilir. Bkz. [Bulk Actions](/guide-moderation.html#bulk-actions).
- Bir yorumcu, yorumlarından herhangi birinden e-posta adresi veya IP adresiyle kalıcı olarak ya da shadow ban ile engellenebilir. Bkz. [Banning Users](/guide-moderation.html#banning-users).
- Moderasyon sayfasında [klavye kısayolları](/guide-moderation.html#keyboard-shortcuts), [filtreler](/guide-moderation.html#filters) ve [arama](/guide-moderation.html#search) bulunur.
- Küfürler, düzenleyebileceğiniz bir kelime kara listesi kullanılarak otomatik olarak maskelenir. Bkz. [Masking Profanity](/guide-moderation.html#profanity-mask).

Moderasyon işlemleri, sayfayı açık tutan ziyaretçilere anında uygulanır. Yorumlar önbelleğe alınmış HTML'in bir parçası olmadığı için Pagely önbelleği temizlemesi gerekmez.

#### E-posta ile Moderasyon

Yöneticiler ve moderatörler günlük, haftalık veya aylık özet e-postaları alabilir. Özet, inceleme gerektiren en son üç yorumu listeler. Her birinin, önce oturum açmaya gerek kalmadan onaylamak, spam olarak işaretlemek veya yanıtlamak üzere açmak için bağlantıları vardır. Sıklık, [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications) sayfasından ayarlanır. Bkz. [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Bu e-postalar FastComments tarafından gönderilir ve WordPress sitesinin e-posta yapılandırmasını kullanmaz.

#### Yazı Üzerinden Moderasyon

Oturum açmış bir moderatör, yazının kendisindeki yorum dizisindeki bir yorum üzerinde işlem yapabilir: sabitleme, düzenleme, silme, silme ve yorumcuyu engelleme, onaylama veya gizleme, spam ya da spam değil olarak işaretleme. Yorum alanının üstündeki menüdeki `Close Thread`, o yazıya yeni yorum yapılmasını durdurur. Bkz. [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

WordPress editöründe `Allow comments` seçeneği kapatılmış bir yazı, mevcut yorumlarını salt okunur olarak gösterir.

#### İşin Paylaşılması

- Moderatörler, [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) sayfasında bir ad ve e-posta adresi ile eklenir. Pagely sitesinde bir WordPress hesabına ihtiyaçları yoktur. Bkz. [Adding Moderators](/guide-moderation.html#moderators-adding).
- Eklentinin SSO seçeneği etkinleştirildiğinde, WordPress kullanıcıları yorum bileşenine WordPress hesaplarıyla oturum açar. WordPress yöneticilerinizi [Users & Administrators](https://fastcomments.com/auth/my-account/users) sayfasına ve moderatörlerinizi Comment Moderators sayfasına aynı e-posta adresleriyle ekleyin.
- Moderatörler sayfası, her moderatör için onaylanan, incelenen, silinen, düzenlenen ve spam olarak işaretlenen yorum sayısını ve engellenen kullanıcı sayısını gösterir. Bkz. [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups), bir moderatörün hangi yorumları göreceğini sınırlar.

#### Otomatik ve Yönetilen Moderasyon

[AI Agents](/guide-ai-agents.html), yeni bir yorum veya işaretleme eşiği gibi olaylara yanıt verir; spam işaretleyebilir, kullanıcıları engelleyebilir ve yanıtlar yazabilir. Her ajan, gerçekten gerçekleştirmeden alacağı işlemleri kaydettiği deneme (dry run) modunda başlar.

[Human Moderation Services](/guide-moderation.html#human-moderation-services), kuyruğunuzun FastComments moderatörleri tarafından sizin kurallarınıza göre moderasyonudur.