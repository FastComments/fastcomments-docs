このガイドでは、Document360 ナレッジベースサイトの記事に FastComments のライブコメントウィジェットを、サイトのカスタム JavaScript 設定を使用して追加します。

Document360 のナレッジベースサイトはシングルページアプリケーションです。読者が別の記事を開くと、記事の内容だけが置き換えられ、ページは再読込されません。このガイドのコードは Document360 の `articleload` イベントで実行されるため、各記事にそれぞれのコメントスレッドが表示されます。

カスタム JavaScript の追加には、ナレッジベースポータルへの管理者レベルのアクセス権を持つユーザーアカウントが必要です。

Document360 には、Disqus と Commento のコメントシステムに対する組み込みの統合機能があります。いずれかが有効になっている場合は、[ステップ 1](#document360-turn-off-existing-comments) の説明に従って無効にしてください。

このガイドには FastComments アカウントが必要です。[こちらからアカウントを作成できます。](https://fastcomments.com/auth/tenant-signup?packageId=flex)