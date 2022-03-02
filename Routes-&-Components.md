# Routes

### 1. Landing Page _'/'_ `<Landing />`
* Navbar with search bar and header underneath
* Featured Categories
    * Circle image row
    * Each image links to respective category

* Scroll to see featured products, alternating with additional featured categories
* Footer at bottom
   * `<NavBar />`
   * `<FeaturedProductTypes />`
   * `<ProductNode />`
   * `<ProductsGrid />`

### 2. Product Page _'/products/:product_id'_ `<ProductPage />`
* Photos gallery view
    * `<ProductPhotos />`
* Name and information on right column with price & add to cart button
    * `<ProductInfo />`
* Scroll down for reviews
    * `<Reviews />`

### 3. Pet Types _'/pets/:pet_id'
* Filter by details on left column
    * `<Filter />`
* Product Type grid on top
    * `<FeaturedProductTypes />`
* Products filtered by pet type
    * `<ProductsGrid />`
    * `<ProductNode />`

### 4. Product Types _'/product_types/:product_type_id'
* Filter by details on left column
    * `<Filter />`
* Products filtered by pet type
    * `<ProductsGrid />`
    * `<ProductNode />`

### 5. Managed Listings _'/manage_listings'
* View user's created listings
    * `<ProductsGrid />`
    * `<ProductNode />`
* When user clicks product node, the product components are hidden and the edit product form is shown
    * `<EditForm />`
* When user clicks "add a listing" button, the product components are hidden and the create product form is shown
    * `<CreateForm />`
* After a user creates a new listing or edits and existing listing, the form is hidden and the product components are shown with the new/edited listing.