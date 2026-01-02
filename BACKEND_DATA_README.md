# NeoCart Backend Data - CSV Files

This directory contains comprehensive CSV files with backend data for the NeoCart e-commerce application. These files contain realistic sample data that matches the application's data models.

## 📁 CSV Files Overview

### 1. **users.csv** - User Accounts
- **Fields**: user_id, name, email, phone, password, role, is_active, created_at, updated_at
- **Records**: 10 users (mix of regular users, sellers, and admins)
- **Roles**: User, Seller, Admin

### 2. **products.csv** - Product Catalog
- **Fields**: product_id, name, description, mrp, price, category, store_id, in_stock, created_at, updated_at
- **Records**: 10 products across various categories
- **Categories**: Electronics, Headphones, Speakers, Watch, Mouse, Keyboard, Decoration, Accessories

### 3. **stores.csv** - Store Information
- **Fields**: store_id, user_id, name, description, username, address, status, is_active, email, contact, created_at, updated_at
- **Records**: 5 stores with different statuses (approved, pending)
- **Status**: approved, pending

### 4. **orders.csv** - Order Headers
- **Fields**: order_id, user_id, total, status, payment_method, is_paid, is_coupon_used, created_at, updated_at
- **Records**: 10 orders with various statuses and payment methods
- **Status**: DELIVERED (all orders are delivered as per requirements)
- **Payment Methods**: COD, STRIPE

### 5. **order_items.csv** - Order Line Items
- **Fields**: order_item_id, order_id, product_id, quantity, price, total, created_at
- **Records**: 17 order line items across all orders
- **Purpose**: Detailed breakdown of what was ordered in each order

### 6. **addresses.csv** - User Addresses
- **Fields**: address_id, user_id, name, email, street, city, state, zip, country, phone, is_default, created_at, updated_at
- **Records**: 10 addresses for different users
- **Purpose**: Shipping/billing addresses for orders

### 7. **categories.csv** - Product Categories
- **Fields**: category_id, name, description, parent_category, is_active, created_at, updated_at
- **Records**: 10 categories with hierarchical structure
- **Purpose**: Product categorization system

### 8. **coupons.csv** - Discount Coupons
- **Fields**: coupon_id, code, discount_type, discount_value, min_order_amount, max_discount, description, is_active, usage_limit, used_count, expires_at, created_at, updated_at
- **Records**: 10 coupons (percentage and flat discounts)
- **Types**: percentage, flat
- **Status**: active, expired

### 9. **reviews.csv** - Product Reviews
- **Fields**: review_id, user_id, product_id, rating, review_title, review_text, images, is_verified, is_helpful, helpful_count, reported_count, created_at, updated_at
- **Records**: 10 reviews with ratings and detailed feedback
- **Ratings**: 4.0-5.0 stars

### 10. **inventory.csv** - Stock Management
- **Fields**: inventory_id, product_id, store_id, quantity_available, quantity_reserved, quantity_sold, last_updated, created_at
- **Records**: 10 inventory records tracking stock levels
- **Purpose**: Real-time inventory management

### 11. **payments.csv** - Payment Transactions
- **Fields**: payment_id, order_id, user_id, payment_method, amount, currency, status, transaction_id, payment_gateway, metadata, created_at, updated_at
- **Records**: 10 payment records matching the orders
- **Status**: completed, pending
- **Gateways**: stripe, cod

## 🔗 Data Relationships

```
users (1) ──── (many) addresses
   │
   ├── (many) orders
   │     ├── (many) order_items ──── (1) products
   │     └── (1) payments
   │
   └── (1) stores ──── (many) products
                        │
                        └── (many) reviews
                              │
                              └── (many) categories
```

## 📊 Sample Data Statistics

- **Total Users**: 10
- **Total Products**: 10
- **Total Orders**: 10
- **Total Order Items**: 17
- **Total Reviews**: 10
- **Total Stores**: 5
- **Total Coupons**: 10
- **Total Addresses**: 10

## 🎯 Key Features Demonstrated

1. **Complete E-commerce Data Model**: All essential entities for an online store
2. **Realistic Relationships**: Proper foreign key relationships between entities
3. **Diverse Data**: Mix of different statuses, payment methods, and user types
4. **Temporal Data**: Proper timestamps for auditing and analytics
5. **Scalable Structure**: Easy to extend with more records or fields

## 📝 Usage

These CSV files can be used for:
- **Database seeding** for development/testing
- **Data analysis** and reporting
- **API testing** with realistic data
- **Frontend development** with mock data
- **Performance testing** with substantial datasets

## 🔄 Data Consistency

All data is internally consistent with:
- Valid foreign key relationships
- Realistic timestamps and sequences
- Proper status transitions
- Accurate calculations (totals, discounts, etc.)