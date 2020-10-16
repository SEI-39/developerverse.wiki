This project is created using Python, Django and PostgreSQL on the back-end, and NodeJS and ReactJS on the front-end

## Initial Downloads and Dependencies:

### Required Dependencies
1. [Python3](https://www.python.org/) *With [Pip](https://pip.pypa.io/en/stable/) installed to install packages*
2. [NodeJS](https://nodejs.org/en/)
3. [PostgreSQL](https://www.postgresql.org/)

The repository can then be cloned down with this link: *https://github.com/SEI-39/developerverse.git*
```bash
git clone https://github.com/SEI-39/developerverse.git
```

## Front-end
Install Node dependencies from the front-end directory with the following command:
```bash
npm install
```
Then run `npm start` to start the development server

## Back-end
Install Python dependencies in a virtual environment from the back-end directory:
```bash
pipenv install
```

### Environment Variables
Certain environment variables are needed for connecting to the database
Write these in a `.env` file:
```
DB_NAME=database-name
DB_USER=database-user
DB_PWD=database-password
DB_HOST=(On a development environment, this should be localhost)
DB_PORT=(On the default settings, this will be 5432)
SECRET_KEY=(This can be generated with a terminal command)
CURRENT_ENV = 'test'
```

### Database Setup
First, open the `settings.sql` file in a text editor and replace the values with those in you `.env`
To create your database, run `psql -f settings.sql` in the back-end directory

### Development Server

Then run `pipenv shell` to enter the virtual environment

From there, you can run the following commands:
```bash
python3 manage.py migrate
```
to run the initial database migrations, and
```bash
python3 manage.py runserver
```
to start the development server.