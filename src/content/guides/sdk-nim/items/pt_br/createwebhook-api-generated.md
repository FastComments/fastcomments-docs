Inscreve uma URL em um evento de comentário (assinatura de REST hook). Inscrever a mesma URL no mesmo
evento e domínio novamente retorna a assinatura existente. As entregas são assinadas com HMAC, consulte o
guia de webhooks; o cabeçalho legado `token` nunca é enviado para assinaturas de API.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| createWebhookParams | CreateWebhookParams | Não |  |

## Resposta

Retorna: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de createWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (webhookResponse, httpResponse) = client.createWebhook(
  tenantId = "my-tenant-123",
  createWebhookParams = CreateWebhookParams(
    url = "https://example.com/hooks/fastcomments",
    events = @["comment.created", "comment.approved"],
    isActive = true
  )
)

if webhookResponse.isSome:
  echo "Webhook criado com sucesso"
else:
  echo "Falha ao criar o webhook"
[inline-code-end]