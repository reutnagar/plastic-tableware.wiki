[sequence diagram](https://drive.google.com/open?id=0B1-RvbY0SK-IbG4zVUJUa1BtQ3M)

####in Admin side:

A login will accure, and be validated in server.
All stock data and orders data will be sent to views.
Changes by Admin will be sent to server and will be applied to DB.

####in Customer side

All stock data will be sent to views.
When an order is completed, its data will be sent to server and will be applied to DB.
An Email will be sent to Customer and Admin.
Customer will be forwarded to payment, and server will be nitified when its done.