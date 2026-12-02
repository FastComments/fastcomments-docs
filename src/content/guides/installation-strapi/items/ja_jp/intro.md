このガイドでは、コンテンツを Strapi で管理しているサイトに FastComments のライブコメントウィジェットを追加する方法を説明します。Strapi はヘッドレス CMS でありページをレンダリングしないため、ウィジェットは Strapi のエントリーをレンダリングするフロントエンドアプリケーションに追加します。各コメントスレッドはエントリーの `documentId` によって識別されるため、スラッグや URL が変更されてもスレッドはエントリーに紐付いたままになります。

Strapi にはサイト訪問者向けのコメントシステムは含まれていません。Strapi Marketplace には、Comments(`strapi-plugin-comments`、Sensinum がメンテナンス)など、この目的のためのサードパーティプラグインが掲載されており、これらはコメントを Strapi データベース内のコンテンツタイプとして保存します。FastComments はコメントを FastComments のサーバーに保存するため、Strapi プラグインは必要ありません。

このチュートリアルには FastComments アカウントが必要です。[こちらからアカウントを作成できます。](https://fastcomments.com/auth/tenant-signup?packageId=flex)