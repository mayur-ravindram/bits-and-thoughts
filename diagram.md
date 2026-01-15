```mermaid
sequenceDiagram
    participant C as Customer Browser
    participant WS as Wholesale Portal
    participant NX as NextJS Frontend
    participant MA as Medusa API
    participant DB as PostgreSQL
    participant ST as Stripe
    participant TD as TransDirect
    participant ES as Email Service
    participant AD as Admin Panel

    Note over C,ES: Retail Customer Flow
    C->>NX: Browse Products
    NX->>MA: GET /store/products
    MA->>DB: Query Products
    DB-->>MA: Product Data
    MA-->>NX: Product List
    NX-->>C: Display Products
    
    C->>NX: Add to Cart
    NX->>MA: POST /store/carts/{id}/line-items
    MA->>DB: Update Cart
    DB-->>MA: Cart Updated
    MA-->>NX: Updated Cart
    
    C->>NX: Checkout
    NX->>MA: POST /store/carts/{id}/payment-sessions
    MA->>ST: Create Payment Intent
    ST-->>MA: Payment Intent
    MA-->>NX: Payment Options
    C->>NX: Complete Payment
    NX->>ST: Confirm Payment
    ST-->>NX: Payment Success
    NX->>MA: POST /store/carts/{id}/complete
    MA->>DB: Create Order
    DB-->>MA: Order Created
    MA->>ES: Send Order Confirmation
    ES-->>C: Confirmation Email
    
    Note over WS,ES: Wholesale Customer Flow
    WS->>NX: Register Wholesale Account
    NX->>MA: POST /store/customers (wholesale flag)
    MA->>DB: Create Pending Wholesale Customer
    DB-->>MA: Customer Created
    MA->>ES: Notify Admin of New Application
    ES-->>AD: New Wholesale Application Email
    
    AD->>MA: GET /admin/customers?wholesale_pending=true
    MA->>DB: Query Pending Customers
    DB-->>MA: Pending List
    MA-->>AD: Display Pending Applications
    
    AD->>MA: POST /admin/customers/{id}/approve
    MA->>DB: Update Customer Status & Assign Customer Group
    DB-->>MA: Customer Approved
    MA->>ES: Send Approval Email
    ES-->>WS: Approval Notification
    
    WS->>NX: Login & Browse Wholesale Catalog
    NX->>MA: GET /store/products (with auth token)
    MA->>DB: Query Products with Wholesale Pricing
    DB-->>MA: Products with Special Prices
    MA-->>NX: Wholesale Product List
    
    WS->>NX: Bulk Order (large quantity)
    NX->>MA: Calculate Freight Options
    MA->>TD: GET Freight Quotes (weight, dimensions, destination)
    TD-->>MA: Freight Options & Prices
    MA-->>NX: Display Freight Options
    
    WS->>NX: Complete Order with Freight Selection
    NX->>MA: POST /store/carts/{id}/complete
    MA->>DB: Create Wholesale Order
    MA->>ST: Process Payment (may be deposit or full)
    ST-->>MA: Payment Confirmed
    MA->>TD: Book Freight Shipment
    TD-->>MA: Booking Confirmation & Tracking
    MA->>DB: Store Tracking Info
    MA->>ES: Send Order & Freight Confirmation
    ES-->>WS: Confirmation Email with Tracking
    
    Note over AD,DB: Admin Inventory Management
    AD->>MA: Update Product Stock
    MA->>DB: Update Inventory Levels
    DB-->>MA: Stock Updated
    
    AD->>MA: Create Promotion/Coupon
    MA->>DB: Store Promotion Rules
    DB-->>MA: Promotion Created
```
