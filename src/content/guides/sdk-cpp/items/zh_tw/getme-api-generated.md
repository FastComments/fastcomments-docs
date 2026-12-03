識別正在使用的憑證：其所屬的租戶，以及（對於 OAuth 權杖）授權該憑證的使用者。
整合功能使用此項來測試連線並為其加上標籤。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |

## 回應

回傳：[`GetMeResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetMeResponse.h)

## 範例

[inline-code-attrs-start title = 'getMe 範例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
api->getMe(utility::string_t(U("my-tenant-123")))
    .then([](std::shared_ptr<GetMeResponse> response) {
        if (response) {
            ucout << U("Current user retrieved successfully.") << std::endl;
        }
    })
    .wait();
[inline-code-end]