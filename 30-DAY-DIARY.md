# My 30-Day StockSense Diary

**Project period:** 22/06/2026 to 21/07/2026  
**Report date / final diary date:** 21/07/2026  
**Project:** StockSense

This diary shows what I learned and what I made while building StockSense. I wrote it in simple language.

## 22 June 2026 - Understanding the project

I studied the project and understood that StockSense is an inventory system. I also saw that it has a warehouse side for staff and a store side for customers.

**What I learned:** A project needs separate areas for users and staff.  
**Technology I learned:** How a web application is divided into pages and features.  
**What I made:** A clear plan for the main project features.

## 23 June 2026 - Learning Next.js

I learned how pages and API routes work in Next.js. I looked at the app folder and saw how the dashboard and other pages are organized.

**What I learned:** Frontend pages and backend APIs can exist in one Next.js project.  
**Technology I learned:** Next.js App Router and React pages.  
**What I made:** A basic idea of how to create pages and connect them to APIs.

## 24 June 2026 - Setting up the database

I learned why the project needs a database. I studied the Prisma schema and the main tables used for users, products, stock, and orders.

**What I learned:** Database models should match real business data.  
**Technology I learned:** PostgreSQL tables, records, and relationships.  
**What I made:** An understanding of the StockSense database structure.

## 25 June 2026 - Understanding users and roles

I studied the three main roles: manager, staff, and customer. I learned that each role should see and use only the areas meant for it.

**What I learned:** Role-based access keeps private warehouse pages safe.  
**Technology I learned:** Middleware and role checks for protecting pages.  
**What I made:** A role plan for manager, staff, and customer.

## 26 June 2026 - Studying Prisma

I learned that Prisma is used to read and write PostgreSQL data. It gives a JavaScript interface for tables and also supports database transactions.

**What I learned:** Prisma helps reduce mistakes in database queries.  
**Technology I learned:** Prisma Client and its JavaScript database queries.  
**What I made:** A first understanding of products, stock levels, and relationships.

## 27 June 2026 - Learning stock locations

I learned that stock cannot be stored for only one product. It must also show the location where the product is kept.

**What I learned:** Stock is stored by product and location.  
**Technology I learned:** Database relations and unique product-location records.  
**What I made:** A plan for warehouses, dark stores, aisles, and stock levels.

## 28 June 2026 - Building the product list idea

I studied how products have a name, SKU, category, unit, price, reorder point, and image. I also learned why every SKU should be unique.

**What I learned:** Good product information makes inventory easy to manage.  
**Technology I learned:** JavaScript objects and form fields for product data.  
**What I made:** A complete product field plan.

## 29 June 2026 - Learning about receipts

I learned how incoming stock is recorded with a receipt. A receipt contains a supplier, location, product lines, and quantities.

**What I learned:** A receipt should add stock only after it is validated.  
**Technology I learned:** Next.js API routes for receiving and saving data.  
**What I made:** A receipt process from DRAFT to DONE.

## 30 June 2026 - Learning about deliveries

I learned how outgoing stock is recorded with a delivery order. This helps staff know what stock is leaving a location.

**What I learned:** A delivery must reduce stock and keep a history record.  
**Technology I learned:** Server-side JavaScript for handling delivery requests.  
**What I made:** A delivery workflow for manual orders and customer orders.

## 1 July 2026 - Understanding transfers

I learned how stock moves between locations. A transfer should reduce stock at the source and add the same amount at the destination.

**What I learned:** The total stock should remain the same during a transfer.  
**Technology I learned:** Prisma database transactions for updating related stock records.  
**What I made:** A transfer workflow with source and destination locations.

## 2 July 2026 - Learning stock adjustments

I learned that physical stock counts can be different from system stock. An adjustment records the real count and the difference.

**What I learned:** Every adjustment needs a reason and an audit record.  
**Technology I learned:** How Prisma stores decimal quantities in PostgreSQL.  
**What I made:** A plan for counted quantity, old quantity, and difference.

## 3 July 2026 - Learning the stock move ledger

I studied the stock move history. It keeps a record of receipts, deliveries, transfers, and adjustments.

**What I learned:** Stock history makes errors easier to trace.  
**Technology I learned:** Database indexes and queries for finding stock history.  
**What I made:** An understanding of the immutable stock ledger.

## 4 July 2026 - Understanding database transactions

I learned that important operations must use transactions. This means all steps succeed together or none of them are saved.

**What I learned:** Transactions prevent half-completed stock updates.  
**Technology I learned:** Prisma's transaction API and atomic database changes.  
**What I made:** A transaction plan for checkout and stock validation.

## 5 July 2026 - Studying the dashboard

I learned how the dashboard combines stock data into useful numbers. It shows in-stock products, low stock, out-of-stock products, and valuation.

**What I learned:** Users need quick and clear information.  
**Technology I learned:** React state and effects for loading dashboard data.  
**What I made:** A dashboard data plan with filters and alerts.

## 6 July 2026 - Learning purchase suggestions

I learned that reorder points can show when a product needs restocking. The system can also suggest how much to buy.

**What I learned:** A reorder plan should use on-hand stock and reorder targets.  
**Technology I learned:** JavaScript array methods for filtering and sorting products.  
**What I made:** A purchase-suggestion logic based on low stock.

## 7 July 2026 - Learning warehouse rebalancing

