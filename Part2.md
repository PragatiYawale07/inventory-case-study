Part 2: Database Design


Schema Design

Company Table
- id (Primary Key)
- name

Warehouse Table
- id (Primary Key)
- name
- company_id (Foreign Key)

Product Table
- id (Primary Key)
- name
- sku (Unique)
- price (Decimal)

Inventory Table
- id (Primary Key)
- product_id (Foreign Key)
- warehouse_id (Foreign Key)
- quantity

Supplier Table
- id (Primary Key)
- name
- contact_email

Product_Supplier Table
- product_id (Foreign Key)
- supplier_id (Foreign Key)

Inventory_Log Table
- id (Primary Key)
- product_id
- warehouse_id
- change_quantity
- change_type
- created_at

Bundle Table
- id (Primary Key)
- name

Bundle_Items Table
- bundle_id (Foreign Key)
- product_id (Foreign Key)
- quantity



Relationships :

- One company can have multiple warehouses  
- One product can be stored in multiple warehouses using inventory table  
- One product can have multiple suppliers  
- One bundle can contain multiple products  



Missing Requirements :

- What is the low stock threshold? Is it same for all products or different?
- Can one product have multiple suppliers or only one?
- Can we transfer stock between warehouses?
- Do we need to keep deleted data or soft delete?


Design Decisions :

- I used separate Inventory table so that one product can exist in multiple warehouses  
- SKU is kept unique to avoid duplicate products  
- Inventory_Log table is used to track stock changes  
- Product and Supplier have many-to-many relationship for flexibility  
- Index can be added on product_id and warehouse_id for better performance  
- Foreign keys are used to maintain proper relationships between tables  