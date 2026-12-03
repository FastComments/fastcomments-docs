Identificira uporabljeno poverznilo: najemnika, ki mu pripada, in pri žetonih OAuth uporabnika, ki ga je pooblastil.
Integracije to uporabljajo za testiranje povezave in njeno označevanje.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |

## Odgovor

Vrne: [`GetMeResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetMeResponse.h)

## Primer

[inline-code-attrs-start title = 'Primer getMe'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
api->getMe(utility::string_t(U("my-tenant-123")))
    .then([](std::shared_ptr<GetMeResponse> response) {
        if (response) {
            ucout << U("Current user retrieved successfully.") << std::endl;
        }
    })
    .wait();
[inline-code-end]