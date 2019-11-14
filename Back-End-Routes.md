# API Endpoints

users

* POST /api/users - Create user
* GET /api/users/:id - Show User

session

* POST /api/session - log in (create session)
* DELETE /api/session - log out (destroy session)

forms

* GET /api/forms/:id - fetch form
* POST /api/forms - create form
* GET /api/forms - fetch all forms
* PATCH /api/forms/:id - update form
* DELETE /api/forms/:id - destroy form

elements 

* POST /api/elements - create element
* GET /api/elements - fetch all elements

options (currently not implemented beyond the database/routes file)

* POST /api/options - create option
* GET /api/options - fetch all options



