# **Shopping App**

## **API Design**

The API for this project allows a user to create a new account, login to the application, view a list of items that can be shopped, add or remove items from the cart, proceed to checkout and buy items from cart by making a payment and view order history. The API uses MongoDB Atlas cloud database and Digital Ocean Ubuntu droplet for hosting our API.

The end points are as follows:
1. POST: 64.227.27.167:3000/api/v1/users/signup
2. GET: 64.227.27.167:3000/api/v1/users/login
3. GET: 64.227.27.167:3000/api/v1/items
4. GET: 64.227.27.167:3000/api/v1/items/12
5. GET: 64.227.27.167:3000/api/v1/images/<img_name>
6. PUT: 64.227.27.167:3000/api/v1/shop/items
7. GET: 64.227.27.167:3000/api/v1/shop/cart
8. GET: 64.227.27.167:3000/api/v1/shop/customerToken
9. GET: 64.227.27.167:3000/api/v1/shop/user/profile
10. DELETE: 64.227.27.167:3000/api/v1/shop/cart
11. GET: 64.227.27.167:3000/api/v1/shop/orders
12. POST: 64.227.27.167:3000/api/v1/shop/checkout

Before any or some of this functionality is provided, this API will execute some custom middleware as discussed below:

### `Middleware`
**1. Connecting to Database:**

Before hitting any of the above listed endpoints except for endpoints fetching items details from the server (end points 3,4,5) our API needs to connect to our MongoDB Atlas database to retrieve/save/update/delete data. This middleware will establish this connection with the database using a database URL before processing any request. If the connection is established, the request will forward to the intended endpoint, otherwise an error response will be returned the users specifying that the database connection cannot be established. End points fetching items details (end points 3,4,5) do not need this middleware as these resources are not saved on the database but on the server itself, which does not need any database connection to be made for information retrieval. 

**2. Authenticating user:**

This middleware will execute only for users who are logged into the system using either login or signup functionality. Whenever a user tries to add/remove an item from the cart, view the present cart, make a payment to buy the cart items or view the order history of his/her account a JWT bearer token needs to be specified in the Authorization header in the request along with other endpoint specific data. This middleware will check for this token. If the token is not found in the request or has elapsed the duration of 1 hour since its issuance then an error response will be sent to the users with an appropriate response, otherwise on successful validation of the token the API will then proceed to fulfill the request using the appropriate endpoint. The JWT is created and validated in the API using jsonwebtoken library of node. Every issued token has 60 minutes time to live after which the token will be treated as invalid. The endpoints fetching item information (end points 3,4,5) will not need this authentication as these are public resources which are available to users even without any login. 

Let's now discuss the API end points in details:

### `API Endpoints`

**1. POST: 64.227.27.167:3000/api/v1/users/signup**

    Body:
    {
        "firstName":"robert",
        "lastName":"stark",
        "gender":"Male",
        "email":"robert@gmail.com",
        "password":"password"
    }
This endpoint is used to create and login a new user into the system. A user needs to sign up with application in order to access any functionality it offers except for viewing items available for shopping. In order to sign in, they need to provide user first name, last name,  gender, email id and password in the POST body of the request. The user will be created only if the first name and last name are alphabetic values, age is an integer value, email id is of the correct format, gender is either Male or Female, password has minimum length of 6 and maximum length of 20 and all the fields specified earlier are part of the body of the request, otherwise an appropriate error response will be sent to the user. Before creating the user in our database, this password will be hashed and salted using bcryptjs library of node and this user with the hashed and salted password will be created and saved on our database. While creating the user, an account will also me created on braintree for the user to be able to make payments in the future using this app. The customer ID returned by braintree upon successful creation of user on its server will also be saved on our database along with other user information. Upon successful creation of the user on our database, the information of unique ID created automatically on our database, first name, last name, gender, braintree customerID and email id along with a newly created and issued JWT will returned to the user. This token now can be used to use any other end point of the API (token has a time to live of 60 minutes, hence can be used to make API calls only for one hour). Email is marked as a unique field on our mongoDB database as it will be the value used for login. Hence if while creating a user a duplicate email id is provided, an error response with an appropriate message will be sent back to the user. 

**2. GET: 64.227.27.167:3000/api/v1/users/login**

    Header:
    {Authorization:Basic <base64encoded_email:password>}
This end point is used to login an existing user into the API using email id and password. This is a get request, hence it will have no body. The email id and password required for login need to provided in the authorization header of the request (basic authentication). In order to provide the necessary login details the string of the format email_id:password which is base 64 encoded needs to be provided in the Authorization header. The API will then check for this header. If the header is not found, then an appropriate error response is provided sent back to the user, otherwise this header value is decoded and split the separate the email id and password. If all necessary information is not found an error response if sent, else a user with this email id is looked for in the database. If the email id is not found in the database, or the email id and provided password for it don't match to its entry in the database, an error response is sent, otherwise a successful response with logged in user information of user id, first name, last name, gender, email id, braintree customer ID along with a newly created JWT having a time to live of 60 minutes is returned to the user. This JWT can now be used to access any other endpoints of the API for up to one hour or till the user logs out. In order to compare passwords, the incoming password is hashed and salted and compared to the hashed and salted password stored in the database (using bcryptjs).

