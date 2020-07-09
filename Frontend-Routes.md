
All Pages except the Splash Page will follow this general structure:

- Root
   - App
     - NavBar(Containing the search fields and search button)
     - (main component of page)
     - Footer

The following routes, defined in App, will render the component between NavBar and Footer.

`/` Renders the Splash Page 

#### Users
`/signup` Renders Sign Up Form 
***
`/login`  Renders Login Form 
***
`/add_photo` Renders Drag/Drop Page to update Profile Picture
`/settings` Renders Profile Information Form
`/users/:id` Renders Profile Page 

#### Restaurants
`/restaurants/:id` Renders Restaurant Profile Page 
`/restaurants/:id/writeareview` Render Review Form 

#### Reviews
`/users/:id/` Renders profile page with reviews

#### Search
`/search?<req.params>` Renders table of search results. This table has a button to order search results by recency and rating 
