Abra a aba `Code` na barra de ferramentas do projeto para visualizar os arquivos do projeto. As `dependencies` no `package.json` devem listar `fastcomments-react` e `lodash`.

O arquivo do componente deve ser equivalente ao seguinte código:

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

O valor de `tenantId` deve ser o seu próprio ID de tenant. Com `demo`, o widget carrega a conta de demonstração pública do FastComments.

Se sua conta do FastComments estiver na região da UE, adicione `region="eu"` ao `CommentWidget`.

#### Renderização no Servidor

Aplicativos Lovable criados a partir de 13 de maio de 2026 usam TanStack Start, que renderiza as páginas no servidor. Em workspaces Enterprise, a data é 22 de junho de 2026. Aplicativos mais antigos usam React e Vite e renderizam as páginas no navegador. Para ver qual deles um projeto usa, abra o `package.json` na aba `Code`. Aplicativos mais recentes listam `@tanstack/react-start`.

O widget de comentários é executado no navegador. O componente importa `fastcomments-react` após ser montado, então o pacote não é carregado enquanto o servidor renderiza a página. O mesmo componente funciona em ambos os tipos de aplicativo.

#### Corrigindo o Componente

Se o componente gerado for diferente, por exemplo porque ele importa `fastcomments-react` no topo do arquivo, cole o código acima no chat do projeto e peça ao Lovable para usá-lo em `src/components/Comments.tsx`.

O arquivo também pode ser editado diretamente:

- Na aba `Code`, em um plano pago. Clique no arquivo, faça a alteração e clique em `Save`. No plano Free, o editor de código é somente leitura.
- Em um repositório GitHub conectado. O Lovable sincroniza as alterações enviadas para o branch ativo de volta ao projeto. Conexões com github.com estão disponíveis em todos os planos do Lovable.