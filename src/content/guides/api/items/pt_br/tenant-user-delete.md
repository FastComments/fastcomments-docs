[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Esta rota fornece a remoção de um `TenantUser` por id.

É possível excluir os comentários do usuário através do parâmetro de consulta `deleteComments`. Observe que, se for true:

1. Todos os comentários do usuário serão excluídos em tempo real.
2. Todos os comentários __filhos__ (agora órfãos) serão excluídos ou anonimizados com base na configuração de página associada a cada comentário. Por exemplo, se o modo de exclusão de thread for "anonymize", as respostas permanecerão e os comentários do usuário serão anonimizados. Isso se aplica apenas quando `commentDeleteMode` é `Remove` (o valor padrão).
3. O `creditsCost` passa a ser `10`.

### Comentários Anonimizados

Você pode manter os comentários do usuário, mas simplesmente anonimizá-los definindo `commentDeleteMode=1`.

Se os comentários do usuário forem anonimizados, os seguintes valores serão definidos como null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` e `isDeletedUser` são definidos como `true`.

Ao renderizar, o widget de comentários usará `DELETED_USER_PLACEHOLDER` (padrão: "[deleted]") para o nome do usuário e `DELETED_CONTENT_PLACEHOLDER` para o comentário. Isso pode ser personalizado através da UI de Customização do Widget.

### Exemplos

[inline-code-attrs-start title = 'Exemplo de cURL para Remoção de TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Requisição de Remoção de TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // default
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da Resposta de Remoção de TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]