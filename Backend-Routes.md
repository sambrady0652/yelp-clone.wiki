# Backend Routes 

### Users 
| Method    | URL                  | Description                                               |
| :---      | :---                 | :---                                                      | 
|**GET**    |`users/signup`        | Renders Sign Up Form                                      |
|**POST**   |`/users`              | Submits Sign Up Form, creating a new user instance.       |
|**GET**    |`/users/:id`          | Renders a single user's Profile Page.                     |
|**GET**    |`/users/:id/settings` | Renders Profile Information Form                          |
|**PATCH**  |`/users/:id`          | Submits Profile Information Form, updating a single user  |
|**DELETE** |`/users/:id`          | Submits  *DESTROY* request for single user                |

### Restaurants 
| Method    | URL              | Description                                               |
| :---      | :---             | :---                                                      |
|**GET**    |*/api/restaurants* |- returns all restaurants.                                |
|**GET**    |*/api/restaurants/:id* |- returns a single restaurant. |

### Reviews 
| Method    | URL                           | Description                                               |
| :---      | :---                          | :---                                                      |
|**GET**    |*/api/restaurants/:id/reviews* |- returns all reviews associated with a single restaurant. |
|**GET**    |*/api/users/:id/reviews*       |- returns all reviews associated with a single user.       |
|**POST**   |*/api/reviews*                 |- submits a form, creating a new review instance.          |
|**PATCH**  |*/api/reviews/:id*             |- submits a form, updating a single review.|
|**DELETE** |*/api/reviews/:id*             |- from submission, sends *DESTROY* request for a single review.|