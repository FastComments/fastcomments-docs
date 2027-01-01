Abre la pestaña `Code` en la barra de herramientas del proyecto para ver los archivos del proyecto. Las `dependencies` en `package.json` deben listar `fastcomments-react` y `lodash`.

El archivo del componente debe ser equivalente al siguiente código:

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

El valor de `tenantId` debe ser tu propio ID de tenant. Con `demo`, el widget carga la cuenta de demostración pública de FastComments.

Si tu cuenta de FastComments está en la región de la UE, añade `region="eu"` a `CommentWidget`.

#### Renderizado en el servidor

Las aplicaciones de Lovable creadas a partir del 13 de mayo de 2026 usan TanStack Start, que renderiza las páginas en el servidor. En los espacios de trabajo Enterprise, la fecha es el 22 de junio de 2026. Las aplicaciones más antiguas usan React y Vite y renderizan las páginas en el navegador. Para ver cuál usa un proyecto, abre `package.json` en la pestaña `Code`. Las aplicaciones más recientes listan `@tanstack/react-start`.

El widget de comentarios se ejecuta en el navegador. El componente importa `fastcomments-react` después de montarse, por lo que el paquete no se carga mientras el servidor renderiza la página. El mismo componente funciona en ambos tipos de aplicación.

#### Corregir el componente

Si el componente generado es diferente, por ejemplo porque importa `fastcomments-react` al principio del archivo, pega el código anterior en el chat del proyecto y pide a Lovable que lo use para `src/components/Comments.tsx`.

El archivo también se puede editar directamente:

- En la pestaña `Code`, en un plan de pago. Haz clic en el archivo, realiza el cambio y haz clic en `Save`. En el plan Free, el editor de código es de solo lectura.
- En un repositorio de GitHub conectado. Lovable sincroniza los cambios enviados a la rama activa de vuelta al proyecto. Las conexiones a github.com están disponibles en todos los planes de Lovable.