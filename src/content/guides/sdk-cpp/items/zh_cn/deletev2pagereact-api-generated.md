## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| urlId | string | 是 |  |
| id | string | 是 |  |
| sso | string | 否 |  |

## 响应

返回：[`CreateV1PageReact`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateV1PageReact.h)

## 示例

[inline-code-attrs-start title = 'deleteV2PageReact 示例'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t urlId = U("blog/understanding-cpp20-concepts");
utility::string_t id = U("00010203-0405-0607-0809-0a0b0c0d0e0f");
boost::optional<utility::string_t> sso = utility::string_t(U("eyJKV1QiOiJIUzI1NiJ9.sso-token-value"));

api->deleteV2PageReact(tenantId, urlId, id, sso)
    .then([](std::shared_ptr<CreateV1PageReact> result) {
        std::wcout << U("页面反应删除成功") << std::endl;
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& ex) {
            std::wcerr << U("删除页面反应失败：") << ex.what() << std::endl;
        }
    });
[inline-code-end]