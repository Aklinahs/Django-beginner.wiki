Our website need four databases.

1. User : To store the data about users
2. Topic : to store the topics
3. Room : to store the created rooms of topics
4. Message : to store the comments of the room

Lets talk about one by one.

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

this should be done ideally in the beginning of a project and with an extra care. It will change the whole database schema. 

lets add new fields as we need.

So the usermodel looks like this (comment out avatar field for later complete)

![image](https://user-images.githubusercontent.com/33391568/172309481-3540132a-a652-4b86-ad92-a8fa90f7606d.png)



