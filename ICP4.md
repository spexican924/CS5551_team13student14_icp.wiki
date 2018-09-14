Jack Goza
14 Sept 2018
Class Id: 14

ICP 4 was a pretty standard introduction to Android programming. We were tasked with a few objectives:
1. Change the "login" logic to validate a username and password specific to us (Not actual login validation, just string comparison).
2. Change the Translate activity to allow the user to select languages from a dropdown list, which required the addition of two Android Spinners and matching list controllers.
3. Create a logout button to return to the login activity. Luckily, a floating action button was already provided in the manifest files, so the change was as simple as adding a method then adding an onClickListener to the button that triggered that method.

For item 1, all that was needed was a change in the strings the "login" was being validated against.
![](https://github.com/spexican924/CS5551_team13student14_icp/blob/master/ICP4/screenshots/passwordchange.png)

For item 2, there was more work involved. This required the addition of some GUI components (two Spinners), which then had to be hooked into the back utilizing android's built in references/listeners/etc. The GUI addition looked like this:
![](https://github.com/spexican924/CS5551_team13student14_icp/blob/master/ICP4/screenshots/contenttranslate.png)

Once the spinners were in the xml files, I wrote the code to initialize them upon Activity creation. Another student (thank you Rachel!) pointed out that we could query the provided API for a json array of all the language translations with their shorthand notations. I attempted that json parsing, as seen in the code [here](https://github.com/spexican924/CS5551_team13student14_icp/blob/b4198dbf15d7d2dd3ab306f673b339a50bd991c6/ICP4/TranslateApp/app/src/main/java/tutorial/cs5551/com/translateapp/TranslateActivity.java#L111), but could not get the timing right between the spinner initialization / updating them when the call completed. I only coded English and Spanish because, to be honest, the list you provided us with was a garbage png file where half the codes weren't readable. Shame. You can see the way I initialized my spinners in the figure below.
![](https://github.com/spexican924/CS5551_team13student14_icp/blob/master/ICP4/screenshots/initspinners.png)

Past the spinners the only thing left was to code the provided FAB to take the app back to the Login activity. This was accomplished fairly easily with:
1) a onClickListener:
![](https://github.com/spexican924/CS5551_team13student14_icp/blob/master/ICP4/screenshots/usingfabaslogout.png)

2) an Intent:
![](https://github.com/spexican924/CS5551_team13student14_icp/blob/master/ICP4/screenshots/backtologin.png)

All in all the app functioned really well; I was happy with how it turned out. Wish I had more than two languages but I work with what I'm provided. Full functionality: achieved.

Code link: https://github.com/spexican924/CS5551_team13student14_icp/tree/master/ICP4/TranslateApp
Video link: https://youtu.be/GiQgUOgNjKE
