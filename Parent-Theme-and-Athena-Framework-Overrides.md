The Online Child Theme makes the following modifications to existing components and utilities provided by the UCF WordPress Theme or the Athena Framework:

## Navigation

- [Customizer options](#Customizer-options)
- [Quotation blockquotes](#Quotation-blockquotes)
- [Display headings](#Display-headings)
- [Page headers](#Page-headers)

-----

## Customizer options

### Subfooter Section
Allows you to specify an existing section that should be included at the bottom of most pages, immediately above the site footer (excludes single degrees, landing pages, and other non-pages).  This section can be disabled per-page.

### Default Header Form
A default form to display in headers for pages and single degrees.  Can be overridden or disabled per-page.

### Degree Catalog Thumbnail
A thumbnail to display in the jumbotron section of the [Form Redirect Confirmation Page template](Templates#Form-Redirect-Confirmation-Page) when a degree information request form has been submitted, and that degree has a Catalog URL assigned.

-----

## Quotation blockquotes

![](img/blockquote-quotation.png)

This theme includes overrides for Athena's [stylized quotation blockquote classes](https://ucf.github.io/Athena-Framework/content/typography/#stylized-quotation-blockquotes) to match the desired look+feel for the site.

### Classes

#### `.blockquote-quotation`
Class for the `<blockquote>` element.

### Usage

```html
<blockquote class="blockquote blockquote-quotation font-serif">
  <p class="mb-0">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer posuere erat a ante.</p>
  <footer class="blockquote-footer text-uppercase">Someone famous in <cite title="Source Title">Source Title</cite></footer>
</blockquote>
```

-----

## Display headings

The `.display-4` font size has been reduced slightly at the -lg breakpoint in this theme.

-----

## Page headers

Page headers have been modified significantly from the UCF WordPress Theme to accommodate design requirements for the UCF Online website:

### Header content
In lieu of a page title and optional subtitle, the Online site's headers utilize the page's title and an optional Gravity Form.  The form will default to whatever the "Default Header Form" Customizer setting is set to, but can be customized per-page or removed entirely.

Page title styling has been modified from the UCF WordPress Theme--headings are now either bold Gotham in black or white, depending on the color selected in the "Header Text Color" field for the page, with no background color.

Like in the parent theme, page header contents are still completely overridable if desired.

### Header image positioning
To account for background images that include photos of people, header image positioning is not perfectly horizontally and vertically centered in this theme.  Positioning will adjust depending on the breakpoint to help keep people's faces in view as much as possible while avoiding clipping or text overlapping.

### Header image sizes
Header images are cropped to a different set of dimensions than the UCF WordPress Theme to account for taller headers at all breakpoints.  Recommended uploaded image sizes are listed below:

**-xs:**
- For page headers that include a form: 575x750px
- For page headers that do not include a form: 575x575px

**-sm+:**
- For page headers that include a form: 1600x800px
- For page headers that do not include a form: 1600x650px
