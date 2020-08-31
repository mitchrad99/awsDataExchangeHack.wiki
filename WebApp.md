The WebApp / Front End of this project serves multiple purposes:

1. User Interaction

2. Data Collection

3. Results Portrayal

For documentations' sake, we will walk through a typical use case, talking through the utilized technology as we go.

* The user will access the WebApp through the [internet](https://dev.d39m95coo0jhve.amplifyapp.com/). This is hosted using AWS Amplify. I uploaded my [file](https://github.com/mitchrad99/awsDataExchangeHack/blob/master/webapp_index.html) which includes code in html, css and javascript.

<img src=https://github.com/mitchrad99/awsDataExchangeHack/blob/master/images/Screen%20Shot%202020-08-31%20at%205.59.14%20PM.png width="800" />

* The user is immediately welcomed with a message requesting for them to input their id and whether or not they have been diagnosed with Covid-19. Depending on their answer to the second question, another set of questions comes up.
    * If they have been diagnosed, they are asked for the dates and times of diagnosis and the first appearance of symptoms.

<img src=https://github.com/mitchrad99/awsDataExchangeHack/blob/master/images/Screen%20Shot%202020-08-31%20at%206.02.38%20PM.png width="800" />
    * If they are not diagnosed, they are walked through a symptoms checklist and asked if they have had known contact with an individual who has been diagnosed. 
        * This checklist has been modeled off of the CDC guidelines and a similar daily health check that I have to complete at [The Ohio State University](https://safeandhealthy.osu.edu/daily-health-check) to go to class.

<img src=https://github.com/mitchrad99/awsDataExchangeHack/blob/master/images/Screen%20Shot%202020-08-31%20at%206.02.47%20PM.png width="800" />
* After answering all questions, they are able to either reset their answers or submit their information.

* Once the information submission button is clicked, a number of processes are triggered through an API powered by AWS Lambda. This API was created through Amazon API Gateway and:
     1. Collects all information inputted in the form, uploading to a DynamoDB table.
     2. Retrieves information from the ids.csv table ([placed in S3 during model run](https://github.com/mitchrad99/awsDataExchangeHack/wiki/Model)) relating to the id inputted by the user.
     3. Assigns all retrieved information to objects in the code which can be referred to later in the application.

* Additionally, when the submission button is clicked, the form disappears and is replaced with a personalized welcome message and dashboard for the user. This dashboard includes:
     1. The total score for the user. This is a score out of 100 with higher being more likely to be infected.
     2. A map showing locations where the user may have interacted with others who were infected.
     3. If the user has not been diagnosed but has a score above a threshold, instructions on how to find their nearest testing site.

<img src=https://github.com/mitchrad99/awsDataExchangeHack/blob/master/images/Screen%20Shot%202020-08-31%20at%206.03.08%20PM.png width="800" />