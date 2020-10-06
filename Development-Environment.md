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
Then run `pipenv shell` to enter the virtual environment

From there, you can run the following command:
```bash
python3 manage.py runserver
```
to start the development server.