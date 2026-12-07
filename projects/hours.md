---
link: 'Library Hours'
permalink: /projects/hours
---

# Displaying library hours

## The short version

* Staff maintain information about library hours in a shared Google spreadsheet.
* This spreadsheet is harvested by a WordPress plugin using the Sheets API, and cached by our WordPress site into a
  series of local JSON files.
* Our WordPress theme includes data attributes in its markup wherever hours information is needed, specifying which
  location is needed and what date is needed (mostly this is the current day, but the master list of hours can specify
  a specific date).
* A javascript library is scans for these data attributes, and when necessary consults the local hours cache and
  calculates the relevant hours data for insertion into markup.

We maintain [additional information in our website documentation](https://github.com/MITLibraries/mitlib-wp-network/blob/master/docs/reference/library-hours.md), or you can check out [the MITlib Pull Hours plugin](https://github.com/MITLibraries/mitlib-wp-network/tree/master/web/app/plugins/mitlib-pull-hours).
