White Labelingのセットアップ手順は以下の通りです:

1. 請求の処理方法を選択します。
   1. FastComments Plus、Business、または Pro では、一定数のホワイトラベルテナントまで固定料金を支払います。
   2. FastComments Flex では、テナントごと、およびそのテナントの利用量に対して支払います。
   3. どちらの場合も、各テナントの上限を設定します。
      1. 上限はテナントごとにカスタマイズできます。さらに、販売するパッケージを更新する場合でも、既存の顧客に提供済みの価格設定を変更することなく行えます。
2. FastComments.com の用語に慣れましょう:
   1. `Tenant` は「顧客」です。
   2. `TenantUser` は `Tenant` 内で一連の権限を持つ管理者です。
   3. `TenantPackage` は `Tenant` が利用可能な、上限と価格設定を持つパッケージです。
3. [API](/guide-api.html) と統合するか、[スクリプト](https://github.com/FastComments/fastcomments-code-examples/tree/master/white-labeling) を使用してテナントをオンボーディングします。