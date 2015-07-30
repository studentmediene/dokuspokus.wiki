WSGI stands for Web Server Gateway Interface, and the wsgi.py is a file Django and a webserver uses to communicate. 

Django needs this to talk to the webserver when the wiki is deployed (or when you run "python3 manage.py runserver"). Basically it works like this:

The webserver gets a response, eg.: "GET /view/akademisk_radioklubb.html", and says:
> Hey, WSGI-application, tell Django I need the file "/view/akademisk_radioklubb.html".

WSGI-application walks over to Django, and says:
> Yo, Django! The webserver needs some file called '/view/akademisk_radioklubb.html'.
> Know what the hell it's talking about?

Then Django respond:
> Howdy there WSGI-applicating, long time no see!
> I don't have any idea what the heck it's doing, but I ain't got no file called that.

The WSGI-server then walks all the way back to the webserver:
> Sorry bro, mr. Django didn't know anything about that file.

Webserver:
> Oh well, worth a shot.
> Should probably throw them an error or something..
> Thanks anyway WSGI-server!

WSGI-server:
> Anytime!

All of this of course happens within the span of a few milliseconds.

You might wonder why this line is in the file:
```python
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "page.settings")
```
A line referencing the settings.py inside the page app. That's weird, wasn't it the settings.py file that referenced this file in the first place?

Actually, yes, but it has a logic explanation. This file is used both by Django and a webserver (eg. Apache), and therefor both Django and the webserver needs to know where this file is. So thats why this file was specified in the settings.py in the page app. It is also specified in the apache configuration. But Apace, or rather the WSGI-file, must also know where Django lives.

When the webserver says "Hey, WSGI-application, tell Django ...", Apache needs to know where the WSGI-application (this file) lives. Since the webserver is a server (hence the name, webserver), and the WSGI never contacts the webserver without first being contacted by the webserver first, the WSGI-file does not need to know where the webserver lives. The webserver simply opens something called a _socet_ (never mind what it is called). You can think of this as if when the webserver talks to WSGI for the first time, it ties a rope onto itself and attaches it to WSGIs foot. When the WSGI says "Yo, Django! The webserver needs ...", WSGI needs to know where Django lives. And, since Django is NOT a server (and therefor cannot tie a rope to either itself not WSGI), Django needs to know where WSGI lives, so it can answer it after it has checked if it can give the webserver what it wants. When WSGI has gotten the response from Django it can simply follow the rope back to the webserver and deliver the answer.

And that's the story why Django and the webserver needs to know where WSGI lives, and WSGI needs to know where Django lives.