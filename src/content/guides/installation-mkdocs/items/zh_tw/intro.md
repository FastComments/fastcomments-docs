本指南說明如何將 FastComments 即時留言小工具加入以 MkDocs 建置的文件網站。

MkDocs 本身不包含留言系統。小工具是透過 `theme.custom_dir` 設定加入的，該設定會以專案中的資料夾覆寫個別主題範本。已安裝的主題本身不會被修改。

操作步驟取決於 `mkdocs.yml` 中設定的主題：

- 若使用 Material for MkDocs(`name: material`),請從[步驟 1:設定覆寫資料夾](#mkdocs-material-step-1)開始。
- 若使用 MkDocs 內建主題(`name: mkdocs` 與 `name: readthedocs`),請參閱[為 mkdocs 與 readthedocs 主題加入留言](#mkdocs-built-in-themes)。

Material for MkDocs 的維護者已宣布該主題將於 2027 年 5 月 5 日終止支援([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs))。本指南中的步驟適用於第 9 版。

本指南需要 FastComments 帳號。[你可以在此建立帳號。](https://fastcomments.com/auth/tenant-signup?packageId=flex)