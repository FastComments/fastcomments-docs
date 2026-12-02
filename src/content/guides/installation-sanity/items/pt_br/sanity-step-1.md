Cada documento do Sanity tem um `_id`, e o ID não pode ser modificado após a criação do documento. Usar o `_id` como o ID da thread do FastComments mantém os comentários vinculados ao documento quando o slug, título ou URL dele mudam.

O frontend geralmente carrega um documento pelo seu slug. Os exemplos neste guia usam um tipo de documento chamado `post` com um campo `slug`. Substitua-os pelos nomes do seu próprio tipo de documento e campo.

Crie um cliente com `@sanity/client`, por exemplo em `sanity/client.ts`. Substitua o ID do projeto e o dataset pelos valores do seu projeto Sanity:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

Consulte o documento pelo slug e selecione seu `_id` com GROQ:

[inline-code-attrs-start title = 'Buscar um Post pelo Slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Rascunhos e o `_id` Publicado

O Sanity armazena um rascunho não publicado como um documento separado cujo ID é o ID publicado com o prefixo `drafts.`, por exemplo `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. O `_id` do documento publicado não tem prefixo. O frontend deve usar o `_id` publicado para que o rascunho e a página publicada exibam a mesma thread.

- Com a versão da API `2025-02-19` e posteriores, as consultas usam a perspectiva `published` por padrão e retornam apenas documentos publicados, então o `_id` não tem prefixo.
- Com a perspectiva `drafts`, usada para pré-visualizações, o `_id` é o ID publicado e o ID do rascunho está em `_originalId`.
- Com a perspectiva `raw`, que é o padrão para versões da API anteriores a `2025-02-19`, uma consulta autenticada pode retornar documentos de rascunho junto com os publicados. Defina `perspective: 'published'` em `createClient`, ou remova o prefixo `drafts.` do `_id` antes de passá-lo ao FastComments.