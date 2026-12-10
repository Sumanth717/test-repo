# The Internet practice site - all requirements should pass

### REQ-501 User can log in and log out
Must - client.
Test steps:
1. Open https://the-internet.herokuapp.com/login -> The Login Page opens
2. Verify 'Login Page' is shown -> The page heading is visible
3. Type 'tomsmith' in 'Username' -> The username is entered
4. Type 'SuperSecretPassword!' in 'Password' -> The password is entered (shown as dots)
5. Click 'Login' -> The Secure Area opens
6. Verify 'You logged into a secure area!' is shown -> The green success message is shown
7. Verify URL contains /secure -> The address bar shows the secure page
8. Click 'Logout' -> The user goes back to the login page
9. Verify 'You logged out of the secure area!' is shown -> The logout message is shown
10. Stop
- Given a registered user on the login page, when they sign in with valid details, then the Secure Area opens with a success message.
- Given a signed-in user, when they click Logout, then they return to the login page with a logged-out message.

### REQ-502 Wrong password is refused
Must - client.
Test steps:
1. Open https://the-internet.herokuapp.com/login -> The Login Page opens
2. Type 'tomsmith' in 'Username' -> The username is entered
3. Type 'wrong-password' in 'Password' -> A wrong password is entered
4. Click 'Login' -> The page stays on login
5. Verify 'Your password is invalid!' is shown -> The red error message is shown
6. Verify 'Secure Area' is not shown -> The user is not let in
7. Stop
- Given the login page, when the user enters a wrong password, then an error is shown and the Secure Area does not open.

### REQ-503 User can add and remove an element
Should - client.
Test steps:
1. Open https://the-internet.herokuapp.com/add_remove_elements/ -> The Add/Remove Elements page opens
2. Verify 'Add/Remove Elements' is shown -> The heading is visible
3. Click 'Add Element' -> A Delete button appears
4. Verify 'Delete' is shown -> The new Delete button is visible
5. Click 'Delete' -> The Delete button is removed
6. Verify 'Delete' is not shown -> No Delete button is left
7. Stop
- Given the Add/Remove Elements page, when the user adds and then deletes an element, then no Delete button is left.
