SSO(シングルサインオン)を使用すると、Joomlaサイトにログインしているユーザーは、自分のJoomlaアカウントでコメントできます。別途アカウントを作成する必要も、ユーザー同期を実行する必要もありません。設定はプラグインの **Single Sign-On** タブにあります。

<div class="screenshot white-bg">
    <div class="title">シングルサインオン設定</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="シングルサインオン設定" />
</div>

## SSOモード

### None(なし)

デフォルト設定です。訪問者はゲストとして、またはFastCommentsアカウントでコメントします。

### Secure(セキュア)

[HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC) を使用して、API Secretで各ユーザーのIDに署名し、FastCommentsがそれを検証できるようにします。訪問者が他のユーザーとして投稿することを防げるのはこのモードだけで、API Secretを設定した後はこのモードが推奨されます。API Secretが入力されるまで、SecureはNoneとして動作するため、ウィジェットがログイン済みユーザーに再ログインを求めることはありません。

### Simple(シンプル)

署名なしで、ユーザーの名前、メールアドレス、アバターをFastCommentsに渡します。API Secretは不要です。

## その他の設定

| 設定 | 説明 |
|---|---|
| **Commenter Name** | コメントにJoomlaの **Name** または **Username** を表示します。 |
| **Gravatar Avatars** | 各ユーザーのGravatarをアバターとして使用します。GravatarのURLにはユーザーのメールアドレスのハッシュが含まれます。 |

Joomlaのスーパーユーザーは管理者としてFastCommentsに渡されるため、コメントウィジェットからモデレーションできます。ウィジェットのログイン・ログアウトリンクは、Joomlaのログインページおよびログアウトタスクに移動し、ユーザーを記事に戻します。

<sup>(任意)</sup> 統計トラッキングを有効にするには、管理者を [Users & Administrators](https://fastcomments.com/auth/my-account/users) に、モデレーターを [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) に追加してください。

## ユーザーデータの変更

ユーザーデータに署名される前に、プラグインは `onFastCommentsUserData` イベントをディスパッチします。プラグインはこのデータを変更できます。例えば、`displayLabel` を追加したり、ユーザーグループに対して `isModerator` を設定したりできます。イベントの引数は `subject`(Joomlaユーザー)、`userData`、`mode`(`secure` または `simple`)です。[README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) にサンプルプラグインがあります。

SSOの一般的な仕組みについては、カスタマイズドキュメントの [SSOセクション](/guide-customizations-and-configuration.html#sso) を参照してください。