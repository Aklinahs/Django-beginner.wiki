uncomment the avatar at the user model.

**`avatar = models.ImageField(null=True, default='avatar.svg')`**

The imageField() is relied on third party package named pillow. So we have to download and install pillow package.

To install pillow run the following command

**`python -m pip install pillow`**

to set default image , we have to specify the link to our default image. the best practice is create a new folder in root folder (where manage.py is at). name it as static, this is the place we are going to keep all of our statics files

![image](https://user-images.githubusercontent.com/33391568/172584535-7b453d0a-15d2-4506-a58a-c6468a2415ed.png)

add preferred default avatar image here.

now we have to inform settings,py that our media files are at this folder. To do so open settings.py and following lines to the file.

**`STATICFILES_DIRS = [`**
    **`BASE_DIR / 'static'`**
**`]`**



