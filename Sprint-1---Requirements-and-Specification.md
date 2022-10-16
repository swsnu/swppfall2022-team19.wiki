
# 도시락솔파미레도 1.0
Design and Planning Document 
10/15/2022

## Project Abstract
We develop a website that quickly and easily evaluates lunch box products of CU, GS25, and 7-Eleven in convenience stores in Korea easily and quickly. On this website, users can check the latest and popular lunch boxes from each of the three companies. The user can view the ratings for all the lunch box products, log in, and leave their own ratings. When evaluating a product, the evaluation is based on taste, cost-effectiveness, and repurchase intentions. Thus, the average of the total score of the evaluation score is set to the total rating. On the Product Details page, there is brief information on the product, evaluation scores, and comments section of the product to freely exchange opinions on the product. The user can check the products they reviewed and comments they left in their personal page. Moreover, the product recommendations are made based on the evaluation data they wrote.

## Customer: 
Customers are people who want to check the rating of convenience store products before purchase of a lunch box. Also, for people who want to participate in the review and people who want to get information about the new lunch box quickly.

## Competitive Landscape
GS, 7-Eleven, CU provides a list of new and differentiated products in their existing convenience store website. Specifically, CU provides details for each of their products, , and 7-Eleven has a function to indicate preference through the Like Button. 

However, the three websites above are focused mainly on product details and it is difficult to find customers review. There is a website called "펴늬," which provides discount information on convenience store products. Still, it is difficult to find out actual consumers' reviews about the products. There are also minor galleries, but the product review and comparison is hard and unclear. Our website focuses on the 'Product Evaluation and Review Sharing' feature that is lacking in the existing market. Product is evaluated based on consumers’ rating according to specific standards which is explained below in User Story section. Also, reviews are shared through the comment section.  Therefore, we believe that our website would provide a clearer and user focused convenience store review product to engage the users. 


## User stories
Regular user here refers to users who want to view or write a review for the product, their scenario varies by login. The product referred below refers to the lunch box. 

Login Pop-up
Feature: Login
Actors: Regular Users
Precondition: Users who are not logged in.
Trigger: Click User Page Button in the header of any pages when they are not logged in. Or click the Rating Tab or click Comment Area when they are not logged in.
Scenario: Users will see a Prompt called Login Pop-up that shows “This Function needs Login.” and have Buttons to log in with Kakaotalk API. 
Exceptions: Users already logged in.
Acceptance Test: 
When the user clicks USER PERSONAL PAGE  button in Header, if they are not logged in, 
Then the user will see a Login Pop-up.
 
Feature: Register
Actors: Regular Users
Precondition: Users who are not registered.
Trigger: Click Register Button in Login page.
Scenario: Using KakaoTalk API, get user information, check terms and policy of this Website and set user Nickname to finish registration. After registration, automatically direct to Home.
Exceptions: Users who were registered before. Users who do not type any character when they set Nickname.
Acceptance Test: 
After registering with Kakaotalk, users see a Page to enter Nickname. 
When the user enter more than one key that does not match with the username in the Website database
Then the user will see an alert that shows the user is successfully registered.
Then the user is directed to the registered login page.
 
## HEADER
Feature: Search
Actors: Regular Users
Precondition: No precondition is needed. This feature exists in all pages.
Trigger: Enter searching keywords in the search box and click Searching Button.
Scenario: With searching keywords, redirect to pages with a grid list of products matching the searching keys. Sort and list them in lexicographical order.
Exceptions: No Searching keywords are entered and click Searching Button.
Acceptance Test: When the user enters more than one key word and clicks Search Button in Header, then users will direct to pages with a grid list of products. The products are shown in lexicographical order.
 
Feature: Category
Actors: Regular Users
Precondition: No precondition is needed. This feature exists in all pages.
Trigger: Click Category Button “CU” “GS25” “7-Eleven” in Header.
Scenario: The users click the category button, then see the Product List Page.
Exceptions: No Exception. 
Acceptance Test: When the user clicks any of the category Button, the user will direct to the Product Lists Page of selected category.
 
