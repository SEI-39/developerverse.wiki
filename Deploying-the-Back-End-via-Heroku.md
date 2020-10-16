You can find the deployed version of the Developer-verse application [here](https://developer-verse.herokuapp.com/). Please keep in mind that since there is not route to the database on the root directory, a 404 error will be returned.

## Getting Started

### Setting Up the Code

After creating the Django app, I navigated to the `settings.py` file within the `developerverse_project` subdirectory and changed the following options:

```Python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'developerverse',
        'USER': 'developerverse_user',
        'PASSWORD': os.getenv("DB_PWD"),
        'HOST': os.getenv("DB_HOST"),
        'PORT': os.getenv("DB_PORT")
    }
}
```

We use a remote PostgreSQL database hosted with Heroku and AWS for our deployed application, so we changed the default engine.

Inside the `back-end` folder, I installed the following packages to our virtual environment:

1. `gunicorn` - light-weight WSGI HTTP server framework we use to set-up our Django server on Heroku
2. `dj-database-url` - allows us to utilize the DATABASE_URL environmental variable found on Heroku's site
3. `whitenoise` - enables us to deploy static files (HTML, CSS, images, etc.)

Once those packages have been successfully installed, run the following code within the virtual environment shell: 

```Shell
pip freeze > requirements.txt 
```

The `requirements.txt` functions similarly to our .Pipfile and tells Heroku what packages we need to successfully run our app once it is deployed to the server.

Now we will create a `Procfile` so that Heroku knows what commands it needs to run to deploy our website. Since we are deploying a web-base API with gunicorn, we will use the following command:

```Shell
web: gunicorn developerverse_project.wsgi --log-file -
```

We will also need a file that tells Heroku our preferred runtime version of Python. Heroku has up to 5 [supported Python runtimes](https://devcenter.heroku.com/articles/python-support#supported-runtimes) depending on the version of Heroku you intend on using for your project. For this particular project, we are using Python 3.8.6. We created the `runtime.txt` file with _**nothing but the following text**_:

```txt
python-3.8.6
```

Finally, we need to make some final adjustments to the `settings.py` file.

Change the following lines of code to prepare for deployment to Heroku:

```Python

ALLOWED_HOSTS = ['.herokuapp.com']

# Add this line of code after your DATABASES variable is declared

db_from_env = dj_database_url.config(conn_max_age=500)
DATABASES['default'].update(db_from_env)
```

### Working with Heroku

Now that our code files have been successfully changed, we need to initialize an application for Heroku. Navigate to the root directory run:

```Shell
heroku create developer-verse
```

This command creates our Heroku app and adds the `Heroku` remote path to our .git file. We will now need to add environmental variables (or config variables in Heroku). You can accomplish this via the command line with `heroku config:set [var_name]`, or directly on Heroku's website under the settings page on your application.

We need to add the following environmental variables for this project to be deployed correctly:

1. SECRET_KEY, so our authentication and encryption perform as expected. _Without this the app will not deploy at all_
2. CURRENT_ENV = 'development', so our settings.py file sets the correct CORS policy and turns off debugging
3. DISABLE_COLLECTSTATIC = 1, so Django does not generate any static files (HTML, CSS, etc.). We want our server to function purely as a back-end with no front-facing UI. _NOTE: this will cause the admin panel to function poorly_

The information to connect to the remote PostgreSQL server should have been automatically generated when Heroku created the PostgreSQL database and is being fed to Heroku using the DATABASE_URL config variable.

## Deploying to Heroku

Once you have added the necessary environmental variables, run the following command to deploy the `back-end` subdirectory **only**:

```Shell
git subtree push --prefix back-end heroku master
```

Verify that the app builds correctly.

In order to make any changes via Django to the database, we need `heroku run` before our regular commands. For example, if I wanted to run my migrations I would type the following code:

```Shell
heroku run python manage.py migrate
```

The commands to make the migrations and to create a superuser follow the same syntax.
