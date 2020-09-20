# install heroku cli

It allows us to deploy our application from terminal using heroku specific commands

```python
sudo snap install --classic heroku
```

# login to heroku
```python
heroku login
```

# install gunicor
```python
pip install gunicorn
```

# create requirements.txt
```python
pip freeze > requirements.txt
```
# initialize git and add .gitignore

# commit the changes

# create app
```python
heroku create app-name
```

# push the changes to heroku
```python
git push heroku master
```

# add static root in settings.py
```python
STATIC_ROOT = os.path.join(BASE_DIR, 'staticfiles')
```
# commit the changes

# redeploy
- will be deployed successfully
- opening app will show error
- heroku logs --tail   -> to view logs files
- error-> no web process

# we need to inform heroku how to run our application
# create procfile and add the web process
```python
Procfile
web: gunicorn django_project.wsgi


```
here
- web -> process type , web declares process type will receive web traffic when deployed
- gunicorn -> command needed to run our webprocess (a way for our python code to talk to webserver which it will do via wsgi file)
- wsgi -> web service gateway interface

# commit changes and deploy
- error in allowed hosts

# add heroku app in allowed host in settings.py
```python
ALLOWED_HOSTS = ['pythoninfo.herokuapp.com']
```
# add env variables in heroku

```python
heroku config:set SECRET_KEY="abcdefgh"
```

# changes settings.py
```python
SECRET_KEY = os.environ.get('SECRET_KEY')
# SECURITY WARNING: don't run with debug turned on in production!
# DEBUG = True
DEBUG = os.environ.get('DEBUG_VALUE')
```
# commit changes and redeploy

# create database on heroku
```python
heroku addons:create heroku-postgresql:hobby-dev
```
# check database status
```python
heroku pg

# install django-heroku
```python
pip install django-heroku
```

# update settings
```python
import django_heroku
django_heroku.settings(locals())


```
# run command on heroku

```python
heroku run python manage.py migrate

```
# open bash to run command on heroku directly
```python
heroku run bash

python manage.py createsuperuser

exit
```

# run heroku app

# to view releases
```python
heroku releases
heroku rollback version_name -- to rollback to specific version
```