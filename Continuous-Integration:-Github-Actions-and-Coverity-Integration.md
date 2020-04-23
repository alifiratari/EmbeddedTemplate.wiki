***
###  Generate a coverity project token 
***

* Sign-up [Coverity](https://scan.coverity.com/users/sign_up) (Recommended method: use sign in with github button)
![image](https://user-images.githubusercontent.com/10004438/80147031-8120a400-85bb-11ea-884c-43331d124fcb.png)
* Allow permission requests.
* Add a new project.
![image](https://user-images.githubusercontent.com/10004438/80147341-0a37db00-85bc-11ea-81ba-59b37be38079.png)
* Click (register my Github project)
![image](https://user-images.githubusercontent.com/10004438/80147445-2f2c4e00-85bc-11ea-9319-c712c80968d8.png)
* Select your repository (Example: EmbeddedIotAcademy/EmbeddedTemplate)
* Fill the form correctly and Submit it!.
* Go to [Covertity Dashboard Page](https://scan.coverity.com/dashboard) and select your project. There is a project token. We use the token for integration.
![image](https://user-images.githubusercontent.com/10004438/80148286-7c5cef80-85bd-11ea-9b6f-8de6b875c9bd.png)


***
###  Add coverity project token to Github Secrets. 
***
* We must add coverity project token for using in Github Actions. 