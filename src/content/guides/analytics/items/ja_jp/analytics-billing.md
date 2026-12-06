レート制限や課金の対象となる可能性のあるメトリクスは、[Billing Analytics Page](https://fastcomments.com/auth/my-account/analytics/billing)で確認できます。

追跡されるメトリクスの例:

- ページロード数(当月分)
- APIクレジット(当月分)
- 新規保存コメント数(当月分)
- テナントユーザー
- SSOユーザー(管理者/モデレーター権限のない通常のSSOユーザー)
- SSO管理者(`isAccountOwner` または `isAdminAdmin` フラグを持つSSOユーザー - 通常のSSOユーザーとは別に課金されます)
- SSOモデレーター(`isCommentModeratorAdmin` フラグを持つSSOユーザー - 通常のSSOユーザーとは別に課金されます)
- モデレーター
- ドメイン

固定プラン(`Mini`、`Plus`、および旧 `Creators` と `Pro`)では、これらのメトリクスは、アカウントの上限に近づいているか、達しているかを知るための目安として機能します。

`Flex` プランの場合、このページには**次回**の請求書に対する現在の使用量のコスト内訳が表示されます。これにより、実際に請求が発生する前に、どのように課金されるかを簡単に把握できます。過去の請求書は [Billing History](https://fastcomments.com/auth/my-account/billing-history) で確認できます。各行の集計方法や請求書の請求タイミングについては、[Billing guide](/guide-billing.html#how-flex-usage-is-measured)で説明されています。

`Page Loads`、`API Credits`、`New Comments Stored` の各メトリクスは、最大1分遅れる場合があります。その他のメトリクスはリアルタイムです。

この情報は履歴のために月単位で1年間、またはテナントを削除するまで保存されますが、UIには現在の期間のみ表示されます。