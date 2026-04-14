# Requirements for Daraz-like E-commerce Application

## Functional Requirements
1. **User Registration and Login**  
   - Users should be able to register with email and password.  
   - Users should be able to log in using credentials.

2. **Product Browsing**  
   - Users can filter products by categories, brands, and price ranges.  
   - Users can search for products using keywords.

3. **Shopping Cart**  
   - Users can add products to a shopping cart.  
   - Users can update quantities and remove items from the cart.

4. **Checkout Process**  
   - Users can enter shipping information.  
   - Users can choose payment methods (credit card, PayPal, etc.).

5. **Order History**  
   - Users can view their past orders and order statuses.

6. **Admin Dashboard**  
   - Admin users can add, update, and remove products.  
   - Admin users can view orders and manage customer queries.

## Non-Functional Requirements
1. **Performance**  
   - The system should handle 1000 concurrent users with a response time of under 2 seconds.

2. **Scalability**  
   - The application should support scaling up to accommodate user growth.

3. **Security**  
   - Data should be encrypted during transmission.  
   - User passwords should be hashed and salted in the database.

4. **Usability**  
   - The application should be user-friendly and accessible on all device types (responsive design).

5. **Availability**  
   - The application should have an uptime of 99.9%.