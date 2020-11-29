Each year, a combination of content entry, configuration updates and minor code changes are required to prepare the website for the coming MidCamp event.  Below follows a list of such changes as well as their motivations.  

# Overview

1. [Production content preparation](#production-content-preparation)
1. [Site information](#site-information)
1. [Homepage](#homepage)
1. [Menu](#menu)
1. Topic
1. Pages/Content
    1. About
    1. Sponsor
    1. Sponsors
    1. News
    1. Organizers
    1. Accepted Sessions

# Production content preparation 

## `Event` taxonomy

The core content element of every event year on the site is the `event` taxonomy term corresponding with a given year.  

From the [`/admin/structure/taxonomy/manage/event/overview` route](https://www.midcamp.org/admin/structure/taxonomy/manage/event/overview), create a new taxonomy term for your event year with a Name like `MidCamp 2021` and a URL alias like `/2021`.

## Custom block content

Create a custom block with a name like `MidCamp 2021` and enter some basic "coming soon" type text for now (or something much better than that).  Upon save, do not save the block to any region, just ensure it exists so it can be placed via config later.

## Basic page content

Additionally, it can be helpful create some Basic page content ahead of time directly in the Production environment.  There will undoubtedly be more content required for the event, but some core pages to ensure basic site functionality include:

* About 
    * Title: `About Midwest Drupal Camp YYYY (MidCamp)`
    * URL alias: `/YYYY/about`
* Sponsor MidCamp
    * Title: `Sponsor MidCamp`
    * URL alias: `/YYYY/sponsor-midcamp`
* Schedule
    * Title: `Schedule`
    * URL alias: `/YYYY/schedule`
* Sponsor MidCamp
    * Title: `Sponsor MidCamp`
    * URL alias: `/YYYY/sponsor-midcamp`
* Sponsors
    * Title: `Sponsors`
    * URL alias: `/YYYY/sponsors`
* Schedule
    * Title: `Schedule`
    * URL alias: `/YYYY/schedule`

These may optionally be left unpublished, and each of these should be tagged with the appropriate `Event` taxonomy term via `field_event` to ensure appropriate contextual display.  If they are left unpublished, they do not even need to be populated with content at this point.

With the above content in place, developers can import the production database to their local environments and begin working while content creators simultaneously can begin populating the site content.

# Site information

The site information config at [`/admin/config/system/site-information`](https://www.midcamp.org/admin/config/system/site-information) must be updated as follows:

* Default front page: `/YYYY` (set this to the URL alias configured on the `Event` taxonomy term for the new event year).
* Site name: `MidCamp YYYY`
* Slogan: `Month DD - DD, YYYY` (i.e. `March 24th - 27st, 2021`)

These content changes will be reflected in various places throughout the site, including the homepage branding block that users first see upon entering the site.

# Homepage

The changes to [site information](#site-information) performed above will result in your new event year displaying as the homepage.  Additional configuration will be required for the menu (see below).  Though content strategy isn't fixed, at the time of this writing the only other homepage-specific content in need of configuration changes is the placement of [custom block mentioned above](#custom-block-content).

The old block should be moved from its placement on `<front>` to its dedicated path alias of `/YYYY`, while the new block should be updated to take its place.

# Menu

1. Create a menu for the new event year named like `Midcamp YYYY Navigation`
1. Set the new menu to exist on all pages, save for those with `/YYYY` paths defined for previous years (via [Block layout](https://www.midcamp.org/admin/structure/block))
1. Update prior year's menu to only show on paths matching `/YYYY` for that given year
1. Update `Basic page` content type to make this new menu available in "Menu settings"
1. Modify the `.theme` file to include relevant theme suggestions via `THEME_theme_suggestions_HOOK_alter()`