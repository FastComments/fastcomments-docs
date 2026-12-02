Kajabi web sitesi sayfaları ve açılış sayfaları (landing pages) özel bir Kod bloğunu (Custom Code) destekler. Kajabi, `<script>` etiketleri içine alındığında bu bloktaki JavaScript'i çalıştırır; FastComments kod parçacığı bunu içerir.

1. Kontrol Panelinden `Website` sekmesini açın ve sayfayı sayfa düzenleyicide açın. Açılış sayfaları `Website` > `Landing Pages` altında listelenir.
2. Yorumların görünmesini istediğiniz bölümü açın ve `Add block` düğmesine tıklayın.
3. `Custom Code` seçeneğini seçin.
4. Aşağıdaki kodu `Code` alanına yapıştırın.
5. Sayfayı kaydedin.

[code-example-start config = {}; title = 'Kajabi Sayfa Yorumları Kodu'; isFunctional = false; code-example-end]

Her sayfa, sayfa adresi tarafından tanımlanan kendi yorum dizisini alır.

Kod parçacığını sayfanın `Settings` sekmesindeki `Custom Code` alanına yapıştırmayın. Kajabi o alanda `<script>` etiketlerini kabul etmez.