Our website need four databases.

1. User : To store the data about users
2. Topic : to store the topics
3. Room : to store the created rooms of topics
4. Message : to store the comments of the room

## 1. User

User must contain following attributes
1. name
2. email
3. Bio
4. avatar

email must be unique to each user, 

Here have to create a custom user model (inherit from default user model).

go to the _base\models.py_ and create the user model

![image](https://user-images.githubusercontent.com/33391568/172293916-28bbd672-88ad-40fc-a352-56240d9dab36.png)

after creating the coustom user model, we have to tell django to use this model instead of the original django user model. update settings.py defining the `**AUTH_USER_MODEL**` property.

![image](https://user-images.githubusercontent.com/33391568/172295336-5ccc5cf3-94c7-45ae-afd7-ebb682e1ffa8.png)

To create new migrations of the user model ,
in command prompt change directory to the studybud and, activate the virtual environment. Then type and enter
**`python manage.py makemigrations`** command

Then apply the migrations using
**`python manage.py migrate`** command

register user model at admin panel. 
to view the created model in django admin panel, we have to inform it, about our new model. to do this, open the **`base\admin.py`** and add flowing code 

![image](https://user-images.githubusercontent.com/33391568/172343680-2c846789-06e7-44ac-aabd-f773402d3298.png)

after creating a data model, we can inspect it using django admin pannel. to do that, activate virtual env and go to the studybud directory.
**`python manage.py createsuperuser`** 

now enter preferred username, email and password.

this should be done ideally in the beginning of a project and with an extra care. It will change the whole database schema. 

lets add new fields as we need.

So the usermodel looks like this (comment out avatar field for later complete)

![image](https://user-images.githubusercontent.com/33391568/172309481-3540132a-a652-4b86-ad92-a8fa90f7606d.png)\

To create new migrations of the user model ,
in command prompt change directory to the studybud and, activate the virtual environment. Then type and enter
**`python manage.py makemigrations`** command

Then apply the migrations using
**`python manage.py migrate`** command

now you can open your web browser and go to the `[http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin)` and login using your email and password
