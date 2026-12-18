The easiest way to add FastComments to Framer is the FastComments code component. It takes no code, and it sizes itself to the comment thread, so there are no fixed heights to manage.

1. Open [FastComments on the Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) and add it to your project.
2. Drop the component on a page. To give every blog post or other CMS item its own thread, drop it on the CMS collection page template instead.
3. With the component selected, set **Tenant ID** in the properties panel on the right. You can find your Tenant ID at [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Add your site's domain to your FastComments account](https://fastcomments.com/auth/my-account/configure-domains), including your `framer.website` or `framer.app` domain if you use one, then publish your site.

<div class="screenshot white-bg">
    <div class="title">FastComments Component Properties</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="FastComments Component Properties" />
</div>

The Framer canvas shows a placeholder for the component. The live widget runs in Preview and on your published site.

The component source is on [GitHub](https://github.com/FastComments/fastcomments-framer) if you'd rather paste it into a new code file by hand.
