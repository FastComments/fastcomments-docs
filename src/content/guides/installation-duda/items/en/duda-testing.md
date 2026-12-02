Duda's custom code guidelines recommend creating a backup of the site before adding custom code, and testing code on a separate test page first.

Duda's preview runs over HTTPS. The FastComments code loads its script over HTTPS, so it is compatible with the preview and the editor.

To preview a page outside of the editor's iframe, change the editor link to the following form, where `xxxxx` is the site identifier from your editor link:

[inline-code-attrs-start title = 'Duda Preview URL'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

Comment threads are identified by page URL. A thread created from a preview URL is separate from the thread on the published page, so check the final result on the published site.

Duda Support does not troubleshoot custom code. For problems with the comment widget, contact FastComments support.
