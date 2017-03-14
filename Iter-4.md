#Iteration 4: Final Product

In this iteration we had to finish all the code to suite the requirements in the SRS we have. We accomplished almost all the goals we set at the beginning of the project, while writing high quality code and serving an amazing application as we wanted. 

As we were developing features of our app we considered again adding a login in the customer side, but we found it redundant and less important than enhancing the quality and reliability of the other features in the project. so we gave up on this feature, putting more efforts and time on basic powerful functionality.

###Iteration goals

In this iteration we wanted to accomplish the following tasks:
 - Shopping cart in client
 - Email sending to admin and customer
 - Payment with PayPal
 - resolving bugs found all over development proccess
 - testing and finish...

###Evaluation Points

1. Shopping cart in client: 40 points
2. Email sending: 10 points
3. Payment: 10 points
4. Orders: 10 points
4. Bugs: 20 points
5. testing and finish: 10 points

Total: 100 points

###Roles in this iteration

Sarie: Shopping cart, Orders, bugs

Ruty: Shopping cart, Orders, bugs

Shani: Payment

Tova: Email, bugs

Zehava Libby: Shopping cart

Reut: finish and Heroku

###Iteration issues &images
[Issues Of this Iteration](https://github.com/reutnagar/plastic-tableware/milestone/5)

####Payment with PayPal
Payment flow:

![Payment flow](https://github.com/reutnagar/plastic-tableware/blob/master/docs/images/payment_flow_paypal.png)

API usage:

![API paypal](https://github.com/reutnagar/plastic-tableware/blob/master/docs/images/API_flow_paypal.gif)

####After we are done with this iteration:
![project board- Iteration end](https://github.com/reutnagar/plastic-tableware/blob/master/docs/images/project_board_after_iter4.PNG)

###Meetings

We discussed issues over the phone.

###Code Reviews
[reviews](https://github.com/reutnagar/plastic-tableware/wiki/Iteration4-reviews)


###Testing
we did manual testing, and fixed what was wrong.

###Iteration Summary

We finished all order process in customer side. all data is applied to DB.
in Admin side the data can be seen and edited.
We have a full e-commerce shop now, with manageability options.

#Project Summary

Our project is built of an Admin site, which to enter, it requires a username and password – in the site, the manager can get information on inventory status in real-time,  insert new products to the inventory, delete products, update products and more.
Likewise,the manager can get information on purchases that were made on the store site.
Also, there is an existing customer site where customers can make a purchase of disposable products according to what’s in stock at the time of purchase. The site is very conveniently arranged and user-friendly as well.
The site is organized by category and sub-categories, each product has a number of colors and the option for the customer to choose their favorite color. The payment is via PayPal or credit card.
The two sites are completely separate. What unites them is that they share a common database, so updates in one site will affect the other site.

###Security

The admin side had to be secured, and we implemented it with a login procedure that had to be done by any client trying to enter admin's app. we wanted to make the login as secured as possible, with tokens and without saving the password directly to DB, but due to time limits we could to offer this, so we compromised on a less secured solution that includes saving the password to DB. 

It is a suggested improvement to enhance security if we will continue developing this app.
###Development process

We tried to divide the project iterations equally, more or less. As well as an equal division of tasks among the girls on our team, but of course there were rounds that were more crowded than others - the last iteration was very packed, that is because we had to fix all the existing bugs, and that’s in order to submit a finished product.
Scoring and measuring our pace helped us a lot. We determined what’s the most important task according to the score, and what we should focus on.
Measuring our working pace gave us an assessment of- how much we did and how much is left for us, as well as comparing our situation with respect to the other groups.

###Tools and Processes

Our project is built with an MVC model, we used innovative technologies –                                  
client side: Angular, server side: Node.js, and mongoose to connect with the DB.
We started working on the admin side and when we saw we were progressing - we started to work as well as on the customer side.

###Values of our team

We tried to work as a team, all members were involved in development and decisions through our project. we had open communication, and open mind to listening to other's ideas. that is the reason that our project was very flexible and changed technologies and structures so easily: we started in regular coding, then Ruty suggested to moving to MVC model, and we did it successfully. later we changed the payment process from stripe to PayPal, according to Shani's recommendation, etc.

We found working on this project as challengind and self- promoting, but also a lot of fun!!
###Course Material

#Project Reflection

###Thank You all who worked hard this Iteration!

