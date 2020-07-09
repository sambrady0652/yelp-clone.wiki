## Yelp Project:

Yelp is a website that provides a users access to a database of businesses. Users can review and rate businesses. Businesses can provide users with information about themselves.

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
   - Ratings (detailed below)
   - Location
   - Photos
   - Reviews Score (see below for more details)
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

##### 3. Reviews and Ratings
- Authorized Users create reviews and ratings on businesses.
- Allow users to post pictures of businesses.
- Allow users to tag reviews with pre-determined values.

##### 4. Search Functionality
- Users can search by business name, type, amenities.
- Search by location (city or zip).
- Incorporate map usage.

##### 5. Filter Functionality
- Filter search results (price, category, and amenities).  

##### Bonus - Possibly implement "Friends"

#### First Draft Database

!(https://github.com/sambrady0652/yelp-clone/blob/master/yelpDB.png)

-------
### Elements
##### Users
    - Name
    - Sign up
    - Sign in
    - Comment
    - Rate
    - Add Pictures

##### Business Page
    - Name
    - Type
    - Subtype
    - Phone Number
    - Address
    - Hours
    - Rating
    - Reviews
    - Pictures

---------

