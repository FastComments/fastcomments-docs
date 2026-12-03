### 从 GitHub 安装

直接从发布标签安装（推荐，完全可复现）：

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

请固定使用标签而非分支，以确保构建是确定性的。同样的形式也适用于 `requirements.txt`：

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0
```

每个已标记的 [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) 还附带了已构建的 wheel 文件，如果您希望直接安装二进制制品，可以使用它。

### 库内容

该库包含两个模块：生成的 API 客户端，以及包含手写实用工具的核心 Python 库，这些工具使使用 API 更加便捷，包括 SSO 支持。

- [API 客户端库文档](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [核心库文档，包括 SSO 示例](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### 公开 API 与受保护 API

对于 API 客户端，有三个类：`DefaultApi`、`PublicApi` 和 `ModerationApi`。`DefaultApi` 包含需要您的 API 密钥的方法，而 `PublicApi` 包含可以直接从浏览器/移动设备等发起且无需身份验证的方法。`ModerationApi` 提供了一套广泛的实时快速审核 API。每个 `ModerationApi` 方法都接受一个 `sso` 参数，可以通过 SSO 或 FastComments.com 会话 cookie 进行身份验证。