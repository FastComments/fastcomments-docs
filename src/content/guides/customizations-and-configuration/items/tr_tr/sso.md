SSO veya tek oturum açma (single-sign-on), sizin veya kullanıcılarınızın başka bir hesap oluşturmak zorunda kalmadan FastComments'i kullanabilmesini sağlayan bir dizi kuraldır.

Anonim yorumlamaya izin vermediğinizi varsayarsak, FastComments ile yorum yapmak için bir hesap gerekir. Bu kayıt sürecini çok kolaylaştırıyoruz - kullanıcı yorum yaparken sadece e-postasını bırakır.
Ancak, bazı sitelerin bundan bile kaçınmak istediği ek sürtünmeyi anlıyoruz.

Bu sürtünmeyi, tüm siteniz için yalnızca tek bir giriş akışına sahip olarak azaltabiliriz.

### Nasıl alırım?
Şu anda tüm hesap türleri SSO erişimine sahiptir. Ancak, maksimum SSO kullanıcı sayısı paketinize göre değişir. Diğer özelliklerde olduğu gibi, Plus ve Pro planları ve üzeri doğrudan geliştirme desteği sağlar.

Seçenekleri karşılaştıralım ve sonra her birinin detaylarına girelim.

### Kullanıcı ve Yorum Geçişleri (Migration)

Disqus gibi SSO'lu bir platformdan geçiş yaparken, zaten kullanıcılarınız ve yorumlarınız olacaktır.

Yorumlar, geçişinizin bir parçası olarak, API, Import UI veya müşteri desteği aracılığıyla içe aktarılır. Geçiş yaptığınız platformu destekliyorsa Import UI tercih edilir, çünkü hata yönetimi, avatar ve medya çıkarma/yükleme ve toplu iş izleme sistemi içerir.

Kullanıcıların kendileri, yorum dizilerini ilk kez görüntülerken otomatik olarak eklenir. Alternatif olarak, API aracılığıyla önceden eklenebilirler, ancak bunun pek çok avantajı yoktur.

Yorumlar içe aktarıldıysa ve SSO kullanıcıları API aracılığıyla manuel olarak eklenmediyse, yorumlar herhangi bir yorum dizisini görüntülediklerinde hesapları ilk oluşturulduğunda otomatik olarak kullanıcının hesabına taşınır. Daha sonra başlangıçta yazdıkları yorumları yönetebilir, düzenleyebilir ve silebilirler.

Otomatik geçiş, e-posta veya kullanıcı adı üzerinden yapılır. Bazı platformlar, Disqus gibi, dışa aktarımda e-posta sağlamaz, bu durumda kullanıcı adına geçeriz.
- Eşleşen bir kullanıcı adı ve SSO payload'ında bir e-posta ilettiğiniz sürece, bildirimlerin ve bahsetmelerin (mentions) çalışması için e-postayı bireysel yorum nesnelerine ekleriz.

Yorumlarınızı ve kullanıcılarınızı aynı anda içe aktarmak isteniyorsa, kullanıcılar API aracılığıyla içe aktarıldıktan sonra yorumların kullanıcıların ilgili hesaplarına taşınması için destek ekibiyle çalışın.

Yani geçiş için atılacak en kolay yolu özetlemek gerekirse:

1. Yorumları içe aktarın.
   1. `Manage Data -> Imports` içindeki Import UI kullanılıyorsa avatarlar ve diğer medyalar otomatik olarak taşınır.
2. Secure veya Simple SSO'yu kurun.
3. Geçişin kullanıcı ilk kez giriş yaptığında kullanıcı başına otomatik olarak gerçekleşmesine izin verin.
   1. Kullanıcının 50 binden az yorumu varsa bu genellikle sayfa yükleme süresine bir saniyeden az ekler.

### WordPress Kullanıcıları
<a href="https://wordpress.org/plugins/fastcomments/" target="_blank">WordPress eklentimizi</a> kullanıyorsanız yazılacak kod yok! Sadece eklentinin Admin sayfasına gidin, SSO Settings'e tıklayın ve ardından Enable'a tıklayın.

Bu sizi, API anahtarınızı oluşturacak, WordPress kurulumunuza gönderecek ve SSO'yu açacak tek tıklamalı bir sihirbaza götürür. Bunu sizin için tek bir düğme tıklamasında birleştirdik.

