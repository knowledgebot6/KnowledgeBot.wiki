# phase 3 increment

### CONTENTS

1.	INTRODUCTION

2.	PROJECT PROPOSAL 

3.	PROJECT THEME

4.	PHASES

i.	Phase-1

ii.	Phase-2

iii.	Phase-3

    5. IMPLEMENTATION

    6. UML DIAGRAMS

    7. SCREENSHOTS

    8. REFERENCES


### Introduction:
A chatbot is a software application used to conduct online chat conversation via text or text-to-speech, of providing direct contact with a live human agent. Designed to convincingly simulate the way a human would behave as a conversational partner, chatbot systems typically require continuous tuning and testing, and many in production remain unable to adequately converse or pass the industry standard Turing test. The term "Chatbot" is to describe these conversational programs. 
Chatbots are typically used in dialog systems for various purposes including customer service, request routing, or for information gathering. While some chatbot applications use extensive word-classification processes, Natural Language processors, and sophisticated AI, others simply scan for general keywords and generate responses using common phrases obtained from an associated library or database.
Today, most chatbots are accessed on-line via website popups, or through virtual assistants such as Google Assistant, Amazon Alexa, or messaging apps such as Facebook Messenger or WeChat. Chatbots are typically classified into usage categories that include e-commerce, education, entertainment, finance, health, news and productivity.
 

### Project proposal:

These days most of the people choose online tutorials/books/articles to gain knowledge. But, most of them face issue while choosing which website is appropriate for them. Our project solves the issue by giving the best tutorial/article/book. 
Knowledge Bot is a chatbot. Chatbot is a software where user communicates with Bot.  Knowledge Bot is basically a texting application. When the user asks the question, it gives the response based on his/her interest. For example, if the user asks question “which is the best tutorial for Python?”. Knowledge Bot will reply the user with the best tutorial for Python. The data requested by the user will be shown in the form of a video/link. This application is feasible to all and accessible everywhere. 

### Project Theme:

KnowledgeBot is basically designed for making it easy to find all the required data at a place. When the user asks for a data, they can access either videos or google links at the same place. They also have references for several language tutorials and their installations too.

### Phases:

i.	Phase-1:

	Created sign-in and sign-up pages to access the KnowledgeBot.

	Imported an angular chatbot.

	Used dialog flow for training bot.

	Trained the bot with basic request and responses.

ii.	Phase-2:

	Added YouTube data api for popular videos to be displayed for user requirement.

	Integrated api using webhook-which is used to integrate a third party api into the dialog flow.

	Deployed it using Heroku.

	Added the UI changes.

iii.	Phase-3:

	Added authentication and validations.

	Added tutorial references, also tools installations, a few ide installations in the same page and a playground to try.

	Made UI changes.

	Trained the bot further. 

	Added projects and code challenges also for the user to view.

	Integrated google custom search api for the user requirement.


### UML DIAGRAMS:

### COMPONENTS:

Components used for the integration of the chat flow and APIS.

### 1.	Dialogflow:

We have used Dialogflow to train our bot. Dialogflow is user-friendly and intuitive. It uses natural language processing to match the intents.
Used below things to train our bot,
1. agent [ Name of our app - KnowledgeBot ]
Agents are described as NLU (Natural Language Understanding) modules. These are included in your application and transforms user requests into actionable data.

### 2. intent [ conversation starter ]

Whenever the user asks a question, it will try to match in corresponding Intent. We have added different intents like video-intent, category, type , level etc. to train as per our requirement.

### 3. fulfilment [ Custom code ]

Dialogflow backed by Google hence it works on cloud functions. When you need to add some custom code, you can do it under the fulfillment tab. 
Here we added a webhook  to use the external api like YouTube api and custom search api to answer the queries the user poses.

### 2.	Webhook:

### 3.	Heroku:

### 4.	kommunicate:


  
### FEATURES:

	Created an HOME page for the website.

	It leads to Login and Registration components with all the functionalities.

	The User Details were stored in the Mongo Database.

	Added validation messages if there are any errors.

	Added alert messages to show if the login/register is successful.

	Created a component where we have tutorials, installations and playground.

	Chat flow is modified by providing options which give the accurate data required by the user.

### IMPLEMENTATION:

In the previous phase we integrated webhook and a third party api was added(YouTube). And also did the login and registration changes and trained a bot with basic UI.

	Changed the UI for all the Bot.

	Added authentication and validations for the sign-in and sign-up pages.

	Added additional features in the chat component page for the user.

	Such as explore, tutorials, installations, playground, and a few IDE installations, where we have all at a place.

	Integrated chat after login is successful.

	Trained the bot further.

	Provided user with courses, projects, code challenges .

	This data can either be viewed in the form of a video or text format.

### DESIGN:

	Changed the login and register pages.

	Added the validation messages for the errors, if any.

	Added  the authorization.

	Added few components to home component after the login successful.

	Added tutorials at a place.

	Added installations.

	Added playground for different frameworks so that it would be fun trying at a place.

	Added tool installations.

	Added few IDE installations.

	Integrated chat component only after the login is successful.

	Trained bot to filter the requirement of the user and provide accurate responses.

	Like filter between courses, projects or code challenges

	Filter between expertise level i.e., beginner, intermediate, expert.

	Filter between video/text .

	Finally provide user with the accurate response he is expecting.

### OUTPUT LINKS:

https://github.com/knowledgebot6/KnowledgeBot

https://github.com/vennelakovuru/videoWebhook

https://github.com/knowledgebot6/KnowledgeBot/wiki

### REFERENCES:

https://dialogflow.com/

https://www.w3schools.com/

https://dashboard.heroku.com/apps

https://console.developers.google.com/apis/library?project=knowledgebot-fifimp

          
                      
