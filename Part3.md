Part 3: API Implementation

Endpoint:

GET /api/companies/{company_id}/alerts/low-stock



Implementation (Java - Spring Boot) :


@GetMapping("/api/companies/{companyId}/alerts/low-stock")
public ResponseEntity<?> getLowStockAlerts(@PathVariable Long companyId) {

    List<Map<String, Object>> alerts = new ArrayList<>();

    // get all warehouses of company
    List<Warehouse> warehouses = warehouseRepository.findByCompanyId(companyId);

    for (Warehouse warehouse : warehouses) {

        // get inventory for each warehouse
        List<Inventory> inventories = inventoryRepository.findByWarehouseId(warehouse.getId());

        for (Inventory inv : inventories) {

            Product product = inv.getProduct();

            // assume product has threshold field
            int threshold = product.getThreshold();

            // check low stock condition
            if (inv.getQuantity() < threshold) {

                // check recent sales (assume method exists)
                boolean hasRecentSales = salesRepository.existsRecentSales(product.getId());

                if (!hasRecentSales) {
                    continue;
                }

                // get supplier info
                Supplier supplier = supplierRepository.findByProductId(product.getId());

                Map<String, Object> alert = new HashMap<>();
                alert.put("product_id", product.getId());
                alert.put("product_name", product.getName());
                alert.put("sku", product.getSku());
                alert.put("warehouse_id", warehouse.getId());
                alert.put("warehouse_name", warehouse.getName());
                alert.put("current_stock", inv.getQuantity());
                alert.put("threshold", threshold);
                alert.put("days_until_stockout", 10); // assumed value

                Map<String, Object> supplierData = new HashMap<>();
                if (supplier != null) {
                    supplierData.put("id", supplier.getId());
                    supplierData.put("name", supplier.getName());
                    supplierData.put("contact_email", supplier.getContactEmail());
                }

                alert.put("supplier", supplierData);

                alerts.add(alert);
            }
        }
    }

    Map<String, Object> response = new HashMap<>();
    response.put("alerts", alerts);
    response.put("total_alerts", alerts.size());

    return ResponseEntity.ok(response);
}



Edge Cases Handled:

Company has no warehouses
Inventory not found
Product has no supplier
No recent sales
Stock is zero or negative

Assumptions:

Each product has a low stock threshold field
Recent sales means product sold in last few days
One product has at least one supplier
days_until_stockout is calculated separately (here assumed value)

Explanation:

- First I get all warehouses of the company
- Then I get inventory for each warehouse
- I check if quantity is less than threshold
- Then I check if product has recent sales
- If both conditions match, I create alert response
- I also include supplier information for reordering


