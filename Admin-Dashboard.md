# Admin Dashboard

### Description
The Admin Dashboard provides administrators with a centralized interface to manage key aspects of the application, including user verification, monitoring reported posts, and handling reported users.

### Files
- `/components/AdminDashboard.js`

### Accessed Components
- `/components/ReportedPosts.js`: Handles the display and management of reported posts, allowing admins to review flagged content and take appropriate action.
- `/components/UserVerification.js`: Allows admins to verify new users, with options to approve or deny access based on the user’s status and actions.

### Key Features
- **User Verification:** 
  - Displays a list of users awaiting verification.
  - Provides admins with options to approve or deny access to new users.
  - Managed through `UserVerification.js`, which interfaces with the backend to update user status.
  
- **Reported Posts:**
  - Displays a list of posts reported by users for potential guideline violations.
  - Allows admins to review each post and decide on actions such as deleting or marking them as reviewed.
  - Managed through `ReportedPosts.js`, which retrieves and displays reported posts from the backend.

- **Subject Submission:**
  - Displays a list of submissions reported by users on the homepage for potential new subjects to be added.
  - Allows admins to review each post and decide on actions such as deleting or marking them as reviewed.
  - Managed through `ReportedPosts.js`, which retrieves and displays reported posts from the backend.

### Usage
1. **Navigate** to the Admin Dashboard from the main application menu.
2. **Access Sections:** Use the sidebar or navigation tabs to access each section (User Verification, Reported Posts, Reported Users).
3. **Perform Actions:** Within each section, admins can view the relevant information and take actions, such as:
   - **User Verification:** Approve or deny user verification requests directly within `UserVerification.js`.
   - **Reported Posts:** Review, delete, or mark posts as reviewed within `ReportedPosts.js`.
   - **Subject Submission:** Review submissions for potential new subjects.



### Example Workflows
- **Verifying a User:** 
  1. Go to the "User Verification" section.
  2. Select a user awaiting verification.
  3. Choose to "Verified" or "Not Verified" based on the user’s profile information.
  
- **Reviewing a Reported Post:**
  1. Navigate to the "Reported Posts" section.
  2. Select a post from the list to review its content.
  3. Decide whether to delete the post or mark it as reviewed.

- **Reviewing a Reported Post:**
  1. Navigate to the "Subject Submission" section.
  2. Review any post from the list for consideration.

