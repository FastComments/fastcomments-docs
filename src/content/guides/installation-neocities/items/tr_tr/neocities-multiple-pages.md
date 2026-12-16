Aynı kod, yorum gerektiren her sayfaya değiştirilmeden yapıştırılabilir. Her sayfa, sayfanın adresi ile tanımlanan kendi yorum dizisine sahip olur.

Neocities, bir HTML dosyasını `.html` uzantısı olmadan sunar ve `/about.html` adresini `/about` adresine yönlendirir. Bu nedenle bir sayfanın tek bir adresi ve tek bir dizisi vardır.

Neocities'in sayfa şablonları yoktur, bu nedenle kod her HTML dosyasına ayrı ayrı eklenir. Statik site üreteci ile oluşturulup Neocities'e yüklenen bir site, kodu üreticinin layout dosyasına bir kez yerleştirebilir.

## Dosya Yeniden Adlandırıldığında Diziyi Koruma

Bir dosyayı yeniden adlandırmak veya taşımak, sayfanın adresini değiştirir. Sayfa daha sonra yeni ve boş bir dizi gösterir ve mevcut yorumlar eski adrese bağlı kalır.

Yorumların dosya adından bağımsız olarak bir sayfaya bağlı kalmasını sağlamak için sabit bir `urlId` belirleyin:

[inline-code-attrs-start title = 'Sabit urlId İçeren Neocities FastComments Kodu'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Her sayfada farklı bir `urlId` kullanın. Aynı `urlId` kullanan sayfalar aynı diziyi gösterir. Ayrıntılar için [Yorumların Sayfalara ve Makalelere Nasıl Bağlandığı](/guide-customizations-and-configuration.html#url-id) sayfasına bakın.