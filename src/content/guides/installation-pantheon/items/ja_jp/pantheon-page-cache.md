PantheonのGlobal CDNはページ全体をキャッシュします。FastCommentsは、WordPressとDrupalのどちらでも、キャッシュルールや除外設定なしでこれと連携できます。

#### 匿名ビジター

WordPressプラグインとDrupalモジュールは、コンテナ要素と、`cdn.fastcomments.com` から読み込まれ `FastCommentsUI` を呼び出すスクリプトを出力します。コメントはビジターのブラウザー内で読み込まれ、HTMLにはレンダリングされません。ページ内のウィジェット設定は、そのページのすべての匿名ビジターに対して同一であるため、キャッシュされたページはすべての匿名ビジターに対して正しく、キャッシュをクリアしなくても新しいコメントが表示されます。

Drupalモジュールは、出力に `user` キャッシュコンテキストと `config:fastcomments.settings` キャッシュタグも追加するため、Drupal自身のレンダーキャッシュがユーザーごとにウィジェットを変化させ、モジュール設定の保存時にそれを無効化します。

#### ログインユーザーとSSO

SSOが有効な場合、ページのHTMLにはログインユーザーのSSOペイロードが含まれます。Global CDNは、セッションCookieを伴うリクエストをキャッシュしません。PantheonのキャッシュバスティングCookieパターンのリストには以下が含まれます([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+` — Drupalの `SESS` および `SSESS` セッションCookieに一致します。
- `wordpress[A-Za-z0-9_]*` — WordPressの `wordpress_logged_in_` Cookieに一致します。

ログインユーザーからのリクエストはキャッシュをバイパスするため、SSOペイロードがキャッシュされたページに保存されたり、他のビジターに提供されたりすることはありません。CookieリストはPantheonがプラットフォーム全体に対して設定するものであり、サイトごとに変更することはできません。

#### キャッシュのクリア

FastCommentsを有効化、設定、または削除した後は、その環境のキャッシュをクリアしてください:

- サイトダッシュボードで環境を開き、`Clear Caches` をクリックします。これにより、環境のキャッシュとGlobal CDNがクリアされます。
- Terminusを使用する場合:

[inline-code-attrs-start title = '本番キャッシュのクリア'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

ダッシュボードからLiveへデプロイする際、`Clear Caches` オプションによってデプロイの一環としてキャッシュがクリアされます。FastCommentsダッシュボードで行ったウィジェットのカスタマイズは、ウィジェットがブラウザー内でそれらを読み込むため、キャッシュのクリアは不要です。