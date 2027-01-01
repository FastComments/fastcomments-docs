WordPress VIPでは、プラグインをコードで有効化することが推奨されています。コードで有効化されていないプラグインは、WordPress管理画面の `Plugins` 画面から有効化できます。

#### コードで有効化する

以下の行を `/client-mu-plugins/plugin-loader.php` に追加し、プラグインと同じブランチでコミットしてください:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

メインファイルへのパスの指定が必要です。`wpcom_vip_load_plugin( 'fastcomments' )` は `fastcomments/fastcomments.php` または `fastcomments/plugin.php` を探しますが、このプラグインにはどちらのファイルも存在しません。

デプロイ後、`Plugins` 画面ではFastCommentsがコード経由で有効化されていると表示され、`Activate` および `Deactivate` リンクは表示されません。

コードで有効化されたプラグインでは、アクティベーションフックは実行されません([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/))。FastCommentsプラグインはアクティベーションフックに依存していません。ロード後の最初のWordPressリクエスト時にデータベーステーブルを作成し、同期イベントをスケジュールするため、先に `Plugins` 画面で有効化しておく必要はありません。

#### Plugins画面で有効化する

`plugin-loader.php` に上記の行を追加しない場合は、各環境のWordPress管理画面の `Plugins` に移動し、FastCommentsの下にある `Activate` をクリックしてください。この有効化は環境のデータベースに保存されるため、別の環境からのデータ同期によって上書きされます。

#### マルチサイト

`wpcom_vip_load_plugin()` でロードされたプラグインは、マルチサイトネットワークのすべてのサイトで有効になります。各サイトは個別にFastCommentsに接続され、管理者がそのサイトでFastCommentsのセットアップを開くまで、FastCommentsへの接続は行われません。接続されていないサイトはWordPressのコメントシステムを引き続き使用します。

特定のサイトのみでプラグインをロードするには、サイトIDを確認してください:

[inline-code-attrs-start title = '選択したネットワークサイトでのみプラグインをロードする'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]