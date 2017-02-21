#Iteration 1: Application Initialization

###Iteration goals

In this iteration we where focusing on starting the project- see something minimal running, and we planned to add the feature of dealing with items DB in the app. Also, we wanted to focus right now only on Admin's view- 'Dashboard', to keep things simple.
The reason for that decision is that the main functionality of the app is related to handling the stock data properly. we wanted to see where we might get stuck and confused early in the life of the project so we can prepare accordinally.

Therefore, we split the the work in this way:

###Roles in this iteration & Code reviews

1. First Initialization

we created the basic structure of the project branch. I was a bit complicated because we did not know yet how things will look like, and where is the best place to hold different code files. When we look back, the decisions we made then are quite wring and we would like to consider fixing it in the next iteration, because we think it is a very important component in the project quality.

2. Creating the DataBase layer (Sarie and Reut):

we took care of first initialization of the DB connection, set up an environment in our PC's to hold a temporary DB server for testing reasons. As planned in design steps before, the DB type is MongoDB, based on .JSON data format.
We learned to operate the DB, run commands via Node.js driver for MongoDB. we made successful transactions from and to our local DB, and finally, we wrote an API that includes functions to use in the logic layer that is responsible of stock data.

3. Making the Logic layer (Ruti and Zehava-Libby):
We had to write the logic layer, queries to connect between to database and the view.
We connected to a database, and we started to write queries, but then we ran into the problem of the distribution of the project and we have seen that our project without an organized format.
So we stopped writing in favor of establishing the project and learning material in depth


4. Making the View layer (Tova and Shani):
We used routing in order to make a single page app, to increase users experience.
We organized and changed the "admin's" template view according to our customer's (administrator's) needs. We also translated the view pages form English to Hebrew, according to the administrator's request. 

Details of Pages:
* Main Page: We are displaying to the manager, all the important data in order to make it easier for him to be be updated.
* Orders: Displays all the orders in a table, plus displays special orders.
* Stock: Displays a table of all the stock in the DB.
* Statistics: Keeps the manager updated with all the statistics, using mathematical graphs and charts.
* Users: Displays a table of all the users using the DB.

###Evaluation Points

1. First Initialization: 25 points
2. Creating the DataBase layer: 25 points
3. Making the Logic layer: 25 points
4. Making the View layer: 25 points

Total: 100 points
###Iteration issues &images
[Issues Of this Iteration](https://github.com/reutnagar/plastic-tableware/milestone/2)

###Meetings

Due to unexpected issues, we did not have a meeting in this iteration. We solved all the problems over the phone.

###Implementation Of Class Materials

We Made the infrastructure to writing in Angular in the client side. We learned how to connect the server data and send it to the client properly.
We used Routing in the server and client side as described in the class. 
And, we are using common modules we also got introduced to in the Lab class.

###Related Links
Our Deployment diagram we are based on:

![Deployment](https://github.com/reutnagar/plastic-tableware/blob/master/docs/images/Deployment%20Diagram.PNG)

###Iteration Summary
After having all this experience, through this tough but rewording period of time, we want to refactor all the coding we have accomplished and start from the beginning... We still think we achieved a lot, but there is still room for improvements, so we are going to do it now, before is will be too late.
So, we want to re-structure our project, in 2 aspects:

####1. The folders structure aspect:

we want to arrange the files to be more accessible, more easy to find, even for someone from outside.
as well, we want to define different files for different modules- features, and define it unambiguously, in order to make writing and accessing the code much more easy.

####2. The code modularity aspect
We would like to switch to using the MVC model, implemented with the languages we planned to use in the first place: Node.js, Angular... . We want to move to implementing a well built CRUD application, because after our searching and learning this model looked like the best way for us.

###Testing
we did manual testing, and fixed what was wrong.

###Next Iteration

In the beginning of the next iteration we will work on those both changes, and after that we will keep coding as we like, providing more features, but this time- keep is easy, simple and accessible!
Next, we are going to provide basic features of our application such as: Admin Login, Stock view and few more.

[Issues for next iteration](https://github.com/reutnagar/plastic-tableware/milestone/3)

###Thank You all who worked hard this Iteration!
###Good Luck!
