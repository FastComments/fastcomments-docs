### 從 GitHub 安裝

直接從 release 標籤安裝（建議，完全可重現）：

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

請固定使用標籤而非分支，以確保建置結果是確定性的。同樣的格式也適用於 `requirements.txt`：

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.2
```

每個有標籤的 [GitHub Release](https://github.com/FastComments/fastcomments-python/releases) 也附有已建置的 wheel 檔案，若您偏好直接安裝二進位成品可以使用。

### 函式庫內容

此函式庫包含兩個模組：自動產生的 API 用戶端，以及核心 Python 函式庫——後者包含手寫的公用工具，讓使用 API 更為容易，包括 SSO 支援。

- [API 用戶端函式庫文件](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [核心函式庫文件，包括 SSO 範例](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### 公開 API 與受保護 API

API 用戶端包含三個類別：`DefaultApi`、`PublicApi` 與 `ModerationApi`。`DefaultApi` 包含需要您的 API 金鑰的方法，而 `PublicApi` 包含可直接從瀏覽器／行動裝置等進行、無需驗證的方法。`ModerationApi` 提供一套廣泛且快速的即時審核 API。每個 `ModerationApi` 方法都接受 `sso` 參數，可透過 SSO 或 FastComments.com 的工作階段 cookie 進行驗證。