Gibt eine Stimme bei einer Umfrage ab oder verschiebt eine bestehende Stimme zu einer anderen Option. Ein Wähler hat höchstens eine Stimme pro Umfrage, sodass ein erneuter Aufruf für denselben Wähler dessen Stimme verschiebt, anstatt eine weitere hinzuzufügen.

Dies folgt den Umfrage-Einstellungen der Seite: Wenn die Abstimmung nur angemeldeten Nutzern erlaubt ist, wird eine Stimme mit nur einer anonUserId abgelehnt, und anonyme Stimmen werden pro IP pro Umfrage ratenbegrenzt.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createPollVoteBody | CreatePollVoteBody | Ja |  |

## Antwort

Gibt zurück: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Beispiel

[inline-code-attrs-start title = 'createPollVote Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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