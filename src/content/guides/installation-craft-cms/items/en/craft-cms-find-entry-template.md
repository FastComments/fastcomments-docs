Channel and structure sections give their entries URLs through the `Entry URI Format` setting. When Craft matches a request to an entry, it renders the section's designated `Template` and provides that template with an `entry` variable.

1. In the control panel, go to `Settings` → `Sections`.
2. Click the section whose entries should have comments, for example a blog channel.
3. Note the path in the section's `Template` setting. The template file is located in the project's `templates/` folder.

Adding the widget to this template limits comments to entries in that section. To add comments to entries in several sections, either repeat the next step in each section's template, or add the widget to a shared layout as described in [Adding the Widget to a Shared Layout](#craft-cms-shared-layout).
