# List of common Django command

## `python3 manage.py runserver`
- This will run the project locally and open a 8000 port

## `python3 manage.py startapp <app-name>`
- This will create a new app

## `python3 manage.py createsuperuser`
- This will open a query to create a superuser in the console

## `python3 manage.py makemigrations --dry-run`
- Used when creating/modifying a model
- This will show all the planned migrations
- Then run `python3 manage.py makemigrations` to actually run the makemigrations

## `python3 manage.py migrate --plan`
- used when creating a new app or modifying/creating models after makemigrations.
- This will show all the planned migrate
- Then run `python3 manage.py migrate` to actually run migrate