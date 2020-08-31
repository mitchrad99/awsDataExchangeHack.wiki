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

After loading the data from S3 using the boto3 library, I filter the location data a bit more for the sake of this exercise. I have decided to include users who have activity within the NYC metro area ({40.5, 41}, {-75, -73.5}