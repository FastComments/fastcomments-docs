レート制限や課金の対象となる可能性のあるメトリクスは、[Billing Analytics Page](https://fastcomments.com/auth/my-account/analytics/billing)で確認できます。

追跡されるメトリクスの例:

- ページロード数(現在の月)
- APIクレジット(現在の月)
- 新規保存コメント数(現在の月)
- テナントユーザー
- SSOユーザー(管理者/モデレーター権限のない通常のSSOユーザー)
- SSO管理者(`isAccountOwner` または `isAdminAdmin` フラグを持つSSOユーザー - 通常のSSOユーザーとは別に課金されます)
- SSOモデレーター(`isCommentModeratorAdmin` フラグを持つSSOユーザー - 通常のSSOユーザーとは別に課金されます)
- モデレーター
- ドメイン

固定プラン(`Mini`、`Plus`、`Business`、および旧プランの `Creators` と `Pro`)の場合、これらのメトリクスは、アカウントの上限に近づいているか、達しているかを知るための目安として機能します。

`Flex` プランの場合、このページには**次の**請求書に対する現在の使用状況のコスト内訳が表示されます。これにより、実際に請求が発生する前に、どのように課金されるかを簡単に把握できます。過去の請求書は [Billing History](https://fastcomments.com/auth/my-account/billing-history) で確認できます。各行の計算方法や請求書の請求時期については、[Billing guide](/guide-billing.html#how-flex-usage-is-measured)で説明されています。

`Page Loads`、`API Credits`、`New Comments Stored` のメトリクスは、最大1分遅れる場合があります。その他のメトリクスはリアルタイムです。

この情報は履歴目的で、1年間(またはテナントを削除するまで)月単位で保存されますが、UIには現在の期間のみ表示されます。