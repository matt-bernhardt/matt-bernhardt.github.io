---
title: "Migrating WordPress to Pantheon"
excerpt: "How we moved from a pet WordPress installation to a deployable application"
collection: portfolio
tags:
- wordpress
---


## The short version

_This skips over a lot of details, but hopefully you'll get the gist of it._

### Background

* Our Wordpress site is a multisite network, in subfolder mode, which allows for user access controls and individual
  control over look-and-feel questions on a section by section basis.
* The legacy infrastructure was a physical server on campus, managed as a "pet". No version control at the application
  level, with engineers opening terminal sessions directly to the server for uploading new theme and plugin versions.
* As a foundation to this migration, we had been standardizing the number of plugins and themes across our network. We
  reduced the number of themes from almost a dozen down to four, and the number of plugins from more than 80 to roughly
  60.

### The process

* Start with a blank WordPress application that uses [Bedrock](https://roots.io/bedrock/). Starting with Bedrock gave us
  one git repository for the entire network, which is something we 
* Gain familiarity with [Pantheon's WebOps workflow](https://docs.pantheon.io/pantheon-workflow) as we added plugins and
  an empty theme to the codebase. Start with dummy content, created as needed without worrying about duplicating site
  content.
* Following an agreed-upon sequence of site features, we added functionality piece by piece using small pull requests
  and frequent deploys / promotions.
* Several components of the site required focused attention, either to recreate existing functionality or to identify
  the actual business requirements if a drop-in replacement was not possible.
  * Examples of this included our library hours system, and the set of custom post types and field groups which had
    evolved over time with litle documentation.

## Additional details

- The [Github repository](https://github.com/MITLibraries/mitlib-wp-network/) includes a set of [developer-focused documentation](https://github.com/MITLibraries/mitlib-wp-network/tree/master/docs).
