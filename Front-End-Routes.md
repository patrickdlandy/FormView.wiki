React components on the single-page app are organized in this structure:

* Root
  * App
    * Main Component
 

The following routes will each render a main component from the app file:

* /
  * Splash or Form Index (conditional based on login)
* /login (Auth Route)
  * LoginForm
* /signup (Auth Route)
  * SignupForm
* /forms/:formId
  * FormShow (Protected Route)
* /new
  * FormCreate (Protected Route)
* /edit/:formId
  * FormEdit (Protected Route)