Identifie l'identifiant en cours d'utilisation : le tenant auquel il appartient et, pour les jetons OAuth, l'utilisateur qui l'a autorisé.
Les intégrations l'utilisent pour tester une connexion et l'étiqueter.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |

## Réponse

Retourne : [`GetMeResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetMeResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple de getMe'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
api->getMe(utility::string_t(U("my-tenant-123")))
    .then([](std::shared_ptr<GetMeResponse> response) {
        if (response) {
            ucout << U("Current user retrieved successfully.") << std::endl;
        }
    })
    .wait();
[inline-code-end]