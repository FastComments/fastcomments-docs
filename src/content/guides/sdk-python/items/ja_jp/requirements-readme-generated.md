- Python >= 3.8

基本インストールは純粋な標準ライブラリのみで構成されており、SSO ユーティリティを提供します。生成された API クライアント(`DefaultApi`/`PublicApi`/`ModerationApi`)には `client` エクストラが必要で、これにより `urllib3 >= 1.25.3`、`python-dateutil >= 2.8.2`、`pydantic >= 2.0.0`、`typing-extensions >= 4.0.0` がインストールされます:

```bash
pip install "fastcomments[client] @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0"
```