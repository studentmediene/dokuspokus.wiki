Welcome to the Dokuspokus wiki!

This meta-wiki is meant as a in-depth documentation of Dokuspokus structure and functionality.

Dokuspokus is written in [Python 3][1] with the web framework [Django][2]. If you are unfamiliar with Django and/or Python, please see the [[Learn Python and Django]] page.

The project consists of to main apps, *page* and *wiki*.

## Page
The page app is just a empty shell to wrap around our main app: wiki. The reason for this is so that we can re-use the wiki app in any Django project. This also allows us to, at a later point, to add other apps to the projects. Perhaps make the page-app the main page, and have the wiki as a sub-page of that. But, for now, the page app is just an empty shell where the wiki app is installed.

There are three important files in the page app:
* __[[settings.py|settings.py (page)]]__ - The main page's setting file
* __[[urls.py|urls.py (page)]]__ - The accessible URLs (includes the wiki app's URLs)
* __[[wsgi.py|wsgi.py (page)]]__ - A file for deploying the page app (used in both local testing and by Apache when deployed)

## Wiki
The wiki app is the main app, and where all the juicy stuff is. This is the actual wiki, and holds all of the static content (JavaScript, CSS, HTML, images etc.) and all of the logic used in the wiki.

There are six important files in the wiki app:
* __[[urls.py|urls.py (wiki)]]__ - All of the valid URL patterns in the wiki, and their respective functions
* __[[views.py|views.py (wiki)]]__ - All of the view-functions for the different URL patterns
* __[[models.py|models.py (wiki)]]__ - The database models
* __[[admin.py|admin.py (wiki)]]__ - Defines the editable models in the admin page
* __[[search_indexes.py|search_indexes.py (wiki)]]__ - Defines the searchable part of the models

And three important folders:
* __[[templates/|templates (wiki)]]__ - Holds all of the wiki's HTML-templates
* __[[static/|static (wiki)]]__ - Holds all the static content the wiki uses (JavaScript, CSS, images etc.)
* __[[utils/|utils (wiki)]]__ - Holds different utilities used in the wiki (e.g.: slugify)

[1]: https://www.python.org/
[2]: https://www.djangoproject.com/