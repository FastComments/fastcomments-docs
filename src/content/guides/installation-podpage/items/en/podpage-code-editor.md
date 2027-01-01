Podpage's visual editor can rewrite hand-written HTML when a page is saved. Podpage describes the `<>` source view as suitable for embeds and small snippets, and provides a code editor for pages where the HTML must stay exactly as written.

If the widget stops appearing after the page is edited, the visual editor may have changed the FastComments code. To prevent this, switch the page to the code editor:

1. In the Podpage dashboard, go to `Pages`, open the custom page, and click `Edit Page`.
2. Click `Switch to the code editor` at the top of the editor. Podpage saves the page and reopens it in the code editor.
3. Check that the FastComments code is complete, and paste it again if it is not.
4. Click `Save`.

Switching back to the visual editor can cause it to rewrite or remove parts of the page's HTML the first time the page is saved.

#### Canvas Pages

A custom page with its `Page Style` set to `Canvas` has no content column, so the widget fills the full width of the page. Podpage pages load Bootstrap 4, so the widget can be given the standard content width by placing the FastComments code inside an element with the `container` class:

[inline-code-attrs-start title = 'Container for a Canvas Page'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Paste the FastComments code here -->
</div>
[inline-code-end]
