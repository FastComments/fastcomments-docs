The widget may show an authorization error like the following:

<div class="screenshot white-bg">
    <div class="title">Domain Configuration Missing</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domain Configuration Missing" />
</div>

This error means the domain of the page is not in the list of domains allowed for your FastComments account.

Add the domain of the frontend that renders your Storyblok stories on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your account. If the site is also served from other domains, such as staging deployments or the preview URL used by the Visual Editor, add those domains as well, or hide the widget on them as described in [The Visual Editor Preview](#storyblok-visual-editor).
