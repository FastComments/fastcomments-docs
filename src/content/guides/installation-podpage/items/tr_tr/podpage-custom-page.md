1. Podpage panelinde `Pages` bölümüne gidin ve yorumların görünmesi gereken özel sayfayı açın. Yeni bir sayfa oluşturmak için `Pages` > `Add Custom Page` yolunu izleyin ve bir `Page Title` girin.
2. Sayfa içerik düzenleyicide, HTML kaynak görünümüne geçmek için `<>` düğmesine tıklayın.
3. Yorumların görünmesini istediğiniz yere, örneğin sayfanın son paragrafından sonra, aşağıdaki kodu yapıştırın:

[code-example-start config = {}; title = 'FastComments Podpage Kodu'; code-example-end]

4. `Save` düğmesine tıklayın.
5. Yorum bileşeninin göründüğünü doğrulamak için sayfayı web sitenizde görüntüleyin.

FastComments'e giriş yaptıysanız, yukarıdaki kod parçacığı kiracı kimliğinizi (tenant ID) içerir. Kod parçacığındaki kiracı kimliği `demo` ise, giriş yapın ve bu sayfayı yeniden yükleyin veya `demo` yerine kendi kiracı kimliğinizi yazın.

Sayfa düzenleyicide `Draft Mode` açıksa, mevcut bir sayfada yapılan değişiklikler taslağa kaydedilir. Ziyaretçilere görünür hale getirmek için `Publish` düğmesine tıklayın.

Kod parçacığı hem bileşenin işlendiği öğeyi hem de onu yükleyen betiği içerir. Sayfanın `Custom Javascript Code` alanına veya `Design` > `Advanced Design` altındaki site genelindeki `Custom Code` paneline herhangi bir şey eklenmesi gerekmez.