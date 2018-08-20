Welcome to the Marketplace wiki!

The project implements Marketplace functionality for Customer, Store Owner, Admin and Super-user functions. This wiki discusses the use cases supported by the contract

### Customer use cases
This is the default role for any address 
1. Browse items: (landing page) browse all the listed and ‘enabled’ items. This is regardless of which store owner If the item goes out of stock, it is disabled to be viewed by the customer
2. Take a tour: (of the listed stores): An alternate way of viewing the marketplace store-by-store, as if customers walked into the mall. Clicking the stores for ‘more’ details takes the customers to the item listings under that store from where they can select items they like, specify quantity and place order to purchase. 
3. Request to be a Store Owner on the platform: Fill out a registration form and submit a request pending approval. Until approved, the role remains as customer

The shopping cart functionality is NOT implemented. When less than 15 items are left, the item listing shows a warning on the order page. 

### Store Owner use cases 
1. View stores - landing page functionality and main user story. Store owner can add up to 3 stores and list up to 10 items under each one. 
2. Listing a new store: Upload the image and specify business title 
3. Browse existing store - review all items already listed. Current inventory levels etc
4. Listing new items: Upload item image, specify title, offer price (in Wei), discounts and inventory quantity etc. 
5. Maintain store: Change business title or storefront image
6. Maintain item: Change offer price, discount, quantity and image of the item 

### Superuser use cases 
1. pprove/Deny pending requests - Review store owner request information (placed by customer) and either approve or deny the request
2. Disable existing store owners - This removes store owner’s role and de-lists the stores and items from the marketplace
3. Pay stores - The customer purchases transfer payments to the contract. Superusers review pending balances of each store and trigger payments to the store owner addresses.

### Admin use cases 
Admin (which is also contract owner) supports all Super user stories and following additional ones 
1. Add new Super users: Admin specifies the address to be added as a Superuser
2. Pause contract - this is a circuit breaker function. All payment functions are  suspended until the contract is unpaused. 

Admin also support contract destruction, however that is only supported at command line



