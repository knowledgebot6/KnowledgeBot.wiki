Features:

•	Created login and register pages.
•	Imported angular chatbot and added UI.
•	Added validation messages to display any input validation errors. Used alert messages to display errors.
•	Created chat page.
 
Implementation:
1)	Created angular routing and also created components.

![project route](https://user-images.githubusercontent.com/61641286/75740610-c4524b00-5ccd-11ea-8283-adda812be047.JPG)

 
2)	Created login & register pages validations.
 
![proj login html](https://user-images.githubusercontent.com/61641286/75740660-e8ae2780-5ccd-11ea-83c4-ccf3d6225a96.JPG)

![image](https://user-images.githubusercontent.com/61641286/75741496-61ae7e80-5cd0-11ea-97c9-69bb37708a35.png)

3)	Added routing modules and defined the routes.
 ![proj app routing](https://user-images.githubusercontent.com/61641286/75741069-0d56cf00-5ccf-11ea-9926-bc219696de84.JPG)


4)	Added styling for the pages.
![proj login css](https://user-images.githubusercontent.com/61641286/75740659-e8ae2780-5ccd-11ea-880d-b27d8830f380.JPG)
 
5)	Created a chat dialog flow and added a service module.

![proj chat html](https://user-images.githubusercontent.com/61641286/75740984-ca94f700-5cce-11ea-97e1-26c9e8b7a8db.JPG)
![proj chatcomponent](https://user-images.githubusercontent.com/61641286/75740985-ca94f700-5cce-11ea-9802-bb7b650afc32.JPG)
![proj chatservice](https://user-images.githubusercontent.com/61641286/75740987-cb2d8d80-5cce-11ea-910c-e11108e4c48b.JPG)

6)	Added styling for the chat.
 
 ![proj chatcss](https://user-images.githubusercontent.com/61641286/75740986-cb2d8d80-5cce-11ea-8ef5-74297d0740ab.JPG)


 
 

Design:
1)	Login page will be displayed as default.
![proj design login1](https://user-images.githubusercontent.com/61641286/75740704-08dde680-5cce-11ea-8ad3-03e56f7f0847.JPG)

2)	If the user doesn’t have an account, click register to create one.
![image](https://user-images.githubusercontent.com/61641286/75741576-a5a18380-5cd0-11ea-89fa-7ed0e04a4369.png)


3)	Login and register validations are done.
![proj design login](https://user-images.githubusercontent.com/61641286/75740702-08dde680-5cce-11ea-9f20-c01ca69db90a.JPG)
 ![image](https://user-images.githubusercontent.com/61641286/75741589-ae925500-5cd0-11ea-9afa-bf6e4bf64739.png)

4)	On creating a account and giving login credentials, it will direct you to knowledgebot page.
![proj design chat](https://user-images.githubusercontent.com/61641286/75740700-08dde680-5cce-11ea-84e4-14812b9e0d94.JPG)
 
5)	Messages are passed using send message and will be getting the responsive data.
![proj design msg](https://user-images.githubusercontent.com/61641286/75740705-09767d00-5cce-11ea-8f43-2312d2315ea5.JPG)


 
Backend:


•	Steps for creating free MongoDB Atlas account

![image](https://user-images.githubusercontent.com/61641286/75732255-92ce8500-5cb7-11ea-8e20-b75b73e3682e.png)

•	After logging in , below page will appear

![image](https://user-images.githubusercontent.com/61641286/75732271-a4b02800-5cb7-11ea-9b52-796bd39b2077.png) 

•	Creating a new AWS cluster by choosing AWS and area
 
![image](https://user-images.githubusercontent.com/61641286/75732281-b09bea00-5cb7-11ea-8fa2-256e3e8434cb.png)

•	Below cluster Tier is free forever
![image](https://user-images.githubusercontent.com/61641286/75732302-bf829c80-5cb7-11ea-8c6a-adeb99f21200.png)
 
•	We can give any name we want for the new cluster
 
![image](https://user-images.githubusercontent.com/61641286/75732375-eccf4a80-5cb7-11ea-9f23-dbded76ec4cb.png)

•	Below screen will appear after creating the cluster
 
![image](https://user-images.githubusercontent.com/61641286/75732396-fb1d6680-5cb7-11ea-9b05-91df37ea63bc.png)


•	To access this DB from any where we need to give access by changing the ip address from local ip adress. Below screen shot shows the ip address of the local machine

![image](https://user-images.githubusercontent.com/61641286/75732409-06709200-5cb8-11ea-9d1d-cb815ccb0875.png) 

•	When I clicked on ‘allow access from anywhere’, whitelist  ip address changes to 0.0.0.0/0
 
![image](https://user-images.githubusercontent.com/61641286/75732432-15574480-5cb8-11ea-98c0-64bfa7a94871.png)

•	Now, MongoDB can be accessed from anywhere 
![image](https://user-images.githubusercontent.com/61641286/75732457-23a56080-5cb8-11ea-9688-ec50366857f0.png)

 


