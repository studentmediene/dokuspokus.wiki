Welcome to the Dokuspokus wiki!

This meta-wiki is meant as a in-depth documentation of Dokuspokus structure and functionality.

Dokuspokus(DP) is written in [Python 3][1] with the web framework [Django][2]. The structure of DP is a pretty straightforward Django structure. If you are unfamiliar with Django, please see the [learn Django and Python] page.

The project consists of to main apps, *page* and *wiki*.

## Page
The page app is just a shell to wrap around our main app: wiki. The reason for this is so that we can re-use the wiki app in any Django project. This also allows us to, at a later point, add other apps to the projects. Perhaps make the page app the main internal page, and have the wiki as a sub-page of that. But, for now, the page app is just an empty shell where the the wiki app installed.

There are three important files in the page app:
* __settings.py__ - The main page's setting file
* __urls.py__ - The accessible URLs (includes the wiki app's URLs)
* __wsgi.py__ - A file for deploying the page app (used in both local testing and by Apache when deployed)

For more info, please see: [Page App].

## Wiki
The wiki app is the main app, and where all the juicy stuff is. This is the actual wiki, and holds all of the static content (JavaScript, CSS, HTML, images etc.) and all of the logic used in the wiki.

There are six important files in the wiki app:
* __urls.py__ - All of the valid URL patterns in the wiki, and their respective functions
* __views.py__ - All of the view-functions for the different URL patterns
* __models.py__ - The database models
* __admin.py__ - Defines the editable models in the admin page
* __search_indexes.py__ - Defines the searchable part of the models

And three important folders:
* __templates/__ - Holds all the wiki's HTML-templates
* __static/__ - Holds all the static content the wiki uses (JavaScript, CSS, images etc.)
* __utils/__ - Holds different utilities used in the wiki (e.g.: slugify)

[1]: https://www.python.org/
[2]: https://www.djangoproject.com/
[3]: https://docs.djangoproject.com/en/1.8/intro/tutorial01/
[4]: http://showmedo.com/videotutorials/video?name=1100000
