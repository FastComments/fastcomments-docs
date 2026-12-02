Ders sayfası şablon düzenleyicide açıkken:

1. Sol kenar çubuğunda `Lesson Body` bölümünü seçin.
2. `Add Content` düğmesine tıklayın ve içerik türü olarak `Code` seçeneğini belirleyin.
3. Aşağıdaki kodu Code bloğuna yapıştırın.
4. `Save` düğmesine tıklayın.

[code-example-start config = {}; title = 'Kajabi Yorumlar Kodu'; isFunctional = false; code-example-end]

Kod parçacığında `tenantId: 'demo'` ifadesi varsa, FastComments'e giriş yapmamışsınız demektir. Giriş yapın ve kod parçacığını tekrar kopyalayın veya `demo` yerine kiracı (tenant) kimliğinizi yazın.

Kod, kursun her ders sayfasında görüntülenir. `urlId` ayarlanmadığında, widget geçerli sayfanın adresini konu (thread) tanımlayıcısı olarak kullanır, böylece her dersin ayrı bir yorum konusu olur.