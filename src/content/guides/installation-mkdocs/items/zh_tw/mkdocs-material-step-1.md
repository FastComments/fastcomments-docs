在專案的根目錄(包含 `mkdocs.yml` 的資料夾)中,建立以下資料夾與空檔案:

[inline-code-attrs-start title = '檔案位置'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

在 `mkdocs.yml` 中加入以下設定:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

請將這些設定與檔案中已有的設定合併。如果 `custom_dir` 已經設定,請使用現有的資料夾而非 `overrides`。

- `site_url` 是網站發佈的位址。MkDocs 使用它來產生每個頁面的完整 URL,FastComments 則用於通知電子郵件與審核頁面中的連結。即時載入(`navigation.instant`)也需要此設定。
- `custom_dir` 是包含範本覆寫檔案的資料夾。其中的檔案會取代主題中相同路徑的檔案。
- `extra_javascript` 的路徑是相對於 `docs` 資料夾的。