This is a shopping cart resembling a project.
# Product list Activity

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/Product_list.png" alt="product list image over here" width="300" height="600">

> At the starting of the application users will land on this page
> This page shows a list of available products. 
> This product list is public information so the user does not need to sign-in or sign-up to see this.

## From this page, users have five options
1. go to the shopping cart
2. go to previous orders
3. go to the product detail page
4. login and
5. logout

> Option 1,2, and 5 are disabled if the user is not logged in.

# Product detail Activity

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/product_detail.png" alt="product list image over here" width="300" height="600">

> on clicking on any product in product list Activity, a detail page will open where if the user wants to add that product to the cart he can add.
> user can specify the count/quantity of product to be added to the cart
> on pressing Add to Cart Application will check if the user is logged in or not.
> If not then the application will ask the user to login show Toast with the message "Please login before you add the item to the cart".
> If yes then it will show a toast message that says "cart Updated"
### Note: Add to cart button will be disabled if the count/quantity of items is zero.


# Shopping cart Activity

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/cart.png" alt="product list image over here" width="300" height="600">

> This activity will show the user with all the items which were added to the cart.
> From here users can increase or decrease the count/quantity of specific products.
The user cannot decrease the count/quantity of product below 1.
> User can choose to empty the cart by clicking on the button "Empty cart".
> By clicking on Proceed to pay the user will be asked to fill out the billing information (which a different activity)

# Billing Activity

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/billing.png" alt="product list image over here" width="300" height="600">

> The user can only come to this activity Is by clicking Proceed to pay in Shopping Cart Activity.
> In this activity the user will fill out the billing information and pay the bill by clicking on the "confirm to pay" button.
> which will then invoke **Braintree Drop-in Ui** Activity asking for Credit Card information.

> In the backend of the application, the application asks the company/application server for the client Token to initiate the payment. (how client token is generated is described on the server page). After getting the client token from the server **BrainTree Drop-in Ui** is called. Getting the user's credit card information and checking the information is done by **BrainTree sdk**. After the credit card is checked **BrainTree SDK** will return a nonce will then send to the company/application server, using which server will communicate with Braintree and complete the payment process.

# previous orders Page

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/previous_order.png" alt="product list image over here" width="300" height="600">

> As the user comes on this page in the backend application checks if the user is already logged in or not.
> If not then the application will show the sign-in page.
> If yes then the application will fetch the user's previous order history.
It will be the list with purchase date, billing amount, and billing address. On clicking on any order will expand a list just underneath it with a list of products, its count/quantity bought, and the price of that product. Again clicking will suppress the product list.

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/payment_activity.png" alt="product list image over here" width="300" height="600">

# Sign in Activity

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/sign_in.png" alt="product list image over here" width="300" height="600">

> There is two cases through which user will land on this Activity.
case 1. User was logged out and want to login. (can be done from the menu in Product list Activity).
<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/without_logged_in_menu.png" alt="product list image over here" width="100" height="100"><br>
case2. User token is expired and user needs to sign in again.

# Sign up Activity

<img src="https://raw.githubusercontent.com/rojatkaraditi/ShoppingApp/master/Images/sign_up.png" alt="product list image over here" width="300" height="600">

> If user does not have any account in this application, he/she can create one using sign-up activity.
> Any user will not able to purchase any product or goto cart/ add to cart, and will not able to see previous orders.

