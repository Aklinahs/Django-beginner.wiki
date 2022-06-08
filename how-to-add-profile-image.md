uncomment the avatar at the user model.

**`avatar = models.ImageField(null=True, default='avatar.svg')`**

The imageField() is relied on third party package named pillow. So we have to download and install pillow package.

To install pillow run the following command

**`python -m pip install pillow`**

to set default image , we have to specify the link to our default image. the best practice is create a new folder in root folder (where manage.py is at). name it as static, this is the place we are going to keep all of our statics files

![image](https://user-images.githubusercontent.com/33391568/172584535-7b453d0a-15d2-4506-a58a-c6468a2415ed.png)

add preferred default avatar image here.

now we have to inform settings.py that our media files are at this folder.

to save user uploaded content, we have to make a new folder inside the inside folder, lets name it as images and specify the path in settings.py, to do so add the following line

**`MEDIA_ROOT = BASE_DIR / 'statics/images'`**

next we have to specify the media URL to those images, so add following tine to the settings.py

**`MEDIA_URL = '/images/'`**

MEDIA_ROOT is for server path to store files in the computer.
MEDIA_URL is the reference URL for browser to access the files over Http.

We also need to configure the root directories' urls.py file

_`from django.conf import settings`_

_`from django.conf.urls.static import static`_

_`urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)`_

To create new migrations of the user model , in command prompt change directory to the studybud and, activate the virtual environment. Then type and enter 
**`python manage.py makemigrations`** command

Then apply the migrations using 
**`python manage.py migrate`** command



