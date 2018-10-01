Jack Goza  

ICP 6  

30 Sept 2018  

Class Id 14  

For ICP 6 we were tasked with building a local login/registration page for an ionic cross platform app. Since this was work I'd been doing for the past week for the project already, this was good news. Hence, I'm going to link my team's project repo for code below; if you go to the repo and look at the login/register pages, you should be able to see that I was the member that committed the code. As the committor of the code, I am representing my own work (which also is my team's work through my contribution).

There was a lot of leeway as to how to implement this code, so I went with something that checked all the ICP boxes but still looked and functioned nicely. First off we have the landing page which can take you to either the login or the register page:

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/loginOptions.png)

Upon clicking "Register" the user is directed to enter an email address, first name, last name, and password twice. The "Register" button is greyed out and not utilizable until all fields are populated.

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/registrationNoFields.png)

If the user does not enter the same password in both fields, they are prompted for re-entry.

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/badPassword.png)

Upon filling the fields successfully, the user is acknowledged as a registered user!

![](https://github.com/spexican924/CS5551_team13_Project/blob/master/screens/registered.png)

Here's a link to the code:
https://github.com/spexican924/CS5551_team13_Project/pull/15/commits/47dcc4e7ef83a1f083a25ed1412c7ebdede0972a