Eklentiyi ilk kez kuruyorsanız, SSO Settings düğmesini içeren admin sayfasını görebilmek için önce kurulum sürecini tamamlamanız gerekeceğini unutmayın.

#### WordPress SSO - Moderatörler

FastComments WordPress eklentisi ile yorum yaptıklarında moderatörlerinizin yanında "Moderator" rozetinin görünmesi için şu anda, aynı zamanda FastComments panelinde Moderatör olarak eklenmiş olmaları ve e-postalarının doğrulanmış olması gerektiğini unutmayın.

### Özel Entegrasyonlar

Özel entegrasyonlar için iki seçenek vardır.

### Seçenek Bir - Secure SSO

Secure SSO ile FastComments, yorum yapan, oy veren ve yorumları okuyan kullanıcının sitenizde gerçek bir kullanıcı olduğunu bilir.

Geçerli bir payload oluşturduğunuz sürece, kullanıcı her zaman kusursuz bir yorum deneyimine sahip olacaktır.

Secure SSO ile, SSO payload'ı **sunucu tarafında** HMAC kimlik doğrulaması kullanılarak oluşturulur ve ardından widget'a **istemciye** iletilir.

Secure SSO ile, kullanıcının hesabı FastComments kullanıcı tabanının geri kalanından **tamamen ayrıdır**. Bu, A Şirketi ve B Şirketi olmak üzere iki ortağımız varsa, her birinin "Bob" kullanıcı adına sahip bir SSO kullanıcısı olabileceği anlamına gelir.

#### Gereksinimler
- Backend geliştirme konusunda temel bilgi.
- Gizli API anahtarlarıyla çalışma konusunda temel bilgi.
- API geliştirme veya sunucu tarafı render konusunda temel bilgi.

#### Artıları
- Güvenli.
- Kusursuz yorum deneyimi.

#### Eksileri
- Backend geliştirme gerektirir.

#### Kullanıcı Verilerini Güncelleme

Secure SSO ile, her sso kullanıcı payload'ını ilettiğinizde, kullanıcılarını en son bilgilerle güncelleriz. Örneğin, kullanıcının kullanıcı adı `X` ise ve SSO payload'ında `Y` iletiyorsanız, kullanıcı adları `Y` olur.

Bu yaklaşımla değerleri kaldırmak istiyorsanız, bunları `undefined` (değil `null`) olarak ayarlayın.

#### Secure SSO API

SSO kullanıcılarıyla etkileşim için bir API de sağlıyoruz. [dokümanlara](/guide-api.html#sso-user-structure) bakın.

Secure SSO kullanırken kullanıcıların sayfa yüklemesinde arka planda otomatik olarak oluşturulduğunu unutmayın. Kullanıcılarınızı toplu olarak içe aktarmanız gerekmez.

### Seçenek İki - Simple SSO

Secure SSO'nun alternatifi, kullanıcı bilgilerini doğrudan yorumlama widget'ına iletmektir.

Simple SSO ile e-posta sağlamak gerekli değildir, ancak bu olmadan yorumları "Unverified" olarak görünür.

<sup>Not!</sup> 2022'nin başlarından itibaren Simple SSO ile kullanıcı adlarının tüm FastComments.com genelinde benzersiz olması gerekmez.

İdeal olarak, Simple SSO yalnızca backend erişimi sağlamayan bir platformda geliştirme yaparken seçilmelidir.

#### Gereksinimler
- İstemci tarafı geliştirme konusunda temel bilgi.
- En azından kullanıcının e-postasını bilmek gerekir.

#### Artıları
- Basit.
- Tüm etkinlikler yine de doğrulanır.
- Kullanıcı asla kullanıcı adını veya e-postasını girmez.

#### Eksileri
- Secure SSO'dan daha az güvenli, çünkü istemci tarafı payload'ı herhangi bir kullanıcı olacak şekilde oluşturulabilir.

#### Simple SSO API

Simple SSO akışı aracılığıyla otomatik oluşturulan kullanıcılar `SSOUser` nesneleri olarak saklanır. `SSOUser` API'si aracılığıyla erişilebilir ve yönetilebilirler. [dokümanlara](/guide-api.html#sso-user-structure) bakın.