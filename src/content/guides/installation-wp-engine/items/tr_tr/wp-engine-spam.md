FastComments kurulumu tamamlandıktan sonra, yorumlar artık WordPress'e gönderilmez. Widget, her yorumu ziyaretçinin tarayıcısından FastComments'e gönderir ve yorum, gösterilmeden önce orada spam kontrolünden geçirilir.

#### Yerel WordPress Yorum Uç Noktaları

Eklenti, WordPress'e yorum göndermenin iki yerel yolunu engeller. `wp-comments-post.php` adresine yapılan istekler ve WordPress REST API üzerinden oluşturulan yorumlar `403` yanıtıyla reddedilir. Bu uç noktalara doğrudan gönderi yapan botlar artık `wp_comments` tablosuna satır ekleyemez.

Akismet gibi yerel WordPress yorum formunu filtreleyen spam eklentileri, FastComments üzerinden gönderilen yorumları kontrol etmez. Spam filtreleme bunun yerine FastComments tarafından yapılır.

#### WordPress'ten İçe Aktarılan Yorumlar

Kurulum sırasında yapılan içe aktarma, her yorumun WordPress'teki durumunu korur:

- WordPress'te spam olarak işaretlenmiş yorumlar spam olarak içe aktarılır ve gizli kalır.
- Moderasyon bekleyen yorumlar onaylanmamış olarak içe aktarılır ve gizli kalır.
- Çöp kutusundaki yorumlar içe aktarılmaz.

#### Spam Algılama

Spam algılama varsayılan olarak etkindir ve bir yorum gönderildiğinde çalışır. Spam olarak algılanan bir yorum, bir moderatör onu `Not Spam` olarak işaretleyene kadar gizli kalır. Yöneticilerin ve moderatörlerin yorumları kontrol edilmez.

Algılayıcı moderasyondan öğrenir. Bir yorumu `Spam` olarak işaretlemek veya algılanan bir yorumu `Not Spam` olarak işaretlemek, onu eğitir. `Spam Filter` ayarı hangi algılayıcının kullanılacağını seçer:

- `Naïve Bayes (Shared)`: tüm FastComments hesapları tarafından eğitilen bir sınıflandırıcı.
- `Naïve Bayes (Isolated)`: yalnızca hesabınızdaki moderasyon eylemleri tarafından eğitilen bir sınıflandırıcı.
- `LLM`: büyük bir dil modeli. Bu seçenek, kullanılan token başına faturalandırıldığı Flex'te ve dahil olduğu Unlimited'da mevcuttur.

FastComments ayrıca, sitedeki her yorumcu için; ne kadar süredir yorum yaptıkları, kaç yorumları olduğu ve yorumlarının sabitlenip sabitlenmediği gibi faktörlere dayanan bir güven faktörü tutar. Spam filtresi, yüksek güven faktörüne sahip yorumcular için daha az katıdır.

Algılayıcılar ve güven faktörü [Spam Detection](/guide-moderation.html#spam-detection) bölümünde açıklanmıştır.

#### Yüksek Spam Hacmi İçin Ayarlar

Aşağıdaki ayarlar [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) sayfasındadır:

- `Block Spam`, spam gibi görünen bir yorumu reddeder ve yorumcudan değiştirmesini ister. Yorum kaydedilmez ve moderasyon kuyruğuna girmez.
- `How to Handle Repeat Comments`, tekrarlanan yorumlara izin vermeyi, engellemeyi veya spam olarak işaretleyip moderasyona almayı sağlar.
- `Only Auto Approve Verified Comments`, e-posta adresini doğrulamamış yorumcuların yorumlarını, bir moderatör onaylayana kadar gizler.
- `Automatically Remove Unverified Comments`, seçtiğiniz bir süre sonrasında hâlâ doğrulanmamış olan yorumları siler. Bir moderatörün onayladığı doğrulanmamış yorumlar korunur.
- `Automatically Send Profane Comments to Spam`, kelime kara listesiyle eşleşen yorumları, eşleşen kelimeleri maskelemek yerine gizler ve spam olarak işaretler.

#### Spam ve Sayfa Önbelleği

Yorumlar widget tarafından tarayıcıda yüklenir ve WP Engine'in önbelleğe aldığı HTML'in bir parçası değildir. Spam olarak işaretlenen veya kaldırılan bir yorum, önbellek temizlenmeden sayfadan kaybolur.