I learned that one location can be empty while another location has extra stock. Rebalancing suggests moving stock between locations.

**What I learned:** Local shortages and surplus stock should be balanced.  
**Technology I learned:** API request methods for reading and creating transfers.  
**What I made:** A rebalancing suggestion flow.

## 8 July 2026 - Learning ABC analysis

I studied ABC analysis. It groups products by importance using stock value or sales value.

**What I learned:** Category A, B, and C help staff decide where to focus attention.  
**Technology I learned:** Data grouping and calculations in JavaScript.  
**What I made:** A plan for showing product class and totals.

## 9 July 2026 - Exploring the customer storefront

I learned how the storefront lets customers browse visible products and open product pages.

**What I learned:** The storefront should show customers only sellable products.  
**Technology I learned:** React components and Next.js links for storefront pages.  
**What I made:** A cart and product-browsing workflow.

## 10 July 2026 - Learning checkout

I studied the checkout process. It checks stock, address, quantity, price, and payment method before placing an order.

**What I learned:** Checkout must validate every item before saving an order.  
**Technology I learned:** Server-side validation and PostgreSQL transactions.  
**What I made:** A cash-on-delivery checkout flow.

## 11 July 2026 - Connecting store and warehouse

I learned that a customer order should also create a delivery order for warehouse staff.

**What I learned:** Store and warehouse systems should share the same inventory data.  
**Technology I learned:** Next.js API routes connecting the customer store to inventory.  
**What I made:** A connected customer-order and delivery workflow.

## 12 July 2026 - Learning order cancellation

I studied how canceled orders should restore stock. The system should also update the delivery document and stock history.

**What I learned:** Cancellation is a stock operation and must be handled carefully.  
**Technology I learned:** Database transactions for safely reversing stock changes.  
**What I made:** A cancellation and restock process.

## 13 July 2026 - Learning authentication

I learned how login, password hashing, cookies, and protected routes work.

**What I learned:** Both the page and API must check user access.  
**Technology I learned:** Password hashing and signed authentication tokens.  
**What I made:** A login plan for manager, staff, and customer accounts.

## 14 July 2026 - Learning password and account recovery

I studied the signup, forgot-password, reset-password, and logout routes.

**What I learned:** Account recovery should use controlled and temporary codes.  
**Technology I learned:** Server-side JavaScript routes for account recovery.  
**What I made:** An understanding of the account security flow.

## 15 July 2026 - Learning reports

I learned how the inventory report is created as a CSV file. The report includes product, stock, reorder point, and status.

**What I learned:** Reports help managers export data for review.  
**Technology I learned:** HTTP responses and CSV text generation.  
**What I made:** A CSV inventory-report design.

## 16 July 2026 - Testing stock operations

I studied the end-to-end test for receipt, transfer, delivery, and adjustment operations.

**What I learned:** Tests help prove that stock changes correctly.  
**Technology I learned:** Node.js test scripts and assertions.  
**What I made:** Test scenarios for stock increase, decrease, transfer, and physical count.

## 17 July 2026 - Testing customer orders

I studied the storefront integration test. It checks order placement, stock reduction, ledger creation, cancellation, and stock restoration.

**What I learned:** Integration tests check that two parts of the project work together.  
**Technology I learned:** Prisma queries and test data setup for integration tests.  
**What I made:** Test cases for the complete customer-order workflow.

## 18 July 2026 - Learning seed data

I learned how seed data creates demo users, locations, categories, suppliers, products, and starting stock.

**What I learned:** Good demo data helps with presentations and testing.  
**Technology I learned:** Node.js scripts and Prisma for adding seed data.  
**What I made:** A realistic grocery inventory dataset plan.

## 19 July 2026 - Reviewing API behavior

I reviewed the API routes for products, locations, receipts, deliveries, transfers, dashboard, and reports.

**What I learned:** APIs should return clear success and error messages.  
**Technology I learned:** JSON request and response data in Next.js route handlers.  
**What I made:** A list of API responsibilities and validation checks.

## 20 July 2026 - Writing the product requirement document

I documented the StockSense goals, users, workflows, features, and acceptance criteria.

**What I learned:** A PRD helps explain what the project should do.  
**Technology I learned:** Markdown for writing clear project documentation.  
**What I made:** A complete PRD for StockSense.

## 21/07/2026 - Final review (last day)

I reviewed the project as a full system. I saw how the database, APIs, dashboard, warehouse pages, and customer store work together.

**What I learned:** Building an inventory system means combining data accuracy, security, workflows, and a simple interface.  
**Technology I learned:** How Next.js, React, Prisma, PostgreSQL, and Node.js work together.  
**What I made:** A stronger understanding of how to complete and present StockSense.

## Final summary

During these 30 days, I learned Next.js, React pages, Prisma, PostgreSQL models, database transactions, authentication, inventory workflows, stock ledgers, customer checkout, testing, and product documentation.

I helped build StockSense features such as:

- Product and category management
- Warehouse and location management
- Stock levels by product and location
- Receipts and incoming stock
- Deliveries and outgoing stock
- Transfers between locations
- Physical stock adjustments
- Stock movement history
- Low-stock and purchase suggestions
- Warehouse rebalancing
- ABC analysis
- SKU scanner
- Customer storefront and shopping cart
- Customer checkout with COD
- Customer order history and cancellation
- Dashboard reports and CSV export
