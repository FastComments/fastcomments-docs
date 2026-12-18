FastComments, Canvas'ta LTI 1.3 Dynamic Registration'ı da destekler. Bir Developer Key oluşturup bir Client ID'yi elle kopyalamak yerine, Canvas sizin için FastComments'i kaydeder ve bir kayıt kodu bunu FastComments hesabınıza bağlar.

#### Kayıt Kodu Alın

1. <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">FastComments LTI 1.3 Yapılandırma sayfanıza</a> gidin.
2. **Platform** seçeneğini **Auto-detect** olarak bırakın ve **Generate URL** düğmesine tıklayın.
3. Görünen URL'yi saklayın. Kod, URL'nin son kısmıdır. Oluşturulduktan 30 dakika sonra geçerliliğini yitirir ve yalnızca bir kez çalışır.

#### FastComments'i Canvas'a Kaydedin

1. Canvas'a yönetici olarak giriş yapın ve **Admin** > hesabınız > **Apps** > **Manage** bölümüne gidin.
2. **Install a New App** düğmesine tıklayın, **Dynamic Registration** seçeneğini seçin ve şu **Dynamic Registration URL**'sini girin:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas, bir kayıt kodu isteyen bir FastComments ekranı açar. Önceki adımdaki URL'yi (veya yalnızca sonundaki kodu) yapıştırın ve **Connect** düğmesine tıklayın.
4. Uygulamayı Canvas'ta inceleyin ve kurulumu tamamlayın. FastComments, **Assignment View**, **Rich Content Editor** ve **Link Selection** (modül öğesi) yerleşimlerini ve **Public** gizlilik düzeyini talep eder; böylece öğrencilerin ve eğitmenlerin adları, e-postaları ve avatarları oturum açmada kullanılır.

Yeni yapılandırma, <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">FastComments Canvas LTI sayfanızda</a> görünür ve başlatmalar, bir Developer Key ile yapılan yapılandırmayla aynı şekilde çalışır. [Add to a Course](#canvas-lms-add-to-course) adımıyla devam edin.

Kod ekranı kodun bulunamadığını söylüyorsa, kodun süresi dolmuş veya daha önce kullanılmış demektir. Yeni bir URL oluşturun ve tekrar deneyin.