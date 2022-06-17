# Django workflow and common command

## How it works?

The django architecture is simplifying how to build functionalities. I like to think of them as objects.  
Each main object/functionality leaves in an app. For example if you wanted to create an web application that would be a e-commerce you would have some products, profile info, contact-us page, wish lists ... All of those could be an app within your project. Then in each app you would have to create a template (.html file), a view in the views.py file, models (classes representing how the object is saved in the database), forms and views.

As well a manage.py file will be created that tells django how to run the app.

### superuser

Django provide a admin panel accessible by appending to the root url `/admin` where you can access additional functionality built in the django framework. To access this functionality you need to have superuser credentials and in order to do so, a superuser can access all user and provide you with the access or you can create one by typing in the terminal `python3 manage.py createsuperuser`. Then follow the steps for username, email and password.

### Base template

- The main base template called `base.html` is situated in **templates/base.html**
- This is where all the main connection to third party are made and it define the base architecture of your .html files
- This file will be connected to all other html file with an extension at the top of each html file with: `{% extends "base.html" %}`
- Note that you can create a css file for each app and connect them as you would connect base.css with base.html

### CSS

- The main css file called `base.css` is situated in **static/css/base.css**
_ This file will be connected to other html template via an extension situated at the top of each html file with: `{% load staic %}` statement.

![image](https://user-images.githubusercontent.com/73825314/174327289-919adc61-243c-4351-b360-363f515c29e1.png)

I will try to explain how an app/object/functionality is created below, but first we need to understand the main project architecture.

## Project architecture

- When a project is created with the `django-admin startproject <project-name> .` command, a folder is created at the root level with the name you have given to the project.

- In this folder you will find the `settings.py` file that host all the settings for the project:
  * secret key
  * installed apps
  * templates configuration 
  * etc ...

- As well there will be a `urls.py` file where you will need to register the url of a each app created.
  * Here we include as well the connection the the media file that host the images if needed.

## Let's create an app called home for demonstration.

- To create the app type `python3 manage.py startapp home` in the terminal

- create a folder called `templates` 
  * and in this folder create another folder having the same name of your app so here `home`
  * then create a .html file that will be your template for this app for example index.html
  * So the template will be found in **home/templates/home/index.html**
  * Add the extension at the top of the html file.

- To render your template you need to create a view.
  * Navigate to `views.py` file (of the home app in this case) and create a view like so:

![image](https://user-images.githubusercontent.com/73825314/174328096-c8a01017-c210-4dc7-84db-d57c5751c85d.png)

  * Here you can see that we have created imported some django functionality and a form.
  * We created a view called index that takes the request parameter: ``def index(request):`
  * We created a variable called template and assigned it the template path for this view: `template = 'home/index.html'`
  * We create a context variable that is a dictionary and is used to pass variable to the template. context are optional but necessary if you want to access some information from the template.
  * Then we render the view/template with `return render(request, template, context)`

- Now you need to register your view.
  * create a `urls.py` file in the home app and register your view as follow:

![image](https://user-images.githubusercontent.com/73825314/174330260-76460bf4-770d-4dbd-9de0-28d073d5c036.png)

  * Note that you need to import the views
  * Note that for any other views created in for this app they will be registered here too.

- Now you need to add your new app **home** to the `INSTALLED_APP` in settings.py

![image](https://user-images.githubusercontent.com/73825314/174330857-0972434f-9a90-410d-a23e-128be9820094.png)

- Now registered your app in the project folder urls.py:
  * `path('', include('home.urls')),`
  * Note that the path here is empty because it correspond to the home page.


That should be it ! I hope this is useful but for any question do not hesitate to reach out ;)









  


   