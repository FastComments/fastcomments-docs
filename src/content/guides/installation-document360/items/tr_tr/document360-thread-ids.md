Kod, yorum dizisini tanımlayan `urlId` değerini makalenin yolu olarak ayarlar. Örneğin, `https://docs.example.com/docs/set-up-billing` adresindeki makalenin `urlId` değeri `/docs/set-up-billing` olur. Sorgu parametreleri, URL hash'i ve alan adı bu değerin bir parçası değildir.

- Bir makalenin slug'ını değiştirmek yolunu değiştirir ve makale daha sonra yeni, boş bir yorum dizisi gösterir. Document360'taki bir yönlendirme kuralı yorumları taşımaz. Yalnızca başlığı değiştirmek slug'ı değiştirmez.
- Varsayılan dildeki bir makale, URL'sinde dil koduyla ve dil kodu olmadan kullanılabilir olabilir; örneğin `/docs/en/set-up-billing` ve `/docs/set-up-billing`. Kod, her iki URL'in de aynı yorum dizisini göstermesi için varsayılan dil kodunu yoldan kaldırır.
- Diğer dillerdeki çeviriler yolunda dil kodunu korur, böylece her çevirinin kendi yorum dizisi olur.

Yorumlar bırakıldıktan sonra `DEFAULT_LANGUAGE` değerini değiştirmek, bazı makalelerin `urlId` değerini değiştirir ve bu makaleler daha sonra farklı bir yorum dizisi gösterir.

Daha fazla bilgi için [urlId dokümantasyonuna](/guide-customizations-and-configuration.html#url-id) bakın.