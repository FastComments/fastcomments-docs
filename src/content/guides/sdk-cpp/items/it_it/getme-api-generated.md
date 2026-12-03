Identifica la credenziale in uso: il tenant a cui appartiene e, per i token OAuth, l'utente che l'ha autorizzata.
Le integrazioni la usano per testare una connessione ed etichettarla.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |

## Risposta

Restituisce: [`GetMeResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetMeResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di getMe'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
api->getMe(utility::string_t(U("my-tenant-123")))
    .then([](std::shared_ptr<GetMeResponse> response) {
        if (response) {
            ucout << U("Current user retrieved successfully.") << std::endl;
        }
    })
    .wait();
[inline-code-end]