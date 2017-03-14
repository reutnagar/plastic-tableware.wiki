# Iteration 4: Final Product

In this iteration we had to finish all the code to suite the requirements in the SRS we have. We accomplished almost all the goals we set at the beginning of the project, while writing high quality code and serving an amazing application as we wanted. 

As we were developing features of our app we considered again adding a login in the customer side, but we found it redundant and less important than enhancing the quality and reliability of the other features in the project. so we gave up on this feature, putting more efforts and time on basic powerful functionality.

### Iteration goals

In this iteration we wanted to accomplish the following tasks:
 - Shopping cart in client
 - Email sending to admin and customer
 - Payment with PayPal
 - resolving bugs found all over development proccess
 - testing and finish...

### Evaluation Points

1. Shopping cart in client: 40 points
2. Email sending: 10 points
3. Payment: 10 points
4. Orders: 10 points
4. Bugs: 20 points
5. testing and finish: 10 points

Total: 100 points

### Roles in this iteration

Sarie: Shopping cart, Orders, bugs

Ruty: Shopping cart, Orders, bugs

Shani: Payment

Tova: Email, bugs

Zehava Libby: Shopping cart

Reut: finish and Heroku

### Iteration issues &images
[Issues Of this Iteration](https://github.com/reutnagar/plastic-tableware/milestone/5)

#### Payment with PayPal
Payment flow:

![Payment flow](https://github.com/reutnagar/plastic-tableware/blob/master/docs/images/payment_flow_paypal.png)

API usage:

![API paypal](https://github.com/reutnagar/plastic-tableware/blob/master/docs/images/API_flow_paypal.gif)

#### After we are done with this iteration:
![project board- Iteration end](https://github.com/reutnagar/plastic-tableware/blob/master/docs/images/project_board_after_iter4.PNG)

### Meetings

We discussed issues over the phone.

### Code Reviews

We sat together to code, reviewing each other's work. we viewed our code to the group after uploading to GitHub, to see if we broke something in the app.

### Testing
we did manual testing, and fixed what was wrong.

### Iteration Summary

We finished all order process in customer side. all data is applied to DB.
in Admin side the data can be seen and edited.
We have a full e-commerce shop now, with manageability options.

# Project Summary 
link to partial summary in Hebrew [here](https://github.com/reutnagar/plastic-tableware/blob/master/docs/%D7%90%D7%99%D7%98%D7%A8%D7%A6%D7%99%D7%94%204.txt)

Our project is built of an Admin site, which to enter, it requires a username and password – in the site, the manager can get information on inventory status in real-time,  insert new products to the inventory, delete products, update products and more.
Likewise,the manager can get information on purchases that were made on the store site.
Also, there is an existing customer site where customers can make a purchase of disposable products according to what’s in stock at the time of purchase. The site is very conveniently arranged and user-friendly as well.
The site is organized by category and sub-categories, each product has a number of colors and the option for the customer to choose their favorite color. The payment is via PayPal or credit card.
The two sites are completely separate. What unites them is that they share a common database, so updates in one site will affect the other site.

### Security

The admin side had to be secured, and we implemented it with a login procedure that had to be done by any client trying to enter admin's app. we wanted to make the login as secured as possible, with tokens and without saving the password directly to DB, but due to time limits we could to offer this, so we compromised on a less secured solution that includes saving the password to DB. 

It is a suggested improvement to enhance security if we will continue developing this app.
### Development process

We tried to divide the project iterations equally, more or less. As well as an equal division of tasks among the girls on our team, but of course there were rounds that were more crowded than others - the last iteration was very packed, that is because we had to fix all the existing bugs, and that’s in order to submit a finished product.
Scoring and measuring our pace helped us a lot. We determined what’s the most important task according to the score, and what we should focus on.
Measuring our working pace gave us an assessment of- how much we did and how much is left for us, as well as comparing our situation with respect to the other groups.

### Tools and Processes

Our project is built with an MVC model, we used innovative technologies –                                  
client side: Angular, server side: Node.js, and mongoose to connect with the DB.
We started working on the admin side and when we saw we were progressing - we started to work as well as on the customer side.

### Values of our team

We tried to work as a team, all members were involved in development and decisions through our project. we had open communication, and open mind to listening to other's ideas. that is the reason that our project was very flexible and changed technologies and structures so easily: we started in regular coding, then Ruty suggested to moving to MVC model, and we did it successfully. later we changed the payment process from stripe to PayPal, according to Shani's recommendation, etc.

We found working on this project as challengind and self- promoting, but also a lot of fun!!

# Project Reflection

### Lessons Learned

1. Teamwork -A team leader is essential!
To create a good working environment with participation of all the staff members. It is a must to set a team leader who will be responsible for a fair division of the tasks, monitoring implementation of the functions and quality, stimulating the team workers and getting them into the project atmosphere.
The team leader needs to be involved and understand the project (not really the code itself- but a good understanding of all parts of the project), and available - in case anyone of the teammates gets stuck - they can communicate with the leader and get help or replace a task,
Thorough - to check that each team worker did her job the best way possible, with a strong personality - in order for everyone to work seriously, but nevertheless pleasant –in order for us to have a good  atmosphere and everyone will be eager to work.
From our own experience in this project - which was the most important turning point in our project and raised it a few levels above - was the fact that we decided to have a team leader. Reut was chosen as the appropriate person for the job and did it perfectly !!!
And thanks to her - the product that’s right here before you .....
2. Modular programming -in large-scaled projects with a number of participants, it is recommended  to have an organized project structure, so each of the participants will be able to know what he has to work on and where he must write code. At first we worked on the project with no particular order until we saw that not everyone is familiar with the whole project and  not exactly knowing where their code belongs, causing confusion and a decision to change the project structure to an MVC model structure.
This change also helped us work with github - Every girl had a role that included writing specific files, so there weren’t (almost ....) any ‘merging’ issues and there was a neat division of tasks.
3. Writing lots of functions before their implementation - at the beginning of the project we tried to run as fast as possible knowing that we had an especially large scaled project, which caused a lot of code written but never implemented. At first we learned mongoDB in the class and immediately we ran to write functions .
The next lesson we learned mongoose and its benefits against mongoDB , prompting a rethinking and a decision to switch to mongoose, and deleting lots of lines of code (the basic functionality of the db that passed tests). 
Likewise, a lot of functions were written and tested assuming that they will be touched in the future - but it did not happen because of lack of time. Some functions have not been implemented and some had to be amended to suit the purpose.
This resulted in much wastage of valuable time and resources.
Challenges and risks 
We had many challenges in our project:
* Teamwork - expanded up.
* Coping with a large volume of work in a short time period. Our project was complicated - it included two separate sites, and what made it hard and what made the project more complicated was the fact that the site contains information and data in real time, and acts accordingly.
* time planning and priorities - our website provided endless possibilities and processes you can go with, and we had to decide what is more important and  what comes first in terms of writing code. Of course, decisions about priorities were according to customer requirements.
* Division of duties in a fair way - helped decide the coronation of the team leader.
* Self-learning of languages and tools we had never heard of before or learned the basics in lectures and practices, and we had to expand our knowledge on these topics, and adapt them to our needs.
 Github helped us very much in our project. It’s  hard to think about how we would work in a team without it (it seems to us that in any future project we will use this tool .....)
* Transferring  customer’s (who doesn’t come from a programming background) requirements to code - the customer came from the business world and did not understand a word in code or programmatic terms, and we had to clarify things to get what we needed to do in terms of code.
Likewise, there were irrational things that he requested- like the option for customers to order over the phone -and the site will provide information in real time ....

### Course Material
* Github helped us very much and it’s hard for us to see ourselves working without it.
github helped us set ourselves goals, see what we did, compared to what else was left to do, to mark  with labels what bugs have yet to be arranged, but in the meantime we do not want to dwell on them, and more ....
github also helped us very much with team effort – Allowed the Team leader to divide tasks and assign them to specific girls, allowed tracking task performance, adding tasks to girls that finished their job and more ....
Likewise, it gave us the option to work in parallel while each girl was working on her own part, each one could keep up with the tasks of the other girls by reading the commits, and urged us to work (comparing each other’s commits ....)
It seems to us that from now on every team project we’ll be using it .....
* A range of subjects taught in lectures and exercises gave us an excellent base to rely on. We used Angular, NodeJs, mongoose that were taught in class and helped us with the self-learning. Likewise, in practice lessons we got help with specific problems that we had.
Of course, we got help as well in the tutorials that were added towards the end of the project ...

### Thank You all who worked hard this Iteration!

