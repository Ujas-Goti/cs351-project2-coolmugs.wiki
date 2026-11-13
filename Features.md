# Cool Mugs Features

Cool Mugs provides an online shopping experience where users can browse mugs, manage their accounts, add products to a cart, and place orders.

## 1. Product Catalog

- Displays 25 mug products stored in MongoDB Atlas.
- Users can browse available products.
- Product details include information such as name, image, price, color, and capacity.

## 2. User Accounts

- Users can create an account.
- Existing users can log in and log out.
- Passwords are hashed before being stored.
- Users can update their account information.
- Account information is used to prefill checkout details.

## 3. Shopping Cart

- Users can add mugs to their cart.
- Users can increase or decrease item quantities.
- Users can remove products from their cart.
- Adding the same product configuration again updates its quantity.
- Cart contents persist across page refreshes through Express sessions.
- The navigation bar displays the total number of items in the cart.

## 4. Checkout

- Checkout is available when the cart contains items.
- Users provide customer, shipping, billing, and payment information.
- Shipping and billing information are validated.
- The server calculates the subtotal, tax, shipping cost, and final total.
- Tax is calculated at 9%.
- Shipping cost is currently $0.
- Only the card type and last four digits are stored. Full card numbers and CVVs are not collected or saved.

## 5. Order Management

- Completed orders are saved in MongoDB Atlas.
- Each order is associated with the logged-in user.
- Users can view their previous orders.
- Order history displays product information, quantities, prices, dates, shipping addresses, totals, and order status.
- Users can only access their own orders.

## 6. Session Management and Security

- Express sessions maintain login state and cart contents.
- Passwords are hashed using bcryptjs.
- API routes validate incoming information.
- Protected account and order routes require authentication.
- Environment variables and database credentials are kept outside the source code.

