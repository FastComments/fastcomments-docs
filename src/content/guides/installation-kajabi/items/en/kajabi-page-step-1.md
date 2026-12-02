Kajabi website pages and landing pages support a Custom Code block. Kajabi runs JavaScript in this block when it is wrapped in `<script>` tags, which the FastComments snippet includes.

1. From the Dashboard, open the `Website` tab and open the page in the page editor. Landing pages are listed under `Website` > `Landing Pages`.
2. Open the section where the comments should appear and click `Add block`.
3. Select `Custom Code`.
4. Paste the following code into the `Code` field.
5. Save the page.

[code-example-start config = {}; title = 'Kajabi Page Comments Code'; isFunctional = false; code-example-end]

Each page receives its own comment thread, identified by the page address.

Do not paste the snippet into the `Custom Code` area of the page `Settings` tab. Kajabi does not accept `<script>` tags in that field.
