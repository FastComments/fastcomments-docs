## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| skip | number | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetSSOUsersResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetSSOUsersResponse.ts)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getSSOUsers'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '55a76a5ab6571c2b567bc4f7';

const response: GetSSOUsersResponse = await getSSOUsers(tenantId);

const paginatedResponse: GetSSOUsersResponse = await getSSOUsers(tenantId, 20);

const firstUser: APISSOUser | undefined = paginatedResponse.users?.[0];

if (firstUser) {
    console.log(firstUser.email);
}
[inline-code-end]