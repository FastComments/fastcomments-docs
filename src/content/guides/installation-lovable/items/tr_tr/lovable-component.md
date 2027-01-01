Proje dosyalarını görüntülemek için proje araç çubuğundaki `Code` sekmesini açın. `package.json` içindeki `dependencies`, `fastcomments-react` ve `lodash` öğelerini listelemelidir.

Bileşen dosyası aşağıdaki koda eşdeğer olmalıdır:

[inline-code-attrs-start title = 'src/components/Comments.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { lazy, Suspense, useEffect, useState } from 'react';

const CommentWidget = lazy(() =>
    import('fastcomments-react').then((module) => ({ default: module.FastCommentsCommentWidget }))
);

interface CommentsProps {
    urlId: string;
    url: string;
    pageTitle?: string;
}

export function Comments({ urlId, url, pageTitle }: CommentsProps) {
    const [isMounted, setIsMounted] = useState(false);

    useEffect(() => {
        setIsMounted(true);
    }, []);

    if (!isMounted) {
        return null;
    }

    return (
        <Suspense fallback={null}>
            <CommentWidget tenantId="demo" urlId={urlId} url={url} pageTitle={pageTitle} />
        </Suspense>
    );
}
[inline-code-end]

`tenantId` değeri kendi kiracı (tenant) kimliğiniz olmalıdır. `demo` değeriyle, widget herkese açık FastComments demo hesabını yükler.

FastComments hesabınız AB bölgesindeyse, `CommentWidget` öğesine `region="eu"` ekleyin.

#### Sunucu Tarafında Render Etme

13 Mayıs 2026 tarihinde veya sonrasında oluşturulan Lovable uygulamaları, sayfaları sunucuda render eden TanStack Start kullanır. Enterprise çalışma alanlarında bu tarih 22 Haziran 2026'dır. Daha eski uygulamalar React ve Vite kullanır ve sayfaları tarayıcıda render eder. Bir projenin hangisini kullandığını görmek için `Code` sekmesinde `package.json` dosyasını açın. Daha yeni uygulamalar `@tanstack/react-start` listeler.

Yorum widget'ı tarayıcıda çalışır. Bileşen, `fastcomments-react` paketini mount edildikten sonra içe aktarır, böylece paket sunucu sayfayı render ederken yüklenmez. Aynı bileşen her iki uygulama türünde de çalışır.

#### Bileşeni Düzeltme

Oluşturulan bileşen farklıysa, örneğin `fastcomments-react` paketini dosyanın en üstünde içe aktardığı için, yukarıdaki kodu proje sohbetine yapıştırın ve Lovable'dan bunu `src/components/Comments.tsx` için kullanmasını isteyin.

Dosya ayrıca doğrudan düzenlenebilir:

- Ücretli bir planda `Code` sekmesinde. Dosyaya tıklayın, değişikliği yapın ve `Save` düğmesine tıklayın. Free planında kod düzenleyici salt okunurdur.
- Bağlı bir GitHub deposunda. Lovable, aktif dal'a (branch) gönderilen (push) değişiklikleri projeye geri senkronize eder. github.com bağlantıları tüm Lovable planlarında mevcuttur.