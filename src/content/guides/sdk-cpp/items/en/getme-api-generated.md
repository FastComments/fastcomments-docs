Identifies the credential in use: the tenant it belongs to and, for OAuth tokens, the user who authorized it.
Integrations use this to test a connection and label it.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |

## Response

Returns: [`GetMeResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetMeResponse.h)

## Example

[inline-code-attrs-start title = 'getMe Example'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
api->getMe(utility::string_t(U("my-tenant-123")))
    .then([](std::shared_ptr<GetMeResponse> response) {
        if (response) {
            ucout << U("Current user retrieved successfully.") << std::endl;
        }
    })
    .wait();
[inline-code-end]
