MERNolithic comes with a few API endpoints already set up ready for use.  There are /auth/ endpoints and /api/ endpoints.  The /auth/ endpoints have to do with user authentication, while /api/ endpoints are for everything else.

**/auth/ endpoints**
* **POST /authenticate** - synonymous with "login".  Accepts email and password in the req.body and returns a JWT auth token if the credentials are valid.
* **POST /user** - used to create a new user.
* **GET /checkToken** - used to verify an existing token in the users browser cookies.
* **GET /logout** - used to invalidate the auth token in the cookie and clear the cookie.

**/api/ endpoints**
* **POST /primaryitems** - used to create the primary items
* **GET /primaryitems/:id** - used to get a primary item by its ID
* **PUT /primaryitems/:id** - used to update a primary item by its ID
* **GET /primaryitems/** - used to getall the primary items for a user

**NOTE: ** The primary items model and endpoints are intended to be replaced with the name of your primary data object.  It is assuming if you decide to use the database that you will have at least one data object you will be using and this is a small head start.
