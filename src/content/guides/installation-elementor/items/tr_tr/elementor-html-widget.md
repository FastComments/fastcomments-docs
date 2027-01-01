Elementor'un HTML widget'ı HTML, CSS ve JavaScript kabul eder ve ücretsiz Elementor eklentisine dahildir ([HTML widget](https://elementor.com/help/html-widget/)). FastComments eklentisi olmadan, bir açılış sayfası gibi tek bir sayfaya yorum eklemek için kullanın.

Varsayılan olarak, yalnızca yöneticiler HTML widget'ını kullanabilir. Bu, Elementor'un Rol Yöneticisi'nden değiştirilebilir.

1. Sayfayı Elementor düzenleyicisinde açın.
2. `HTML` widget'ını widget panelinden, yorumların görünmesini istediğiniz konuma sürükleyin.
3. Aşağıdaki kodu `HTML Code` alanına yapıştırın:

[code-example-start config = {}; title = 'FastComments Elementor Kodu'; code-example-end]

Sayfayı yayınlayın veya zaten yayınlanmışsa güncelleyin.

FastComments'e giriş yaptıysanız, yukarıdaki kod parçacığı kiracı kimliğinizi (tenant ID) içerir. Kod parçacığındaki kiracı kimliği `demo` ise, giriş yapın ve bu sayfayı yeniden yükleyin veya `demo` yerine [kiracı kimliğinizi](https://fastcomments.com/auth/my-account/get-acct-code) yazın.

#### Yorum Konuları

Kod parçacığı, yorum konusunu sayfa URL'sine göre tanımlar, böylece aynı kod birden fazla sayfaya yapıştırılabilir ve her sayfanın kendi konusu olur. URL değiştiğinde konuyu korumak için yapılandırmada bir [URL ID](/guide-customizations-and-configuration.html#url-id) ayarlayın ve her sayfada farklı bir değer kullanın.

#### Sayfa Başına Tek Yöntem Kullanın

HTML widget'ı WordPress yorum bölümünü kaldırmaz. Sayfa aynı zamanda WordPress yorum bölümünü de gösteriyorsa, sayfa ayarlarından `Allow Comments` seçeneğini kapatın.

Kod parçacığını, FastComments eklentisi aracılığıyla yorum gösteren yazılara eklemeyin. Eklenti konuları WordPress yazı kimliğine göre, kod parçacığı ise sayfa URL'sine göre tanımlar; bu nedenle ikisi farklı konular gösterirdi. Eklentinin zamanlanmış senkronizasyonu, kod parçacığı aracılığıyla gönderilen yorumları WordPress veritabanına kopyalamaz.