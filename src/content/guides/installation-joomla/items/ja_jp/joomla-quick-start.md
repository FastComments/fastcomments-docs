これはJoomla手順の「要約版」です。

1. [最新リリース](https://github.com/FastComments/fastcomments-joomla/releases/latest)から `pkg_fastcomments-<version>.zip` をダウンロードします。
2. Joomlaの管理画面で `System > Install > Extensions` に移動し、ZIPをアップロードします。
3. 確認メッセージ内のリンクからプラグイン設定に移動します。プラグインはインストール時に有効化されます。
4. [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) ([EU](https://eu.fastcomments.com/auth/my-account/api)) からテナントIDを入力して保存します。
5. サイト上の任意の記事を開きます。コンテンツの下にコメントが表示されます。

Joomlaのユーザーをコメントにサインインさせるには、APIシークレットも入力し、**SSO Mode** を **Secure** に設定してください。このパッケージは4つのモジュール(Widget、Recent Comments、Recent Discussions、Top Pages)もインストールするので、任意のテンプレート位置に配置できます。

ソースコードとリリースは [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla) にあります。