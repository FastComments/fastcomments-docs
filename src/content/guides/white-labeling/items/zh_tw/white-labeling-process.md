設定白標（White Labeling）的流程如下：

1. 選擇計費的處理方式。
   1. 使用 FastComments Pro、Plus 或 Business，您需支付固定金額以獲得一定數量的白標租戶（tenant）。使用 FastComments Unlimited，您支付固定金額即可擁有任意數量的租戶。
   2. 使用 FastComments Flex，您需為每個租戶及其使用量付費。
   3. 在這兩種情況下，您都可以設定每個租戶的限制。
      1. 限制可以按租戶個別自訂。此外，如果您更新所銷售的方案，也不會影響您已提供給現有客戶的定價。
2. 熟悉 FastComments.com 的術語：
   1. `Tenant` 是「客戶」。
   2. `TenantUser` 是在 `Tenant` 中擁有一組權限的管理員。
   3. `TenantPackage` 是一個包含一組限制與定價、可供 `Tenant` 使用的方案。
3. 透過我們的 [API](/guide-api.html) 或使用 [腳本](https://github.com/FastComments/fastcomments-code-examples/tree/master/white-labeling) 來為租戶完成註冊開通。