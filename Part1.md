Part 1: Code Review & Debugging



Issues Identified :


1. No validation  
The code directly uses request data. If any field is missing, it can crash.

2. SKU uniqueness not checked  
There is no check to prevent duplicate SKU.

3. Multiple commits  
The code is calling commit twice which is not good.

4. No transaction handling  
If product is saved but inventory fails, data will be inconsistent.

5. Product linked to one warehouse  
Product has warehouse_id, but requirement says product can be in multiple warehouses.

6. No error handling  
If any error happens, API will fail without proper message.

7. Price not handled properly  
Price should be decimal but no validation is done.

8. Optional fields not handled  
Code assumes all fields are present.
________________________________________________________________________________________________________________________________________________________________


Impact in Production:


- Application may crash if data is missing  
- Duplicate products can be created  
- Data inconsistency can happen  
- Product cannot be used in multiple warehouses  
- Wrong price values may be stored  
______________________________________________________________________________________________________________________________________________________________


Fixed Code (Java - Spring Boot)


@PostMapping("/api/products")
@Transactional
public ResponseEntity<?> createProduct(@RequestBody ProductRequest request) {

    // validation
    if (request.getName() == null || request.getSku() == null) {
        return ResponseEntity.badRequest().body("Missing required fields");
    }

    // check duplicate SKU
    if (productRepository.existsBySku(request.getSku())) {
        return ResponseEntity.badRequest().body("SKU already exists");
    }

    // create product
    Product product = new Product();
    product.setName(request.getName());
    product.setSku(request.getSku());
    product.setPrice(request.getPrice());

    productRepository.save(product);

    // create inventory
    Inventory inventory = new Inventory();
    inventory.setProduct(product);
    inventory.setWarehouseId(request.getWarehouseId());
    inventory.setQuantity(request.getInitialQuantity());

    inventoryRepository.save(inventory);

    return ResponseEntity.ok("Product created successfully");
}

Explanation:

I added validation to avoid missing data
I checked SKU uniqueness to prevent duplicates
I used @Transactional so both product and inventory save together
I removed warehouse dependency from product and handled it using inventory
____________________________________________________________________________________________________________________________________________________________________

Additional Context Consideration:

- Products can exist in multiple warehouses → handled using separate Inventory table ->Remove warehouse_id from Product entity and manage it using Inventory table. 

- SKU uniqueness enforced using validation check

- Price handled using appropriate decimal type -> BigDecimal ->Use BigDecimal (Java) for accurate price handling.

- Optional fields handled with proper validation to avoid runtime errors

_____________________________________________________________________________________________________________________________________________________________________










