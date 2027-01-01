Özel JavaScript tüm projeye uygulanır; tüm çalışma alanlarını ve dilleri kapsar. Yalnızca bazı makalelerde yorumları göstermek için, [Adım 2](#document360-add-javascript) bölümündeki koddaki `shouldShowComments` fonksiyonunu değiştirin. Bu fonksiyon makalenin yolunu alır ve yorumları göstermek için `true`, gizlemek için `false` döndürür.

Bir makalenin slug'ı, URL'sinin son segmentidir. Örneğin, `docs.example.com/docs/set-up-billing` adresinin slug'ı `set-up-billing`'dir.

#### Makaleleri Hariç Tutma

[inline-code-attrs-start title = 'Seçili Makalelerde Yorumları Gizle'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Yalnızca Seçili Makaleleri Dahil Etme

[inline-code-attrs-start title = 'Yalnızca Seçili Makalelerde Yorumları Göster'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Yorumları Bir Çalışma Alanıyla Sınırlama

Birden fazla çalışma alanı olan bir projede, makale URL'si `docs.example.com/v1/docs/set-up-billing` örneğindeki gibi çalışma alanının slug'ını içerebilir. `/v1/` yerine çalışma alanınızın yol segmentini yazın:

[inline-code-attrs-start title = 'Tek Bir Çalışma Alanında Yorumları Göster'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

`Connections` > `Integrations` bölümündeki `Code inclusion/exclusion conditions` ayarları entegrasyonlar için geçerlidir. `JavaScript` sekmesindeki kod için geçerli değildir.