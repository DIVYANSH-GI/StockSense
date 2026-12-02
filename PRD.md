# StockSense Product Requirements Document

**Version:** 1.0  
**Status:** Draft for implementation planning  
**Product stage:** Hackathon/MVP with operational E-commerce integration  
**Prepared:** December 1, 2026

## 1. Product Summary

StockSense is a multi-location inventory management and quick-commerce storefront platform for grocery and retail operations. It gives managers and warehouse staff real-time stock visibility across dark stores and fulfillment centers, while allowing customers to browse products and place cash-on-delivery orders.

A customer order is operationally connected to warehouse inventory: it creates a customer order and linked delivery document, reserves or removes stock at the selected location, and adds an immutable stock-movement entry.

## 2. Problem Statement

Grocery and retail operators often manage inventory across multiple locations using spreadsheets or disconnected systems. This leads to:

- Unknown stock by location
- Stockouts and overstock at the wrong location
- Manual and error-prone receipts, transfers, and adjustments
- Slow conversion of customer demand into warehouse tasks
- Missing traceability for stock changes
- Poor replenishment and inventory-health decisions

StockSense replaces isolated records with a shared inventory ledger and a direct storefront-to-warehouse workflow.

## 3. Goals

1. Provide accurate on-hand stock totals and location-level stock.
2. Make inventory-changing transactions atomic and auditable.
3. Convert customer orders into fulfillment tasks without manual re-entry.
4. Help staff identify and resolve low stock, stockouts, excess stock, and order imbalance.
5. Support role-based operations for managers, staff, and customers.
6. Produce actionable dashboards and reports from live transaction data.

## 4. Target Users

### 4.1 Store Manager

- Monitors inventory health and warehouse workload.
- Creates and approves operational documents.
- Maintains catalog, locations, suppliers, and pricing.
- Reviews reports and stock movement history.

### 4.2 Warehouse Staff

- Receives inbound stock.
- Picks, fulfills, and validates deliveries.
- Performs transfers and physical stock adjustments.
- Uses the scanner to locate products.

### 4.3 Customer

- Browses visible store products.
- Adds products to a cart.
- Checks out with a shipping address.
- Places and cancels cash-on-delivery orders.
- Tracks order and delivery status.

## 5. Scope

### 5.1 In Scope for MVP

- Secure authentication and role-based route protection
- Product, category, supplier, and location management
- Real-time stock levels by product and location
- Receipt, delivery, transfer, and adjustment document lifecycles
- Stock movement ledger
- Customer storefront and cash-on-delivery checkout
- Customer order history and cancellation
- Inventory dashboard and KPIs
- Low-stock purchase suggestions
- Warehouse rebalance suggestions
- ABC inventory analysis
- CSV inventory report
- Seeded demo data and end-to-end test scripts

### 5.2 Out of Scope for Current Release

- Online payment gateway integration
- Real barcode/QR hardware integration
- Demand forecasting from historical time-series data
- Supplier purchase orders and supplier portal workflows
- Native mobile applications
- Warehouse picking-route optimization
- Multi-tenant organizations
- Tax, invoicing, and accounting integrations
- Live inventory synchronization with external ERPs
- Notifications through SMS, push, or email for every status change

## 6. User Journeys

### 6.1 Manager Reviews Operations

1. The manager signs in.
2. The dashboard displays product, stockout, low-stock, valuation, and pending-document KPIs.
3. The manager filters by location, category, status, or operation.
4. The manager opens a low-stock item or purchase suggestion.
5. The manager creates a receipt or transfer to restore stock.

**Success criteria:** KPIs reflect the current database state; no pending or inventory metrics require manual refresh.

### 6.2 Staff Receives Stock

1. Staff opens Receipts.
2. Staff creates a DRAFT receipt and adds supplier, location, products, quantities, and UOM.
3. Staff progresses the receipt to READY or executes validation.
4. Validation atomically increments stock and creates one RECEIPT ledger entry per receipt line.

**Success criteria:** A successful receipt changes stock once, remains attached to the receipt, and appears in history.

### 6.3 Staff Transfers Stock

1. Staff creates a transfer from a source location to a destination location.
2. Staff adds product lines and quantities.
3. Validation checks that the source location has sufficient stock.
4. Execution atomically decrements the source, increments the destination, and creates paired transfer ledger entries.

**Success criteria:** The total stock across both locations is unchanged after transfer.

### 6.4 Staff Performs a Physical Adjustment

1. Staff enters the actual counted quantity for a product at a location.
2. The system captures the previous quantity and calculates the variance.
3. Adjustment atomically updates stock and creates an ADJUSTMENT ledger entry.

**Success criteria:** Previous quantity, counted quantity, difference, reason, and creator are retained.

### 6.5 Customer Places an Order

