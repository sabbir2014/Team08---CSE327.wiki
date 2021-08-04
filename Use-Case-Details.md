# Use Case Details

## Title: Add to Cart

Actor: Buyer

Scenario:

1. Buyer has to navigate to the category page or search his/her desired category of product.
1. Buyer has to choose his/her desired product and select add to cart button.
1. System will save the selected product into the cart.

Exception:

1. Buyer traffic due to too much users at the same time.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.

Precondition:

1. Buyers can read and write English.
1. Buyers have smart devices with stable internet service.
1. Buyers have basic functional knowledge regarding E-commerce websites.

Post condition:

1. Successful: Buyer will be able to see their added products in the cart.
1. Unsuccessful: Buyer will not be able to see their added products in the cart.
1. Exception: Stay in the same page if possible.

## Title: Delete/Update Cart

Actor: Buyer

Scenario:

1. Buyer has to navigate to the shopping cart page or shopping cart icon on top right of the homepage.
1. Buyer can remove his/her products from the shopping cart list view or from the view page by pressing the remove button.
1. System will then update the cart accordingly.

Exception:

1. User traffic due to too much users at the same time.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.

Precondition:

1. Buyers can read and write English.
1. Buyers have smart devices with stable internet service.
1. Buyers have basic functional knowledge regarding E-commerce websites.

Post condition:

1. Successful: After removing the selected product(s) buyer will be able to see the updated the shopping cart.
1. Unsuccessful: After removing the selected product(s) the shopping cart remains unchanged.
1. Exception: Stay in the same page if possible.

## Title: Add Products in Wish List

Actor: Buyer

Scenario:

1. Buyer can save his/her wished products into the wish list.
1. System will save all the wished items selected by the buyer.
1. Buyers can save maximum 20 products in the wish list.

Exception:

1. Buyer traffic due to too much users at the same time.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.
1. Buyer input error.

Precondition:

1. Buyers can read and write English.
1. Buyers have smart devices with stable internet service.
1. Buyers have basic functional knowledge regarding E-commerce websites.
1. Buyer has to stay logged in to access wish list functionality.

Post condition:

1. Successful: Buyer will be able to see their wished products in the wish list.
1. Unsuccessful: Buyer will not be able to see their products in the wish list.
1. Exception: Stay in the same page if possible.

## Title: Search Products

Actor: Buyer, Visitor

Scenario:

1. Buyer/Visitor has to navigate to the search bar to search his/her desired product.
1. Buyer/Visitor can search products by brands, names and related words.

Exception:

1. Buyer/Visitor traffic due to too much users at the same time.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.

Precondition:

1. Buyers/Visitors can read and write English.
1. Buyers/Visitors have smart devices with stable internet service.
1. Buyers/Visitors have basic functional knowledge regarding E-commerce websites.

Post condition:

1. Successful: Buyer/Visitor can find their desired products through searching.
1. Unsuccessful: Buyer/Visitor do not find their desired products due to server problem or database error. Buyer/Visitor can see an error message and system may ask to try again.
1. Exception: Stay in the same page if possible.

## Title: Shipping Details

Actor: Visitor

Scenario:

1. Visitor has to navigate to the shipping details page to learn about shipping procedures and delivery options.

Exception:

1. User traffic due to too much users at the same time.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.

Precondition:

1. Visitors can read and write English.
1. Visitors have smart devices with stable internet service.
1. Visitors have basic functional knowledge regarding E-commerce websites.

Post condition:

1. Successful: Visitor can be able to see the shipping details page.
1. Unsuccessful: Shipping details page fails to load.
1. Exception: Stay in page if possible.

## Title: Return Policy

Actor: Visitor

Scenario:

1. Visitor has to navigate to the return policy page to learn about return policy, terms and conditions.

Exception:

1. User traffic due to too much users at the same time.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.

Precondition:

1. Visitors can read and write English.
1. Visitors have smart devices with stable internet service.
1. Visitors have basic functional knowledge regarding E-commerce websites.

Post condition:

1. Successful: Visitor can be able to see the return policy page.
1. Unsuccessful: Return policy page fails to load.
1. Exception: Stay in page if possible.

