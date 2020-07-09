# Backend Routes 

### Users 
| Method    | URL              | Description                                               |
| :---      | :---             | :---                                                      |
|**GET**    |*/api/users*      |- returns all users.                                       |
|**POST**   |*/api/users*      |- submits a form, creating a new user instance.            |
|**GET**    |*/api/users/:id*  |- returns a single user.                                   |
|**PATCH**  |*/api/users/:id*  |- submits a form, updating a single user.                  |
|**DELETE** |*/api/users/:id*  |- from submission, sends *DESTROY* request for single user.|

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