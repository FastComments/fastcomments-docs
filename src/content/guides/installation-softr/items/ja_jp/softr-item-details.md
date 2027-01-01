これらの手順はSoftr Classicアプリに適用されます。

Item Detailsブロックは、すべてのレコードを同じページ上に表示します。レコードはURLによって選択されます。例: `https://yourapp.softr.app/item-details?recordId=XXXXX`。そのページ上の1つのCustom Codeブロックがすべてのレコードに対応し、コードはレコードIDを使用してコメントスレッドを識別します。

1. Softr StudioでItem Detailsブロックを含むページを開きます。
2. Item Detailsブロックの下にブロックを追加し、`Static`を選択してから`Custom code`を選択します。
3. ブロック設定を開き、以下のコードを貼り付けます:

[inline-code-attrs-start title = 'FastComments Softr Item Details コード'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // SoftrのSEO URLは /r/ の後にレコードIDが続く形式です。
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // レコードがない場合、表示するスレッドはありません。
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

`demo`をあなたのテナントIDに置き換えてください。テナントIDは[アカウントコードページ](https://fastcomments.com/auth/my-account/get-acct-code)に表示されています。

アプリを公開し、リストから2つのレコードを開きます。各レコードにはそれぞれ固有のコメントスレッドがあります。

#### レコードURL

Softrでは、レコードのURL形式が2つドキュメント化されています。`recordId`クエリパラメータと、SEO形式 `https://yourdomain.com/page-name/SEO-slug/r/recordID` です。コードはどちらの形式からもレコードIDを読み取ります。

URLにレコードIDが含まれていない場合、コードはウィジェットを表示しません。

#### 複数のItem Detailsページを使用する場合

スレッドはページではなくレコードIDによって識別されます。2つのItem Detailsページが同じレコードを表示している場合、両方に同じコメントが表示されます。スレッドを分けたい場合は、いずれかのページで `softr-record-` プレフィックスを変更してください。詳細は[URL ID](/guide-customizations-and-configuration.html#url-id)を参照してください。