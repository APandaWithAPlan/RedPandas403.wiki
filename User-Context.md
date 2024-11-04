# User Context

### Files
- `/components/UserContext.js`

### Description
`UserContext.js` serves as a central store for managing user state across the application, allowing components to access shared user information such as authentication status, user ID, and username. This context provides a consistent, application-wide user state without requiring repeated fetches from the backend.

---

### User Context Overview
- **Purpose:** `UserContext.js` maintains user-specific data, such as authentication status, user ID, username, and other details.
- **State Management:** By centralizing user state, `UserContext.js` ensures consistent access to user information throughout the application. The user data is stored in localStorage, enabling persistence even when the page is refreshed.

  ```javascript
  // Initial setup to load user data from localStorage on component mount
  useEffect(() => {
      const storedUser = localStorage.getItem('user');
      if (storedUser) {
          setUser(JSON.parse(storedUser));
      }
  }, []);
