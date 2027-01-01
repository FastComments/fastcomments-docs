This section applies to posts that are not assigned to an Elementor Single Post template. The content of the post can be written in the WordPress editor or built with Elementor.

The theme's template outputs the post content followed by the comment section, and the FastComments plugin replaces the comment section. No changes in Elementor are needed. Elementor's Hello Elementor theme outputs the comment template below the content of posts and pages.

#### Page Layout

The `Page Layout` setting determines whether the theme's template is used. To check it, open the post in the Elementor editor and click the page settings icon in the top bar.

- `Theme` uses the layout defined by the theme, which includes the comment section if the theme has one.
- `Default` uses the layout selected in Elementor's site settings.
- `Elementor Canvas` and `Elementor Full Width` output only the content built in Elementor, with or without the site's header and footer. They do not output the comment section.

If comments are missing on a post or page that uses `Elementor Canvas` or `Elementor Full Width`, select `Theme`, or add comments with the [HTML widget](#elementor-html-widget).
