### GitHubからのインストール

リリースタグから直接インストールします(推奨、完全に再現可能):

```bash
pip install git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

ブランチではなくタグを指定することで、ビルドが決定論的になります。同じ形式は `requirements.txt` でも使用できます:

```
fastcomments @ git+https://github.com/fastcomments/fastcomments-python.git@v3.1.1
```

タグ付けされた各[GitHubリリース](https://github.com/FastComments/fastcomments-python/releases)には、バイナリアーティファクトを直接インストールしたい場合に備えて、ビルド済みのwheelも添付されています。

### ライブラリの内容

このライブラリには2つのモジュールが含まれています: 生成されたAPIクライアントと、SSOサポートを含む、APIの操作を容易にするための手書きユーティリティを含むコアPythonライブラリです。

- [APIクライアントライブラリドキュメント](https://github.com/FastComments/fastcomments-python/blob/main/client/README.md)
- [SSOの例を含むコアライブラリドキュメント](https://github.com/FastComments/fastcomments-python/blob/main/sso/README.md)

### 公開APIとセキュアAPI

APIクライアントには、`DefaultApi`、`PublicApi`、`ModerationApi` の3つのクラスがあります。`DefaultApi` にはAPIキーを必要とするメソッドが含まれ、`PublicApi` には認証なしでブラウザ/モバイルデバイスなどから直接実行できるメソッドが含まれています。`ModerationApi` は、ライブかつ高速なモデレーションAPIの充実したスイートを提供します。すべての `ModerationApi` メソッドは `sso` パラメータを受け入れ、SSOまたはFastComments.comのセッションCookie経由で認証できます。