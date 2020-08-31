## The model is where the majority of the contact-tracing is occurring. This model is in python, hosted on AWS Sagemaker. While it is not a 'trainable' model, I struggled to find a better place to host and schedule the routine running of the model in the AWS environment.



### Model Inputs:
* 'UserDatabase.csv' from my S3 bucket, as has been collected through user interaction on the [WebApp](https://github.com/mitchrad99/awsDataExchangeHack/wiki/WebApp). 

* * (Every time a user interacts on the app, the data is collected into a DynamoDB. Daily, before the model is run, the newly collected data is fed through an AWS Data Pipeline into S3.)

'Location_Data.csv' from my S3 bucket. This is the resulting dataset of the [Athena query](https://github.com/mitchrad99/awsDataExchangeHack/wiki/Data) on the Data Exchange data.


### Model Output: