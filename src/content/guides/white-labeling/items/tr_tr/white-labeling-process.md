White Labeling kurulum süreci aşağıdaki gibidir:

1. Faturalandırmanın nasıl yapılacağını seçin.
   1. FastComments Plus veya Pro ile, belirli sayıda white label kiracıya (tenant) kadar sabit bir tutar ödersiniz.
   2. FastComments Flex ile, her kiracı ve o kiracının kullanımı için ödeme yaparsınız.
   3. Her iki durumda da her kiracının limitlerini siz belirlersiniz.
      1. Limitler kiracı bazında özelleştirilebilir. Ayrıca, sattığınız paketleri güncellerseniz, bunu mevcut müşterilere sağladığınız fiyatlandırmayı bozmadan yapabilirsiniz.
2. FastComments.com terminolojisiyle tanışın:
   1. `Tenant` bir "müşteri"dir.
   2. `TenantUser`, `Tenant` içinde bir dizi ayrıcalığa sahip bir yöneticidir.
   3. `TenantPackage`, bir `Tenant` için kullanılabilir limit ve fiyatlandırma setine sahip bir pakettir.
3. Kiracıları kaydetmek (on-board) için [API](/guide-api.html) ile entegre olun veya [script'leri](https://github.com/FastComments/fastcomments-code-examples/tree/master/white-labeling) kullanın.