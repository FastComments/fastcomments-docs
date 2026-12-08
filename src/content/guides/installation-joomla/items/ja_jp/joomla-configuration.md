プラグインの設定は `System > Manage > Plugins > Content - FastComments` にあります。モジュールはプラグインのテナントID、リージョン、SSO設定を使用するため、これらを入力する必要があるのはこの場所だけです。

<div class="screenshot white-bg">
    <div class="title">プラグイン設定</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="プラグイン設定" />
</div>

## プラグインタブ

| 設定 | 説明 |
|---|---|
| **Tenant ID** | [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) から取得できる、あなたの FastComments テナントID。必須です。 |
| **API Secret** | 同じページから取得します。セキュアSSO、ページ同期、投稿者メールアドレスに必要です。 |
| **Data Region** | fastcomments.com のアカウントは **United States**、eu.fastcomments.com のアカウントは **European Union** を選択します。**Custom** を選ぶと、専用デプロイ用の CDN URL と Site URL フィールドが表示されます。 |
| **Commenting Style** | Comments、Live Chat、Collab Chat、Collab Chat + Comments、または Image Chat。詳細は Commenting Styles を参照してください。 |
| **Comment Counts in Listings** | カテゴリ、ブログ、注目記事、アーカイブの各ビューに、各記事のコメント数を表示します。 |

## Where to Show タブ

| 設定 | 説明 |
|---|---|
| **Who Sees Comments** | コメントとコメント数を表示するために訪問者に必要な閲覧アクセスレベル。デフォルトは Public です。 |
| **Categories** | すべてのカテゴリ、選択したカテゴリのみ、または選択したカテゴリ以外のすべて。サブカテゴリは自動的には含まれません。 |

**Who Sees Comments** を使用して、コメントを特定のユーザーグループに制限できます。右側の列にあるプラグイン自体の **Access** 設定は、FastComments のウェブフックがゲストとしてサイトにアクセスするため、Public のままにしておく必要があります。

各記事は、記事エディターの FastComments タブからこれらのルールを上書きできます。詳細は Per-Article Settings を参照してください。

## スレッド識別子

各記事のコメントスレッドは `joomla-article-<id>` で識別され、記事の数値IDを使用します。そのため、記事のタイトル、エイリアス、カテゴリが変更されてもスレッドは同じままです。スレッドと共に送信されるページURLは、`utm_source` などのトラッキングパラメータを除いた記事の正規URLです。

<sup>注意！</sup> コメントウィジェットは単一記事のビューでのみ表示されます。カテゴリ、ブログ、注目記事、アーカイブの各ビューでは、**Comment Counts in Listings** が有効な場合にコメント数が表示されます。