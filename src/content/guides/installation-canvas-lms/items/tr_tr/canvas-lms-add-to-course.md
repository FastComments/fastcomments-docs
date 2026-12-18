#### Yorumların Derslerinizde Nasıl Göründüğü

LTI entegrasyonu etkinleştirildikten ve External App yüklendikten sonra, FastComments yapılandırdığınız yerleşimlere göre otomatik olarak çalışır:

#### Assignment View

**Assignment View** yerleşimi etkinse, yorumlar dersteki her ödevin altında otomatik olarak görünür. Öğrenciler ve eğitmenler bir ödevi görüntülediklerinde dişli yorum bölümünü görür. Ödev başına ek kurulum gerekmez.

Her ödev kendi ayrı yorum dizisini alır.

#### Rich Content Editor Button

**Editor Button** yerleşimi etkinse, eğitmenler Rich Content Editor kullanan herhangi bir içeriğe FastComments ekleyebilir:

1. Bir **Page**, **Quiz** veya **Announcement** düzenleyin.
2. Rich Content Editor araç çubuğunda **FastComments** düğmesine tıklayın.
3. Bir yorumlama stili seçin: **Comments**, **Collab Chat** veya **Collab Chat + Comments**. Collab Chat stilleri için okumaya bir başlık verin ve metnini yapıştırın. Bkz. [Commenting Styles](#canvas-lms-commenting-styles).
4. **Add** düğmesine tıklayın. FastComments içeriğe gömülür.
5. Sayfayı kaydedin.

Öğrenciler sayfayı görüntülediğinde, gömülü FastComments o sayfaya özgü bir diziyle yüklenir.

#### Modules

Eğitmenler FastComments'ı bir modül öğesi olarak da ekleyebilir; bu, Collab Chat okuması atamanın olağan yoludur:

1. Dersin **Modules** sayfasını açın.
2. Bir öğe eklemek için modül üzerindeki **+** düğmesine tıklayın ve **External Tool** seçeneğini seçin.
3. Listede **FastComments** düğmesine tıklayın.
4. Bir yorumlama stili seçin ve Collab Chat için okumaya bir başlık verip metnini yapıştırın. **Add** düğmesine tıklayın.
5. **Add Item** düğmesine tıklayın. Öğrencilerin görmesine hazır olduğunuzda öğeyi yayınlayın.

Canvas, modül öğesinin sayfa başlığını okumanın başlığından alır. Öğrenciler öğeyi açar ve okumayı, ona bağlı Collab Chat ile birlikte görür.

**FastComments, External Tool altında listelenmiyor mu?** Modül öğesi yerleşimi Aralık 2026'da eklendi. Canvas, bir aracın yerleşimlerini Developer Key kaydedildiğinde okur; bu tarihten önce oluşturulan anahtarlar yalnızca Assignment View ve Editor Button yerleşimlerini sunar. Bir Canvas yöneticisi, **Admin > Developer Keys** bölümünü açarak, FastComments anahtarını düzenleyerek ve yeniden kaydederek (böylece Canvas yapılandırmayı Configuration URL'nizden yeniden yükler) bunu ekleyebilir. FastComments bu tarihten önce Dynamic Registration ile yüklendiyse, yerleşimi eklemenize yardımcı olmamız için <a href="https://fastcomments.com/auth/my-account/help" target="_blank">bize ulaşın</a>. Bu arada, Editor Button zaten her yorumlama stilini sunmaktadır.

#### Otomatik SSO

Her yerleşimde öğrenciler Canvas hesapları aracılığıyla otomatik olarak oturum açar. Adlar, e-postalar ve avatarlar LTI launch üzerinden senkronize edilir; ayrı bir oturum açma gerekmez.

#### Genel Erişimi Kilitleyin (Önerilir)

Varsayılan olarak, FastComments yorum verileri herkese açık şekilde okunabilir. Bir dizinin URL'sini veya API uç noktasını tahmin edebilen herkes, Canvas dışında bile yorumlarını görüntüleyebilir. Ders tartışmaları için görüntülemeyi neredeyse kesinlikle yalnızca kayıtlı öğrencilerle sınırlamak istersiniz.

<a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget özelleştirme sayfanızı</a> açın ve **Require SSO To View Comments** etkinleştirilmiş bir kural oluşturun, ardından güvenlik düzeyini **Secure SSO** olarak ayarlayın; böylece diziler yalnızca imzalı LTI launch üzerinden yüklenebilir.

Kuralın tek bir alan adına veya sayfaya nasıl kapsamlandırılacağı dahil, tam rehber için bkz. [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments).