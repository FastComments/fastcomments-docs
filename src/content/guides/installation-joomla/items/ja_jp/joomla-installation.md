FastCommentsのJoomla拡張機能は、Joomlaの記事にリアルタイムコメント、ライブチャット、コラボチャット、画像チャットを追加します。Joomla 4.4、5、6に対応しています。Joomla 3のサイトやK2アイテムへのコメントの追加については、[Joomla 3 and K2](#joomla-3-and-k2)をご覧ください。

この拡張機能は、以下をインストールする単一のパッケージです:

- **Content - FastComments**: 記事にコメントウィジェットを追加し、記事一覧にコメント数を表示するプラグイン
- **FastComments - Widget**: 任意のページにコメント、ライブチャット、コラボチャット、または画像チャットを配置できるモジュール
- **FastComments - Recent Comments**、**Recent Discussions**、**Top Pages** モジュール
- プラグインとモジュールが使用する共有ライブラリ

<div class="screenshot white-bg">
    <div class="title">Joomla記事の下のコメント</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Joomla記事の下のコメント" />
</div>

## パッケージのインストール

1. [最新リリース](https://github.com/FastComments/fastcomments-joomla/releases/latest)から `pkg_fastcomments-<version>.zip` をダウンロードします。インストール不可能な「Source code」アーカイブではなく、パッケージZIPを使用してください。
2. Joomlaの管理画面で、`System > Install > Extensions` に移動します。
3. `Upload Package File` タブでZIPをアップロードします。

インストーラーはJoomlaとPHPのバージョンを確認し、パッケージのすべての部分をインストールして、プラグインを有効化します。確認メッセージにはプラグイン設定へのリンクが含まれています。

## アップデート

このパッケージはFastCommentsのアップデートサーバーを登録します。新しいバージョンは `System > Update > Extensions` の下に表示され、他のJoomlaアップデートと同様にインストールできます。設定はアップデート後も保持されます。

<sup>注意!</sup> この拡張機能はJoomlaコアのみに依存しています。インストールする必要のある他の拡張機能やライブラリはありません。