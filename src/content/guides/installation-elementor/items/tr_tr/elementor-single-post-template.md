Elementor'un Theme Builder'ında oluşturulan bir Single Post şablonu, uygulandığı yazılar için temanın şablonunun yerini alır. Temanın yorum bölümü bir Elementor şablonunun parçası değildir, bu nedenle şablonun Elementor'un Post Comments widget'ına ihtiyacı vardır. Theme Builder ve Post Comments widget'ı Elementor Pro gerektirir.

#### Post Comments Widget'ını Ekleme

1. WordPress yönetim panelinde `Elementor > Theme Builder` bölümüne gidin.
2. Single Post şablonunu seçin ve `Edit` düğmesine tıklayın. Bir şablon oluşturmak için `Single Post` yanındaki artı işaretine tıklayın.
3. `Post Comments` widget'ını widget panelinden, yorumların görünmesini istediğiniz konuma, örneğin `Post Content` widget'ının altına sürükleyin.
4. Widget'ın `Content` sekmesinde, `Skin` değerini `Theme Comments` ve `Source` değerini `Current Post` olarak bırakın.
5. `Publish` düğmesine tıklayın. Yeni bir şablon için, uygulandığı yazıları seçen bir görüntüleme koşulu ekleyin ve `Save & Close` düğmesine tıklayın.

`Theme Comments`, widget'ın sahip olduğu tek kaplamadır. WordPress yorum şablonunu çıktı olarak verir ve FastComments eklentisi bunu FastComments widget'ı ile değiştirir. `Source` değeri `Current Post` olarak ayarlandığında, her yazı kendi yorum dizisini gösterir. `Source` değeri `Custom` olarak ayarlandığında, şablonu kullanan her yazı seçtiğiniz tek bir yazının dizisini gösterir.

Sonucu kontrol etmek için yayınlanmış bir yazıyı açın. Bir şablona yalnızca bir Post Comments widget'ı ekleyin, çünkü eklenti sayfa başına bir yorum widget'ı görüntüler.

#### Şablon Uygulanmadıysa

Bir Single Post şablonu, yalnızca sayfa ayarlarında `Default Template` kullanan yazılara uygulanır. Canvas, Full Width veya başka bir şablona ayarlanmış yazılar, görüntüleme koşullarıyla eşleşseler bile bu şablonu kullanmaz ([Create a Single Post template](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).