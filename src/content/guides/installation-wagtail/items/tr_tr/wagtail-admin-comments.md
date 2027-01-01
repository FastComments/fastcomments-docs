Wagtail, sayfa düzenleyicide bir yorum özelliği içerir. Editörler bunu bir sayfanın alanlarına not bırakmak ve yönetim panelinde birbirlerine cevap vermek için kullanır. Bu yorumlar site ziyaretçilerine gösterilmez ve FastComments ile ilişkili değildir. Her ikisi de aynı sitede kullanılabilir.

Yönetici yorumları varsayılan olarak etkindir. Bunlar bir Django ayarı ile kontrol edilir:

[inline-code-attrs-start title = 'Wagtail Yönetici Yorumlarını Kapat'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Bu ayarın FastComments widget'ı üzerinde hiçbir etkisi yoktur. FastComments yorumları, Wagtail yönetim panelinde değil, [FastComments hesabınızda](https://fastcomments.com/auth/my-account) moderasyon edilir.