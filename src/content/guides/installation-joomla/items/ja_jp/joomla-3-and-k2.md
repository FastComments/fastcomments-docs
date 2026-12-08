Joomla 3.9 または 3.10 をまだ実行しているサイト向けには、別パッケージの FastComments for Joomla 3 が用意されています。このパッケージは、Joomla 4.4 以降向けパッケージと同じ機能、設定、スレッド識別子を備えており、K2 アイテム上の K2 独自のコメントも置き換えます。

Joomla 3.9 または 3.10、および PHP 5.6 以降が必要です。K2 はオプションです。

## Joomla 3 パッケージのインストール

1. [最新の Joomla 3 リリース](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest) から `pkg_fastcomments-joomla3-<version>.zip` をダウンロードします。
2. Joomla 管理画面で `Extensions > Manage > Install` に移動し、ZIP をアップロードします。
3. 確認メッセージ内のリンクから **Content - FastComments** の設定画面に移動し、テナント ID を入力して保存します。

このパッケージは、**Content - FastComments** プラグイン、**K2 - FastComments** プラグイン、および同じ 4 つのモジュールをインストールします。両方のプラグインはインストール時に有効化されます。新しいバージョンは `Extensions > Manage > Update` に表示されます。

## K2 アイテム

K2 がインストールされている場合、FastComments は各 K2 アイテム上で K2 独自のコメントの代わりに表示され、K2 の一覧にもコメント数が表示されます。K2 プラグインは **Content - FastComments** の設定を使用し、カテゴリおよびアイテムごとの K2 独自の **Comments** オプションに従います。コメントが無効化されているアイテムには、ウィジェットもコメント数も表示されません。ページ同期や投稿者メールの機能は、記事と同様に K2 アイテムでも機能します。

**Content - FastComments** の **K2** タブで、各アイテムのスレッド識別子を設定します。デフォルトの **Item ID** は、`9263` のような K2 アイテム ID そのものをスレッド名として使用します。Disqus および JComments の K2 プラグインも同じ識別子を使用します。**k2-item-ID** を選択すると、代わりに `k2-item-9263` という名前になります。

## Disqus からの K2 コメントの移行

K2 アイテムで Disqus プラグインを使用していた場合は、**K2 Thread Identifier** を **Item ID** のままにしてください。その上で、FastComments アカウントの [Import](https://fastcomments.com/auth/my-account/manage-data/import) から Disqus のエクスポートをインポートし、**Use Disqus Identifiers instead of page URLs** にチェックを入れてください。これで、各 K2 アイテムに以前の Disqus コメントが表示されるようになります。

## Joomla 4.4 以降へのアップグレード

Joomla 3 パッケージは、サイトのコアを Joomla 4.4 にアップグレードした後も動作し続けます。また、Joomla は `System > Update > Extensions` で Joomla 4.4 以降向けパッケージを提供します。[ダウンロード](https://github.com/FastComments/fastcomments-joomla/releases/latest) して、Joomla 3 パッケージの上にインストールすることもできます。プラグインの設定は保持され、記事はスレッド識別子とコメントを維持します。

<sup>注意！</sup> K2 は Joomla 3 でのみ動作するため、アップグレード前に K2 アイテムには Joomla 記事などの新しい置き場所が必要です。移動後もアイテムのコメントを維持するには、新しい記事の **Thread Identifier** をアイテムの古い識別子に設定してください。

ソースコードとリリースは [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy) にあります。