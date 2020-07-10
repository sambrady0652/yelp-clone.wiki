
All Pages excluding the Splash Page will follow this general structure:

- Root
   - App
     - NavBar(Containing the search fields and search button)
     - (main component of page)
     - Footer
The following routes, defined in App, will render the component between NavBar and Footer.

### Home, Search, and Login
| Method    | URL                  | Description                                               |
| :---      | :---                 | :---                                                      | 
|**GET**    |`/`                   | Renders the Splash Page                                   |
|**GET**    |`/login`              | Renders Login Form                                        |
|**POST**   |`/login`              | Submits Login Form, logs user in, redirects to Splash Page  |
|**GET**    | `/search?<req.params>`| Renders table of search results. This table has a button to order search results by recency and rating|


### Users 
| Method    | URL                  | Description                                               |
| :---      | :---                 | :---                                                      | 
|**GET**    |`/users/signup`        | Renders Sign Up Form                                      |
|**POST**   |`/users`              | Submits Sign Up Form, creating a new user instance.       |
|**GET**    |`/users/:id`          | Renders a single user's Profile Page.                     |
|**GET**    |`/users/:id/settings` | Renders editable Profile Information Form. Editable elements include profile picture, name, email, and password.                     |
|**PATCH**  |`/users/:id`          | Submits Profile Information Form, updating a single user  |
|**DELETE** |`/users/:id`          | Submits  *DESTROY* request for single user                |
|**GET**    |`/users/:id/favorites` | Renders list of users favorite restaurants | 
|**POST**    |`/users/:id/favorites` | Adds restaurant to User's Favorites List | 
|**DELETE**    |`/users/:id/favorites/:id` | Removes restaurant from User's Favorites List | 


### Restaurants 
| Method    | URL              | Description                                               |
| :---      | :---             | :---                                                      |
|**GET**    |`/restaurants/:id` | Renders a restaurant's Profile Page. This includes a list of all of its reviews. |

### Reviews 
| Method    | URL                           | Description                                               |
| :---      | :---                          | :---                                                      |
|**GET**    |`/restaurants/:id/reviews/new` | Renders New Review Form. |
|**POST**   |`/restaurants/:id/reviews`     |Submits New Review form, creating a new review instance |
|**GET**    |`/restaurants/:id/reviews/:id/edit` | Renders Edit Review Form |
|**PATCH**  |`/restaurants/:id/reviews/:id`     |Submits Edit Review Form, updating a single review.|
|**DELETE** |`/restaurants/:id/reviews/:id`            |Submits *destroy* request for a single review.|