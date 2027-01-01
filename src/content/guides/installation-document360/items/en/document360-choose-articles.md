Custom JavaScript applies to the entire project, including all workspaces and languages. To show comments on some articles only, replace the `shouldShowComments` function in the code from [Step 2](#document360-add-javascript). The function receives the path of the article and returns `true` to show comments or `false` to hide them.

An article's slug is the last segment of its URL. For example, the slug of `docs.example.com/docs/set-up-billing` is `set-up-billing`.

#### Exclude Articles

[inline-code-attrs-start title = 'Hide Comments on Selected Articles'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Include Only Selected Articles

[inline-code-attrs-start title = 'Show Comments on Selected Articles Only'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Limit Comments to a Workspace

In a project with more than one workspace, the article URL can contain the slug of the workspace, as in `docs.example.com/v1/docs/set-up-billing`. Replace `/v1/` with the path segment of your workspace:

[inline-code-attrs-start title = 'Show Comments in One Workspace'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

The `Code inclusion/exclusion conditions` in `Connections` > `Integrations` apply to integrations. They do not apply to code in the `JavaScript` tab.
