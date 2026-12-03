### 从 GitHub 安装

直接从发布标签安装（推荐，完全可复现）：

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

请固定使用标签而非分支，以确保构建是确定性的。同样的形式也适用于 `requirements.txt`：

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

每个带标签的 [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) 还附带了构建好的 wheel 文件，如果您愿意，可以直接安装二进制制品。

### 库的内容

该库包含两个模块：生成的 API 客户端，以及包含手写实用工具的核心 Python 库，这些工具使使用 API 更加方便，包括 SSO 支持。

- [API 客户端库文档](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [核心库文档，包括 SSO 示例](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### 公开 API 与受保护 API

对于 API 客户端，有三个类：`DefaultApi`、`PublicApi` 和 `ModerationApi`。`DefaultApi` 包含需要您的 API 密钥的方法，`PublicApi` 包含可以直接从浏览器/移动设备等无需身份验证即可调用的方法。`ModerationApi` 提供了一套广泛且快速的实时审核 API。每个 `ModerationApi` 方法都接受一个 `sso` 参数，可以通过 SSO 或 FastComments.com 会话 cookie 进行身份验证。