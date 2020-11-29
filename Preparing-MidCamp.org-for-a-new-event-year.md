Each year, a combination of content entry, configuration updates and minor code changes are required to prepare the website for the coming MidCamp event.  Below follows a list of such changes as well as their motivations.  

# Overview

1. [Production content preparation](#production-content-preparation)
1. Site information
1. Homepage 
1. Menu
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

These may optionally be left unpublished, and each of these should be tagged with the appropriate `Event` taxonomy term via `field_event` to ensure appropriate contextual display.

