SSO veya tek oturum açma (single-sign-on), sizin veya kullanıcılarınızın başka bir hesap oluşturmak zorunda kalmadan FastComments'i kullanabilmesini sağlayan bir dizi kural bütünüdür.

Anonim yorumlamaya izin vermediğiniz varsayılırsa, FastComments ile yorum yapmak için bir hesap gereklidir. Bu kayıt sürecini çok kolaylaştırıyoruz - kullanıcı yorum yaparken sadece e-postasını bırakır.
Ancak, bazı sitelerin bundan kaçınmak istediği ek bir sürtünme olduğunu anlıyoruz.

Bu sürtünmeyi, tüm siteniz için yalnızca tek bir giriş akışı bulundurarak azaltabiliriz.

### Nasıl alırım?
Şu anda tüm hesap türleri SSO erişimine sahiptir. Ancak, maksimum SSO kullanıcı sayısı paketinize göre değişecektir. Diğer özelliklerde olduğu gibi, Pro, Plus ve Business planları ve üzeri doğrudan geliştirme desteği sağlar.

Seçenekleri karşılaştıralım ve ardından her birinin detaylarına girelim.

### Kullanıcı ve Yorum Geçişleri (Migration)

Disqus gibi SSO destekli bir platformdan geçiş yaparken, zaten kullanıcılarınız ve onların yorumları mevcut olacaktır.

Yorumlar, geçişinizin bir parçası olarak, API, Import UI'miz veya müşteri desteği aracılığıyla içe aktarılır. Geçiş yaptığınız platformu destekliyorsa Import UI tercih edilir; çünkü hata yönetimi, avatar ve medya çıkarma/yükleme ve bir toplu iş izleme sistemi içerir.

Kullanıcıların kendileri, yorum dizilerini ilk kez görüntülediklerinde otomatik olarak eklenir. Alternatif olarak, API üzerinden önceden eklenebilirler, ancak bunun pek çok avantajı yoktur.

Yorumlar içe aktarıldıysa ve SSO kullanıcıları API üzerinden manuel olarak eklenmediyse, yorumlar herhangi bir yorum dizisini görüntülediklerinde hesapları ilk oluşturulduğunda otomatik olarak kullanıcının hesabına taşınır. Daha sonra, başlangıçta yazdıkları yorumları yönetebilir, düzenleyebilir ve silebilirler.

Otomatik geçiş, e-posta veya kullanıcı adı üzerinden yapılır. Bazı platformlar, Disqus gibi, dışa aktarımda e-posta sağlamaz, bu durumda kullanıcı adına geri düşeriz.
- SSO payload'ında eşleşen bir kullanıcı adı ve bir e-posta ilettiğiniz sürece, bildirimlerin ve bahsetmelerin (mentions) çalışması için e-postayı bireysel yorum nesnelerine ekleriz.

Yorumlarınızı ve kullanıcılarınızı aynı anda içe aktarmak isteniyorsa, kullanıcılar API üzerinden içe aktarıldıktan sonra yorumların kullanıcıların ilgili hesaplarına taşınması için destek ekibiyle çalışın.

Özetlemek gerekirse, geçiş için izlenecek en kolay yol:

1. Yorumları içe aktarın.
   1. `Manage Data -> Imports` içindeki Import UI kullanılıyorsa avatarlar ve diğer medyalar otomatik olarak taşınır.
2. Secure veya Simple SSO'yu kurun.
3. Geçişin kullanıcı ilk kez giriş yaptığında kullanıcı başına otomatik olarak gerçekleşmesine izin verin.
   1. Bu, kullanıcı 50 binden az yoruma sahipse sayfa yükleme süresine genellikle bir saniyeden az ekler.

### WordPress Kullanıcıları
<a href="https://wordpress.org/plugins/fastcomments/" target="_blank">WordPress eklentimizi</a> kullanıyorsanız, yazılacak kod yok! Sadece eklentinin Admin sayfasına gidin, SSO Settings'e tıklayın ve ardından Enable'a tıklayın.

Bu sizi, API anahtarınızı oluşturacak, WordPress kurulumunuza gönderecek ve SSO'yu açacak tek tıklamalı bir sihirbaza götürür. Bunu sizin için tek bir düğme tıklamasında birleştirdik.

