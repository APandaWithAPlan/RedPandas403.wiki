the /frontend/ directory, install react-router-dom for component navigation.
sh

Copy
npm install react-router-dom
Create the .js files for the Homepage, Login, and Signup components in the src/components/ directory.
On Linux:

sh

Copy
touch Homepage.js Login.js Signup.js
On Windows, use GUI or PowerShell:

sh

Copy
type NUL > Homepage.js
type NUL > Login.js
type NUL > Signup.js
Then create basic functions for each component to return their respective pages.

[Signup.js](https://signup.js/?formCode=MG0AV3)
javascript

Copy
function Signup() {
  return (
    <div>
      <h1>Signup</h1>
      <form>
        <div>
          <label htmlFor="username">Username:</label>
          <input type="text" id="username" name="username" required />
        </div>
        <div>
          <label htmlFor="studentEmail">Student Email:</label>
          <input type="email" id="studentEmail" name="studentEmail" required />
        </div>
        <div>
          <label htmlFor="newPassword">New Password:</label>
          <input type="password" id="newPassword" name="newPassword" required />
        </div>
        <button type="submit">Signup</button>
      </form>
    </div>
  );
}

export default Signup;
[Login.js](https://login.js/?formCode=MG0AV3)
javascript

Copy
function Login() {
  return (
    <div>
      <h1>Login</h1>
      <form>
        <div>
          <label htmlFor="username">Username:</label>
          <input type="text" id="username" name="username" required />
        </div>
        <div>
          <label htmlFor="password">Password:</label>
          <input type="password" id="password" name="password" required />
        </div>
        <button type="submit">Login</button>
      </form>
    </div>
  );
}

export default Login;
[Homepage.js](https://homepage.js/?formCode=MG0AV3)
javascript

Copy
import { Link } from 'react-router-dom';

function Homepage() {
  return (
    <div>
      <h1>Welcome to the Homepage</h1>
      <button><Link to="/signup">Go to Signup</Link></button>
      <button><Link to="/login">Go to Login</Link></button>
    </div>
  );
}

export default Homepage;
[App.js](https://app.js/?formCode=MG0AV3)
javascript

Copy
import { BrowserRouter as Router, Route, Routes } from 'react-router-dom';
import Homepage from './components/Homepage';
import Signup from './components/Signup';
import Login from './components/Login';

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/" element={<Homepage />} />
        <Route path="/signup" element={<Signup />} />
        <Route path="/login" element={<Login />} />
      </Routes>
    </Router>
  );
}

export default App;