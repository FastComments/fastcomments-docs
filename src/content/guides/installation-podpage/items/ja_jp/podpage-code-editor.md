Podpageのビジュアルエディターは、ページの保存時に手書きのHTMLを書き換えることがあります。Podpageは`<>`ソースビューを埋め込みや小さなスニペット向けとして説明しており、HTMLが書かれた通りに正確に保たれる必要があるページ向けにはコードエディターを提供しています。

ページを編集した後にウィジェットが表示されなくなった場合、ビジュアルエディターがFastCommentsのコードを変更した可能性があります。これを防ぐには、ページをコードエディターに切り替えてください:

1. Podpageダッシュボードで`Pages`に移動し、カスタムページを開いて`Edit Page`をクリックします。
2. エディター上部の`Switch to the code editor`をクリックします。Podpageはページを保存し、コードエディターで再度開きます。
3. FastCommentsのコードが完全であることを確認し、完全でない場合は再度貼り付けてください。
4. `Save`をクリックします。

ビジュアルエディターに戻すと、ページが初めて保存された際にページのHTMLの一部が書き換えられたり削除されたりする可能性があります。

#### Canvasページ

`Page Style`が`Canvas`に設定されたカスタムページにはコンテンツカラムがないため、ウィジェットはページの全幅を占有します。PodpageのページはBootstrap 4を読み込むため、FastCommentsのコードを`container`クラスを持つ要素内に配置することで、ウィジェットに標準のコンテンツ幅を与えることができます:

[inline-code-attrs-start title = 'Canvasページ用のコンテナー'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- ここにFastCommentsのコードを貼り付けてください -->
</div>
[inline-code-end]