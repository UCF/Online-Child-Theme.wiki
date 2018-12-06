The Online Child Theme provides built-in compatibility for the plugins listed below.  The extensions or overrides provided by this theme are also noted.

Note that **this is not a comprehensive list of all plugin overrides** on the UCF Online site; additional plugin overrides are included in the Online Utilities plugin, and are [documented here](https://github.com/UCF/Online-Utilities/wiki/Plugin-Extensions-and-Overrides).

## Navigation
- [Advanced Custom Fields PRO](#Advanced-Custom-Fields-PRO)
- [UCF Degree Custom Post Type](#UCF-Degree-Custom-Post-Type)
- [UCF Degree Search Plugin](#UCF-Degree-Search-Plugin)
- [UCF News](#UCF-News)
- [UCF Post List Shortcode](#UCF-Post-List-Shortcode)
- [UCF Social Plugin](#UCF-Social-Plugin)
- [UCF Tuition and Fees Plugin](#UCF-Tuition-and-Fees-Plugin)

-----

## [Advanced Custom Fields PRO](https://www.advancedcustomfields.com/)
- Adds a custom ACF WYSIWYG toolbar called "Inline Text" that only includes simple inline text formatting tools and link insertion/deletion.  This toolbar is used on the single degree "Quote" WYSIWYG field.

  ![Inline Text WYSIWYG example](img/acf-inline-text-wysiwyg.jpg)

-----

## UCF Degree Custom Post Type
- Adds a filter for the `ucf_degree_list_sort_grouped_degrees` hook, which modifies the sort order of grouped degree lists returned by the `[degree-list]` shortcode

-----

## UCF Degree Search Plugin
- UCF Degree Picker Layout: The `inline` layout is available for use within this theme. To use, specify the `inline` layout in the `layout` attribute: `[ucf-degree-picker layout="inline"]`.

  ![](img/ucf-degree-picker-inline-layout.png)

- Typeahead modifications:
  - Markup for typeahead search suggestions has been modified to include degree thumbnails next to each degree's title, when available.

    ![](img/ucf-degree-search-typeahead-thumbs.png)
  - Typeahead footer markup has been modified to include a list of all top-level programs pages.

    ![](img/ucf-degree-search-typeahead-footer.png)
  - Typeahead scripts are disabled in favor of enqueuing Handlebars and typeahead scripts at the theme level, shared between this plugin and the UCF Post List Shortcode plugin
  - Typeahead auto initialization is disabled to allow the theme to apply custom initialization options

-----

## UCF News
- Added a custom layout for this theme, `simple`, which displays a basic list of article titles and publication dates.

  Usage: `[ucf-news-feed layout="simple"]`

  ![](img/ucf-news-layout-simple.png)

-----

## UCF Post List Shortcode
- Modified the `default` layout included by the plugin to display stories in a grid layout with thumbnails and excerpts.  Thumbnail images are wrapped in a media background container to ensure all images are of an equal height.

  ![](img/ucf-post-list-layout-default.jpg)

  This layout pulls thumbnail images using the new `post-list-default-img` image size.
- Added a new `thumbnail` layout that displays posts in a grid-like layout, with post titles and thumbnails.  Thumbnail images are wrapped in a media background container to ensure all images are of an equal height.  All list items are of equal height, regardless of the amount of vertical space the post title consumes.

  ![](img/ucf-post-list-layout-thumbnail.jpg)

  This layout pulls thumbnail images using the new `post-list-thumbnail-img` image size.
- Typeahead scripts are disabled in favor of enqueuing Handlebars and typeahead scripts at the theme level, shared between this plugin and the UCF Degree Search Plugin
- Searchable values for each person in a search-enabled `people` post list search have been modified (via the `ucf_post_list_search_localdata` hook).

-----

## UCF Social Plugin
- The `grey` color scheme for social icons provided by the UCF Social Plugin have been modified for usage in the site footer.

  ![](img/ucf-social-grey.png)

-----

## UCF Tuition and Fees Plugin
- The "Degree Plan Code meta name" option for this plugin has been overridden at the theme level to support the existing `degree_code` field name for degree plan codes.
