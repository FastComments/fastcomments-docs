WordPress VIP'de eklentiler WordPress yönetim panelinden kurulamaz, güncellenemez veya silinemez. Eklentiler, uygulamanın wpcomvip GitHub deposundaki `/plugins` dizinine dosyaları commit edilerek eklenir ([Eklenti ekleme](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP her eklenti için ayrı bir pull request ister.

Her ortam, deponun bir dalından (branch) dağıtım yapar. Dal, VIP Dashboard'da seçili ortam için `Code > Repository Management` altında gösterilir. Aşağıdaki komutlarda `<repository>` yerine depo adını, `<non-production-branch>` yerine ise production olmayan bir ortama dağıtım yapan dalı yazın:

[inline-code-attrs-start title = 'FastComments Eklentisini Ekle'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

Arşiv, [wordpress.org](https://wordpress.org/plugins/fastcomments/) üzerindeki güncel sürümdür. `plugins/fastcomments` dizinine açılır ve eklentinin ana dosyası `plugins/fastcomments/fastcomments-wordpress-plugin.php` dosyasıdır.

`add/fastcomments` dalından, production olmayan dala karşı bir pull request açın. Birleştirilmesi, kodun o ortama dağıtılmasını sağlar. Testlerden sonra, `add/fastcomments` dalından production'a dağıtım yapan dala karşı ikinci bir pull request açın.

Bu adımlar, Default Deployment kullanan ortamlar için geçerlidir. Custom Deployment kullanan bir ortam, kodu başka bir depodan dağıtır. Bu durumda eklentiyi oradaki `/plugins` dizinine ekleyin.

#### Dosya Sistemi

WordPress VIP'deki uygulama konteynerleri salt okunurdur ve yerel dosya sistemine dosya yazan eklentiler değişiklik yapılmadan çalışmaz ([Eklenti uyumsuzlukları](https://docs.wpvip.com/plugins/incompatibilities/)). FastComments eklentisi dosya yazmaz. Ayarlarını WordPress options olarak ve senkronizasyon durumunu, sitenin tablo önekiyle birlikte `fastcomments_comment_ids` ve `fastcomments_event_ids` adlı iki veritabanı tablosunda saklar.

#### Giden İstekler

Eklenti ile FastComments arasındaki tüm iletişim, WordPress HTTP API üzerinden WordPress sunucusundan `fastcomments.com`'a (AB hesapları için `eu.fastcomments.com`) giden HTTPS istekleridir. FastComments siteye gelen bağlantılar açmaz.

Eklenti bu istekleri kurulum sırasında, senkronizasyon çalıştığında, bir yönetici eklentinin senkronizasyon ve SSO ayarlarını kullandığında ve SSO etkinleştirilmişken bir WordPress kullanıcısı oluşturulduğunda veya değiştirildiğinde gönderir. Bir yazı görüntülenirken FastComments'e istek göndermez. Yorumları ziyaretçinin tarayıcısı yükler.