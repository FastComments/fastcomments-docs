This guide adds the FastComments live commenting widget to a documentation site built with MkDocs.

MkDocs does not include a comment system. The widget is added with the `theme.custom_dir` setting, which overrides individual theme templates from a folder in your project. The installed theme is not edited.

The instructions depend on the theme set in `mkdocs.yml`:

- For Material for MkDocs (`name: material`), start with [Step 1: Configure the Overrides Folder](#mkdocs-material-step-1).
- For the themes included with MkDocs (`name: mkdocs` and `name: readthedocs`), see [Add Comments to the mkdocs and readthedocs Themes](#mkdocs-built-in-themes).

The maintainers of Material for MkDocs have announced that the theme reaches end of life on May 5, 2027 ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). The steps in this guide apply to version 9.

This guide requires a FastComments account. [You can create an account here.](https://fastcomments.com/auth/tenant-signup?packageId=flex)
