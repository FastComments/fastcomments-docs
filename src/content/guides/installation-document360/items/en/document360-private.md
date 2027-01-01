Document360's `Private` and `Mixed` reader access settings control who can open an article. They do not control access to its comments, which are stored in FastComments. By default, comment data in FastComments is publicly available.

The code in this guide does not pass the signed-in Document360 reader to FastComments. Readers of a private knowledge base comment in the same way as readers of a public one.

FastComments can authenticate commenters with Single Sign-On (SSO), and can restrict reading and writing comments to SSO users. Secure SSO requires a server that creates a signed payload for each user. FastComments does not provide a ready-made SSO integration for Document360.

See the [SSO documentation](/guide-customizations-and-configuration.html#sso) and [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).
