# Project Increment-2 
### Knowledge Bot 
________________________________________
  
 
### Motivation: 
These days most of the people choose online tutorials/books/articles to gain knowledge. But, most of them face issue while choosing which website is appropriate for them. Our project knowledge bot solves the issue by giving the best tutorial/article/book.  
 
### Goal: 
Knowledge Bot is a chatbot. Chatbot is a software where user communicates with Bot.  Knowledge Bot is basically a texting application. When the user asks the question, it gives the response based on his/her interest. For example, if the user asks question “which is the best tutorial for Python?”. Knowledge Bot will reply the user with the best tutorial for Python. The data requested by the user will be shown in the form of a video/link. This application is feasible to all and accessible everywhere. 
 

### Features: 

•	Created Database for storing login and register pages.
•	Youtube api implementation is done.
•	Used dialog flow for the chat implementation. 
•	Used intent, entities and fulfillment for the chat request and responses. 
•	Used webhooks for the third party api integration.
•	Made changes to the UI. 
•	Displayed the youtube links for the user.


### Implementation:

•	Created a backend file for storing the values.
 

•	Implemented Dialog flow for chat request and response.
 
•	Created a webhook to integrate the third party api.(Youtube)
 

•	Created an index.js file for the implementation of the webhook and also to get http.
 
•	Api calling is done in the index file.
 
•	Response is given for the links.
 
•	A package.json file is created to display the json format of the webhook.
 
•	A package-lock.json is created for the response back from the dialogflow.
 


•	A mongo dB connection is stablished to store all the values.
 
•	Create a apikey.js for storing the key value. 
 
•	Changed the UI for the login page.
 
•	Changed the UI for the register page.
 



### Design:
•	Created a home screen to display sign-in and sign-up options.
 
•	Sign-in page is shown as below for the user details.
 
•	If the user is not yet registered, the sign-up option is used.
 
•	Then the chatbot is displayed after the signin session once the details are validated.
 
•	Then the user request-response are displayed using dialogflow.
 
•	Then the third party api is integrated using webhooks.
 
 
•	If the request of the user is not clear, then the bot replies with a standard message.
 


### References:
•	https://www.w3schools.com/
•	https://dialogflow.com/
•	https://angular.io/guide/form-validation


