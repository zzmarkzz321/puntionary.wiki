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

How does the service flow?
Input: User sentence
Output: a new punny sentence derived from the Input

From the Input, we will use **Google's NLP API** to analyze the text. We will be looking for two key things:
1. Entities
2. Part-of-Speech tags

After analyzing the input text, our app will gather a list of possible puns associated with the keywords in the sentence. 

A special algorithm will determine which of the puns better fits the context of the sentence. 

#### An Example of the flow
Input: "I just got back from the store and bought a can of red bull"

Breaking down the sentence, we see that **can**, **red bull**, and **store** are entities in the sentence. 

a list of puns that are indexed from these keywords is then filtered and given a score of how close they fit the context of the input sentence.

The highest score will be returned.

Output: 


### Additional Features
When adding a pun, we can analyze the input text and find the keywords (entities) in the sentence. 
