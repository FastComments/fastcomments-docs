The widget may show an authorization error like the following:

<div class="screenshot white-bg">
    <div class="title">Domain Configuration Missing</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domain Configuration Missing" />
</div>

This error means the domain of the page is not in the list of domains allowed for your FastComments account.

Add the domain your MkDocs site is published to on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your account. The local preview started by `mkdocs serve` does not need to be added.
