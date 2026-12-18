FastCommentsをFramerに追加する最も簡単な方法は、FastCommentsコードコンポーネントを使用することです。コードを書く必要がなく、コメントスレッドのサイズに自動的に合わせるため、固定の高さを管理する必要もありません。

1. [Framer MarketplaceのFastComments](https://www.framer.com/marketplace/components/fastcomments/)を開き、プロジェクトに追加します。
2. コンポーネントをページに配置します。すべてのブログ投稿やその他のCMSアイテムにそれぞれ専用のスレッドを持たせたい場合は、CMSコレクションページのテンプレートに配置してください。
3. コンポーネントを選択した状態で、右側のプロパティパネルで**Tenant ID**を設定します。Tenant IDは[fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret)で確認できます。
4. [サイトのドメインをFastCommentsアカウントに追加](https://fastcomments.com/auth/my-account/configure-domains)します。`framer.website`や`framer.app`のドメインを使用している場合は、それらも含めてください。その後、サイトを公開します。

<div class="screenshot white-bg">
    <div class="title">FastCommentsコンポーネントのプロパティ</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="FastCommentsコンポーネントのプロパティ" />
</div>

Framerのキャンバスにはコンポーネントのプレースホルダーが表示されます。実際のウィジェットは、プレビューおよび公開されたサイト上で動作します。

コンポーネントのソースコードは[GitHub](https://github.com/FastComments/fastcomments-framer)で公開されているため、手動で新しいコードファイルに貼り付けて使用することもできます。