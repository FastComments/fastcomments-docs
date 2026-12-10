FastComments ayrıca Canvas'ta LTI 1.3 Dynamic Registration'ı destekler. Bir Developer Key oluşturup Client ID'yi elle kopyalamak yerine, Canvas sizin için FastComments'i kaydeder ve bir kayıt kodu bunu FastComments hesabınıza bağlar.

#### Kayıt Kodu Alın

1. <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">FastComments LTI 1.3 Yapılandırma sayfanıza</a> gidin.
2. **Platform** seçeneğini **Auto-detect** olarak bırakın ve **Generate URL** düğmesine tıklayın.
3. Görünen URL'yi saklayın. Kod, URL'nin son kısmıdır. Oluşturulduktan 30 dakika sonra geçerliliğini yitirir ve yalnızca bir kez çalışır.

#### Canvas'ta FastComments'i Kaydedin

1. Canvas'a yönetici olarak giriş yapın ve **Admin** > hesabınız > **Apps** > **Manage** bölümüne gidin.
2. **Install a New App** düğmesine tıklayın, **Dynamic Registration** seçeneğini seçin ve şu **Dynamic Registration URL**'sini girin:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas, bir kayıt kodu isteyen bir FastComments ekranı açar. Önceki adımdaki URL'yi (veya yalnızca sonundaki kodu) yapıştırın ve **Connect** düğmesine tıklayın.
4. Uygulamayı Canvas'ta inceleyin ve kurulumu tamamlayın. FastComments, **Assignment View** ve **Rich Content Editor** yerleşimlerini ve **Public** gizlilik düzeyini talep eder; böylece öğrenci ve eğitmenlerin adları, e-postaları ve avatarları oturum açmak için kullanılır.

Yeni yapılandırma <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">FastComments Canvas LTI sayfanızda</a> görünür ve başlatmalar, Developer Key ile yapılan bir yapılandırmayla aynı şekilde çalışır. [Add to a Course](#canvas-lms-add-to-course) adımıyla devam edin.

Kod ekranı kodun bulunamadığını söylüyorsa, kodun süresi dolmuş veya daha önce kullanılmış demektir. Yeni bir URL oluşturun ve tekrar deneyin.