1. The customer signs in or creates a customer account.
2. The storefront shows products marked visible on the store.
3. The customer selects products and quantities.
4. Checkout validates the address and available stock.
5. The system creates the customer order, linked delivery order, stock reductions, and movement ledger entries in one transaction.

**Success criteria:** Stock is reduced only after all order validation succeeds; a single failure does not produce partial records.

### 6.6 Customer Cancels an Order

1. The customer opens order history.
2. The customer cancels an eligible order.
3. The system changes order and delivery status and restores stock.
4. The system records a reverse stock-movement entry.

**Success criteria:** Cancellation is atomic and restores exactly the canceled quantities.

## 7. Functional Requirements

### 7.1 Authentication and Authorization

- The system must authenticate Manager, Staff, and Customer users.
- Credentials must be stored using password hashing.
- Protected inventory routes must reject unauthenticated users and Customers.
- Customer checkout and order routes must require a Customer or eligible signed-in role.
- The system must expose signed-in identity to server operations for audit attribution.

### 7.2 Product and Catalog Management

- Managers must create, edit, search, filter, and view products.
- Products must include SKU, name, UOM, category, reorder point, price, image, description, and store visibility.
- SKU must be unique.
- Products must support stock across multiple locations.
- Initial stock may be assigned when creating a product.
- Products marked hidden must not be returned by the storefront.

### 7.3 Location Management

- The system must support active/inactive locations.
- Locations must support hierarchical parent-child relationships.
- Location codes must be unique.
- Managers must view location stock totals and item counts.
- Documents must support source and destination locations.

### 7.4 Stock and Ledger

- Stock must be stored by the product-location pair.
- Stock-changing operations must use database transactions.
- Every successful receipt, delivery, transfer, and adjustment must create a stock movement.
- Stock movement records must retain product, location, quantity change, move type, reference, reference type, creator, and timestamp.
- The system must not allow a stock balance to become negative through validated documents.
- Move history must support filtering and CSV export.

### 7.5 Document Lifecycle

Inventory documents must support:

- DRAFT
- WAITING
- READY
- DONE
- CANCELED

Rules:

- A document may be validated only when it is in an allowed active state.
- A DONE or CANCELED document must not be validated twice.
- Receipt and transfer validation must be transactionally atomic.
- Customer delivery documents must remain linked to their customer order.

### 7.6 Receipts

- A receipt must identify a receiving location and may identify a supplier.
- A receipt must support one or more product lines with quantity and UOM.
- Validation must increment stock and append ledger entries.
- Staff must be able to create, view, search, and cancel receipts according to role permissions.

### 7.7 Deliveries

- A delivery must identify a customer name and fulfillment location.
- A manual delivery must support product lines and quantities.
- A storefront order must automatically create a delivery with source CUSTOMER_ORDER.
- Validation or fulfillment must decrement stock and append ledger entries.
- Insufficient stock must prevent placement or fulfillment.

### 7.8 Transfers

- A transfer must have a source and a destination.
- Source and destination must be different locations.
- Validation must verify stock availability.
- Execution must decrement and increment corresponding stock levels and create transfer-out and transfer-in entries.

### 7.9 Adjustments

- An adjustment must capture prior quantity, counted quantity, difference, reason, location, product, and creator.
- The stock level must be set to the counted quantity.
- The ledger quantity change must equal the calculated difference.

### 7.10 Dashboard

The dashboard must provide:

- Total products
- Products in stock
- Low-stock count
- Out-of-stock count
- Stock valuation
- Pending receipts
- Pending deliveries
- Pending transfers
- Pending customer orders
- Locations and unit counts
- Recent stock movements
- Low-stock items
- Pending store orders

Filters must support location, category, status, and operation where applicable.

### 7.11 Purchase Suggestions

- Suggestions must be calculated from reorder points.
- A product must appear when on-hand stock is less than or equal to its reorder point.
- Suggested quantity must target at least twice the reorder point.
- The result must include urgency, on-hand quantity, reorder point, suggested quantity, estimated cost, and location details.
- Results must support location and category filters.

### 7.12 Rebalancing

- The system must identify severe shortages and donor locations.
- A recommendation must include source, destination, product, quantity, and rationale.
- Applying a suggestion must create a READY internal transfer.
- Recommendations must not be executed more than once unless the resulting transfer is valid.

### 7.13 Inventory Analytics

- The system must classify products using ABC analysis.
- Analysis must be location-independent or location-filterable.
- Results must include product, SKU, unit volume, revenue, and cumulative percentage.
- The system must show A, B, and C segments and totals.

### 7.14 Scanner

- Staff must be able to enter or scan a SKU.
- The scanner must resolve the product and show total stock and location-level stock.
- The result must support navigating to a receiving, delivery, transfer, or adjustment workflow.

### 7.15 Storefront

