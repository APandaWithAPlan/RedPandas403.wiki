# Welcome to the RedPandas403 wiki!

## Startup documentation for /backend directory

First, `mkdir PandaProf`

Then make sure pipenv is installed. `pip install pipenv` 

### _Make sure pipenv is added to PATH_

To start pipenv, `pipenv shell`

Install django on pipenv `pipenv install django`

Once the directory is created, then `django-admin startproject backend`

You can migrate and test the server in the backend directory with
`python manage.py migrate`
`python manage.py runserver`

## React or /frontend directory Initial Creation

Go back into root directory of project 

`npx create-react-app frontend`

and then to test
`cd frontend`
`npm start`

Finally, add /components directory to src folder to add in files.

In /frontend/src/ `mkdir components`



