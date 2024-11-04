# Email Verification

### Files
- `/api/sendVerificationEmail.js`
- `/api/verify.js`
- `/components/EmailVerification.js`

### Description
The email verification feature ensures that users provide valid email addresses upon signing up, helping maintain account security and authenticity.

### Email Verification Flow
1. **Generating the Verification Link:**  
   - `sendVerificationEmail.js` generates a unique verification link with a token and sends it to the user’s email address upon registration.
2. **Confirming Email Verification:**
   - When the user clicks the verification link, it triggers `verify.js` to confirm the user’s email in the database, completing the verification process.

### Component Details
- **EmailVerification.js**: This frontend component is responsible for displaying the user interface for verification. It shows success or error messages depending on the outcome of the verification.

### Troubleshooting
- **Common Issue 1:** *Verification link not sending*  
  - Solution: Check the email service setup in `sendVerificationEmail.js` to ensure it’s correctly configured and can send emails.
  
- **Common Issue 2:** *Token expired or invalid*  
  - Solution: Ensure that tokens are generated correctly in `sendVerificationEmail.js` and have an adequate expiration period to prevent early invalidation.

- **Common Issue 3:** *Email verification UI not updating*  
  - Solution: Verify that `EmailVerification.js` is correctly linked to the verification endpoint in `verify.js` and is handling responses properly to display success or error messages.

