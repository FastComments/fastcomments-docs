Duda sitesinin üst bilgisine (header) veya alt bilgisine (footer) yerleştirilen bir HTML bileşeni, sitenin tüm sayfalarında görünür.

Siteyi Duda düzenleyicisinde açın. Yan panelde `Add` seçeneğine, ardından `Elements` seçeneğine tıklayın. `HTML` araması yapın ve HTML bileşenini site alt bilgisinin (footer) bir satırına veya sütununa sürükleyin.

Bileşene sağ tıklayın ve `Edit Content` seçeneğini seçin. Flex modunda veya Editor 2.0'da, içerik düzenleyicisini bileşenin yüzen menüsünden açın. Aşağıdaki kodu içerik düzenleyiciye yapıştırın:

[code-example-start config = {}; title = 'FastComments Duda Tüm Sayfalar Kodu'; code-example-end]

Siteyi yayınlayın. Her sayfanın kendi yorum dizisi olur, çünkü bileşen diziyi sayfa URL'sine göre tanımlar.

Bileşen, yorumların istenmediği sayfalarda da görünür, örneğin bir iletişim sayfası. Yorumları yalnızca seçili sayfalarda göstermek için bunun yerine [belirli sayfa](#duda-page-step-1) yöntemini kullanın.