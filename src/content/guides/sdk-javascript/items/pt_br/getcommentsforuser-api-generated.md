## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| userId | string | Não |  |
| direction | SortDirections | Não |  |
| repliesToUserId | string | Não |  |
| page | number | Não |  |
| includei10n | boolean | Não |  |
| locale | string | Não |  |
| isCrawler | boolean | Não |  |

## Resposta

Retorna: [`GetCommentsForUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetCommentsForUserResponse.ts)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de getCommentsForUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const userId: string = 'user_4821a9f3e2';
const direction: SortDirections = 'DESC';
const page: number = 1;
const locale: string = 'en';

const response: GetCommentsForUserResponse = await getCommentsForUser({
    userId,
    direction,
    page,
    locale,
    includei10n: true
});

const comments: PublicCommentWithPage[] = response.comments;
comments.forEach((comment: PublicCommentWithPage) => {
    const commenterName: string = comment.user && comment.user.name ? comment.user.name : 'Anonymous';
    console.log(`${commenterName}: ${comment.comment}`);
});
[inline-code-end]