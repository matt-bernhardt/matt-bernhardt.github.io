---
title: "Library Hours"
excerpt: "<img src='/images/portfolio-library-hours.png' alt=''><br>How the MIT Libraries display hours of operation across multiple contexts without duplication of effort"
collection: portfolio
date: 2026-12-28
---

![A screenshot of the Libraries' overall schedule, with multiple rows indicating different locations and the columns showing a range of dates.](/images/portfolio-library-hours.png)

## Background

The MIT Libraries maintain about a dozen locations across our campus. Some locations, like Hayden Library, can be
visited at specific times by patrons. Others, like the Aga Khan Documentation Center, may only accept visitors by
appointment. [You can see the full list of locations here](https://libraries.mit.edu/hours/).

Each of these locations has different hours of operation, and these schedules change from semester to semester.
Additionally, each location's schedule may be subject to change - sometimes on short notice (for example when winter
weather forces the campus to close, or an outage affects the building which houses one of our locations).

Information about our schedule is shown in multiple places around our website, including:

* Our [homepage](https://libraries.mit.edu/) lists today's hours for the four primary library locations.
* Each location page ([Rotch Library example](https://libraries.mit.edu/rotch/)) includes that day's hours for that location.
* The [study spaces page](https://libraries.mit.edu/study/) lists all locations which can be used by students on campus, including that day's hours.
* Specific pages may also include relevant hours for that day ([Resource Sharing example](https://libraries.mit.edu/docs/))
* And, finally, the [Hours page](https://libraries.mit.edu/hours/) includes the overall list of all locations, with a week-long grid of hours. Users can
  navigate to any future date to see the hours which have been announced.

The organization needs a way to present accurate information about our schedule in a way that can be updated quickly,
without repeated effort.

## The short version

* Staff maintain information about library hours in a shared Google spreadsheet.
  * Dates are broken into "terms" - which are typically a semester in length but can also cover any range of dates (a
    week, a 17-day period, two months, etc.)
  * Each term includes space for every location to declare a base set of hours for a week.
  * Exceptions are supported on a separate sheet, allowing any location to provide unique hours.
  * In all cases, the contents of the spreadsheet cells are _strings_, rather than times. Examples include `10am - 4pm`,
    `Closed` or `By appt only`.
* This spreadsheet is harvested by a WordPress plugin using the Sheets API and cached by our WordPress site into a
  series of JSON files.
* Our theme includes data attributes in its markup wherever hours information is needed, specifying which location and
  what date (mostly this is the current date, but the general display includes a weekly calendar which can be stepped
  forward or back in time).
* A javascript library scans for these data attributes; when found, it consults the local hours cache and calculates the
  relevant hours data for insertion into markup.

## Additional details

We maintain [additional information in our website documentation](https://github.com/MITLibraries/mitlib-wp-network/blob/master/docs/reference/library-hours.md),
or you can check out the [MITlib Pull Hours plugin](https://github.com/MITLibraries/mitlib-wp-network/tree/master/web/app/plugins/mitlib-pull-hours).
