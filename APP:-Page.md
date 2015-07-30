The page app is just a empty shell to wrap around our main app: [[wiki|APP: Wiki]]. The reason for this is so that we can re-use the wiki app in any Django project. This also allows us to, at a later point, to add other apps to the projects. Perhaps make the page-app the main page, and have the wiki as a sub-page of that. But, for now, the page app is just an empty shell where the wiki app is installed.

There are three important files in the page app: [[settings.py|page/settings.py]], [[urls.py|page/urls.py]] and [[wsgi.py|page/wsgi.py]].

## settings.py

## url.py

## wsgi.py