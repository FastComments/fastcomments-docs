- Python >= 3.8

基礎安裝僅使用純標準函式庫（pure-stdlib），並提供 SSO 工具。產生的
API 用戶端（`DefaultApi`/`PublicApi`/`ModerationApi`）需要 `client` 額外依賴，
它會一併安裝 `urllib3 >= 1.25.3`、`python-dateutil >= 2.8.2`、
`pydantic >= 2.0.0` 與 `typing-extensions >= 4.0.0`：

```bash
pip install "fastcomments[client] @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0"
```