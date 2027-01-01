WordPress VIP 应用有一个生产环境，并可以有多个非生产环境。每个新环境都有一个便捷域名，即 `go-vip.net` 或 `go-vip.co` 的子域名。非生产环境可以保留其便捷域名，也可以使用自定义域名。生产环境必须使用自定义域名才能上线（[便捷域名](https://docs.wpvip.com/domains/convenience-domains/)）。

#### 数据同步

数据同步会将一个环境的完整数据库复制到另一个环境，并将源环境的域名替换为目标环境的域名（[环境之间的数据同步](https://docs.wpvip.com/databases/data-sync-between-environments/)）。数据库中包含 FastComments 插件的设置以及将插件连接到您的 FastComments 账户的令牌。从生产环境同步而来的环境会加载与生产环境相同的评论线程，因为插件是通过 WordPress 文章 ID 来标识每个线程的。

从 3.20.0 版本开始，插件会检测到站点运行在与当初连接时不同的地址上。这种检测不受域名替换的影响。插件会停止在该环境中同步评论和用户，并在 WordPress 管理后台显示一条通知，提供三个选项：

- `This is a copy`（这是一个副本）：该环境中的同步保持关闭，评论为只读。非生产环境请使用此选项。
- `The site moved`（站点已迁移）：连接迁移到此地址，同步在此恢复。旧地址上的站点将停止同步。
- `This is a new site`（这是一个新站点）：站点与 FastComments 断开连接，并重新开始设置。WordPress 中的评论会被保留。

在做出选择之前，非生产环境上的评论是只读的。在这些环境中，`wp_get_environment_type()` 返回 `development`、`staging` 或 `local`，并且插件会在除 `production` 以外的任何环境类型中，将地址发生变化的站点的评论设为只读。

该选择会存储在环境的数据库中。下一次从生产环境进行的数据同步会覆盖它，通知会再次出现。

#### 保持非生产环境只读

要在所有非生产环境中暂停 FastComments，而无需在每次数据同步后进行选择，请在 `/vip-config/vip-config.php` 中定义 `FASTCOMMENTS_SAFE_MODE`：

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

将此常量设置为 `true` 后，同步将关闭，现有评论以只读方式显示，并且不再需要该通知。在该常量为 `true` 的环境中，无法完成 FastComments 的设置。

#### 在非生产环境上测试评论发布

要测试发布评论，请在该环境中保持 `FASTCOMMENTS_SAFE_MODE` 未定义。如果其数据库是从已连接的生产环境复制而来的，请选择 `This is a new site`。然后运行设置，并将该环境连接到一个单独的 FastComments 账户，这样测试评论就不会被添加到生产环境的评论线程中。

#### 上线站点

在 VIP 控制面板中将自定义域名设置为主域名，会替换数据库中的便捷域名。如果插件是在生产环境使用其便捷域名时连接的，这就属于地址变更。访客仍然可以在生产环境中发布评论，但同步会暂停。在 WordPress 管理后台选择 `The site moved` 即可恢复同步。