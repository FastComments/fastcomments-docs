In the WordPress admin, go to `Plugins > Add Plugin`, search for `FastComments`, click `Install Now`, and then `Activate`. Click `FastComments` in the admin menu and complete the setup, which connects the site to your FastComments account and can upload the site's existing WordPress comments. The setup, moderation, notifications, and SSO are described in the [WordPress guide](/guide-installation-wordpress.html).

After the setup is complete, the plugin replaces the output of the WordPress comment template with the FastComments widget. This applies to every place that outputs the comment template, including the theme's post template and Elementor's Post Comments widget. No FastComments code is added in Elementor.

Each post has its own comment thread, identified by the WordPress post ID. Switching between the theme's template and an Elementor template, or changing the post's URL, does not change the thread.
