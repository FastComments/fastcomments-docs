White Labeling kurulum süreci aşağıdaki gibidir:

1. Faturalandırmanın nasıl yapılacağını seçin.
   1. FastComments Pro, Plus veya Business ile, belirli sayıda white label kiracı (tenant) için sabit bir ücret ödersiniz. FastComments Unlimited ile, sınırsız sayıda kiracı için sabit bir ücret ödersiniz.
   2. FastComments Flex ile, her kiracı ve o kiracının kullanımı için ödeme yaparsınız.
   3. Her iki durumda da her kiracının limitlerini siz belirlersiniz.
      1. Limitler kiracı başına özelleştirilebilir. Ayrıca, sattığınız paketleri güncellerseniz, mevcut müşterilere sağladığınız fiyatlandırmayı bozmadan bunu yapabilirsiniz.
2. FastComments.com terminolojisiyle tanışın:
   1. `Tenant` bir "müşteri"dir.
   2. `TenantUser`, `Tenant` içinde bir dizi ayrıcalığa sahip bir yöneticidir.
   3. `TenantPackage`, bir `Tenant` için kullanılabilir limit ve fiyatlandırma setine sahip bir pakettir.
3. Kiracıları dahil etmek için [API](/guide-api.html) ile entegre olun veya [scriptleri](https://github.com/FastComments/fastcomments-code-examples/tree/master/white-labeling) kullanın.