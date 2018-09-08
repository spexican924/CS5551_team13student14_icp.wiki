Jack Goza 

7 Sept 2018

Class Id: 14

ICP 3 forced us to work with two different APIs and integrate their data into a given example program. The first api was the IBM Watson text to speech API. After signing up for an account, I integrated the API into the code as seen in the image below. (The image below is really zoomed in so that it did not include my api key. Apologizes for the forced perspective).

![](https://github.com/spexican924/CS5551_team13student14_icp/blob/master/ICP3/doc/Screen%20Shot%202018-09-07%20at%207.14.47%20PM.png)

We were also instructed to integrate with the NutritionIX API to be able to present caloric and serving size information about a given food. My integration looked like this:

![](https://github.com/spexican924/CS5551_team13student14_icp/blob/master/ICP3/doc/Screen%20Shot%202018-09-07%20at%207.15.02%20PM.png)

Once both APIs were hooked up, the page was changed to allow space for the nutritional information to display. I also removed the annoying alert box that popped out when a food item was entered. The page without a food item entered looked like this:

![](https://github.com/spexican924/CS5551_team13student14_icp/blob/master/ICP3/doc/Screen%20Shot%202018-09-07%20at%207.14.05%20PM.png)

When a user entered a food item and pressed the button, the two new API integrations functioned well. Watson translated the food text into speech, which played audibly, and NutritionIX gave back the calorie count for a standard serving and the serving size.

![](https://github.com/spexican924/CS5551_team13student14_icp/blob/master/ICP3/doc/Screen%20Shot%202018-09-07%20at%207.14.25%20PM.png)

Code and screenshots of the work are here: https://github.com/spexican924/CS5551_team13student14_icp/tree/master/ICP3

Video of my work can be found here: https://youtu.be/PKH1dDFGFBw