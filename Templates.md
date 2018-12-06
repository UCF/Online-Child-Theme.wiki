In addition to the templates provided by the [UCF WordPress Theme](https://github.com/UCF/UCF-WordPress-Theme/), this theme provides the templates listed below, which you can use to style posts, pages, or other custom post types.

## Navigation
- [Single Degree](#Single-Degree)
- [Single Person](#Single-Person)
- [Form Redirect Confirmation Page](#Form-Redirect-Confirmation-Page)
- [Simple Vertical](#Simple-Vertical)
- [Standard Vertical](#Standard-Vertical)
- [Standard Vertical Child Page](#Standard-Vertical-Child-Page)

-----

## Single Degree
**Post types:** Degree

![Single Degree template examples on desktop and mobile screens](img/template-single-degree.jpg)

Custom template for displaying individual degree profiles.  Custom fields are available for defining related quotes, custom badges, and other degree-specific information.

The Tuition and Fees plugin must be activated with fee data imported for the in-state/out-of-state fees box to appear.

-----

## Single Person
**Post types:** Person

![Single Person examples on desktop and mobile screens](img/template-single-person.jpg)

Custom template for displaying invididual person profiles.  Depends on the UCF People Custom Post Type plugin being installed.

If a single person is assigned a related vertical, the vertical's subnav menu will appear at the top of the page, as shown in these screenshots.

Not shown in these screenshots: email, phone, and office location information can be defined for individual people and will be displayed in the left-hand column below the person's name.

-----

## Form Redirect Confirmation Page
**Post types:** Page

![Form Redirect Confirmation Page template examples on desktop and mobile screens](img/template-form-confirmation.jpg)

Template that is intended for use on pages that are redirected to when a user submits a form requesting information for a specific program.

Not shown in these screenshots: if a catalog document URL is set for the degree that was selected in the form filled out by the user, a stylized jumbotron including a download link to the document will be shown immediately above the page content.  The submitted form must pass a GET param `label` with a value of the degree's title for this jumbotron to appear.

-----

## Simple Vertical
**Post types:** Page

![Simple Vertical examples on desktop and mobile screens](img/template-vertical-simple.jpg)

Simple verticals, like standard verticals, are intended to display a top-level collection of degrees, filterable by college, program type, area of interest, and/or tag.  Unlike standard verticals, related child posts/people cannot be assigned, and simple verticals do not have their own subnav menus.

-----

## Standard Vertical
**Post types:** Page

![Standard Vertical examples on desktop and mobile screens](img/template-vertical-standard.jpg)

Standard verticals, like simple verticals, are intended to display a top-level collection of degrees, filterable by college, program type, area of interest, and/or tag.

Standard verticals, however, are set up to allow subpages and related blog posts or people to be established, with custom URL rewrites for posts and people to prefix the vertical's URL before the slugs of the related content.  For instance, a single person named "John Doe" whose assigned related vertical is "Healthcare" would have a URL path that looks like: `/online/healthcare/person/john-doe/`; a single blog post named "My Article" under the related vertical "Healthcare" would have the path `/online/healthcare/news/my-article/`.

Additionally, standard verticals may display a custom subnavigation menu, which appears immediately below the site navigation on the vertical itself, as well as any related blog posts/people, and child pages using the Standard Vertical Child Page template.

-----

## Standard Vertical Child Page
**Post types:** Page

![Standard Vertical Child template examples on desktop and mobile screens](img/template-vertical-child.jpg)

The vertical child template is intended for subpages of a page using the "standard vertical" template.  The template itself serves no real technical purpose beyond being able to toggle custom fields for vertical children when selected.

The vertical child page template inherits the UCF WordPress Theme's `singular.php` template directly--it will behave like a standard page, except that a related vertical's subnavigation menu will be displayed at the top of the page if one is set.
