The widget may show an authorization error like the following:

<div class="screenshot white-bg">
    <div class="title">Domain Configuration Missing</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domain Configuration Missing" />
</div>

This error means the domain of the page is not in the list of domains allowed for your FastComments account.

Add each domain that should load comments on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your account:

- The published address, which has the form `your-app.lovable.app`. Workspaces on the Business and Enterprise plans can use addresses of the form `app-name.workspace-subdomain.lovable.app`.
- Your custom domain, if the app has one. Lovable offers custom domains on paid plans. When a custom domain is set as the primary domain, the `lovable.app` address and the app's other domains redirect to it.
- The preview, if the widget should also load there. The preview has its own address. Open the preview in a new tab and copy the host name from the browser's address bar.

Add the full host name, including the part before `lovable.app`. Do not add `lovable.app` by itself, because other Lovable users' apps are published on the same domain.

If you change the URL subdomain in the Lovable project settings, the published app moves to a new `lovable.app` address. Add the new address to your FastComments account.
