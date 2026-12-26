设置白标（White Labeling）的流程如下：

1. 选择计费处理方式。
   1. 使用 FastComments Pro、Plus 或 Business 时，您为一定数量的白标租户支付固定费用。使用 FastComments Unlimited 时，您为任意数量的租户支付固定费用。
   2. 使用 FastComments Flex 时，您按每个租户及其使用量付费。
   3. 在这两种情况下，您都可以设置每个租户的限制。
      1. 限制可以按租户进行自定义。此外，如果您更新了所销售的套餐，也不会影响您已向现有客户提供的定价。
2. 熟悉 FastComments.com 的术语：
   1. `Tenant` 是“客户”。
   2. `TenantUser` 是在 `Tenant` 中拥有一组权限的管理员。
   3. `TenantPackage` 是为 `Tenant` 提供的一组限制和定价的套餐。
3. 通过我们的 [API](/guide-api.html) 或使用 [脚本](https://github.com/FastComments/fastcomments-code-examples/tree/master/white-labeling) 来接入租户。