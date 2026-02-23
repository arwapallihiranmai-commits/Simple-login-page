# Authentication Pages (HTML Demo)

This project contains 5 basic HTML authentication pages with simple
redirection logic using JavaScript.\
It is a front-end demo (no backend/database).

## 📂 Project Structure

auth_pages_interlinked/ │ ├── index.html ├── login.html ├──
register.html ├── forgot-password.html ├── reset-password.html └──
dashboard.html

## 📌 Pages Overview

### 1️⃣ Login Page (login.html)

-   Username input
-   Password input
-   Login button (redirects to Dashboard)
-   "Forgot Password?" link
-   "Create a New Account" link

### 2️⃣ Registration Page (register.html)

-   Name input
-   Email input
-   Phone number input
-   Password input
-   Confirm password input
-   Register button (redirects to Login page)

### 3️⃣ Forgot Password Page (forgot-password.html)

-   Email input
-   Send reset link button (redirects to Reset Password page)

### 4️⃣ Reset Password Page (reset-password.html)

-   New password input
-   Confirm password input
-   Update button (redirects to Login page)

### 5️⃣ Dashboard Page (dashboard.html)

-   Displays: Welcome to My Dashboard
-   Logout button (redirects to Login page)
-   Demo login protection using localStorage

------------------------------------------------------------------------

## 🚀 How to Run the Project

### Option 1: Open Directly

1.  Download and extract the ZIP file.
2.  Open index.html in your browser.

### Option 2: Run Using Local Server (Recommended)

1.  Open terminal inside the project folder.
2.  Run:

python -m http.server 8000

3.  Open browser and visit:

http://localhost:8000

------------------------------------------------------------------------

## 🔐 Demo Authentication Logic

-   When Login is clicked, localStorage stores a flag (isLoggedIn).
-   Dashboard checks this flag before loading.
-   Logout clears the flag.

⚠️ This is for demonstration purposes only (not secure for production).

------------------------------------------------------------------------

## 🛠 Technologies Used

-   HTML5
-   CSS3
-   Vanilla JavaScript
-   Browser LocalStorage (for demo session handling)

------------------------------------------------------------------------

## 📌 Notes

-   All files must remain in the same folder for links to work
    correctly.
-   This project does not include backend authentication.
-   Suitable for beginners learning page navigation and basic auth flow
    UI.

------------------------------------------------------------------------

## 👨‍💻 Author

Your Name Here