- Customers must browse visible products and product details.
- The cart must retain selected products and quantities.
- Checkout must calculate totals from current product prices.
- The MVP payment method is COD.
- Customers must view and cancel eligible orders.
- The storefront must be distinct from warehouse operations.

### 7.16 Reporting

- The system must export inventory as CSV.
- The export must include product, SKU, category, UOM, on-hand quantity, reorder point, and stock status.
- The export must support location and category context or clearly represent aggregate inventory.

## 8. Data Model

Core entities:

- User
- Address
- Location
- Category
- Product
- StockLevel
- Supplier
- Receipt and ReceiptLine
- CustomerOrder and CustomerOrderLine
- DeliveryOrder and DeliveryLine
- InternalTransfer and TransferLine
- StockAdjustment
- StockMove

## 9. Non-Functional Requirements

### 9.1 Accuracy

- Decimal quantities must preserve at least three decimal places.
- Monetary values must preserve two decimal places.
- Financial and inventory calculations must not rely on floating-point rounding for persistence.
- Every stock mutation must be atomic.

### 9.2 Performance

- Dashboard and primary list views must render initial results within 2 seconds under the seeded demo dataset.
- Search and filtering must return within 2 seconds for 10,000 products.
- Order checkout and document validation must complete within 5 seconds.

### 9.3 Reliability

- Database transactions must prevent partial stock or order creation.
- Insufficient stock and missing resources must return explicit errors.
- Canceled or completed documents must remain immutable from repeated validation actions.

### 9.4 Security

- Passwords must be hashed.
- Authentication tokens must be signed and use HTTP-only cookies where applicable.
- Authorization must be enforced on server routes, not only in navigation.
- Operational APIs must not allow customer-role access.
- Secrets must remain in environment variables and must never be committed.

### 9.5 Accessibility

- Primary actions must be keyboard accessible.
- Forms must have visible labels and error states.
- Status must not be conveyed by color alone.
- Data tables must retain usable mobile or horizontal-scroll behavior.

### 9.6 Maintainability

- Stock mutation logic must remain centralized and transaction-based.
- API failures must be logged with sufficient context.
- Seed data must be resettable for demos and tests.
- Integration flows must be covered by automated test scripts.

## 10. Release Plan

### Phase 1: MVP — Implemented

- Multi-location catalog and stock
- Role-based authentication
- Receipts, deliveries, transfers, and adjustments
- Stock ledger and history
- Customer storefront and COD checkout
- Dashboard, analytics, rebalance, suggestions, and CSV report

### Phase 2: Operational Hardening

- Complete server-side authorization checks on every API mutation
- Idempotency for document validation and order placement
- Customer-order cancellation policy and partial-cancellation support
- Delivery status synchronization
- Audit log for catalog and configuration changes
- Pagination and server-side sorting for large datasets
- Improved validation and accessible error summaries
- Automated API and transaction tests

### Phase 3: Procurement and Demand Planning

- Supplier purchase-order documents
- Lead times and replenishment forecasts
- Safety stock and seasonality
- Supplier performance metrics
- Purchase approval workflow
- Reorder point recommendations based on movement history

### Phase 4: Fulfillment and Scale

- Barcode and QR scanning with camera devices
- Picking tasks and optimized routes
- Batch and expiry-date management
- Low-level location/bin support
- Real payment and shipping integrations
- Tenant and regional warehouse support
- SMS, email, and push notifications

## 11. Success Metrics

The MVP is successful when:

- 100% of stock-changing operations complete atomically or fail atomically.
- Every stock move is traceable to a product, location, document, and creator.
- A customer order produces exactly one customer order and linked delivery document.
- Managers can identify low-stock and out-of-stock products from the dashboard.
- Staff can complete receive, transfer, adjustment, and delivery workflows end to end.
- Transfer totals are conserved across source and destination locations.
- Seeded demo data can be reset and the two integration suites can complete successfully.
- No customer can access warehouse-only routes or APIs.

## 12. Acceptance Criteria

1. Manager and Staff can sign in and access warehouse pages.
2. Customer can sign in and access store order pages.
3. Customer is redirected away from warehouse-only routes.
4. Creating a receipt and validating it increments location stock and records movement.
5. Executing a transfer decreases source stock and increases destination stock in the same transaction.
6. Executing an adjustment updates stock to counted quantity and records the exact variance.
7. Customer checkout cannot create an order if stock is insufficient.
8. Successful checkout creates an order, delivery document, stock deductions, and ledger entries.
9. Cancellation restores stock and records reversal movement.
10. Low-stock suggestions include only products at or below their reorder point.
11. ABC analysis and inventory CSV output reflect live database state.
12. Repeated validation of a completed or canceled inventory document does not mutate stock twice.
13. Seeded demo credentials remain available as documented for demos.
