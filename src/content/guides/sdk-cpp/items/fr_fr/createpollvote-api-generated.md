Enregistre un vote sur un sondage, ou déplace un vote existant vers une autre option. Un votant a au plus un vote par
sondage, donc appeler cette méthode à nouveau pour le même votant déplace son vote plutôt que d'en ajouter un.

Ceci respecte les paramètres de sondage du site : si le vote est réservé aux utilisateurs connectés, un vote avec
seulement un anonUserId est rejeté, et les votes anonymes sont limités en fréquence par IP et par sondage.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| createPollVoteBody | CreatePollVoteBody | Oui |  |

## Réponse

Retourne : [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple createPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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