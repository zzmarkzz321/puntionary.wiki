## Available Resources
1. [Setting Up Python in Google Cloud](https://cloud.google.com/appengine/docs/standard/python/getting-started/python-standard-env)
2. [SparkPost API Documentation](https://developers.sparkpost.com/api/index.html#header-api-examples)
3. [Azure Text Analysis](https://azure.microsoft.com/en-us/services/cognitive-services/text-analytics/)
4. [Google NLP API](https://cloud.google.com/natural-language/)

## What
A service to enhance a users pun skills 

## Who
We are targetting users that would like to be punny and annoy their friends to whole new level

## How
We will be using an NLP framework to analyze a user's sentence and determine what pun would fit the context of the user's sentence. Our service will provide a REST endpoint for users to access puns.

## RESTful Design

HTTP | URI | Action
--- | --- | ---
**GET** | http://pun-tionary.com/api/v1/puns?| Retrieves puns filtered by keywords
**POST** | http://pun-tionary.com/api/v1/puns | Create a new PUN

## Integrating the services (at a lower level)
- The python/flask application will **serve** our web page and act as a means of creating our RESTful Service. 
- These endpoints will interact with the MongoDB database.


