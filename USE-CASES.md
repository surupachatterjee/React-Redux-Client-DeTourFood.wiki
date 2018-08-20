### Use Case 1: User to User Relation
All logged in users can view each other's reviews. On every restaurant page there are a list of reviews for that restaurant. 

Anonymous users can only see those reviews. 

Premium users can click on a the name of the user who has written a review. When a user clicks on a particular user's name mentioned on the review they navigate to their profile. The profile page has a public and private display. When a user views his/her own profile, they can see all confidential information including the details entered by them. When a user views another user's profile they see only the information that is made publicly available. On the profile page they can view all the reviews written by that user. 

### Use Case 2 : User Searches for a list of domain objects that match a criteria

All users have the privilege of searching the list of restaurants available on the website. There is a search bar at the top right corner of the website screen which gives the users a choice to select a city from the list of available options. 

Once the user clicks on the Select By City button, the user navigates to a search result page. On that page, all the restaurants who have registered with us are visible. 

### Use Case 3 : User views details of a particular domain object listed in the search results

All users can choose a city from the list of available options on the navbar at the right hand top corner of the website. Once the user clicks on the Select By City button, the user navigates to a search result page. On that page, all the restaurants who have registered with us are visible. 

Each restaurant has a button Order Now. Once the user clicks on the button, she/he navigates to the restaurant page. The restaurant page has the restaurant address below it's featured image. Below that the users can see the Menu and all the menu items are listed along with their price. 

Users can see reviews of other users for that particular restaurant. If they want to order any food item, users will have to sign up or login. 

### Use Case 4 : User views all domain objects related to the user

All users have different roles. And depending on their roles they have certain specific privileges. Anonymous users can see the list of restaurants and the menu items for a particular restaurant. They can read the reviews written by other users. 

Premium users can register on the website. They can view all the restaurants and menu items. They can order items from the menu. They can read and write reviews. Visit other people's profiles and view reviews written by them. 

Managers register their restaurant on the website by signing up and filling all the fields. They have access to the restaurant page and they can update the menu items. They can view the reviews on the page and they can manage orders. 

Chefs have access to add menu items to the menu. They have that privilege. They can add new items to the list, update the menu items. 

Admins have access to every user and restaurant who have registered with us. They can perform CRUD operations. They can create a user and a restaurant. They can view all the information. They can update the profiles. They can also delete the profiles. They have all the privileges that other users have.

### Use Case 5 : User views all other users related to the user

Premium users can view other users profiles and view the reviews written by them. They can view the public profile information of other users. 

### Use Case 6 : User related to a domain object

Premium users can order food online. They can add the menu items from the menu and confirm their order. They have the privilege to write reviews about restaurants. Users can add multiple addresses. They might have a primary and secondary addresses.

### Use Case 7 : Domain object related to another domain object

In our website many domain objects are linked to each other. Starting with users, users are related to the restaurants, reviews, order, address, and admin. Users can order from many restaurants. When users register on our website they can write reviews. They can update multiple addresses on their profile. And admin have CRUD rights over the user object.

Restaurants are linked with menu, orders, user and admin. Restaurants have menus and menus have menu items. Users can order from restaurants. The orders for a particular restaurant are linked with them. And admin have CRUD rights over the user object.

### Use Case 8 : Admin creates a user

Admin can create two types of users. One is a premium user and one is a restaurant. So an admin can register as both. Admin can update the profile information of users. Admin can CRUD reviews of users. Admin can order food from the menu. Admin can confirm orders. 

### Use Case 9 : Admin lists all users

Admin can view the list of all users on a page. All the users registered with the website will be displayed. 

### Use Case 10 : Admin edits/updates a particular user

Admin can create a new user, update the existing list of users. And can delete a user. Admin can edit and update a particular user's profile information. He can also add addresses for users. 

### Use Case 11 : Admin removes a user

Admin can delete a user from the list of registered users.

### Use Case 12 : Admin approves a restaurant

Admin has the right to approve a restaurant on our website. Once admin approves the restaurant, the restaurant appears in the list of active restaurants. Admin can set the state of restaurants to inactive as well. 