**3. GET: 64.227.27.167:3000/api/v1/items**

This endpoint will allow the user to fetch all items available for shopping in our app from the server. Since viewing items available for shopping is a public resource no authorization is required for it. This endpoint will fetch all items available on the server and return the information to the user.

**4. GET: 64.227.27.167:3000/api/v1/items/<id>**

This endpoint will allow the user to fetch information about a particular item from the server using an id assigned to the item. If the item with the id is found all of the item information available for that product will be returned to the user, otherwise an appropriate error response will be returned saying that item with <id> does not exist. Since viewing items available for shopping is a public resource no authorization is required for it.

**5. GET: 64.227.27.167:3000/api/v1/images/<img_name>**

This endpoint will allow the user to fetch an image associated with any item available to be shopped. The image files are served as static files from the server, hence the endpoint will look for the image file with <image_name> on the server and will render it to the user. Since viewing items available for shopping is a public resource no authorization is required for it. 

**6. PUT: 64.227.27.167:3000/api/v1/shop/items**

    Header:
    {Authorization:Basic Bearer <token>}

    Body:
    {
        "id":7,
        "quantity":1,
        "operation":"add"
    }
This endpoint will allow the user to add/remove/modify cart items. User will generate a request with the item id, quantity needed to be added or remove and the operation (add or remove) to be done on the item as shown above. Upon receiving this request, the server will first check if id and quantity are integer values, if the item with id is available for shopping and if the operation is add or remove. If any of these conditions are violated, appropriate error responses will be sent to the user. Going further, based on whether the operation is add or remove the item will be added or removed from the user cart. If the user is requesting to add an item, server will check if the item already exists in the cart or not. If it does exist, the quantity will simply be added to the existing quantity, else the item will be added as a new item to the cart with specified quantity. If the operation is remove, then the server will check if an item with the specified id is present in the cart or not and if present is the quantity to be removed lesser than or equal to the quantity already present in the cart for that item. If these validations are violated appropriate error responses are sent to the user, else the quantity is subtracted from the quantity currently present for that item in the user cart. If the quantity to be removed is equal to the quantity present in the cart for that item, the the whole item is removed from the cart. 

**7. GET: 64.227.27.167:3000/api/v1/shop/cart**

    Header:
    {Authorization:Basic Bearer <token>}
This endpoint will fetch all the items present in the cart of the logged in user and return the list to him/her. Along with the list, a total of all item prices is also returned in the response. The total is calculated by referring the price of every item, the quantity of the item present in the cart and the discount available on the item price. If no items are found in the cart, then all the user will get in the response is a total of 0. 

**8. GET: 64.227.27.167:3000/api/v1/shop/customerToken**

    Header:
    {Authorization:Basic Bearer <token>}
This endpoint is will generate the customer token from the braintree server in order to help a customer make a payment using the app. This token will help the client generate a nonce for making a successful payment. When a request to this endpoint is made by the user, the server will generate a token from braintree by specifying the customer ID of the user registered on braintree and upon successful creation, this cleintToken will be returned back to the user in the response. While creating this token, we set a verifyCard option to true. By doing this, whenever a client tries to create a nonce using this token, braintree will first verify whether the card number used for making the payment is valid or not. If it is not valid, braintree will not return a nonce and display an error on the client, else a nonce will be generated and returned, which can then be used for completing the payment. This is the card validation mechanism our server has used for verifying cards. 

**9. GET: 64.227.27.167:3000/api/v1/shop/user/profile**

    Header:
    {Authorization:Basic Bearer <token>}
This endpoint will allow the user to fetch his/her profile information. The profile will be returned based on the token that is passed in the request. The token will be decoded and the id of the user present in the decoded payload of the token will be used to fetch the user from the database. This user information except for password will then be returned to the user in the response. 


**10. DELETE: 64.227.27.167:3000/api/v1/shop/cart**

    Header:
    {Authorization:Basic Bearer <token>}
This endpoint is used to delete all cart items present in the cart of the logged in user. If the cart is found to be empty, an appropriate error response will be returned to the user, else the whole cart will be emptied. 


**11. GET: 64.227.27.167:3000/api/v1/shop/orders**

    Header:
    {Authorization:Basic Bearer <token>}
This endpoint is used to fetch previous order histories of logged in users. When a user makes a request to this endpoint, the server will first check if the logged in user has any previous orders or not. If they don't, then an appropriate error will be returned to the user. If previous order history is found, information of the order like amount that was paid, address and phone number associated with the order, the date the order was placed and all the items that were shopped in the order along with the quantities are returned to user in the response. 

**12. POST: 64.227.27.167:3000/api/v1/shop/checkout**

    Header:
    {Authorization:Basic Bearer <token>}

    Body:
    {
        "amount":20.00,
        "nonce":"fake-valid-nonce",
        "deviceData":{
            "correlation_id":"string_correlation_id"
        },
        "date":"date string",
        "address":"street apartment",
        "city":"city",
        "state":"state",
        "zipCode":28262,
        "phoneNumber":"1111111111"
    }
