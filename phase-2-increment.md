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

 ![image](https://user-images.githubusercontent.com/61641286/77989378-41c8a580-72e4-11ea-92e6-f23cbc03bcb2.png)

•	Implemented Dialog flow for chat request and response.

 ![image](https://user-images.githubusercontent.com/61641286/77989391-4b520d80-72e4-11ea-8696-62e1742de5ab.png)

•	Created a webhook to integrate the third party api.(Youtube)

![image](https://user-images.githubusercontent.com/61641286/77989398-5311b200-72e4-11ea-8b79-43143250cd8d.png)

•	Created an index.js file for the implementation of the webhook and also to get http.

![image](https://user-images.githubusercontent.com/61641286/77989410-5b69ed00-72e4-11ea-9fb6-9f5574365dcf.png)

•	Api calling is done in the index file.

 ![image](https://user-images.githubusercontent.com/61641286/77989532-ad127780-72e4-11ea-8bbd-773bb3378ac4.png)

•	Response is given for the links.

 ![image](https://user-images.githubusercontent.com/61641286/77989539-b3085880-72e4-11ea-9929-efdc4cbabda5.png)

•	A package.json file is created to display the json format of the webhook.
 
![image](https://user-images.githubusercontent.com/61641286/77989550-b8fe3980-72e4-11ea-8670-aed790e80cdf.png)

•	A package-lock.json is created for the response back from the dialogflow.

![image](https://user-images.githubusercontent.com/61641286/77989560-be5b8400-72e4-11ea-8f7d-d2a8c2ae1a4f.png)

•	A mongo dB connection is stablished to store all the values.

 ![image](https://user-images.githubusercontent.com/61641286/77989720-18f4e000-72e5-11ea-99b6-d6dc58f6c727.png)

•	Create a apikey.js for storing the key value. 

 ![image](https://user-images.githubusercontent.com/61641286/77989730-1db99400-72e5-11ea-9199-ca47f0708c0c.png)

•	Changed the UI for the login page.
 
![image](https://user-images.githubusercontent.com/61641286/77989740-2316de80-72e5-11ea-907c-30e6f23c50d5.png)

•	Changed the UI for the register page.
 
![image](https://user-images.githubusercontent.com/61641286/77989747-28742900-72e5-11ea-9e8e-cc14e04a1254.png)

### Design:
•	Created a home screen to display sign-in and sign-up options.

 ![image](https://user-images.githubusercontent.com/61641286/77989964-b6501400-72e5-11ea-8b39-3d1f165fe9c6.png)

•	Sign-in page is shown as below for the user details.

 ![image](https://user-images.githubusercontent.com/61641286/77989975-bc45f500-72e5-11ea-8ef2-150fc3a541e5.png)

•	If the user is not yet registered, the sign-up option is used.
 
![image](https://user-images.githubusercontent.com/61641286/77989986-c23bd600-72e5-11ea-8cc6-889ebe151a93.png)

•	Then the chatbot is displayed after the signin session once the details are validated.

 ![image](https://user-images.githubusercontent.com/61641286/77989995-c7992080-72e5-11ea-9e94-537c58384bd0.png)

•	Then the user request-response are displayed using dialogflow.

 ![image](https://user-images.githubusercontent.com/61641286/77990102-134bca00-72e6-11ea-9b0a-a2b4e25cfc70.png)


•	Then the third party api is integrated using webhooks.

 ![image](https://user-images.githubusercontent.com/61641286/77990110-18a91480-72e6-11ea-91c4-0ae8f7e4f4f2.png)

•	If the request of the user is not clear, then the bot replies with a standard message.

![image](https://user-images.githubusercontent.com/61641286/77990121-1d6dc880-72e6-11ea-89f1-0a010b61a68b.png)

### References:
•	https://www.w3schools.com/

•	https://dialogflow.com/

•	https://angular.io/guide/form-validation


