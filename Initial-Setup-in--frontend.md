In the /frontend/ directory, install react-router-dom for component navigation.

npm install react-router-dom

Create the .js files for the Homepage, Login, and Signup components in the src/components/ directory.
On Linux:

`touch Homepage.js Login.js Signup.js`

On Windows, use GUI or PowerShell:

`type NUL > Homepage.js`

`type NUL > Login.js`

`type NUL > Signup.js`




Then create functions for each component to return their respective pages.

### Signup.js

Added username, password, and email fields.

Signup Button

### Login.js

Added username and password fields.

Login Button

### Homepage.js

Added buttons that go to /login and /signup

### App.js

Using react-router-dom to declare all routes within the app.

Each route goes to a corresponding component.

/ going to homepage

/login going to login

/signup going to signup




This all goes with the original push of the frontend and backend folder to main branch


