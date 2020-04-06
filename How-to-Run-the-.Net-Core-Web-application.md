Please follow below steps in order to setup .Net Core Web application on your local machine.

# Pre-requisites
While I started this project on my Mac, I had eventually migrated to latest Windows 10 machine. I have successfully run it on both Mac and Windows 10 so It should run on both platforms. 

At the moment, the project is configured to use SqLite 3 database so make sure you have it installed. If you want to change the database to SQL Server then you can do so. But you may have to do some code changes in the Api project which is Project#3.

# Bit about the set-up
* Project#2 is only a web application that makes call to APIs which are part of Project#3. So first you have to run Project#3 on port 5001. Once it is running, only then run the Project#2.
* I haven't had a chance yet to build the 'Register user' functionality so clicking on that link will give 'no page found' error. that's ok. In order to register user, you can call the API directly via Postman.

# How to register user via Postman
- Download Postman and make sure that in postman settings, you have "SSL Certificate verification" is set as OFF.
- Create a new POST request as below to register your user.
Note: There are password rules in place so use below password and you will be fine.

```
Request: https://localhost:5001/user/register
Type: POST`
Payload Example: 
{
"Email": "dilip@yahoo.com",
"Password":"Pa$$W0rd",
"DisplayName":"Dilip"
}
```

![](https://github.com/dilipagheda/flashcards/blob/master/screenshots/wiki/img2.PNG)

- Now, you can use this user to login via UI.

# How to setup and run API Project (Project # 3)

You first need to add a "TokenKey" in the appsettings.json as below. This key can contain any string value but make sure that is a very long string other wise you will get 500 error.

I've already committed this, so you can check out the latest.

NOTE: I have included `TokenKey` here only to make this work locally. In production, we should never include here it as it is one of the App Secret and should never be in the git repo at the first place. If this app is to be deployed in Prod, app secretes should go in the Environment variables of host container environment.
```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*",
  "TokenKey":  "token key is a very long string indeed. dont use short string"
}

```
Next you need to create your database by Running `Update-Database` command in your package manager console. see the screenshot. This creates SQLite 3 database on your local drive.

![](https://github.com/dilipagheda/flashcards/blob/master/screenshots/wiki/img1.PNG)

Now, you can run this project. Don't run it using IIS express if you want to run it on port 5001.

# How to run Project #
- Once you have API project running and you have registered a user then you can simply run this project. It should work.
- On Login page, try to login. You should be able to login at this point.





