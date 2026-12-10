# Swag Labs practice shop - REQ-602 fails on purpose (requirement asks for something the shop does not show)

### REQ-601 Customer can buy a backpack
Must - client.
Test steps:
1. Open https://www.saucedemo.com/ -> The Swag Labs login page opens
2. Type 'standard_user' in 'Username' -> The username is entered
3. Type 'secret_sauce' in 'Password' -> The password is entered
4. Click 'Login' -> The Products page opens
5. Verify 'Products' is shown -> The product list is visible
6. Verify 'Sauce Labs Backpack' is shown -> The backpack is listed
7. Click 'Add to cart' -> The first product (Sauce Labs Backpack) is added to the cart
8. Open https://www.saucedemo.com/cart.html -> The cart opens
9. Verify 'Your Cart' is shown -> The cart heading is visible
10. Verify 'Sauce Labs Backpack' is shown -> The backpack is in the cart
11. Click 'Checkout' -> The Your Information page opens
12. Type 'Asha' in 'First Name' -> First name entered
13. Type 'Rao' in 'Last Name' -> Last name entered
14. Type '500081' in 'Zip/Postal Code' -> Postal code entered
15. Click 'Continue' -> The Overview page opens
16. Verify 'Checkout: Overview' is shown -> Order summary is visible
17. Click 'Finish' -> The order is placed
18. Verify 'Thank you for your order!' is shown -> The confirmation is shown
19. Stop
- Given a signed-in customer, when they add the backpack to the cart and complete checkout, then "Thank you for your order!" is shown.

### REQ-602 Overview page shows free shipping
Must - client.
Test steps:
1. Open https://www.saucedemo.com/ -> The Swag Labs login page opens
2. Type 'standard_user' in 'Username' -> The username is entered
3. Type 'secret_sauce' in 'Password' -> The password is entered
4. Click 'Login' -> The Products page opens
5. Click 'Add to cart' -> The backpack is added to the cart
6. Open https://www.saucedemo.com/cart.html -> The cart opens
7. Click 'Checkout' -> The Your Information page opens
8. Type 'Asha' in 'First Name' -> First name entered
9. Type 'Rao' in 'Last Name' -> Last name entered
10. Type '500081' in 'Zip/Postal Code' -> Postal code entered
11. Click 'Continue' -> The Overview page opens
12. Verify 'Free shipping' is shown -> The overview says shipping is free
13. Stop
- Given a customer on the checkout overview, when the summary loads, then it says "Free shipping".
