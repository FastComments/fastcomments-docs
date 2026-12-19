レート制限や課金の対象となる可能性のあるメトリクスは、[Billing Analytics Page](https://fastcomments.com/auth/my-account/analytics/billing)で確認できます。

追跡されるメトリクスの例:

- ページロード数(現在の月)
- APIクレジット(現在の月)
- 保存された新規コメント数(現在の月)
- テナントユーザー
- SSOユーザー(管理者/モデレーター権限のない通常のSSOユーザー)
- SSO管理者(`isAccountOwner` または `isAdminAdmin` フラグを持つSSOユーザー - 通常のSSOユーザーとは別に課金されます)
- SSOモデレーター(`isCommentModeratorAdmin` フラグを持つSSOユーザー - 通常のSSOユーザーとは別に課金されます)
- モデレーター
- ドメイン

固定プラン(`Creators`、`Pro`、および該当アカウントの場合は `Mini`、`Plus`、`Business`)では、これらのメトリクスは、アカウントの上限に近づいているか、達しているかを把握するための目安として機能します。

`Flex` プランの場合、このページには**次の**請求書に対する現在の使用状況のコスト内訳が表示されます。これにより、実際に請求される前に、どのように課金されるかを簡単に把握できます。過去の請求書は [Billing History](https://fastcomments.com/auth/my-account/billing-history) で確認できます。各行の計上方法と請求書の請求タイミングについては、[Billing guide](/guide-billing.html#how-flex-usage-is-measured)で説明されています。

`Page Loads`、`API Credits`、`New Comments Stored` の各メトリクスは、最大1分遅れる場合があります。その他のメトリクスはリアルタイムです。

この情報は履歴目的で、月単位で1年間、またはテナントを削除するまで保存されますが、UIには現在の期間のみ表示されます。