## The model is where the majority of the contact-tracing is occurring. This model is in python, hosted on AWS Sagemaker. While it is not a 'trainable' model, I struggled to find a better place to host and schedule the routine running of the model in the AWS environment.



### Model Inputs:

* 'UserDatabase.csv' from my S3 bucket, as has been collected through user interaction on the [WebApp](https://github.com/mitchrad99/awsDataExchangeHack/wiki/WebApp). 
  * A row in this table includes all answers to questions answered by the user on the web app. This includes covid positivity, symptoms, timing information, and known contact.

  * (Every time a user interacts on the app, the data is collected into a DynamoDB. Daily, before the model is run, the newly collected data is fed through an AWS Data Pipeline into S3.)

* 'Location_Data.csv' from my S3 bucket. This is the resulting dataset of the [Athena query](https://github.com/mitchrad99/awsDataExchangeHack/wiki/Data) on the Data Exchange data.

  * A row in this table represents an instance of device usage. Each row includes device_id, time, lat, long and geo_hash location.

### Model Output:

* 'ids.csv' is written to my S3 bucket. This is accessed by the webapp to display the user's individual scores, locations of concern, etc.

  * A row in this table represents all information for a single user. This includes contamination concern scores (total, symptoms and lifestyle/location-based), locations of concern, and timing information.

### Model Process:

1. After loading the data from S3 using the boto3 library, I filter the location data a bit more for the sake of this exercise. I have decided to include users who have activity within the NYC metro area ({40.5, 41}, {-75, -73.5}). Additionally, because the area is larger than a single institution, I decrease the precision of the geohashes from 12 digits to 5. If we were using this product for a single university, business, etc, we would want more digits so location precision can be higher.

2. Next, the ids table is created. This will be the output table and thus needs to include all information that could be needed on the front end WebApp. This includes: if individual is infected or suspected; when they were last infected, suspected, or tested; lat and long locations where they have interacted with infected or deeply suspected individuals; contamination likelihood scores.

3. We also create a table for locations. This table has a row for every unique geohash that appears in the locations data. The more precise the geohashes, the more rows will be in this table. Additionally, the more precise, the less likely it is that two users will appear at the same location.

4. Now, we enter into the calculation portion of the model:
  
* For each row of user input:

    * If the user is infected, update their id and all locations they have visited while infected. This will raise the potential for contamination score of these locations.
    * If the user is not infected:
       * Calculate symptom score from symptoms entered on the WebApp. These symptoms are based off the CDC guidelines with additional inspiration from the [Cleveland Clinic Covid-19 Risk Calculator](https://consultqd.clevelandclinic.org/first-of-kind-covid-19-risk-calculator-helps-predict-likelihood-of-testing-positive-and-potential-disease-outcomes/)
       * Get list of all locations the individual has visited, including information on when they arrived and left.
       * Based on these times and locations, compare to the timings of other individuals who have visited the locations. If there is overlap with an infected or deeply suspected person, the risk score for contamination for the user increases.
       * From these overlaps, scores are created for interaction with 1. Infected and 2. Suspected people.
       * If for a certain location, the scores are high enough, the location is flagged as a potentially contaminated place. The user will be notified of this through a map in the WebApp.
       * Calculate the lifestyle score from interaction times with other individuals who are infected. Then, calculate the total score: a combination of lifestyle and symptoms.
       * Finally, if the total score is above a threshold, this user is flagged as deeply suspected and their locations are consequently flagged for future users.

5. 'ids.csv' is saved to my S3 bucket to be accessed by the WebApp.

