Registra um voto em uma enquete ou move um voto existente para uma opção diferente. Um eleitor tem no máximo um voto por
enquete, então chamar isso novamente para o mesmo eleitor move o voto dele em vez de adicionar um novo.

Isto obedece às configurações de enquete do site: se a votação estiver definida apenas para usuários logados, um voto com apenas um
anonUserId é rejeitado, e votos anônimos são limitados por taxa por IP por enquete.

## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| createPollVoteBody | CreatePollVoteBody | Sim |  |

## Resposta

Retorna: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de createPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreatePollVoteBody pollVoteBody;
pollVoteBody.setPollId(U("poll-abc123"));
pollVoteBody.setOptionId(U("option-456"));
pollVoteBody.setVisitorId(U("visitor-7890"));

api->createPollVote(U("my-tenant-123"), pollVoteBody)
    .then([](std::shared_ptr<CreatePollVoteResponse> response)
    {
        if (response->getStatus() == U("success"))
        {
            std::wcout << U("Vote recorded successfully.") << std::endl;
        }
        else
        {
            std::wcout << U("Vote failed.") << std::endl;
        }
    })
    .wait();
[inline-code-end]