This is a shopping cart application resembling a project where the user can shop and pay for the shopped items. The payment is implemented using the BrainTree server.

1. ## **Product list Activity**

### `Design`

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/Product_list.png" alt="product list image over here" width="300" height="600">

As shown in the above screenshot, all the details of the products are displayed on this page. The other settings like Login, Go to Cart, Previous Orders and Logout are implemented in the three dots of the toolbar.

> At the starting of the application users will land on this page
> This page shows a list of available products. 
> This product list is public information so the user does not need to sign-in or sign-up to see this.

### `Implementation`

# From this page, users have five options
> Go to the cart
> Go to previous orders
> Go to the product detail page
> Login and
> Logout

### `Data Design`

> * As mentioned above since the product and the details of the product are public it comes as the initial page. 
> * But to add to the cart or visit the previous orders page, the user has to login using his/her credentials. 
> * And if the user is not logged in then the Go to Cart, Previous Order and Logout buttons are disabled. 
> * First, when the app is opened, the system verifies if a token is present or not, if the token is present then the app will enable or disable the buttons accordingly.

2. ## **Product detail Activity**

### `Design`

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/product_detail.png" alt="product list image over here" width="300" height="600">

As shown in the above screenshot, the product detail page is displayed like this.

### `Implementation`

> on clicking on any product in product list Activity, a detail page will open where if the user wants to add that product to the cart he can add.
> user can specify the count/quantity of product to be added to the cart
> on pressing Add to Cart Application will check if the user is logged in or not.
> If not then the application will ask the user to login show Toast with the message "Please login before you add the item to the cart".
> If yes then it will show a toast message that says "cart Updated"
### Note: Add to cart button will be disabled if the count/quantity of items is zero.

### `Data Design`

The Add To Cart button will be enabled only when the quantity is more than 1. And the minus button will also be enabled only when the quantity is more than 1. 

3. ## **Shopping cart Activity**

### `Design`

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/cart.png" alt="product list image over here" width="300" height="600">

As shown in the above screenshot, this is the screen for the shopping cart. Here the user can finalize all the products, delete the cart and increase or decrease the quantity as shown. 

### `Implementation`

> This activity will show the user with all the items which were added to the cart.
> From here users can increase or decrease the count/quantity of specific products.
The user cannot decrease the count/quantity of product below 1.
> User can choose to empty the cart by clicking on the button "Empty cart".
> By clicking on Proceed to pay the user will be asked to fill out the billing information (which a different activity)

### `Data Design`

The main data design in this part is when the user modifies his cart, an endpoint to update the cart will be called, and then again the getCart endpoint will be called to fetch the latest items in the cart.

4. ## **Billing Activity**

### `Design`

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/billing.png" alt="product list image over here" width="300" height="600">

As shown above, the user is asked for all the details for the shipping address and once the user enters the address and clicks on Proceed to Pay then the Braintree drop-in UI will be called as explained below.

### `Implementation`

> The user can only come to this activity Is by clicking Proceed to pay in Shopping Cart Activity.
> In this activity the user will fill out the billing information and pay the bill by clicking on the "confirm to pay" button.
> which will then invoke **Braintree Drop-in Ui** Activity asking for Credit Card information.

> In the backend of the application, the application asks the company/application server for the client Token to initiate the payment. (how client token is generated is described on the server page). After getting the client token from the server **Braintree Drop-in Ui** is called. Getting the user's credit card information and checking the information is done by **Braintree sdk**. After the credit card is checked **Braintree SDK** will return a nonce will then send to the company/application server, using which server will communicate with Braintree and complete the payment process.

### `Data Design`

> *  Only after when the users enter the billing/shipping the proceed to pay button will work.
> *  The client token is received from the server and using the client token the app is connected to the braintree server which inturns return us the payment nounce.
> * This payment nounce is sent to the server again and the server indicates if the payment is successful or not.
> * If the user has already paid using the braintree server then the previously used cards will be displayed in the dropIn UI.

## **Previous Orders Page**

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/previous_order.png" alt="product list image over here" width="300" height="600">

### `Design`

As shown in the above screenshot this is the previous order page where the logged in user can view their previous orders.

### `Implementation`

> As the user comes on this page in the backend application checks if the user is already logged in or not.
> If not then the application will show the sign-in page.
> If yes then the application will fetch the user's previous order history.
It will be the list with purchase date, billing amount, and billing address. On clicking on any order will expand a list just underneath it with a list of products, its count/quantity bought, and the price of that product. Again clicking will suppress the product list.

### `Data Design`

> * The main motive of the screen is to display the previous orders in the screen. If the user is not logged in then the previous order menu will not be enabled.
> * If the token is expired then the user will be automatically redirected to the login screen where the user can login again and get a new token and come back.
> * If there are no previous orders for the logged-in user, an appropriate toast message is sent to the user saying there are no previous orders and it will land back to the shopping activity where all the items are displayed along with its price.

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/payment_activity.png" alt="product list image over here" width="300" height="600">

## **Sign in Activity**

### `Design`

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/sign_in.png" alt="product list image over here" width="300" height="600">

### `Implementation`

The user can sign in using his/her credentials or sign up using the sign up button.

> There are two cases through which users will land on this Activity.
case 1. The user was logged out and want to login. (can be done from the menu in Product list Activity).

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/without_logged_in_menu.png" alt="product list image over here" width="100" height="100"><br>

case 2. The user token is expired and the user needs to sign in again.

### `Data Design`

Once the user is logged in the user gets his customer id and the token from the server.

# Sign up Activity

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/sign_up.png" alt="product list image over here" width="300" height="600">

> If user does not have any account in this application, he/she can create one using sign-up activity.
> Any user will not able to purchase any product or goto cart/ add to cart, and will not able to see previous orders.

