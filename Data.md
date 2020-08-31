Data was from AWS Data Exchange. [(Linked Here)](https://console.aws.amazon.com/dataexchange/home?region=us-east-1#/subscriptions/prod-qcgfvl5bxmrnm)

This is data from Kochava Collective (https://www.kochava.com/) and was provided free to individuals working on projects relating to Covid-19.

Throughout the project, I was in contact with Garrett MacDonald at Kochava, who was very helpful with information related to the data.

***


This data set contains precision latitude/longitude coordinates for mobile devices with global geographic coverage. Each revision to the data set contains one day's worth of processed precision geo data. Data is provided via the Kochava Collective's SDK based GPS mobile device location footprint.

Data is from individuals all over the world, tracking location by longitude, latitude and geo_hash.

***

Data Dictionary/Contents:

* sha1_device_id_value VARCHAR(40)
* device_id_type VARCHAR(4)
* activity_datetime TIMESTAMP
* latitude NUMERIC(9,6)
* longitude NUMERIC(9,6)
* horizontal_accuracy DOUBLE PRECISION
* ip_address VARCHAR(40)
* country_code CHAR(2)
* country_name VARCHAR(256)
* geo_hash VARCHAR(12) (Precision within 10 meters)
* consent VARCHAR(12)

For the sake of the project, I used a single day's worth of data. I imported this single data set into S3 using AWS Glue.

Here are some images of the settings I used for this process:

<img src=https://github.com/mitchrad99/awsDataExchangeHack/blob/master/images/Screen%20Shot%202020-08-31%20at%202.45.25%20PM.png width="600" />
<img src=https://github.com/mitchrad99/awsDataExchangeHack/blob/master/images/Screen%20Shot%202020-08-31%20at%202.45.33%20PM.png width="600" />
<img src=https://github.com/mitchrad99/awsDataExchangeHack/blob/master/images/Screen%20Shot%202020-08-31%20at%202.45.38%20PM.png width="600" />
<img src=https://github.com/mitchrad99/awsDataExchangeHack/blob/master/images/Screen%20Shot%202020-08-31%20at%202.45.43%20PM.png width="600" />
<img src=https://github.com/mitchrad99/awsDataExchangeHack/blob/master/images/Screen%20Shot%202020-08-31%20at%202.45.53%20PM.png width="800" />


***

Once the data had been successfully saved into my S3 bucket, I used Amazon Athena to query down to the data I specifically needed for the solution.

The code for my query can be viewed in-depth [here](https://github.com/mitchrad99/awsDataExchangeHack/blob/master/athena_query.sql).

Essentially, this query shaves the dataset into only entries from people who have more than 20 entries in the US. This lowered the number of individual users in the dataset to around 15,000. Finally, for the sake of the hackathon, I filtered down to the data of 1,000 random individuals who had fit the criteria. This was my final dataset which is fed to the model.

The dataset is saved to my S3 bucket, where it can be accessed by the model in future steps.

***

In the future, the next step would be to automate the updating of data from the data source. I am only using a single day's data for my demonstration, but for a robust tool, this updating would need to be occurring frequently. As I will share in my video, the main goal of this project is to demonstrate an opportunity that could be utilized by institutions that have access to location data. In a final version of this project, the data from Kochava would be replaced with a different collection from a different source.