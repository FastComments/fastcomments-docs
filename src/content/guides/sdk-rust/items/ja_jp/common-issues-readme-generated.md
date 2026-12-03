### 401 未認証エラー

認証付きAPIを使用している際に401エラーが発生する場合:

1. **APIキーの確認**: FastCommentsダッシュボードから取得した正しいAPIキーを使用していることを確認してください
2. **テナントIDの確認**: テナントIDがアカウントと一致していることを確認してください
3. **APIキーの形式**: APIキーはConfigurationで渡す必要があります:

```rust
use fastcomments_sdk::client::apis::configuration::{ApiKey, Configuration};

let mut config = Configuration::new();
config.api_key = Some(ApiKey {
    prefix: None,
    key: "YOUR_API_KEY".to_string(),
});
```

### SSOトークンの問題

SSOトークンが機能しない場合:

1. **本番環境ではセキュアモードを使用**: 本番環境では、APIキーを使用した `FastCommentsSSO::new_secure()` を必ず使用してください
2. **サーバーサイドのみで実行**: SSOトークンはサーバー上で生成し、APIキーをクライアントに公開しないでください
3. **ユーザーデータの確認**: 必須フィールド(id、email、username)がすべて提供されていることを確認してください

### 非同期ランタイムエラー

このSDKは非同期処理にtokioを使用しています。以下を確認してください:

1. 依存関係にtokioを追加する:
```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

2. tokioランタイムを使用する:
```rust
#[tokio::main]
async fn main() {
    // ここに非同期コードを記述します
}
```