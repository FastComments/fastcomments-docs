Aşağıdaki kodu gömme kodu kutusuna yapıştırın, ardından **İleri** ve **Ekle** seçeneklerine tıklayın.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Google Sites FastComments Kodu'; code-example-end]

Her sayfa için vurgulanan iki değeri değiştirin:

- `urlId`, yorum dizisini tanımlar. Her sayfada farklı bir değer kullanın, örneğin `'about-page'` veya `'contact-page'`. Aynı `urlId` değerini kullanan sayfalar aynı diziyi gösterir.
- `url`, sayfanın yayınlanmış adresidir. Örneğin bildirim e-postalarında sayfaya verilen bağlantılar için kullanılır.

Google Sites, gömme kodunu sitenizin sayfa adresinde değil, bir Google alan adından sunulan ayrı bir çerçevede çalıştırır. `urlId` olmadan, widget bu çerçevenin adresini kullanır; bu adres sayfa yüklemeleri arasında değiştiği için dizi tekrar bulunamaz. Her gömmeye `urlId` değerini ekleyin.