Feature: User Personal Page Button 
Actors: Regular Users 
Precondition: Users who are logged in
Trigger: Click User Personal Page Button in Header. 
Scenario: The User will see a mini Toggle Page on the same page that the user was in. Inside the Toggle Page, there are Logout Button, My Liked Products Button, My Comments Button. 
Exceptions: The users who are not logged in will see Login Pop-up Page. 
Acceptance Test: When the user clicks the User Personal Page button, if the user is not logged in, then the user will see Login Pop-up Page. The whole website is covered with a half-transparent gray screen. If the user is logged in, then see Toggle Page. When clicking the Logout Button, the user is logged out and goes back to the Home Page. When clicking My Liked Products and My Comments Button,  direct to User Personal Page specific Tabs.
 
Feature: Logout
Actors: Regular Users
Precondition: Users who are logged in. 
Trigger: Click Logout Button in User Personal Page Toggle Page, when they are logged in. 
Scenario: Users are logged out and automatically go to the Home Page.
Exceptions: Users who are not logged in ( users who were not possible to see User Personal Page Toggle Page )
Acceptance Test: When the user clicks User Personal Page Button in User Personal Page Toggle Page, if the user clicks Logout, the user will direct to Home Page. If the user clicks the Cancel Button, the user stays on the original page. 
	

## HOME
Feature: To check the newest and most popular products among all the convenient stores. 
Actors: Regular Users
Precondition: No precondition is needed. This feature exists in Home page.
Trigger: No Trigger is needed. This feature exists in Home page.
Scenario: 
Exceptions: No Exception is needed. This feature exists in Home page.
Acceptance Test: 
 
Feature: To See the Detail Products. 
Actors: Regular Users
Precondition: No precondition is needed. This feature exists in Home page.
Trigger: No Trigger is needed. This feature exists in Home page.
Scenario: User enters Product detail page by clicking product details and using header. 
Exceptions: No Exception is needed. 
Acceptance Test: When User first enters the Home page, the user sees newest products and can slide left and right to see other products. By clicking one product, direct to the Product Detail Page.


## Product List Page

Feature 1) Show a grid of products
Actors: Regular users
Precondition: No precondition is needed. Any user can visit this page regardless of login.
Trigger: User clicks on the CU Button, 7-Eleven Button or GS Button on the bottom of the Home page.
Scenario: 
The products are shown in 4 columns and all products are shown in one page. 
The Detail Page is opened when the user clicks the Image of the product.
Exceptions: There are no exceptions for this page.
Acceptance Test: 
When the user scrolls down the page then it should show the images with related information on the bottom of each image.

Feature 2) Show the detail page of the selected product
Actors: Regular users
Precondition: No precondition is needed. Any user can visit this page regardless of login.
Trigger: User clicks the Image of a product.
Scenario: The page is redirected to ‘/Detail Page’.
Exceptions: There are no exceptions for this page.
Acceptance Test: 
When the user clicks on the Image then the user should see the Detail Page of that product.

## Detail page
Feature1) Shows the detail page of the product
Actors: Regular users
Precondition: No preconditions needed. 
Trigger: User clicks the image of Product in Product List Page or User Page.
Scenario: 
Half of the left side of the page shows the detailed information of the product like product name, price, picture and rating of the total review. 
The right side shows total reviews for specific criteria(taste, satiety, cost-effectiveness, Repurchase) in a form of rating scale of 5. There are two buttons at the top of the right side so that the user can switch between total review and user rating. The default would show the total review.
All comments for the product will be shown as the user scrolls down the page. The comments are listed by the latest comment. 
Exceptions: If there are no ratings for the product, the rating scale is set to 0.
Acceptance Test: 
	When the user clicks the Picture of the product. 
Then the user should see the details of the product, specific ratings, and comments. 

Feature2) Pop up Kakao Login page if user is not logged in
Actors: Regular user
Precondition: User is not logged in.
Trigger: User clicks My Review Button 
Scenario:
Since the user is not logged in, Kakao Login Page will pop up with a message “My Review is available after Login.” Users can move back to by clicking the Move Back Button.
When the user clicks login, the user will be Logged in with Kakao API. 
Exceptions: User is logged in.
Acceptance Test:
	When the user clicks My review  Button
	Then the user will see a message and a Kakao Login pop up. 
	When the user clicks Move back
	Then the user move move back to the previous step

