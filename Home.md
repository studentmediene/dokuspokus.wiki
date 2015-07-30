Welcome to the Dokuspokus wiki!

This meta-wiki is meant as a in-depth documentation of Dokuspokus structure and functionality.

Dokuspokus(DP) is written in [Python 3][1] with the web framework [Django][2]. The structure of DP is a pretty straightforward Django structure. If you are unfamiliar with Django, please see the [[Learn Python and Django]] page.

The project consists of to main apps, *[[page|APP: Page]]* and *[[wiki|APP: Wiki]]*.

## Page
[[The page app|APP: Page]] is just a empty shell to wrap around our main app: [[wiki|APP: Wiki]]. The reason for this is so that we can re-use the wiki app in any Django project. This also allows us to, at a later point, to add other apps to the projects. Perhaps make the page-app the main page, and have the wiki as a sub-page of that. But, for now, the page app is just an empty shell where the wiki app is installed.

There are three important files in the page app:
* __[[settings.py|settings.py (page)]]__ - The main page's setting file
* __[[urls.py|urls.py (page)]]__ - The accessible URLs (includes the wiki app's URLs)
* __[[wsgi.py|wsgi.py (page)]]__ - A file for deploying the page app (used in both local testing and by Apache when deployed)

For more info, please see: [[APP: Page]].

## Wiki
[[The wiki app|APP: Wiki]] is the main app, and where all the juicy stuff is. This is the actual wiki, and holds all of the static content (JavaScript, CSS, HTML, images etc.) and all of the logic used in the wiki.

There are six important files in the wiki app:
* __[[urls.py|wiki/urls.py]]__ - All of the valid URL patterns in the wiki, and their respective functions
* __[[views.py|wiki/views.py]]__ - All of the view-functions for the different URL patterns
* __[[models.py|wiki/models.py]]__ - The database models
* __[[admin.py|wiki/admin.py]]__ - Defines the editable models in the admin page
* __[[search_indexes.py|wiki/search_indexes.py]]__ - Defines the searchable part of the models

And three important folders:
* __[[templates/|wiki/templates/]]__ - Holds all of the wiki's HTML-templates
* __[[static/|wiki/static/]]__ - Holds all the static content the wiki uses (JavaScript, CSS, images etc.)
* __[[utils/|wiki/utils/]]__ - Holds different utilities used in the wiki (e.g.: slugify)

For more info, please see: [[APP: Wiki]]

[1]: https://www.python.org/
[2]: https://www.djangoproject.com/