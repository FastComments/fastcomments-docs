スタイリングとウィジェットのオプションについては、[カスタマイズドキュメント](/guide-customizations-and-configuration.html)に記載されています。

コードで設定するオプションは、`window.FastCommentsUI` に渡されるオブジェクトに記述します。コードを必要としないオプションは、[Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) で設定できます。

## 暗い背景

ウィジェットはページの暗い背景を検出し、明るい文字色に切り替えます。この検出がサイトのデザインと合わない場合は、コードで `hasDarkBackground` を設定してください。詳細は [Supporting Dark Backgrounds](/guide-customizations-and-configuration.html#has-dark-background) をご覧ください。

## カスタム CSS

ウィジェットは iframe 内にレンダリングされるため、Neocities サイトの CSS ファイルは適用されません。ウィジェット用のスタイルは、Widget Customization UI の `Custom CSS` に追加するか、`customCSS` オプションで渡してください。詳細は [Custom Styling](/guide-customizations-and-configuration.html#custom-css) をご覧ください。

ウィジェットのデフォルトスタイルを削除し、空の状態からスタイリングしたい場合は、[Disabling All Default Styles](/guide-customizations-and-configuration.html#no-styles) をご覧ください。