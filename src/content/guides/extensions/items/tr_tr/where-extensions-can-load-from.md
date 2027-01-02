Yorum widget'ı, bir uzantının betiği yalnızca hesabınızın izin verdiği bir kaynaktan geliyorsa o uzantıyı yükler. Aksi takdirde uzantı atlanır ve
widget'ın geri kalanı normal şekilde yüklenir.

Bir uzantı, `path` değeri aşağıdakilerden biriyse yüklenir:

- Hesabınız için yapılandırılmış bir alan adı üzerinde, <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a> sayfasında tanımlı.
- İzin verilen betiklerinize eklediğiniz bir betik.
- İzin verilen alan adlarınıza eklediğiniz bir alan adı üzerinde veya onun bir alt alan adında.
- Geliştirme için `localhost` üzerinde.

#### Betik ve Alan Adlarına İzin Verme

Uzantılarınızı kendi siteniz dışında bir yerde, örneğin bir CDN üzerinde barındırıyorsanız, o yeri
<a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a> sayfasına ekleyin. Bu sayfa
panel menüsünde yer almaz. Panelin üst kısmındaki arama kutusuna `extension` yazarak da bulabilirsiniz. Sayfayı açmak için hesap yöneticisi
olmanız gerekir.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='İzin verilen betiklerin ve izin verilen alan adlarının listelendiği, her birinde yeni bir tane ekleme alanı bulunan Extension Sources sayfası'; title='Extension Sources' app-screenshot-end]

İki liste vardır:

- **Allowed Scripts**, bir betiği tam `https` adresiyle tek tek eklemenize olanak tanır, örneğin `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  Sorgu dizesi yok sayılır, dolayısıyla önbellekleri aşmak için `path` değerine `?v=2` gibi bir şey eklemeye devam edebilirsiniz.
- **Allowed Domains**, bir alan adındaki ve alt alan adlarındaki tüm betiklere izin verir, örneğin `static.example.com`.

Her liste en fazla 100 kayıt içerebilir. Bunlar alan adı olarak faturalandırılmaz ve My Domains altında da yapılandırılmadıkları sürece
yorum widget'ı bunlar üzerinde kullanılamaz.

Değişikliklerin etkili olması bir dakikaya kadar sürebilir.

#### Herkese Açık CDN'ler

Uzantılar yorum widget'ındaki her şeyi okuyabilir ve değiştirebilir, bu nedenle yalnızca güvendiğiniz kaynaklara izin verin.

`cdn.jsdelivr.net`, `unpkg.com` ve `raw.githubusercontent.com` gibi herkese açık CDN'ler ve dosya barındırma hizmetleri alan adı olarak eklenemez, çünkü
oraya herkes betik yayınlayabilir. Bunun yerine betiğinizin adresini Allowed Scripts listesine ekleyin ve CDN destekliyorsa içinde bir sürüm belirtin.

#### API'yi Kullanma

Her iki liste de `Tenant` nesnesinin parçasıdır: `allowedExtensionScripts` ve `allowedExtensionDomains`. Bunları bir tenant
<a href="/guide-api.html#tenant-post">oluştururken</a> veya <a href="/guide-api.html#tenant-patch">güncellerken</a> ayarlayabilirsiniz.

#### Uzantım Yüklenmiyor

Şunları kontrol edin:

- `path` değeri `https://` ile başlıyor mu.
- `path` içindeki alan adı hesabınız için yapılandırılmış mı, ya da betik veya alan adı Extension Sources sayfasında listeleniyor mu.
- Widget yapılandırmasındaki `tenantId`, uzantıyı eklediğiniz hesap mı.
- Allowed Scripts içindeki adres, kullandığınız adresle aynı yola sahip mi; büyük ve küçük harfler dahil.