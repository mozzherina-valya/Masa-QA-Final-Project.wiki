Here are some Test Cases Examples

***


### 1. E2E Testing 

| Step | Description | Data | Expected result |
| :---: | --- | --- | --- |
| 1 | Scroll the Home page down | | The second subsection with brand line and 3 ad banners showed up |
| 2 |Click on “SHOP NOW“ button from the left banner | | The Women page with female products opened |
| 3 | Type in the “Search product” field the query “jeans“ and press Enter | | The catalogue showed relatable products, the sorting settings changed from “default“ to “relevance“ |
| 4 | Drag the filter scale to “90 ₪ – 120 ₪“ and press “FILTER“ button | | The products that do not match the filtered price disappeared |
| 5 | Click on “Sort by price: low to high“ button from the sorting settings list | | The products were sorted according to the requirement |
| 6 | Click on “Basic Grey Jeans“ item from the catalogue | | The product card opened, description, additional info, tags and photo are correlated to the item |
| 7 | Click on “Additional information“ button below the product photo | | “Additional information” subsection opened, text corresponds with the item |
| 8 | Click on “ADD TO CART“ button | | The line “''Basic Grey Jeans'' has been added to your cart“ appeared above the product card, the product number updated to “1“ on the cart bag icon, the subtotal nearby updated to the item’s price |
| 9 | Click on item from the “Related products“ suggestions (ex.: “Lemons Tshirt“) | | The product card opened, description, additional info, tags and photo are correlated to the item
| 10 | Click on “Reviews“ link below the product photo | | The list of reviews and “Add a review“ form opened
| 11 | Fill in required fields in the “Add a review“ form | Your rating: *****. Your review: “pretty thing, loved it, purchasing two more for my sisters“. Name: “testname“. Email: “test@gmail.com“ | The fields were filled with the current data, rating scale was set
| 12 | Click on “SUBMIT“ button | | The review appeared at the end of the review list with “Your review is awaiting approval” marking
| 13 | Return to the product card and enlarge quanity to 2 | | The quanity box filled with 2
| 14 | Click on “ADD TO CART“ button | | The line “2 × ‘'Lemons Tshirt’' have been added to your cart” appeared above the product card, the product number updated to “3“ on the cart bag icon, the subtotal updated according to the price of the added items
| 15 | Click on “VIEW CART“ button | | The Cart page with added items opened
| 16 | Enlarge “Basic Grey Jeans“ quanity to 2 | | The quanity box filled with 2
| 17 | Click on “UPDATE CART“ button | | The items' quanity and subtotal updated according to the changes
| 18 | Click on removal button (X) | | The items were removed from the cart, the subtotal updated according to the changes, the line “'Basic Grey Jeans'' removed” with the “Undo?“ button appeared above the product list
| 19 | Click on “Undo?“ button | | The items returned to cart, the subtotal updated according to the changes
| 20 | Fill the “Coupon code“ box with the “OFF20“ and click on “APPLY COUPON“ button | | The subtotal changed according to the applied coupon
| 21 | Cut “Lemons Tshirt“ quanity to 0 and click on “UPDATE CART“ button | | The items were removed from the cart, the subtotal updated according to the changes
| 22 | Click on “PROCEED TO CHECKOUT“ button | | The Checkout page opened
| 23 | Fill in the required fields from the billing details form | First name: “testname“. Last name: “nametest“. Country: “Israel”. Street: “HaRav Nisanbaum 37“. Apartment: “127“. Postcode: “634693”. City: “Bat Yam”. Phone: “0583658907”. Email address: “test@gmail.com” | The fields were filled with the current data
| 24 | Change shipping tariff from “Free shipping“ to “Delivery Express“ | | The tariff changed, the total updated according to the shipping price
| 25 | Choose the payment method | | The payment information updated according to the selected method
| 26 | Click on “PLACE ORDER“ button | | The page with payment opened

***

### 2. Website Search Testing

| Step | Description | Data | Expected result |
| :---: | --- | --- | --- |
| 1 | Click in search button from the header of the site | | Search field opened |
| 2 | Type in the product name | “bag“ | Search results page opened, relatable products were found |
| 3 | Click in search button from the header of the site | | Search field opened |
| 4 | Type in the subsection title | “men“ | Search results page opened, the link to the required subsection and the relatable products were found |
| 5 | Click in search button from the header of the site | | Search field opened |
| 6 | Type in the keyword | “team“ | The page containing required keyword was found |
| 7 | Click in search button from the header of the site | | Search field opened |
| 8 | Type in a digit | “2“ | The page returned no results and “Sorry, but nothing matched your search terms. Please try again with some different keywords“ line |
| 9 | Click in search button from the header of the site | | Search field opened |
| 10 | Type in a number | “240“ | The page returned no results and “Sorry, but nothing matched your search terms. Please try again with some different keywords“ line |
| 11 | Click in search button from the header of the site | | Search field opened |
| 12 | Press space and enter | | The page returned no results and “Sorry, but nothing matched your search terms. Please try again with some different keywords“ line |
| 13 | Click in search button from the header of the site | | Search field opened |
| 14 | Type in a special character | “!“ | The page returned no results and “Sorry, but nothing matched your search terms. Please try again with some different keywords“ line |
| 15 | Click in search button from the header of the site | | Search field opened  |
| 16 | Type in a sequence of special characters | “!#$%“ | The page returned no results and “Sorry, but nothing matched your search terms. Please try again with some different keywords“ line|

***

### 3. Catalogue Testing

| Step | Description | Expected result 
| :---: | --- | --- 
| 1 | Type in the “Search product” field the query “shoes“ and press Enter | The catalogue showed relatable products, the sorting settings changed from “default“ to “relevance“
| 2 | Drag the filter scale to “100 ₪ – 120 ₪“ and press “FILTER“ button | The products that do not match the filtered price disappeared
| 3 | Click the “Women“ link under the “Categories“ section | The Women page with female products opened, filter & sorting settings returned to default mode
| 4 | Click on “Sort by popularity“ button from the sorting settings list | The products were sorted according to the requirement
| 5 | Click on “Sort by average rating“ button from the sorting settings list | The products were sorted according to the requirement
| 6 | Click on “Sort by latest“ button from the sorting settings list | The products were sorted according to the requirement
| 7 | Click on “Sort by price: low to high“ button from the sorting settings list | The products were sorted according to the requirement
| 8 | Click on “Sort by price: high to low“ button from the sorting settings list | The products were sorted according to the requirement
| 9 | Drag the filter scale to “30 ₪ – 180 ₪“ and press “FILTER“ button | The products that do not match the filtered price disappeared, sorting settings saved (“Sort by price: high to low“)
| 10 | Click on arrow switch button | The second page with products opened, filtering and sorting settings saved
| 11 | Click on “1“ page button | The first page with the same filtering and sorting settings opened
| 12 | Close the page and exit the test | Page closed, test complited
