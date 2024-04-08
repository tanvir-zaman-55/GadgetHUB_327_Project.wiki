# Software Requirements Specification  for GadgetHUB  
**Prepared by**  
Tanvir Zaman - 203 1592 642  
Hasan Mumtaz- 212 1647 642  
Ramiza Rahman- 212 2370 642  
Lamia Kalim - 213 1980 042  

## Chapter 1: Introduction
GadgetHUB is an online tech store with a wide selection of electronic products necessary. In the present era, efficiency and convenience are the driving forces behind customer behavior. Our Web Application will act as a one-stop shop, providing a simple, user-friendly platform for clients to browse and buy the newest electronics with ease, especially considering how competitive the e-commerce industry is.

### 1.1 Purpose
The purpose of this document is to outline the Software Requirements Specification (SRS) for the Tech Shop Web Application. With features like product management, sophisticated search and filtering, product recommendations, a smooth checkout procedure, user accounts, wish lists, and user reviews and ratings, this application seeks to deliver an amazing online shopping experience. To draw in and keep users, the portal will also offer discounts and promotions.

### 1.2 Intended Audience
 * Developers: To comprehend the needs of the system and direct the  creation of the application.  
 * Project testers should base their tests on the functional and non-functional specifications listed in this document.  
 * Marketing Department: To plan how to successfully market the features and     advantages of the program.  
### 1.3 Intended Use
As an online shopping platform, the Gadgethub Web Application will allow users to: 
  * Browse and buy electronic products.
  * Take care of their orders and monitor delivery.
  * Gain from tailored product suggestions.
 * Take part in sales and maximize your discounts. 

### 1.4 Product Scope
This web application, which offers a large selection of devices, will appeal to both casual shoppers and tech enthusiasts. Its objective is to make online buying easier, more approachable, and pleasurable for consumers while simultaneously providing a venue for sellers to raise the awareness of their wares.
### 1.5 Risk Definition
 * Technical issues that could compromise the user's experience.
 * Security holes that might allow user information to be compromised.
  * Inventory mishandling resulting in problems with order fulfillment

## Chapter 2: Overall Description
Our Tech Shop Web Application seeks to revolutionize electronic device online shopping.
### 2.1 User Classes and Characteristics
 * End users(Customers): People who want to buy electronics online.
 * Vendors: Companies or people looking to use the platform to sell their electronic goods.
 * Administrators: Those who oversee and uphold the web application, guaranteeing its smooth functioning.
### 2.2 User Needs
Customers require an easy-to-use, dependable, and safe online shopping experience for electronics. For vendors to sell their items, a platform with strong product management features is necessary, and administrators need effective tools for platform management.
### 2.3 Operating Environment
 * OS Compatibility: The application should be compatible with major operating systems (iOS, Android, Windows, macOS) with web access.  
 * Database: MongoDB
 * Platform: HTML, CSS, JS, ReactJS framework, Bootstrap
### 2.4 Constraints
 * A maximum of 6-8 weeks are allotted for development.
 * Scalability is required to handle an expanding user base and product database.
### 2.5 Assumptions
 * Users are familiar with the fundamentals of internet buying.
 * Users can access a gadget that is connected to the   internet.

## Chapter 3: Requirements
### 3.1 Functional Requirements
1. As a user, I want to be able to quickly look up products using keywords.  
Confirmation:     
   * Based on the supplied keywords, quickly and precisely receive search results.  

2. As a user, I want to be able to refine my surfing experience by exploring products and filtering search results based on brands, categories, and price ranges.  
Confirmation:   
   * Examine refined search results skillfully arranged according to brands, categories, and price points.
3. As a user,I want to be able to add, amend, and remove products from my account, as well as add photographs and thorough descriptions.    
Confirmation:     
   * Product details have been successfully updated with pictures and descriptions.    

4. I want to be able to add the things I want, see what's in it, and change the quantity as needed by using a shopping cart.  
Confirmation:     
    * Easily modify quantities while viewing the new cart contents with accuracy.  
  
5. As a user, I want to make purchases quickly and easily by using a checkout procedure that is simple, offers guest checkout, a variety of payment options, and safe transactions.  
Confirmation:  
     * Complete purchases using preferred payment options and get an order confirmation.  

6. In order to track orders, modify preferences, and view order history, I as a user would like to establish and maintain user accounts.  
Confirmation:   
    * Get access to customized settings, order tracking, and a confirmation that your account was created.  

7. As a consumer, I want to put my favorite things on wish lists so I can buy them later or share them with others.  
 Confirmation :  
    * Verify that products have been added to wishlists and check the items you've bookmarked for further review. 
 
8. As a user, I wish to rate and evaluate things personally to help other buyers make wise selections.  
Confirmation:   
    * After reviews and ratings are successfully posted, you will receive a confirmation that will be accessible to help other consumers make judgments about what to buy.  

### 3.2 Non-Functional Requirements  
Performance Requirements:
  * The program needs to be able to effectively manage several users at once.
 *  Page and interaction load times shouldn't be longer than three seconds.
Error Handling:
 * Errors should be graciously handled by the system, giving users accurate information and safeguarding their data.
Safety Requirements:
 * User data must be protected, ensuring privacy and trust.
## Appendix A: Glossary
SRS:The Software Requirements Specification (SRS) is a document that outlines the functions and expected performance of the software.  
UI/UX: The foundation for design and usability that guarantees user interface/user experience


