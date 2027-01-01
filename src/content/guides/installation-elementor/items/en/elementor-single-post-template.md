A Single Post template created in Elementor's Theme Builder replaces the theme's template for the posts it applies to. The theme's comment section is not part of an Elementor template, so the template needs Elementor's Post Comments widget. The Theme Builder and the Post Comments widget require Elementor Pro.

#### Add the Post Comments Widget

1. In the WordPress admin, go to `Elementor > Theme Builder`.
2. Select the Single Post template and click `Edit`. To create a template, click the plus sign next to `Single Post`.
3. Drag the `Post Comments` widget from the widget panel to the position where the comments should appear, such as below the `Post Content` widget.
4. In the `Content` tab of the widget, leave `Skin` set to `Theme Comments` and `Source` set to `Current Post`.
5. Click `Publish`. For a new template, add a display condition that selects the posts it applies to, and click `Save & Close`.

`Theme Comments` is the only skin the widget has. It outputs the WordPress comment template, which the FastComments plugin replaces with the FastComments widget. With `Source` set to `Current Post`, each post shows its own comment thread. With `Source` set to `Custom`, every post that uses the template shows the thread of the one post you select.

Open a published post to check the result. Add only one Post Comments widget to a template, because the plugin displays one comment widget per page.

#### If the Template Is Not Applied

A Single Post template applies only to posts that use `Default Template` in their page settings. Posts set to Canvas, Full Width, or another template do not use it, even if they match the display conditions ([Create a Single Post template](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).
