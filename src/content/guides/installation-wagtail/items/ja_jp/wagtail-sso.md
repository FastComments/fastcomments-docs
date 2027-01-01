Secure SSO を使用すると、Django サイトにサインインした訪問者は、サイトのアカウントでコメントできます。[FastComments Django パッケージ](/guide-lib-django.html) は、サーバー上で署名済みの SSO データを作成し、テンプレートタグでウィジェットを出力します。

このパッケージは Django 4.2、5.0、5.1、5.2 をサポートし、Python 3.10 以降が必要です。Wagtail 8.1 は Django 5.2、6.0、6.1 をサポートしているため、Wagtail 8.1 の場合、このパッケージは Django 5.2 を使用するプロジェクトに適用されます。その他の Django バージョンでは、[Secure SSO ドキュメント](/guide-customizations-and-configuration.html#sso-secure) の説明に従って、独自のサーバーコードで SSO データを生成してください。

#### コメントテンプレートでパッケージを使用する

[パッケージドキュメント](/guide-lib-django.html) の説明に従ってパッケージをインストールし、`fastcomments_django` を `INSTALLED_APPS` に追加します。次に、設定ファイルに以下の設定を追加します:

[inline-code-attrs-start title = 'FastComments の設定'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY` は [FastComments API シークレット](https://fastcomments.com/auth/my-account/api-secret) です。テンプレートや JavaScript 内に出力しないでください。

`includes/fastcomments.html` の内容をテンプレートタグに置き換えます:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

ウィジェットのログインおよびログアウトリンクは、`login` と `logout` という名前の Django URL パターンを使用します。プロジェクトで別の URL を使用している場合は、`SSO` 設定内の `LOGIN_URL` と `LOGOUT_URL` を設定してください。

このタグはリクエストからサインイン中のユーザーを読み取ります。Wagtail 管理アカウントは Django ユーザーであるため、管理画面にサインインしている編集者は、公開サイトでもそのアカウントでコメントできます。

デフォルトでは、パッケージは Django ユーザーのプライマリキーを FastComments のユーザー ID として使用します。ID、名前、アバターを他のフィールドにマッピングする方法については、パッケージドキュメントを参照してください。後で ID を変更するとユーザーと既存のコメントが分断されるため、公開前に ID を選択してください。

このテンプレートの出力にはサインイン中のユーザーのデータが含まれています。キャッシュされたテンプレートフラグメント内に配置したり、ユーザー間で共有されるページキャッシュから提供したりしないでください。