## Title: Payment Options

Actor: Visitor

Scenario:

1. Visitor has to navigate to the payment option page to learn about different payment methods to choose.

Exception:

1. User traffic due to too much users at the same time.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.

Precondition:

1. Visitors can read and write English.
1. Visitors have smart devices with stable internet service.
1. Visitors have basic functional knowledge regarding E-commerce websites.

Post condition:

1. Successful: Visitor can be able to see the payment options page.
1. Unsuccessful: Payment option page fails to load.
1. Exception: Stay in page if possible.

## Title: Manage Customer Info

Actor: Admin

Scenario:

1. Admin has to open the dashboard panel.
1. Admin has to navigate to the customer management page.

Exception:

1. Database error.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.

Precondition:

1. Admin has to stay logged in to access admin dashboard panel.
1. Admin can read and write English.
1. Admin has a stable internet connection with smart devices.
1. Admin has the required knowledge over customer management.

Post condition:

1. Successful: Admin can be able to manage customer information.
1. Unsuccessful: Admin fails to manage customer information.
1. Exception: Redirect to admin dashboard panel.

## Title: Manage Contents

Actor: Admin

Scenario:

1. Admin has to open his/her dashboard panel.
1. Admin has to navigate to content management.

Exception:

1. Database error.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.

Precondition:

1. Admin has to stay logged in to access admin dashboard panel.
1. Admin can read and write English.
1. Admin has a stable internet connection with smart devices.
1. Admin has the required knowledge over customer management.

Post condition:

1. Successful: Admin can be able to manage order and shipping status.
1. Unsuccessful: Admin cannot be able to manage order and shipping status.
1. Exception: Redirect admin to dashboard panel.

## Title: Manage Discounts and Promotion

Actor: Admin

Scenario:

1. Admin has to open his/her dashboard panel.
2. Admin has to navigate to discounts and promotions.

Exception:

1. Database error.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.

Precondition:

1. Admin has to stay logged in to access admin dashboard panel.
1. Admin can read and write English.
1. Admin has a stable internet connection with smart devices.
1. Admin has the required knowledge over customer management.

Post condition:

1. Successful: Admin can be able to manage discounts and promotions.
1. Unsuccessful: Admin cannot be able to manage discounts and promotions.
1. Exception: Redirect admin to dashboard panel.

## Title: Manage Payments/Taxes

Actor: Admin

Scenario:

1. Admin has to open his/her dashboard panel.
2. Admin has to navigate to payments and taxes.

Exception:

1. Database error.
1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.

Precondition:

1. Admin has to stay logged in to access admin dashboard panel.
1. Admin can read and write English.
1. Admin has a stable internet connection with smart devices.
1. Admin has the required knowledge over customer management.

Post condition:

1. Successful: Admin can be able to manage payments and taxes.
1. Unsuccessful: Admin cannot be able to manage payments and taxes.
1. Exception: Redirect admin to dashboard panel.

## Title: Update Products

Actor: Seller

Scenario:

1. Seller has to go to the product page and upgrade his products.
2. System will update his request accordingly.

Exception:

1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.
1. Seller input error.

Precondition:

1. Sellers can read and write English.
1. Sellers have smart devices with stable internet service.
1. Sellers have basic functional knowledge regarding E-commerce websites.
1. Seller has to stay logged in to access update products functionality.

Post Condition:

1. Successful: Seller can be able to update his products.
1. Unsuccessful: Seller cannot be able to update his products.
1. Exception: Stay on the same page if possible.

## Title: Payment

Actor: Seller

Scenario:

1. Seller has to go to the product page and upgrade his products.
2. System will update his request accordingly.

Exception:

1. Website fails to load due to server crash.
1. Unstable network can cause disruption and website would not load.
1. Seller input error.

Precondition:

1. Sellers can read and write English.
1. Sellers have smart devices with stable internet service.
1. Sellers have basic functional knowledge regarding E-commerce websites.
1. Seller has to stay logged in to access update products functionality.

Post Condition:

1. Successful: Seller can be able to update his products.
2. Unsuccessful: Seller cannot be able to update his products.
3. Exception: Stay on the same page if possible.
