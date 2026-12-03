Identifiziert die verwendeten Anmeldeinformationen: den Mandanten, zu dem sie gehören, und bei OAuth-Tokens den Benutzer, der sie autorisiert hat.
Integrationen verwenden dies, um eine Verbindung zu testen und zu beschriften.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |

## Antwort

Gibt zurück: [`GetMeResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetMeResponse.h)

## Beispiel

[inline-code-attrs-start title = 'getMe Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
api->getMe(utility::string_t(U("my-tenant-123")))
    .then([](std::shared_ptr<GetMeResponse> response) {
        if (response) {
            ucout << U("Current user retrieved successfully.") << std::endl;
        }
    })
    .wait();
[inline-code-end]