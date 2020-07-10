### Project Overview:
------

Welp is a website that allows users to view, review, and search restaurants in their area. Users can search for their favorite restaurants by name, keyword, or location and refine their searches by featured amenities available at each restaurant.
 
------
### Plan for Implementation:
##### 1. User Accounts
- A Guest Login Account is available to demo all features of the site as an Authorized User. 
- New Users can create, read, update, and delete Account information to become an Authorized User. In order to create an account, users must provide the following information: 
   - First Name
   - Last Name
   - Unique email 
   - City and State 
   - password

- Authorized Users will have a Profile Page, which detail the following information:
   - Profile Picture
   - First Name
   - Last Initial
   - Reviews (detailed below)
   - Location
   - Photos
   - Reviews Score (see below for more details)
- Authorized Users will have a Favorites Page, which shows all restaurants that the User has Favorited. Users can un-favorite Restaurants to remove them from this list. 
- Authorized Users will have a Settings Page, which allows them to change their name, email, password, location, and edit their Reviews.
> Note: Authorized Users do not have the ability to create, update, or remove Restaurants from the site at this time

##### 2. Restaurant Pages
- Restaurants have Profile Pages, which detail the following information: 
   - Name
   - Location & Hours 
   - Website & Phone Number 
   - Photos
   - Average Star Rating 
   - Reviews 
   - Amenities list - a checkbox-style indicator of various restaurant qualities (e.g. "Delivery", "Outdoor Seating", etc.)
   - Keyword Categories (e.g. "Pizza", "Burgers", etc.)
- Restaurants with the most Favorites in each keyword category will be displayed on the Splash Page as the "Top Picks". 

##### 3. Reviews
- Authorized Users can create, read, update, and remove Reviews of Restaurants.
- A Review includes:
  - A Rating from 1 to 5 Stars
  - A Timestamp detailing when the rating was posted.
  - Optional Photos
  - Required Text Area field
  - A 'Funny', 'Useful', and 'Cool' rating of the Review 
- Upon Submission, Reviews will be posted on the User's Profile and Restaurant's Profile Pages. Users can edit or delete their reviews from their Profile Settings Page. 
- Users can read Reviews on Restaurant Profile Pages, Users' Profile Pages, and the Splash Page in order of Newest First, Oldest First, Highest Rating(5 Stars) First, or Lowest Rating(1 Star) First.

##### 4. Search Functionality
- Users can search for Restaurants by Name and/or Keywords 
- Users can search by location (city or zip), but not by address or Geographical Nearness
- Faceted Search using MapBox, Users can view businesses on map feature.
- Faceted Search Checkbox Sidebar to filter search results by Amenities (e.g. "Has Outdoor Seating") 

##### 5. Site and Database are hosted by Heroku 

##### 6. Expanded Social Features
- Users have a Friends List they can Add and Remove other Users to/from 
- Users have a Favorites List they can Add and Remove Restaurants to/from
- Restaurants with the most Favorites in each category (e.g. "Pizza") can be designated "Top Choice" on their Profile Page

##### 7. Provided README.md and Documentation
- README will contain Screenshots of Implementation, Code Snippets, and detailed information of each Feature.
- Documentation will contain schemas and wireframes.
