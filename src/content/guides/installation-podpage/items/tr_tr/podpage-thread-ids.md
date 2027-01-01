Her sayfanın kendi yorum dizisi vardır. Varsayılan olarak, widget diziyi sayfa URL'sine göre tanımlar, böylece aynı kod birden fazla özel sayfaya yapıştırılabilir.

Sayfanın slug'ını değiştirmek veya siteye özel bir alan adı bağlamak, sayfa URL'sini değiştirir. Sayfa daha sonra yeni, boş bir dizi gösterir. URL değiştiğinde aynı diziyi korumak için `urlId` değerini sabit bir değere ayarlayın:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'Sabit Dizi Kimliğine Sahip FastComments Podpage Kodu'; code-example-end]

Her sayfada farklı bir `urlId` değeri kullanın. Aynı değere sahip sayfalar aynı yorumları gösterir. Değeri, sayfa yorumları almadan önce ayarlayın, çünkü sayfa URL'si altında bırakılan yorumlar yeni bir `urlId` altında görünmez.

Daha fazla bilgi için [urlId dokümantasyonuna](/guide-customizations-and-configuration.html#url-id) bakın.