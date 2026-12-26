レート制限や課金の対象となる可能性のあるメトリクスは、[課金アナリティクスページ](https://fastcomments.com/auth/my-account/analytics/billing)で確認できます。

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

固定プラン(`Creators`、`Pro`、および該当アカウントの `Mini`、`Plus`、`Business`)の場合、これらのメトリクスは、アカウントの上限に近づいているか、達しているかを知るための目安として機能します。`Unlimited` プランには上限がないため、使用状況の表示のみが行われます。

`Flex` プランの場合、このページには**次の**請求書に対する現在の使用状況のコスト内訳が表示されます。これにより、請求が発生する前にどのように課金されるかを簡単に把握できます。過去の請求書は[課金履歴](https://fastcomments.com/auth/my-account/billing-history)で確認できます。各行の集計方法や請求書の請求タイミングについては、[課金ガイド](/guide-billing.html#how-flex-usage-is-measured)で説明されています。

`Page Loads`、`API Credits`、`New Comments Stored` のメトリクスは、最大1分遅れる場合があります。その他のメトリクスはリアルタイムです。

この情報は履歴目的で、月単位で1年間、またはテナントを削除するまで保存されますが、UIには現在の期間のみ表示されます。