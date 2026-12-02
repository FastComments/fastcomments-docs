O Visual Editor carrega a URL de preview do frontend, definida em Settings > Visual Editor, em um iframe. O Storyblok exige que o preview seja servido via HTTPS. O widget do FastComments roda nessa página como no site público, por isso está sujeito à mesma verificação de domínio.

Há duas maneiras de lidar com o widget no Visual Editor.

#### Mostrar o Widget no Visual Editor

Adicione o domínio da URL de preview à [página de configuração de domínios](https://fastcomments.com/auth/my-account/configure-domains) da sua conta FastComments. O widget no preview carrega a mesma thread que a página pública, porque o `urlId` é o UUID da story em ambos os lugares. Comentários postados a partir do preview são comentários reais nessa thread.

#### Ocultar o Widget no Visual Editor

O Visual Editor adiciona parâmetros de query à URL de preview, incluindo `_storyblok`, que contém o ID numérico da story sendo editada. O frontend pode verificar esse parâmetro e pular o widget. Na rota de [Adicionar um Bloco FastComments para Editores](#storyblok-fastcomments-block), omitir `storyUuid` faz com que o bloco não renderize nada:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

Ler `searchParams` faz com que o Next.js renderize a página em tempo de requisição em vez de em tempo de build. Se o preview rodar como um deployment separado, uma variável de ambiente definida apenas nesse deployment pode ser verificada em vez disso, o que mantém as páginas públicas estáticas.

Este exemplo mostra apenas o tratamento dos comentários. O carregamento de conteúdo de rascunho e as atualizações ao vivo no Visual Editor são abordados no [guia de visual preview do Next.js do Storyblok](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).