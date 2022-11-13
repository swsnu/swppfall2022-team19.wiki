
# LET ME CU 2.0
Design and Planning Document 
11/13/2022

## System Architecture
<img width="605" alt="스크린샷 2022-11-13 21 20 07" src="https://user-images.githubusercontent.com/52576276/201521483-ef1a0a45-79d9-4a0c-a58e-40102343640e.png">


## MVC pattern 
Above is the overall MVC pattern for our project. There are 7 Views and 5 Models. The controller is specified in the later part of this document. 

## Model 
Here is E-R(Entity Relationship) diagram for model design. 

<img width="996" alt="스크린샷 2022-11-13 21 24 35" src="https://user-images.githubusercontent.com/52576276/201521523-b32beba7-5955-4bdb-a887-93050c389e32.png">

Rectangle stands for entity set, with attributes listed below. The top attribute with an underline represents the primary key for each entity. The relationships are linked with lines. For example, the user to Comment entity is mandatory to many optional relationships since users may or may not have written comments. This applies to the rest of the entities. 
 
## View
<img width="991" alt="스크린샷 2022-11-13 21 26 13" src="https://user-images.githubusercontent.com/52576276/201521578-56d23c21-2039-4832-9f77-6bc13c057c55.png">
<img width="988" alt="스크린샷 2022-11-13 21 26 20" src="https://user-images.githubusercontent.com/52576276/201521582-e68ea0dd-c03e-4685-9db9-2ec6704673e8.png">

Difference: In View, we change Page Names written above. We combined several Detail Pages into one Detail Page. Header is changed according to user stories. Also Added Sign Up Page and after signing up, the user will be directed to Sign In Page. 
 
 
### Sign In Page ( ‘/signin’) 
Start with signin. 
If the user enters ID and Password and clicks the Sign In button. Go to Main Page with entered user ID.
 
### Header
Exists on all pages except for Sign In Page and Sign Up Page.
If the user clicks MainPageButton, go to Main Page.
If the user clicks CompanyButton, go to the Product List Page with a certain category.
If the user enters searching keywords in searchingBox, then show the result that matches with a searched key in the Product List Page.
If the user clicks my Page Button, show personal page information.
 
### Main Page ( ‘/home’)
shows product block list with two sorted methods, one for the newest products, and one for the hottest products. 
If the user clicks a certain product block, show the detail product on the Product Detail Page.
If the user clicks the ‘moveRight’ or ‘moveLeft  button, then other products matched with a certain filter will be presented in order.
 
### Category Page( ‘/category/:mainCategory/’)
shows product block list in grid style that matches filters of mainCategory.
If the user clicks a certain product block, it shows a detailed product in the Product Detail Page.
If the user clicks the page index button, it shows up to 32 products.
 
### Search Result Page( ‘/searchProduct/:searchingKey’)
shows product block list in grid style that matches certain filters like searching result products.
If the user clicks a certain product block, it shows a detailed product in the Product Detail Page.
 
### Product Detail Page( ‘/productDetail/:id/’)
Product Detail Page performs four components. One is to see the detail of product(ProductBlock.tsx), another is the personal rate to the product(RatingForm.tsx), third is to show the total Rating(TotalRatingList.tsx), and  a list of all reviews by users on that product(ReviewList.tsx). The only component that changes based on the state of user is RatingForm. 
If the user did not leave a rate
If the user clicks clicks “내 평가 남기러 가기” button, user can leave review for the product. 
It shows “저장”button “취소”button. If the user clicks “저장” button, the review is saved. If the user clicks “취소”button, the user goes back to seeing “내 평가 남기러 가기” button.
If user  did leave a rate
User can see “평가 수정” button and “평가 삭제” button. 
If user clicks “평가 수정” button, user can modify the review. User can click “수정 저장” button to save the edit or click “평가 취소”button to move back to seeing their review. 
If user clicks “평가 삭제”button, the review is deleted and user will see “내 평가 남기러가기” button again. 
 
### My Page(‘/user/:id’)
shows products that the user rated and comments that a user liked.
If the user clicks a certain product block, it leads to its Product Detail Page.
If the user clicks the 'MoveRight’ or ‘MoveLeft’ button, it places the next product block in the middle. 
If the user clicks a certain review block, it leads to its Product Detail Page.
If the user clicks the page index button, it shows up to 5 reviews for each. 
 

