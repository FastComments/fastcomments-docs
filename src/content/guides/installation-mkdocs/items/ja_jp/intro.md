このガイドでは、MkDocs で構築されたドキュメントサイトに FastComments のライブコメントウィジェットを追加する方法を説明します。

MkDocs にはコメントシステムが含まれていません。ウィジェットは `theme.custom_dir` 設定を使用して追加します。この設定により、プロジェクト内のフォルダから個々のテーマテンプレートを上書きできます。インストール済みのテーマ自体は編集しません。

手順は `mkdocs.yml` で設定したテーマによって異なります:

- Material for MkDocs(`name: material`)の場合は、[ステップ 1: オーバーライドフォルダの設定](#mkdocs-material-step-1) から始めてください。
- MkDocs に同梱されているテーマ(`name: mkdocs` および `name: readthedocs`)の場合は、[mkdocs および readthedocs テーマへのコメントの追加](#mkdocs-built-in-themes) を参照してください。

Material for MkDocs のメンテナーは、2027 年 5 月 5 日にテーマがサポート終了(EOL)を迎えると発表しています([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs))。このガイドの手順はバージョン 9 に適用されます。

このガイドには FastComments アカウントが必要です。[こちらからアカウントを作成できます。](https://fastcomments.com/auth/tenant-signup?packageId=flex)