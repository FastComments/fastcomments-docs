Registra un voto su un sondaggio, oppure sposta un voto esistente verso un'opzione diversa. Un votante ha al massimo un voto per
sondaggio, quindi chiamare questa funzione nuovamente per lo stesso votante sposta il suo voto invece di aggiungerne uno.

Rispetta le impostazioni dei sondaggi del sito: se il voto è consentito solo agli utenti registrati, un voto con soltanto un
anonUserId viene rifiutato, e i voti anonimi sono limitati per IP per sondaggio.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| createPollVoteBody | CreatePollVoteBody | Sì |  |

## Risposta

Restituisce: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di createPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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