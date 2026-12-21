[api-resource-header-start name = 'Comment'; route = 'POST /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Este endpoint de API fornece a capacidade de criar comentários.

Os casos de uso comuns são UIs personalizadas, integrações ou importações.

Notas:

- Esta API pode atualizar o widget de comentários "ao vivo", se desejado (isso aumenta `creditsCost` de `1` para `2`).
- Esta API criará automaticamente objetos de usuário em nosso sistema se o e-mail for fornecido.
- Tentar salvar dois comentários com e-mails diferentes, mas o mesmo nome de usuário, resultará em um erro para o segundo comentário.
- Se você estiver especificando `parentId`, e um comentário filho tiver `notificationSentForParent` como false, **enviaremos notificações para o comentário pai**. Isso é feito a cada hora (agrupamos as notificações para diminuir o número de e-mails enviados).
- Se você quiser enviar e-mails de boas-vindas ao criar usuários, ou e-mails de verificação de comentários, defina `sendEmails` como `true` nos parâmetros de consulta.
- Comentários criados via esta API aparecerão nas páginas de Analytics e Moderação do app admin.
- "palavrões" ainda são mascarados nos nomes dos comentaristas e no texto dos comentários se a configuração estiver ativada.
- Comentários criados via esta API ainda podem ser verificados quanto a spam, se desejado.
- Configurações como comprimento máximo do comentário, se configuradas via página admin de Customization Rule, serão aplicadas aqui.

Os dados mínimos necessários para enviar um comentário que aparecerá no widget de comentários são os seguintes:

[inline-code-attrs-start title = 'Exemplo mínimo de requisição POST de comentário via cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"date": 1622644382148,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true
}'
[inline-code-end]

Uma requisição mais realista pode parecer com:

[inline-code-attrs-start title = 'Exemplo de requisição POST de comentário via cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true&doSpamCheck=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"approved": true,
	"avatarSrc": "https://static.fastcomments.com/1605337537848-DSC_0841.JPG",
	"comment": "some-comment",
	"commenterName": "some-commenter-name",
	"commenterEmail": "fordperfect@spaceship.com",
	"date": 1622644382148,
	"isSpam": false,
	"locale": "en_us",
	"notificationSentForParent": true,
	"notificationSentForParentTenant": true,
	"reviewed": true,
	"urlId": "some-place",
	"url": "https://exmaple.com/some-page",
	"verified": true,
	"votes": 1,
	"votesUp": 2,
	"votesDown": 1,
	"ip": "123.456.789.000"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da requisição POST de comentário'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPostQueryParams {
    tenantId: string
    API_KEY: string
    doSpamCheck?: 'true' | 'false'
	/** Whether the comment should appear "live" to users viewing instances of the comment widget with the same urlId. NOTE: Doubles credit cost from 1 to 2. **/
    isLive?: 'true' | 'false'
    sendEmails?: 'true' | 'false'
    populateNotifications?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Estrutura da resposta POST de comentário'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPostResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email';
    /** Included on failure. **/
    reason?: string
    /** The created comment. **/
    comment?: Comment
    /** The associated user, which may or may not have already existed. **/
    user?: User
}
[inline-code-end]