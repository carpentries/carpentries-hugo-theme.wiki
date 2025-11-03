This theme includes several page layouts and many other layouts for shortcodes, partials, and other blocks.

## Page layouts

* single: used for most general pages
* no-sidebar: similar to single, but does not include the sidebar
* [workshops](#workshops-layout): used to display the workshops feed with a card for each workshop and a filter tool in the sidebar.  By default, the filter includes options to filter by country, delivery (online or in-person), curriculum, and lesson program. The lesson program filter option can be hidden by adding the lesson program to the page's frontmatter: `lesson_program: 'SWC'`.  This will hide the redundant lesson program filter when the workshops list is on a lesson program's website.
* lessons:  used to display the lessons feed with a card for each workshop and a filter tool in the sidebar.
* front page layouts: block layout templates as defined in [/layouts/partials/blocks/templates](https://github.com/carpentries/carpentries-hugo-theme/tree/main/layouts/partials/blocks/templates)
    * select-cta: creates drop down with "Call to Action" links
    * hero: sets main image with text overlay as title and text color
    * stats: circles that highlight stats retrieved from a specified json feed.  Stats can not be nested or calculated.
    * 2-col-image-text: creates two column grid with image and text
    * logo-grid: creates grid of logos with title and copy
    * quote-slider: creates carousel slider of testimonials with quote, person name, person info, person image

* footer layouts: A set of layouts as defined in [/layouts/partials](https://github.com/carpentries/carpentries-hugo-theme/tree/main/layouts/partials) is used to build the page footer. Site definitions are provided in the site's `menus.yaml` file.  The footer appears at the bottom of every page.
    * footer: Layout that holds footer-branding, footer-menu, and footer-legal-social 
    * footer-branding: Layout for the site's logo and overview text 
    * footer-menu: Layout for series of menus across the footer of the page
    * footer-submenu: Layout for each menu in footer-menu
    * footer-legal-social: Layout for footer section containing privacy policy, license, and social media links

### Workshops layout

Workshop lists are displayed as a list of cards, with an optional feature to search/filter the list. See the [list of upcoming workshops](https://carpentries.org/workshops/upcoming-workshops/) as an example.  The layout comes from a series of steps: 

1. The workshops feed is retrieved via the GetFeed.html function.  The feed url is defined in each individual page's yaml frontmatter as `data_source`.  
2. The raw feed is parsed via the ParseWorkshop.html function into a list of entries.
3. The GetWorkshops.html function retrieves and parses the source list of workshops into a list using the above functions.
4. The [workshops](https://github.com/carpentries/carpentries-hugo-theme/blob/main/layouts/_default/workshops.html) layout uses the list `$entries` as returned by `Getworkshops.html` to build a card for each workshop.  The `card` layout is defined in [workshop/card.html](https://github.com/carpentries/carpentries-hugo-theme/blob/main/layouts/partials/workshop/card.html).

Example of yaml frontmatter for workshops page:

```
---
title: Carpentries Hosted Workshops
layout: workshops
data_source: https://feeds.carpentries.org/all_upcoming_workshops.json
hideToc: true # Optional, available to all pages in theme.  False by default. 
aliases: # Optional, available to all pages in theme 
- /carpentries_hosted_workshops/
host: The Carpentries Workshops # Optional, Restricts returned results to only the specified host
hide_sidebar_search: true # Optional, hides sidebar search.  Useful when host is identified as it may not be useful when results are limited anyways
---
```









