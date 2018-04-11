
## 1. Overview
 
Overview of the web application to be implemented where modules are identified and briefly described.


|||
|-|-|
|M01: Authentication and Personal Profile| Web resources associated with user authentication and individual profile management, includes the following features: login/logout, registration, credential recovery, view and edit profile information (including purchase history).|
|M02: Products|Web resources associated with catalog items, includes the following features: items list and search, view, edit and delete items.|
|M03: Reviews and Wish list| Web resources associated with reviews and wish list, includes the following features: rate product, add, see and delete reviews, add and remove items from wishlist.|
|M04: Purchases| Web resources associated with purchases, includes the following features: view purchase history, view cart, add product to cart and finalize purchase.|
|M04: Purchases| Web resources associated with purchases, includes the following features: view purchase history, view cart, add product to cart and finalize purchase.|
|M05: User Administration and Static Pages|Web resources associated with user management, includes the following features: view and search user, delete user accounts. Web resources with static content are associated with this module: home, about and faq.|


## 2. Permissions
 
Permissions to be used in the modules in order to establish the conditions of access to resources.

| | | |
|-|-|-|
|PUB|Public| Group of users without any privileges|
|USR|User| Authenticated user|
|OWR|Owner| Authenticated user, can updated their profiles and make purchases|
|ADM|Administrator| Group of administrators|


 
## 3. Modules
  
### Module M01: Authentication and Personal Profile

Endpoints of Module Authentication and Personal Profile


* R101: Login Action /login
* R102: Logout Action /logout
* R103: Register From /register
* R104: Register Action /register
* R105: View Profile /users/{id}
* R106: Edit Profile Form /user/{id}/edit
* R107: Edit Profile Action /users/edit/{id}
* R108: Password Reset Form /password/reset
* R109: Password Reset Action /password/reset
* R110: Home Page

### R101: Login Action












 
## 4. JSON/XML Types
 
> Document the JSON or XML responses that will be used by the web resources.
 
## Web resources descriptors <note important>Do not include on the final artefact</note>
 
  * URL - Resource identifier, following the RESTful resource naming conventions 
  * Description - Describe the resource, when it's used and why
  * UI - Reference to the A3 user interface used by the resource
  * SUBMIT - Reference to the actions/requests integrated with the resource
  * Method - HTTP request Method
  * Parameters - Information that is sent through the URL, by a query string or path
  * Request Body - Data associated and transmitted with each request
  * Returns - HTTP code returned from a request
  * Response Body - Data sent from the server, in response to a given request
  * Permissions - Required permissions to access the resource