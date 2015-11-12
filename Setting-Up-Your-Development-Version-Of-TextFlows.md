# Local installation of the TextFlows project #
## Prerequisites ##

- python = 2.7.x
- pip
- virtualenv/wrapper (optional)

## Installation ##
### Creating the environment ###
Create a virtual python environment for the project.
If you're not using virtualenv or virtualenvwrapper you may skip this step.

#### For virtualenvwrapper ####
```bash
mkvirtualenv --no-site-packages textflows-env
```

#### For virtualenv ####
```bash
virtualenv --no-site-packages textflows-env
cd textflows-env
source bin/activate
```

### Clone the code ###
Obtain the url to your git repository.

```bash
git clone git@github.com:xflows/textflows.git
```

### Install requirements ###
```bash
cd textflows
pip install -r requirements.txt
```

### Configure project ###
```bash
cp mothra/__local_settings.py mothra/local_settings.py
nano mothra/local_settings.py
```

### Sync database ###
NOTE: when asked to create a superuser, answer 'no'. You will do that a little later.

```bash
python manage.py syncdb
```

### Migrate database ###
```bash
python manage.py migrate
```

### Create a superuser ###
```bash
python manage.py createsuperuser
```

### Import packages ###
```bash
python manage.py import_all
```

## Running ##
```bash
python manage.py runserver
```

## Running with debugger ##
```bash
python manage.py runserver_plus
```

Open browser to http://127.0.0.1:8000

## MAINTENANCE NOTE: ##
Everytime you pull a new version from the repository, you must run in order to import new packages.

```bash
python manage.py import_all
```