カスタムJavaScriptは、すべてのワークスペースと言語を含むプロジェクト全体に適用されます。一部の記事にのみコメントを表示するには、[Step 2](#document360-add-javascript) のコード内の `shouldShowComments` 関数を置き換えてください。この関数は記事のパスを受け取り、コメントを表示する場合は `true` を、非表示にする場合は `false` を返します。

記事のスラッグとは、そのURLの最後のセグメントのことです。例えば、`docs.example.com/docs/set-up-billing` のスラッグは `set-up-billing` です。

#### 記事を除外する

[inline-code-attrs-start title = '選択した記事のコメントを非表示にする'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### 選択した記事のみを含める

[inline-code-attrs-start title = '選択した記事にのみコメントを表示する'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### コメントをワークスペースに限定する

複数のワークスペースを持つプロジェクトでは、`docs.example.com/v1/docs/set-up-billing` のように、記事のURLにワークスペースのスラッグが含まれることがあります。`/v1/` をお使いのワークスペースのパスセグメントに置き換えてください:

[inline-code-attrs-start title = '1つのワークスペースにコメントを表示する'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

`Connections` > `Integrations` の `Code inclusion/exclusion conditions` は、インテグレーションに適用されます。`JavaScript` タブ内のコードには適用されません。