Each year, a combination of content entry, configuration updates and minor code changes are required to prepare the website for the coming MidCamp event.  Below follows a list of such changes as well as their motivations.  

# Overview

1. [Production content preparation](#production-content-preparation)
1. [Site information](#site-information)
1. [Homepage](#homepage)
1. [Menu](#menu)
1. [Pages and site content](#pages-and-site-content)
    1. [Topic content](#topic-content)
    1. [About](#about)
    1. [Sponsor](#sponsor)
    1. [Sponsors](#sponsors)
    1. [News](#news)
    1. [Organizers](#organizers)
    1. [Accepted Sessions](#accepted-sessions)
    1. [Jobs](#jobs)
    1. [Custom code](#custom-code)
1. [Session Submission](#session-submission)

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
* Schedule
    * Title: `Schedule`
    * URL alias: `/YYYY/schedule`
* Sponsor MidCamp
    * Title: `Sponsor MidCamp`
    * URL alias: `/YYYY/sponsor-midcamp`
* Sponsors
    * Title: `Sponsors`
    * URL alias: `/YYYY/sponsors`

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

# Pages and site content

As a general rule, ensure your content is tagged to the current `Event` taxonomy term (via `field_event`), or that its URL alias is set to begin with `/YYYY` for your given year

## Topic content

The `Topic` content type should be updated so that the current year's `Event` taxonomy term is set by default.  Set this at the [`/admin/structure/types/manage/topic/fields/node.topic.field_event`](https://www.midcamp.org/admin/structure/types/manage/topic/fields/node.topic.field_event) route.

## About

This content was [addressed above](#basic-page-content).  Once published and populated with content, this should be added to the new menu for the current event year, typically as the first top-level item.

## Sponsor

This content was [addressed above](#basic-page-content).  Once published and populated with content, this should be added to the new menu for the current event year, typically as the first top-level item.

## Sponsors

This content was [addressed above](#basic-page-content).  Once published and populated with content, this should be added to the new menu for the current event year, typically as a child item of the Sponsor page (above).  

With the appropriate URL alias set (as described above), this page will automatically be populated with several Views displays per configuration on the Block layout page.  These blocks should be something like "Core Sponsors," "Supporting Sponsors" and "In-Kind Sponsors."  Sponsors for the current event year should automatically appear here once they are created and assigned sponsorship levels.

## News

The News page for MidCamp.org is a simple Views page controlled at [`/admin/structure/views/view/news`](https://www.midcamp.org/admin/structure/views/view/news).  To create a new page for a new event year, simply duplicate the latest display and update the following settings:

* Page Settings
    * Path: `/YYYY/news`
    * Menu: The newly created menu for the event year
* Filter Criteria
    * Content: Event: Set to the new `Event` taxonomy term for the given event year

Once created, this will automatically populate with `Article` content tagged as `News` and including the relevant `Event` term

## Organizers

The Organizers page for MidCamp.org is a simple Views page controlled at [`/admin/structure/views/view/organizers`](https://www.midcamp.org/admin/structure/views/view/organizers).  To create a new page for a new event year, simply duplicate the latest display and update the following settings:

* Display name: `YYYY Organizers`
* Page Settings
    * Path: `/YYYY/organizers`
    * Menu: The newly created menu for the event year
* Filter Criteria
    * User: Organizer year: Set to the new `Event` taxonomy term for the given event year

Once created, this will automatically display `User` entities who have been assigned the relevant `Event` term in `field_organizer_year`

## Accepted Sessions

Consistent with the two displays mentioned previously, this is controlled by Views pages configured at [`/admin/structure/views/view/sessions`](https://www.midcamp.org/admin/structure/views/view/sessions).  To create the new page for your event year, duplicate the latest display and update the following settings:

* Display name: `Accepted YYYY`
* Page Settings
    * Path: `/YYYY/accepted-sessions`
    * Menu: The newly created menu for the event year
* Filter Criteria
    * Content: Event: Set to the new `Event` taxonomy term for the given event year

## Jobs

The `Jobs` content type references `Sponsor` content tagged with the latest event year by way of `field_sponsor_company` and the View which filters its content: `sponsor_company_field_filter`.  This view must be updated to target the new event year's taxonomy term ID.

## Custom Code

There is some tragic code doing tragic things like hard-coding taxonomy term IDs to keep contextual Views arguments functioning where there otherwise are none.  An example of this is in `web/modules/custom/midcamp_utility/midcamp_utility.module`:

```php
/**
 * Implements hook_views_pre_view().
 */
function midcamp_utility_views_pre_view(ViewExecutable $view, $display_id, array &$args) {
  /*
   * Ensure the Event Venue, Sponsors views get the correct argument when contextual filters not available.
   * Set `$event_default` to the current active event term ID.
   */
  $event_default = '231';
  $event_views = ['event_venue', 'event_sponsors'];
  if (in_array($view->id(), $event_views)) {
...
        $view->setArguments([$tid]);
...
```

There is also a similar instance in `midcamp_utility_entity_view_mode_alter()` in that same module.  This is targeting 2020 and 2021 term IDs since they are remote events and setting the view mode appropriately.  Ensure these are updated to the current event year's term ID until this gets cleaned up and done a better way.

## Session Submission

1. Clone the most recent "Submit a session" page
    - Update the dates
    - Re-add the link to `/node/add/topic`
    - Review the content
    - Save the page as unpublished for review.
1. Update permissions 
  - At `/admin/config/people/accounts`, set ` Who can register accounts?` to `Visitors`
  - At `/admin/people/permissions`, set `Topic Proposal: Create new content` to `Anonymous Users`
1. Publish the page
1. Update the redirect to `/submit-session` to `/YYYY/submit-session`
1. Go to `admin/structure/views/view/sessions/edit/user_sessions` and change the Event filter to the current year.

### Closing Session Submission

1. Edit the current year Event term to remove or change the “Submit a Session” call to action.
1. Reset permissions
  - At `/admin/config/people/accounts`, change `Who can register accounts?` to `admin only`
  - At `/admin/people/permissions`, change `Topic Proposal: Create new content` to only `Content Editor` and `Administrator`
1. Edit `/submit-session` 
  - Update the content and remove the CTA button on the page
  - Change the menu position to put it under `/schedule`