Feature3)  Shows user’s review of the specific product
Actors: Regular user
Precondition: User is logged in
Trigger: User clicks My review Button 
Scenario: 
Users can see the rating scale for each of the criteria for review. 
Users can drag the rating scale and when they press Submit Button, their rating data will be added and updated to the total reviews. 
Exceptions: User is not logged in.
Acceptance Test: 
	When the user clicks My review Button
	Then the user can see the Rating Form and submit button
	
## COMMENT
	Feature1): Posts comment on detail page
Actors: Regular user
Precondition: User is logged in
Trigger: User click Post Button beside the comment input box
Scenario: 
The comment will be added to the top of the comment list. 
Exceptions: if no text is written in the comment input box, the post button is disabled.
Acceptance Test: 
	When the user clicks Post Button
	The the user will see their comment in the comment list

Feature2): Redirect to the Login page if not logged in
Actors: Regular user
Precondition: User is not logged in
Trigger: User clicks the Comment Input Box or Submit Comment Button
Scenario: 
Kakao Login Page will pop up with a message “Write Comment is available after Login.” Users can move back to by clicking the Move Back Button.
User can login with Kakao or move back to previous step by clicking Move Back
Exceptions: No exceptions.
Acceptance Test: 
		When the user clicks Comment Input Box or Submit Comment Button
		Then the user will see Kakao Login API and a Move Back Button


## USER PERSONAL PAGE 

Feature 1) See products that a user rated
Actors: Regular user
Precondition: A User is logged in
Trigger: A User clicks the Login Button.
Scenario: 
Users can see the list of products that the user rated.
Users can click banners to switch to other companies’ products that user rated. The default company would be CU.
Users can slide horizontally to see the products.
Exceptions: No exceptions.
Acceptance Test: 
When a user clicks the banner of other companies then the user should see those companies’ products that the user rated.
When a user clicks the banner of the same company the user is currently at, then again the user should arrive at the same page.
When a user slides to the right, then the new products should appear from the left and disappear to the right.

Feature 2) See Comments that a user wrote
Actors: Regular user
Precondition: User is logged in
Trigger: User clicks the Login Button.
Scenario: 
The comments that the user wrote are shown beneath the list of products the user rated.
The comments are shown in order of time.(the recent one at the top)
5 comments are shown for each page. By using the index, the user can see the previous comments.
Exceptions: No exceptions.
Acceptance Test: 
When the user gets into User Personal Space, then the user should see the
comments the user wrote with the recent ones on top.
When the user clicks the index number, then the user should see the comments the user wrote before. 

Feature 3) Delete Account
Actors: Regular user
Precondition: User is logged in
Trigger: User clicks the Delete Account Button.
Scenario: 
The Delete Account Button is placed on the left side of the page.
An alert message pops up and asks whether the user wants to delete the account.
If ‘Yes’ is clicked, the user is logged out and the Home Page is shown.
If ‘No’ of ‘Cancel’ is clicked, the user stays on the same page.
Exceptions: 
Acceptance Test: 
When the user clicks the Delete Account Button then the user will see a Prompt shows “Do you want to delete the account? This process is not possible to withdraw.” with two buttons “Yes” and “No” Buttons. 
When the user clicks the ‘Yes’ Button then the user should see an alert saying “Successfully Finished Delete Account. Hope to see you again!” and direct to the Home Page and also the user should be logged out.
When the user clicks the ‘No’ Button then the user should stay on the User Personal Space page.
When the user clicks the Cancel Button, the user stays in User Personal Page.

## User interface requirements
![스프린트1 목업 링크](https://user-images.githubusercontent.com/104995652/196046429-393d04d4-fd1e-47dc-a6b0-649891064547.png)

## Discussion for future iterations
We are considering to put a Like Button on each products so that user can track which product they prefer in their Personal Page. The number of likes in each product may be used as a scale to sort products. 
Since there is a Login function, we are considering implementing Account sign out in the Personal Page. 
If possible, we plan to do NLP on the comments to extract keywords that are relevant. Thus, it will be shown in the home page. There would be more discussions about using NPL throughout sprint2. 



## Implementation Plan
<img width="249" alt="화면 캡처 2022-10-17 012031" src="https://user-images.githubusercontent.com/104995652/196046470-fc8bc588-1449-4038-b1da-8549c8b238d3.png">





