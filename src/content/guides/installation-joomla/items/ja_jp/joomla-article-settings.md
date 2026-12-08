このプラグインは、管理画面およびフロントエンドの記事エディターに **FastComments** タブを追加します。

<div class="screenshot white-bg">
    <div class="title">記事エディター内の FastComments タブ</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="記事エディター内の FastComments タブ" />
</div>

| 設定 | 説明 |
|---|---|
| **Comments** | **Use plugin settings** を選択すると、プラグインのカテゴリールールが適用されます。**Show** と **Hide** は、この記事に対してそれらを上書きします。 |
| **Thread Identifier** | 空の場合は `joomla-article-<id>` が使用されます。別の値を設定すると、別のスレッドが使用されます。 |

カスタム Thread Identifier には2つの用途があります:

- **インポートされたスレッドを保持する。** 記事の古い URL など、別の識別子で他のシステムからコメントがインポートされていた場合、その識別子を入力すると、記事にインポートされたコメントが表示されます。
- **記事間でスレッドを共有する。** 同じ識別子を持つ記事は同じコメントを表示します。そのうちの1つが削除されても、ページ同期により共有スレッドはそのまま残ります。