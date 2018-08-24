# Step by Step guide
### Step 1 Add Accounts to Metamask

The Ganache-CLI or Ganache instance running your machine has the account list. We will be using that to test out different functionalities. 

1. Configure at least first 3 accounts using private keys in MetaMask
2. By default account[0] is used for truffle migrate and constructor of the MarketPlace contract grants it Admin role. 
3. You can use account[1] as StoreOwner and account[2] as customer 

### Step2 Request StoreOwner access to account[1]

1. Using switch to account[1] in Metamask. Default role for this account is customer. Currently the marketplace has no stores listed, hence nothing will be displayed. Customer menu is displayed. 
2. Go to "Become a Storeowner" tab and fill out registration form before submitting. 

### Step3 Granting access as Storeowner 
Switch back to account[0] in Metamask and reload the page. This should bring you to default "Approve Request" tab. You should see the account[1] request. Go ahead and approve it. 

### Step4 Adding Stores and Items to the store 
1. You can use account[1] to add stores. The Stores Fronts need Title and Image. Image is stored on IPFS as well. Thus takes some time to trigger a submit transaction. 
2. Once the Store is added, you switch back to main page, where you now see Storefront logo and title. It has two buttons under "More" and "Edit" 
"More" - Browsing and adding items 
"Edit" - Editing store info, title/image 
3. Go ahead and click on "More". This will say no items listed. Click on "Add item". Fill out item details and upload item image. Submit will take some time to get IPFS hash. 

### Step5 
Rinse and Repeat to add more stores or more items under the stores 

### Step6 Customer Purchase 
1. Switch to account[2] in MetaMask. You should be able to see all listed items. 
2. Click on "More" to view item details and place order. 

### Step 7- Pay Store 
1. Switch back to account [0] in meta mask. 
2. Go to Pay Store tab. List of pending store payment will show along with contract balance. 
3. Click 'Pay' button to confirm store payment 






   

 

