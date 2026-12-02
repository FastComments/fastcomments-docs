FastCommentsモジュールは [drupal.org/project/fcom](https://www.drupal.org/project/fcom) で公開されています。Drupal 10 と 11 をサポートし、PHP 8.1 以降が必要です。Composer パッケージは `drupal/fcom` で、モジュールのマシン名は `fastcomments` です。コアの `user` モジュールと `field` モジュールのみに依存しています。

#### Integrated Composer を使用したモジュールの追加

Pantheon の `drupal-composer-managed` upstream を使用する Drupal サイトは Integrated Composer を利用します。Pantheon はコミットされた `composer.lock` を使用して、コードのプッシュ時に `composer install` を実行するため、`composer.json` と `composer.lock` のみがコミットされます。Drupal の管理画面からモジュールをインストールしても `composer.json` は更新されず、その方法で追加されたモジュールは次のビルドで削除されます。

1. Pantheon サイトダッシュボードで `Dev` タブを開き、`Code` を選択し、接続モードを `Git` に設定します。
2. `Clone with Git` をクリックし、ターミナルでクローンコマンドを実行します。
3. クローン内でモジュールを追加し、変更をプッシュします:

[inline-code-attrs-start title = 'FastCommentsモジュールの追加'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev 環境は `master` ブランチを追跡します。Pantheon が Composer を実行し、変更を Dev にデプロイします。

#### Dev での有効化と設定

Terminus を使用するか、Dev サイトの `Extend` (`/admin/modules`) からモジュールを有効にします:

[inline-code-attrs-start title = 'Devでのモジュールの有効化'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

`Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) で Tenant ID、API Secret、SSO モードを設定し、コンテンツタイプに `FastComments` フィールドを追加します。これらの手順、およびデータベース外に API Secret を保存するオプションについては、[Drupalガイド](/guide-installation-drupal.html) で説明されています。

#### Test と Live へのデプロイ

1. `Test` タブを開き、`Deploys` を選択し、`Deploy Code from Development to Test Environment` をクリックします。
2. `Live` タブを開き、`Deploys` を選択し、`Deploy Code from Test to Live Environment` をクリックします。

デプロイはコードのみを移動します。モジュールのステータスと設定は各環境のデータベースに保存されます。Test と Live でモジュールを有効化して設定するか、設定管理ワークフローを使用して設定をデプロイします:

[inline-code-attrs-start title = 'Liveでのモジュールの有効化'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

このモジュールは Drupal cron を使用しないため、Pantheon の毎時 cron の影響を受けません。ウィジェットはページが表示されたときにブラウザから FastComments にコメントを読み込みます。

#### Webhook URL

モジュールの設定ページには、コメント通知メール用に [FastComments webhooksページ](https://fastcomments.com/auth/my-account/manage-data/webhooks) で設定する webhook URL (`/fastcomments/webhook`) が表示されます。この URL は設定ページを開いた環境のドメインから構築されます。サイトのカスタムドメインを使用して Live 上で設定ページを開いてください。そうすることで、webhook は `pantheonsite.io` ドメインではなく Live を指すようになります。