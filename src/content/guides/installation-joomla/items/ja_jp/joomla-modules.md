このパッケージは4種類のモジュールをインストールします。Joomlaでは、ご自身で設定するまでページには表示されません。

| モジュール | 説明 |
|---|---|
| **FastComments - Widget** | 任意のページにコメント、ライブチャット、コラボチャット、または画像チャットを表示します。 |
| **FastComments - Recent Comments** | サイト全体の最新のコメントを表示します。 |
| **FastComments - Recent Discussions** | 最新のディスカッション活動があるページを表示します。 |
| **FastComments - Top Pages** | コメント数の多いページを表示します。 |

## モジュールの追加

1. `Content > Site Modules` に移動し、`New` をクリックします。
2. `FastComments - ...` モジュールのいずれかを選択します。
3. サイドバーなどのテンプレート位置を選択します。
4. **Menu Assignment** と **Access** を使用して、表示するページと表示できるユーザーを設定します。
5. 保存します。

モジュールはプラグインのテナントID、リージョン、SSO設定を使用します。Recent Comments、Recent Discussions、Top Pages は独自のテナントIDを設定でき、Recent Comments と Recent Discussions は表示件数(1〜50)を設定できます。「詳細」タブには、コアモジュールと同様の Layout、Module Class、Caching のオプションがあります。

<div class="screenshot white-bg">
    <div class="title">サイドバーに表示されたRecent Comments</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="サイドバーに表示されたRecent Comments" />
</div>

## Widgetモジュール

<div class="screenshot white-bg">
    <div class="title">サイト全体のライブチャットとして設定されたWidgetモジュール</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="サイト全体のライブチャットとして設定されたWidgetモジュール" />
</div>

| 設定 | 説明 |
|---|---|
| **Widget** | Comments、Live Chat、Collab Chat、Collab Chat + Comments、または Image Chat。 |
| **Thread Identifier** | 空の場合、各ページに固有のスレッドが割り当てられます。記事ページでは記事のスレッドが使用され、その他のページではそのURLが使用されます。値を設定すると、モジュールが表示されるすべてのページでそのスレッドが共有されます。例えば、サイト全体のライブチャットには `site-chat` を指定します。 |
| **Content Selector** | Collab Chat と Image Chat の場合、アタッチする要素のCSSセレクター。 |

Widgetモジュールは、プラグインがカバーしていないページ(お問い合わせページ、カテゴリページ、サードパーティコンポーネントなど)にFastCommentsを配置します。記事ページでは、記事のスレッドに対して別のウィジェットを追加できます。例えば、プラグインのコメントの横にライブチャットを表示できます。同じスレッドに対してページにすでに表示されているウィジェットは繰り返しません。そのため、プラグインがコメントを表示している記事ページにCommentsモジュールを配置しても、何も表示されません。