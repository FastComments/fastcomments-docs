スタイリングとウィジェットのオプションについては、[カスタマイズドキュメント](/guide-customizations-and-configuration.html)に記載されています。

コードで設定するオプションは、Smart Snippet 内の `window.fcConfigs` オブジェクト内の `tenantId` の隣に記述します。コードを必要としないオプションは、スニペットを編集することなく [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) で設定できます。

## ダーク背景

ウィジェットはページの暗い背景を検出し、明るい文字色に切り替えます。検出結果がブログのデザインと合わない場合は、コードで `hasDarkBackground` を設定してください。[ダーク背景への対応](/guide-customizations-and-configuration.html#has-dark-background)を参照してください。

## カスタム CSS

ウィジェットは iframe 内にレンダリングされるため、DropInBlog のブログデザイン設定やウェブサイトの CSS は適用されません。Widget Customization UI の `Custom CSS` にウィジェット用のスタイルを追加するか、`customCSS` オプションで渡してください。[カスタムスタイリング](/guide-customizations-and-configuration.html#custom-css)を参照してください。