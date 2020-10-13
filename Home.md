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

This endpoint will allow the user to fetch information about a particular item from the server using an id assigned to the item. If the item with the id is found all of the item information available for that product will be returned to the user, otherwise an appropriate error response will be returned saying that item with <id> does not exist. Since viewing items available for shopping is a public resource no authorization is required for it

**5. GET: 64.227.27.167:3000/api/v1/images/<img_name>**

This endpoint will allow the user

**6. PUT: 64.227.27.167:3000/api/v1/shop/items**

    Header:
    {Authorization:Basic Bearer <token>}

    Body:
    {
        "id":7,
        "quantity":1,
        "operation":"add"
    }

**7. GET: 64.227.27.167:3000/api/v1/shop/cart**

    Header:
    {Authorization:Basic Bearer <token>}


**8. GET: 64.227.27.167:3000/api/v1/shop/customerToken**

    Header:
    {Authorization:Basic Bearer <token>}


**9. GET: 64.227.27.167:3000/api/v1/shop/user/profile**

    Header:
    {Authorization:Basic Bearer <token>}


**10. DELETE: 64.227.27.167:3000/api/v1/shop/cart**

    Header:
    {Authorization:Basic Bearer <token>}


**11. GET: 64.227.27.167:3000/api/v1/shop/orders**

    Header:
    {Authorization:Basic Bearer <token>}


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


--------------------------------------------------------------------------------------------------------------------------------------------


