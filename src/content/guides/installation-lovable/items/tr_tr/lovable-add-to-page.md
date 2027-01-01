Kaydı gösteren sayfa, bileşeni içe aktarmalı ve ona kaydın değerlerini iletmelidir. Bu örnekte, sayfa bir blog yazısını `post` adlı bir değişkene yüklemiştir:

[inline-code-attrs-start title = 'Bir Blog Yazısı Sayfasındaki Yorumlar'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

Değişken adı, alan adları ve yol projenize bağlıdır. Proje `@` içe aktarma takma adını tanımlamıyorsa, bileşene göreli bir yol kullanın.

#### Değerler

- `urlId` yorum dizisini tanımlar. Kaydın veritabanı kimliği gibi değişmeyen bir değer kullanın. Bunun yerine slug kullanılırsa, slug'ı değiştirmek yeni bir dizi başlatır. Bkz. [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` bildirim e-postalarında ve moderasyon bağlantılarında kullanılır. E-postalardaki bağlantıların Lovable önizlemesine işaret etmemesi için yayınlanmış uygulamanın adresini kullanın.
- `pageTitle`, moderasyon araçlarında kullanılmak üzere diziyle birlikte saklanır.

Bir kayıt göstermeyen bir sayfada, `urlId` için `urlId="about"` gibi sabit bir değer kullanın. Kendi dizisine sahip olması gereken her sayfa farklı bir değere ihtiyaç duyar.

Bir ziyaretçi tam sayfa yüklemesi olmadan bir yazıdan diğerine geçtiğinde, `urlId` prop'u değişir ve widget yeni yazının dizisini yükler. Bunun için `fastcomments-react` 4.1.4 veya üzeri gerekir. Daha eski bir sürümü güncellemek için, proje sohbetinde Lovable'dan `fastcomments-react`'i en son sürüme güncellemesini isteyin.

Önizleme ve yayınlanmış uygulama aynı `urlId` değerlerini kullanır, böylece önizlemede gönderilen yorumlar yayınlanmış uygulamada da görünür.