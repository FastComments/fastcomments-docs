WordPress VIP 應用程式有一個正式環境，並可以有多個非正式環境。每個新環境都有一個便利網域，即 `go-vip.net` 或 `go-vip.co` 的子網域。非正式環境可以保留其便利網域或使用自訂網域。正式環境必須使用自訂網域才能上線（[便利網域](https://docs.wpvip.com/domains/convenience-domains/)）。

#### 資料同步

資料同步會將一個環境的完整資料庫複製到另一個環境，並將來源環境的網域替換為目標環境的網域（[環境之間的資料同步](https://docs.wpvip.com/databases/data-sync-between-environments/)）。資料庫包含 FastComments 外掛設定以及將外掛連結到您的 FastComments 帳戶的權杖。從正式環境同步而來的環境會載入與正式環境相同的留言串，因為外掛是以 WordPress 文章 ID 來識別每個留言串。

自 3.20.0 版本起，外掛會偵測到網站執行所在的位址與其原本連結時的位址不同。此偵測不受網域替換的影響。外掛會在該環境中停止同步留言與使用者，並在 WordPress 管理介面顯示一個通知，提供三個選項：

- `This is a copy`：同步保持關閉，且此環境中的留言為唯讀。請在非正式環境中使用此選項。
- `The site moved`：連結移至此位址，同步在此恢復。位於舊位址的網站會停止同步。
- `This is a new site`：網站與 FastComments 中斷連結，並重新開始設定。WordPress 中的留言會保留。

在做出選擇之前，非正式環境中的留言為唯讀。`wp_get_environment_type()` 在這些環境中會回傳 `development`、`staging` 或 `local`，而外掛會在 `production` 以外的任何環境類型中，於位址變更時將留言設為唯讀。

此選擇會儲存在環境的資料庫中。下一次從正式環境進行的資料同步會覆寫它，通知會再次出現。

#### 保持非正式環境為唯讀

若要在所有非正式環境中暫停 FastComments，而無需在每次資料同步後進行選擇，請在 `/vip-config/vip-config.php` 中定義 `FASTCOMMENTS_SAFE_MODE`：

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

將此常數設為 `true` 後，同步會關閉，現有留言會以唯讀方式顯示，且不需要通知。在此常數為 `true` 的環境中，無法完成 FastComments 的設定。

#### 在非正式環境上測試留言發佈

若要測試留言發佈，請在該環境中不定義 `FASTCOMMENTS_SAFE_MODE`。如果其資料庫是從已連結的正式環境複製而來，請選擇 `This is a new site`。然後執行設定，並將該環境連結到一個獨立的 FastComments 帳戶，如此測試留言就不會被加入正式環境的留言串中。

#### 網站上線

在 VIP Dashboard 中將自訂網域設為主要網域，會替換資料庫中的便利網域。如果外掛是在正式環境使用其便利網域時連結的，這就屬於位址變更。訪客仍然可以在正式環境上發佈留言，但同步會暫停。請在 WordPress 管理介面中選擇 `The site moved` 以恢復同步。