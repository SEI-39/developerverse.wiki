Sometimes it is better to test any potential changes to the application locally rather than connecting to a remote PostgreSQL server. Below are the steps needed to get a local server up and running on your personal computer.

## Getting Started

If you haven not already, make sure to have PostgreSQL installed on your local machines. You can [install it via homebrew](https://wiki.postgresql.org/wiki/Homebrew) or [download it directly to your local machine](https://www.postgresql.org/download/). Once installed, make sure that your local PostgreSQL server is up and running otherwise you will not be able to connect.

Similarly, make sure that you have Python and `pip` installed on your local machine. You can either [download it directly] (https://www.python.org/downloads/) or [install it via homebrew](https://docs.python-guide.org/starting/install3/osx/)

## Creating Your Virtual Environment

To run the server, we need to create a virtual environment and install the packages required. If you have not, [install `pipenv` using your method of choice](https://pypi.org/project/pipenv/)

To create our virtual enviornment:
1. Navigate to the `back-end` directory
2. In your terminal, enter `pipenv install`. This accomplishes two things: 1) you create the virtual environment, and 2) you install all of the dependencies the back-end needs to function properly

## Creating Your Database and Setting Up Your Environment

Now that the virtual environment is up and running, we need to create the database itself. Once again, double check that PostgreSQL is running on your local machine. Then follow the instructions in the `settings.sql`. _Note: You are not supposed to directly run this file. It is there for illustrative purposes only._ Make sure to save the information you substituted in for `DB_NAME`, `DB_USER`, and `DB_PWD`.

When you have finished creating the database, create a `.env` file in the `back-end` directory with the following format:

```bash
SECRET_KEY = [your secret key]

DB_NAME = [database name]
DB_USER = [database user]
DB_PWD =  [database password]

DB_HOST = 'localhost'
DB_PORT = ''

CURRENT_ENV = 'test'
```

substituting the variables as appropriate. To generate a new secret key for Django, run the following command in your terminal:

```bash
python -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
```

## Migrating Changes

Once the database is set-up, we have three steps left:
1. Run `python3 manage.py migrate` to migrate all of the settings and models from Django to your local database
2. Run `python3 manage.py createsuperuser` so that you are able to access the admin panel for your local database
3. Run `python3 manage.py runserver` to get your server up and running