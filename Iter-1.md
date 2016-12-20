####Iteration 1 Review:

In this iteration we where focusing on starting the project- see something minimal running, and we planned to add the feature of dealing with items DB in the app. Also, we wanted to focus right now only on Admin's view- 'Dashboard', to keep things simple.
The reason for that decision is that the main functionality of the app is related to handling the stock data properly. we wanted to see where we might get stuck and confused early in the life of the project so we can prepare accordinally.

Therefore, we split the the work in this way:

##First Initialization

we created the basic structure of the project branch. I was a bit complicated because we did not know yet how things will look like, and where is the best place to hold different code files. When we look back, the decisions we made then are quite wring and we would like to consider fixing it in the next iteration, because we think it is a very important component in the project quality.

##Creating the DataBase layer:

we took care of first initialization of the DB connection, set up an environment in our PC's to hold a temporary DB server for testing reasons. As planned in design steps before, the DB type is MongoDB, based on .JSON data format.
We learned to operate the DB, run commands via Node.js driver for MongoDB. we made successful transactions from and to our local DB, and finally, we wrote an API that includes functions to use in the logic layer that is responsible of stock data.

##Making the Logic layer:

##Making the View layer:

####Conclusions:
