Anexa uma enquete a um comentário, ou define o estado completo da enquete que ele já possui.

As opções são correspondidas por id: uma opção enviada com o id de uma opção existente mantém seus votos (e recebe o
novo rótulo e posição), uma opção enviada sem id é adicionada, e as opções existentes omitidas da lista
são removidas junto com os votos nelas registrados.

Não manter nenhum id de opção existente em uma enquete que possui votos exclui todos eles, então isso requer replaceVotes=true.

## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim |  |
| commentId | string | path | Sim |  |
| replaceVotes | boolean | query | Não |  |

## Resposta

Retorna: [`SavePollResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/SavePollResponse.php)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de putPoll'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: api_key
$config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = FastComments\Client\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new FastComments\Client\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

$tenant_id = 'tenant_id_example'; // string
$comment_id = 'comment_id_example'; // string
$comment_poll_put_input = new \FastComments\Client\Model\CommentPollPutInput(); // \FastComments\Client\Model\CommentPollPutInput
$replace_votes = True; // bool


try {
    $result = $apiInstance->putPoll($tenant_id, $comment_id, $comment_poll_put_input, $replace_votes);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->putPoll: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]