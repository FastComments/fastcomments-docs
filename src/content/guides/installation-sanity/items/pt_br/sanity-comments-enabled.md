Um campo booleano no tipo de documento permite que editores desativem comentários em documentos individuais. O frontend lê o campo e renderiza o widget apenas quando os comentários estão habilitados.

#### Adicionar o Campo ao Schema

Adicione um campo `commentsEnabled` ao schema do tipo de documento no seu projeto Studio:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // campos existentes como title e slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` define o campo como `true` nos documentos criados no Studio após a adição do campo. Documentos existentes não contêm a chave `commentsEnabled` até que um editor defina o campo, e o GROQ retorna `null` para a chave ausente.

#### Verificar o Campo no Frontend

Adicione o campo à projeção GROQ:

[inline-code-attrs-start title = 'Consulta GROQ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

Na página Next.js do Passo 2, renderize o componente `FastComments` apenas quando o campo não for `false`:

[inline-code-attrs-start title = 'Renderização Condicional'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

Se você estiver logado no FastComments, o trecho acima contém seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

A verificação usa `!== false` para que documentos sem valor para o campo ainda exibam comentários. Para ocultar comentários em documentos sem valor, use `post.commentsEnabled === true`.

Ocultar o widget não exclui os comentários existentes do documento. Eles são exibidos novamente quando o campo volta a ser definido como `true`.