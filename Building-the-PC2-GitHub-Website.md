PC&sup2; uses [GitHub.IO](xxx) to build its [github.io website](https://pc2ccs.github.io/).  

The PC&sup2; github.io website is a set of static web pages which are dynamically created (updated) 
each time a new "build" is created.  That is, each time an update is pushed to either the "develop" or "master" branch, a new (set of) web pages is built.

Building the web pages is done by a tool called [Hugo](https://gohugo.io/).  Hugo is invoked as one of the steps in the PC&sup2; [[Continuous Integration and Deployment (CI CD)]] process, which is controlled by the file _.gitlab-ci.yml_.  (Specifically, this file gets executed (on [GitLab](https://gitlab.com/)) each time a GitHub change invokes the PC&sup2; GitLab build pipeline, and the file contains an invocation of Hugo as part of its "deploy" stage.)

Hugo reads a set of files under the folder **pc2v9/website** to determine what the content of the web pages should be and how the pages should be formatted. Details of the complete Hugo directory structure under **/website** can be found [here](https://gohugo.io/getting-started/directory-structure/), but the following are the most relevant for the PC&sup2; website:

* **/content** : contains [Markdown](https://guides.github.com/features/mastering-markdown/) files describing the basic content of each of the main PC&sup2; website pages. _These are the files that one would edit to change the basic contest of a given web page._[1]  Content pages (Markdown files) for the website currently include:
  * **_index.md**: the main "home page" for the website.
  * **all-builds.md**: a page containing links to PC&sup2; builds in chronological order.
  * **current.md**: a page with links to the most recent **stable public release**, **next release candidate**, and **most recent nightly** builds. This page also contains a link for downloading the current PC&sup2; Contest Administrator's Guide.
  * **previous.md**: a page with links to previous stable versions of PC&sup2;.

* **/layouts**: contains [Hugo HTML _templates_](https://gohugo.io/templates/) defining the static appearance of the web pages.  For the PC&sup2; website, these templates are stored as Hugo [shortcodes](https://gohugo.io/content-management/shortcodes/) contained in subfolder **/layouts/shortcodes**.

* **/static**: holds files that are applied statically ("as-is", without modification) to the web page.  This folder includes subfolders **/doc**, which holds documents such as the PC&sup2; Contest Adminstrator's Guide (linked from the **Current Downloads** page), and **/img**, which holds image files, such as the PC&sup2; logo, which are displayed in various web pages.

In addition to creating each of the pages defined under **/content** and laying them out as described under **/layouts**, Hugo arranges that pages (files) listed under **/content** automatically appear as selectable items in the web page's left-nav bar.  Each page file under **/content** normally includes a Markdown "table" containing general information about the page; Hugo uses this table to obtain information for building the left-nav bar.  A typical example of a web page Markdown file table is:
```
---
title: "Home"
description: "Programing Contest Control (PC^2) system implemented by the PC^2 Development Team for use at the ICPC World Finals and other programming contests"
date: 2019-11-12T21:10:52+01:00
draft: false
weight: 1
icon: fas fa-home
---
```
This table, which comes from the **/content/_index.md** file, causes Hugo to add a left-nav bar item named **Home** which links to the **_index.md** page.   See the Hugo documentation for further information on exactly how this table is used by Hugo.

---------
[1] It is important to understand that, while the PC&sup2; github.io website actually exists as a separate repository which is visible in the **pc2ccs** organization (specifically, it is the repository https://github.com/pc2ccs/pc2ccs.github.io), one should NOT clone that repository nor attempt to edit any files within it.  This is because _that repository is dynamically regenerated, each time a PC&sup2; "build" occurs_.  The proper way to update the PC&sup2; github.io website is to edit files under **/website** in the **pc2v9** repository.


    