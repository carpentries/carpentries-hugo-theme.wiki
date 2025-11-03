This theme includes several page layouts and many other layouts for shortcodes, partials, and other blocks.

## Page layouts

* single: used for most general pages
* no-sidebar: similar to single, but does not include the sidebar
* [workshops](#workshops-layout): used to display the workshops feed with a card for each workshop and a filter tool in the sidebar.  By default, the filter includes options to filter by country, delivery (online or in-person), curriculum, and lesson program. The lesson program filter option can be hidden by adding the lesson program to the page's frontmatter: `lesson_program: 'SWC'`.  This will hide the redundant lesson program filter when the workshops list is on a lesson program's website.
* lessons:  used to display the lessons feed with a card for each workshop and a filter tool in the sidebar.

### Workshops layout

Workshop lists are displayed as a list of cards, with an optional feature to search/filter the list. See the [list of upcoming workshops](https://carpentries.org/workshops/upcoming-workshops/) as an example.

The workshops feed is retrieved via the GetFeed.html function.  





