In order to protect the project in the project folder settings.py, the `SECRET_KEY` and `DEBUG` variable have been set up to fetch the variable in the environment.

![settings.py](https://github.com/Tom-Nagy/together-hackathon-june-22/blob/main/documentation/wiki-images/security-settings.png)

You can set those variables by adding them to your workspace in GitPod or by creating an env.py file.
I have done the later as you can see below!

![env.py file](https://github.com/Tom-Nagy/together-hackathon-june-22/blob/main/documentation/wiki-images/env-settings.png)

The only thing you need to do is to create the `env.py` file and copy paste the following code and replace the secret key value by one that you can get on this website ==> [secretkey generator Djecrety](https://djecrety.ir/)

```python

import os

os.environ.setdefault('SECRET_KEY', '<secret key value>')
os.environ.setdefault('DEVELOPMENT', 'True')

```