This endpoint is used to make the actual payment for any order. The information required for this endpoint is as you can see above in the body. In order to make the payment using braintree, the amount, nonce and deviceData are required. This data is generated by the client using the client token the server returned using the endpoint 8. Upon successfully creating a nonce and device data, this information is sent to the server via this endpoint to make the final payment. The server here, will first check if there are any items in the cart or not. If the cart is empty, the user will be informed that some cart items are required in order to make a payment. If cart items are found, the server will contact braintree and make the payment using the amount, nonce and deviceData. Upon successful payment, the cart items will be emptied and the transaction along with the address, phone number and shopped items is saved in our database in the previous orders of our logged in user. Before making any king of payment, the server will first make sure that all the necessary data is provided and is in the correct format. If some missing/invalid values are found in the request an appropriate error message will be returned back to user. 

### `Authentication Methods`

For authentication on all endpoints except login, signup and endpoints related to fetching item information (endpoitn3,4,5), we have used jsonwebtoken (JWT). This bearer token will be generated and returned to the user on login or signup. This token then has to be used to process other requests in the application (bearer Authorization header). Any created token will have a time to live of 60 minutes after which it will become invalid and cannot be used further for processing any requests. Upon expiry, user will have to login again and generate a new token for further use. Our API does not refresh tokens automatically on expiry. 

    Authorization Header Value format: Bearer <token>

While logging into the API, basic Authorization header needs to be provided. This header value will be a string of format email_id:password which is base 64 encoded.

    Authorization Header Value format: Basic <base64encoded_email:password>

Signup and fetching items information does not require any Authorization header.

### `Database Schema`

We have used MongoDB database for our application. The database resides on an Atlas cloud cluster. 

**1. The database has a users collection which will store the following fields when a user is created.**

<img src="https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/UsersCollection.png" width="1000" height="500"><br>
[Database schema](https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/UsersCollection.png)

- _id : This is the unique id generated by mongoDB automatically for the record entry. 
- firstName : First name of user
- lastName : Last Name of user 
- gender : User gender
- email : Email ID of user. This is a unique field, hence no two records can have the same email id (since it is used for user login)
- password : Hashed and salted value of user password.
- customerId : id generated and returned by branitree when the user is created on the braintree server.

**2. The database also has a  usersItems collection which will store the following fields**

<img src="https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/UsersInfo.png" width="1000" height="200"><br>
[Database schema](https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/UsersInfo.png)

- _id : This is the unique id generated by mongoDB automatically for the record entry. 
- userId : ID of the user present in the users collection (to help us link users to cart items and previous order histories)
- cartItems : list of items present in the cart of the user. 
- previousOrders : list of all previous orders of the user.

Each cartItem will have the following fields:

<img src="https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/UserCart.png" width="1000" height="200"><br>
[Database schema](https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/UserCart.png)

- id : id of the item put in the cart
- quantity : quantity of the item in the cart

Each previousOrder will have the following fields:

<img src="https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/UserPreviousOrders.png" width="1000" height="500"><br>
[Database schema](https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/UserPreviousOrders.png)

- amount : amount paid of the order
- date : date when the order was placed
- address : street address associated with the order
- city : city associated with the order
- state : state associated with the order
- zipCode : zip code associated with the order
- phoneNumber : phone number associated with the order
- items : list of items present in every order 

Every item in the items list of the previousOrder has the following fields:
- id : id of the item in the order
- quantity : quantity of the item in the order

Each previous order will also save the transaction data received from braintree as follows:

<img src="https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/CardInfo.png" width="1000" height="500"><br>
[Database schema](https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/CardInfo.png)

- id : id assigned to the transaction by braintree
- status : status of the payment
- type : type of payment
- currencyIsoCode : payment currency ISO code
- amount : amount of payment
- merchantAccountId : merchant account id to whom payment was made
- createdAt : payment created time
- updatedAt : payment updated time


Inside the transaction, the customer information returned by braintree is also saved. It has the following information: 

- id : customer id who made the payment (braintree customer id)
- firstName : customer first name
- lastName : customer last name
- email : customer email id

Inside the transaction, the credit card details used for payment which are returned by braintree is also saved. It has the following information: 

- maskedNumber : a masked version of credit card number used
- expirationDate : expiration date of credit card
- cardType : type of card
- customerLocation : location of customer
- cardholderName : name of the card holder 

### `Server Data`

All information about the items available to be shopped in our application is present on the server. A json file holding the list of all items along with their information is stored on the server. This json file is itself used to return items information the user. Each item in the json file stores the following information:

<img src="https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/Items.png" width="1000" height="500"><br>
[Database schema](https://github.com/rojatkaraditi/ShoppingApp/blob/master/Images/Items.png)

- id : unique id of the item
- price : price of the item
- discount : discount available on the item
- name : name of the item
- photo : name of the image associated with the item. 
- region : domain of product

The images associated with each item are also stored and retrieved from the server (these are served as static server files). 