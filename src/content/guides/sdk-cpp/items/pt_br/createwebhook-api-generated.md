Inscreve uma URL em um evento de comentário (assinatura de REST hook). Inscrever a mesma URL novamente no mesmo evento e domínio retorna a assinatura existente. As entregas são assinadas com HMAC, consulte o guia de webhooks; o cabeçalho legado `token` nunca é enviado para assinaturas via API.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| createWebhookParams | CreateWebhookParams | Sim |  |

## Resposta

Retorna: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de createWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreateWebhookParams params;
params.url = utility::string_t(U("https://mysite.com/api/fastcomments-webhook"));
params.event = utility::string_t(U("new-comment"));

api->createWebhook(utility::string_t(U("my-tenant-123")), params)
    .then([](std::shared_ptr<CreateWebhookResponse> response) {
        if (response) {
            utility::cout_t << U("Webhook created: ")
                            << response->id << std::endl;
        }
    })
    .wait();
[inline-code-end]