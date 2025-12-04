# django project notes

pip install django

python -m django --version

then django-admin startproject BlogWepapp or (if the first didn't work) python -m django startproject BlogWebapp

change the directery

cd BlogWebapp

run it python manage.py runserver

i went to setting.py and added my app name in installed app

then i went to views.py and create homepage function

then i went to urls.py and added path to activate the homepage function

i runned the server python manage.py runserver

i downloaded some bootstrap templates

created templates folder inside my app not in projectname
1. coverpage.html
2. homepage.html
3. register.html
4. signin.html

then created static folder inside my app not in projectname 
for css purpose
added css from templates which i downloaded

i went setting.py 
imported os module
    linked templates -> TEMPLATES_DIR = os.path.join(BASE_DIR, 'templates'foldername) then called this variable_name in templates and dirs in square brackets

    linked static -> STATIC_DIR = os.path.join(BASE_DIR, 'static'foldername)
    under STATIC_URL i created STATICFILES = [STATIC_DIR] TO LINK IT 

then i created some function in views.py
1. def signin()
2. def register()
3. def homepage()
    ...