Eklentiyi ilk kez kuruyorsanız, SSO Settings düğmesini içeren yönetici sayfasını görebilmeniz için kurulum sürecini tamamlamanız gerekeceğini unutmayın.

#### WordPress SSO - Moderatörler

FastComments WordPress eklentisi ile yorum yaptıklarında moderatörlerinizin yanında "Moderator" rozetinin görünmesi için, şu anda aynı zamanda FastComments panelinde Moderatör olarak eklenmiş olmaları ve e-postalarının doğrulanmış olması gerektiğini unutmayın.

### Özel Entegrasyonlar

Özel entegrasyonlar için iki seçenek vardır.

### Seçenek Bir - Secure SSO

Secure SSO ile, FastComments yorum yapan, oy veren ve yorumları okuyan kullanıcının sitenizdeki gerçek bir kullanıcı olduğunu bilir.

Geçerli bir payload oluşturduğunuz sürece, kullanıcı her zaman kusursuz bir yorum deneyimine sahip olacaktır.

Secure SSO ile, SSO payload'ı **sunucu tarafında** HMAC kimlik doğrulaması kullanılarak oluşturulur ve ardından widget'a **istemciye** iletilir.

Secure SSO ile, kullanıcının hesabı FastComments kullanıcı tabanının geri kalanından **tamamen ayrıdır**. Bu, A Şirketi ve B Şirketi olmak üzere iki ortağımız varsa, her birinin "Bob" kullanıcı adına sahip bir SSO kullanıcısı olabileceği anlamına gelir.

#### Gereksinimler
- Backend geliştirme konusunda bazı temel bilgiler.
- Gizli API anahtarlarıyla çalışma konusunda bazı temel bilgiler.
- API geliştirme veya sunucu tarafı render konusunda bazı temel bilgiler.

#### Artıları
- Güvenli.
- Kusursuz yorum deneyimi.

#### Eksileri
- Backend geliştirme gerektirir.

#### Kullanıcı Verilerini Güncelleme

Secure SSO ile, sso kullanıcı payload'ını her ilettiğinizde, kullanıcının bilgilerini en son bilgilerle güncelleriz. Örneğin, kullanıcının kullanıcı adı `X` ise ve SSO payload'ında `Y` iletiyorsanız, kullanıcı adı `Y` olur.

Bu yaklaşımı kullanarak değerleri kaldırmak istiyorsanız, bunları `undefined` (değil) `null` olarak ayarlayın.

#### Secure SSO API

SSO kullanıcılarıyla etkileşim için bir API de sağlıyoruz. [dokümanlara](/guide-api.html#sso-user-structure) bakın.

Secure SSO kullanırken, kullanıcıların sayfa yüklemesinde arka planda otomatik olarak oluşturulduğunu unutmayın. Kullanıcılarınızı toplu olarak içe aktarmanız gerekmez.

### Seçenek İki - Simple SSO

Secure SSO'nun alternatifi, kullanıcı bilgilerini doğrudan yorumlama widget'ına iletmektir.

Simple SSO ile bir e-posta sağlamak gerekli değildir, ancak bu olmadan yorumları "Unverified" olarak görünür.

<sup>Not!</sup> 2022'nin başlarından itibaren Simple SSO ile kullanıcı adlarının tüm FastComments.com genelinde benzersiz olması gerekmemektedir.

İdeal olarak, Simple SSO yalnızca backend erişimi sağlamayan bir platformda geliştirme yaparken seçilmelidir.

#### Gereksinimler
- İstemci tarafı geliştirme konusunda bazı temel bilgiler.
- En azından kullanıcının e-postasını bilmek gerekir.

#### Artıları
- Basit.
- Tüm aktiviteler yine de doğrulanır.
- Kullanıcı asla kullanıcı adını veya e-postasını girmez.

#### Eksileri
- Secure SSO'dan daha az güvenlidir, çünkü istemci tarafındaki payload herhangi bir kullanıcı olacak şekilde oluşturulabilir.

#### Simple SSO API

Simple SSO akışı aracılığıyla otomatik olarak oluşturulan kullanıcılar `SSOUser` nesneleri olarak saklanır. `SSOUser` API'si üzerinden erişilebilir ve yönetilebilirler. [dokümanlara](/guide-api.html#sso-user-structure) bakın.