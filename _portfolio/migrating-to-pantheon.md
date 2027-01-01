---
title: "Migrating WordPress to Pantheon"
excerpt: "How we moved from a pet WordPress installation to a deployable application"
collection: portfolio
---

_This skips over a lot of details, but hopefully captures the main points._

### Background

* Our public-facing website, both before and after the migration, has been a multisite WordPress network, configured in
  subfolder mode. This allows for user access controls and individual control over look-and-feel questions on a section
  by section basis.
* The legacy infrastructure was a physical server on campus, managed as a "pet". No version control at the application
  level, with engineers opening terminal sessions directly to the server for uploading new theme and plugin versions.
* As a foundation to this migration, we had been standardizing the number of plugins and themes across our network. We
  reduced the number of themes from almost a dozen down to four, and the number of plugins from more than 80 to roughly
  60.


### The process

* Start with a blank WordPress application that uses [Bedrock](https://roots.io/bedrock/). Starting with Bedrock gave us
  one git repository for the entire network, which is something we did not have prior to the migration.
* Gain familiarity with [Pantheon's WebOps workflow](https://docs.pantheon.io/pantheon-workflow) as we added plugins and
  an empty theme to the codebase. Start with dummy content, created as needed without worrying about duplicating site
  content.
* Following an agreed-upon sequence of site features, we added functionality piece by piece using small pull requests
  and frequent deploys / promotions.
* Several components of the site required focused attention, either to recreate existing functionality or to identify
  the actual business requirements if a drop-in replacement was not possible.
  * Examples of this included our library hours system, and the set of custom post types and field groups which had
    evolved over time with litle documentation.
* Content was migrated in stages:
  * Initially, the goal was to gain experience with the mechanics (export / import XML files for post types on a
    site-by-site basis).
  * Intermediate steps allowed refinement of new theme templates and presentation logic, without needing to worry about
    tracking ongoing content edits in legacy site.
  * Final import was performed in the days prior to launch, in conjunection with a content freeze on legacy site.
* Inadvertently gained practice in disaster recovery processes when content import process went awry late in the weeks
  before launch.


## Additional details

- The [Github repository](https://github.com/MITLibraries/mitlib-wp-network/) includes a set of [developer-focused documentation](https://github.com/MITLibraries/mitlib-wp-network/tree/master/docs).
