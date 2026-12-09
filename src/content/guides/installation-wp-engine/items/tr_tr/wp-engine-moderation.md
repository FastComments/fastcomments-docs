Yorumlar, WordPress yönetim panelindeki `Comments` ekranı yerine FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) sayfasında moderasyona tabi tutulur. WordPress yönetim panelindeki FastComments eklenti sayfası bu sayfaya bağlantı verir. Tam referans için [Moderasyon rehberine](/guide-moderation.html) bakın.

#### Ne Kadarının İnceleneceğini Seçme

İnceleme gereken yorum sayısı, [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) sayfasındaki onay ayarlarına bağlıdır:

- `Automatically Approve Comments`, spam olarak algılanmadıkları sürece yorumları yayınlandıkları anda gösterir. Bu ayar kapalıyken, her yorum bir moderatör tarafından onaylanana kadar gizlenir.
- `Only Auto Approve For Approved Users`, yalnızca bir yorumcunun ilk yorumunun onaylanmasını gerektirir. Yorumlarından biri onaylandıktan sonra, sonraki yorumları inceleme olmadan gösterilir.
- `Only Auto Approve Verified Comments`, yalnızca e-posta adreslerini doğrulamamış yorumcuların yorumlarının onaylanmasını gerektirir.
- `Automatically Un-Approve Flagged Comments`, bir yorum sizin belirlediğiniz sayıda okuyucu tarafından işaretlendikten sonra gizler; böylece okuyucular, bir moderatör yorumu görmeden önce onu kaldırabilir.

Bu ayarlar [How Approvals Work](/guide-moderation.html#moderation-approvals) ve [Flagging](/guide-moderation.html#flagging) bölümlerinde açıklanmıştır.

#### Kuyrukla Çalışma

- Toplu işlemler, seçili tüm yorumları onaylar, siler, spam olarak işaretler veya incelenmiş olarak işaretler. `Select All`, yalnızca geçerli sayfadaki yorumları değil, geçerli filtreyle eşleşen tüm yorumları kapsayacak şekilde genişletilebilir. Bkz. [Bulk Actions](/guide-moderation.html#bulk-actions).
- Bir yorumcu, yorumlarından herhangi birinden e-posta adresi veya IP adresi ile kalıcı olarak ya da shadow ban ile engellenebilir. Bkz. [Banning Users](/guide-moderation.html#banning-users).
- Moderasyon sayfasında [klavye kısayolları](/guide-moderation.html#keyboard-shortcuts), [filtreler](/guide-moderation.html#filters) ve [arama](/guide-moderation.html#search) bulunur.
- Küfürler, düzenleyebileceğiniz bir kelime kara listesi kullanılarak otomatik olarak maskelenir. Bkz. [Masking Profanity](/guide-moderation.html#profanity-mask).

Moderasyon işlemleri, sayfayı açık tutan ziyaretçilere anında uygulanır. Yorumlar önbelleğe alınmış HTML'in bir parçası olmadığından WP Engine önbelleğinin temizlenmesi gerekmez.

#### E-posta ile Moderasyon

Yöneticiler ve moderatörler günlük, haftalık veya aylık bir özet e-postası alabilir. Özet, inceleme gereken en son üç yorumu listeler. Her birinin, önce oturum açmadan onaylamak, spam olarak işaretlemek veya yanıtlamak üzere açmak için bağlantıları vardır. Sıklık, [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications) sayfasında ayarlanır. Bkz. [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Bu e-postalar FastComments tarafından gönderilir ve WordPress sitesinin e-posta yapılandırmasını kullanmaz.

#### Yazı Üzerinden Moderasyon

Oturum açmış bir moderatör, yazının kendisindeki yorum dizisindeki bir yorum üzerinde işlem yapabilir: sabitleme, düzenleme, silme, silme ve yorumcu engelleme, onaylama veya gizleme, spam ya da spam değil olarak işaretleme. Yorum alanının üstündeki menüdeki `Close Thread`, o yazıya yeni yorum yapılmasını durdurur. Bkz. [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

WordPress düzenleyicisinde `Allow comments` seçeneği kapatılmış bir yazı, mevcut yorumlarını salt okunur olarak gösterir.

#### İşin Paylaşılması

- Moderatörler, [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) sayfasında bir ad ve e-posta adresi ile eklenir. WP Engine sitesinde bir WordPress hesaplarına ihtiyaçları yoktur. Bkz. [Adding Moderators](/guide-moderation.html#moderators-adding).
- Eklentinin SSO seçeneği etkinleştirildiğinde, WordPress kullanıcıları yorum bileşenine WordPress hesaplarıyla oturum açar. WordPress yöneticilerinizi [Users & Administrators](https://fastcomments.com/auth/my-account/users) sayfasına ve moderatörlerinizi aynı e-posta adresleriyle Comment Moderators sayfasına ekleyin.
- Moderatörler sayfası, her moderatör için onaylanan, incelenen, silinen, düzenlenen ve spam olarak işaretlenen yorum sayısını ve engellenen kullanıcı sayısını gösterir. Bkz. [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups), bir moderatörün hangi yorumları göreceğini sınırlar.

#### Otomatik ve Yönetilen Moderasyon

[AI Agents](/guide-ai-agents.html), yeni bir yorum veya işaret eşiği gibi olaylara yanıt verir; spam işaretleyebilir, kullanıcıları engelleyebilir ve yanıtlar yazabilir. Her ajan, alacağı işlemleri gerçekleştirmeden kaydettiği deneme (dry run) modunda başlar.

[Human Moderation Services](/guide-moderation.html#human-moderation-services), kuyruğunuzun FastComments moderatörleri tarafından sizin kurallarınıza göre moderasyonudur.