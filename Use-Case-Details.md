# Use Case Details

## 1. Product Search  
**Title**:Product Search  
**Actor:** User  
**Scenario:**  
* User enters keywords in the search bar.
* The system displays relevant search results instantly based on the keywords.
**Exception:**  
* Incorrect or unclear keywords leading to irrelevant results.  

**Precondition:**  
* User has internet connectivity.
* User accesses the GadgetHub platform through an supported device.    

**Postcondition:**    
* Successful: User views a list of products matching the search criteria.    
* Unsuccessful: User receives an error or no results message, with suggestions to refine their keywords.  
  
## 2. Filter Products  
**Title:** Filter Products  
**Actor:** User  
**Scenario:** 
* User searches for products and then applies filters like categories, and price ranges.
* System updates the search results based on selected filters.  

**Exception: ** 
* Filters leading to no results.  
* Incorrect filter settings by the user. 
 
**Precondition:**  
* User is on the search result page.  
* Relevant filters are available and working. 
 
**Postcondition:**  
* Successful: User sees expected search results.  
* Unsuccessful: No results being found  

## 3. Manage Product Listings  
Title: Manage Product Listings  
Actor: Seller  

**Scenario:** 
* User chooses to become a seller from their account and adds new products to their inventory, enters details, and uploads images.  
* Seller can also edit or delete products from their account.  

**Exception:**
* Data entry errors such as incorrect descriptions or categories.  
* System rejection of unsupported image formats or large file sizes.  

**Precondition:** 
* User must be logged in with sufficient permissions (e.g.User account login).  

**Postcondition:** 
* Successful: Product listings are updated in the user’s account.  
* Unsuccessful: Error message displayed, prompting to correct inputs or try again.  

## 4. Cart Management  
**Title:** Cart Management  
**Actor:** User  

**Scenario:**  
* User adds items to their shopping cart.  
* User can view, modify quantities, or remove items from the cart. 
 
**Exception:**
* Attempting to add out-of-stock items.  
* Errors in updating quantities.  

**Precondition:**
* Items are displayed on the website with an "Add to Cart" option. 
 
**Postcondition:**
* Successful: Cart updates to current selections and quantities.  
* Unsuccessful: Inability to update cart.

## 5. Checkout Process  
**Title:** Checkout Process  
**Actor:** User  

**Scenario:**   
* User proceeds to checkout from Home page  
* User selects from various payment methods and completes the transaction   

**Exception:**  
* Payment authorization fails.  
* Missing or incorrect information in payment or shipping details.  

**Precondition:**  
* Shopping cart has items.  
* Online payment account for online transactions  

**Postcondition**:  
* Successful: Transaction completed, order confirmation is sent.  
* Unsuccessful: Transaction failed, user is prompted to correct details or try another payment method.  

## 6. User Account Management  
**Title:** User Account Management  
**Actor:** User  

**Scenario:**
* User registers, logs in, updates preferences and views order history.  

**Exception:**
* Login issues due to incorrect details..  
* Delays or errors in updating preferences.  

**Precondition:**  
* User is on the GadgetHub website or app.  

**Postcondition:**  
* Successful: User accesses or modifies account settings.  
* Unsuccessful: Errors are reported, with user being asked to retry 
  
## 7. Wishlist Management  
**Title:** Wishlist Creation and Management  
**Actor:** User  

**Scenario:**  
* User adds items to their wishlist for future purchase.  
* User reviews and modifies items in the wishlist.  

**Exception:**  
* Issues adding items to the wishlist.  
* Problems accessing or sharing the wishlist.  

**Precondition:**  
* User is registered and logged in.  

Postcondition:   
* Successful: Wishlist is updated and can be viewed  
* Unsuccessful: User faces errors in managing their wishlist.  

## 8. Product Ratings and Reviews  
**Title:** Product Ratings and Reviews  
**Actor:** User  

**Scenario:**  
* User submits ratings and written reviews for products they have purchased or used.  
* Other users can view these ratings and reviews to make informed purchasing decisions.  

**Exception:**  
* Submission errors due to network issues.  
* Reviews exceed the given space  

**Precondition:**  
* User must have purchased the product User is logged in to their account.  

**Postcondition:** 
* Successful: Reviews and ratings are posted under the product for other users to see.  
* Unsuccessful: Review is not posted, and user is asked retry.  
   
