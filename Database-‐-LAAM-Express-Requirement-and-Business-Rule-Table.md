
# Functional Requirement Table


# LAAM Express — Functional Requirements

| ID | Functional Requirement | Related Business Rule | ER Entities / Relationships | Database Implementation |
|---|---|---|---|---|
| FR-01 | Track a parcel using its tracking number | BR-02, BR-07, BR-08 | Parcel (1) → Parcel_Status_History (1..*) |parcel.tracking_number UNIQUE, parcel.current_status, parcel_status_history.parcel_id FK, update_parcel_status(), Tracking JOIN (queries.sql)|
| FR-02 | View scheduled pickup appointments | BR-05 |Employee (1) → Pickup (0..), Pickup (1) → Order (0..)|pickup.employee_id (FK), appointment_date (NOT NULL), appointment_time (NOT NULL), pickup_result (CHECK), orders.pickup_id (FK). Pickup Schedule JOIN in queries.sql.|
| FR-03 | Access contact details for assigned deliveries or pickups | BR-17 |Employee 1:M Pickup; Employee 1:M Delivery; Customer 1:M Order|pickup.employee_id FK, delivery.employee_id FK, orders.sender_phone, receiver_phone, sender_address, receiver_address; Rider Contact JOIN (queries.sql)|
| FR-04 | Update parcel delivery status | BR-07, BR-08 |Parcel 1:M Parcel_Status_History; Employee 1:M Parcel_Status_History |parcel.current_status, parcel_status_history.parcel_id FK, employee_id FK, status, timestamp, location; update_parcel_status() function; trg_validate_parcel_status_change trigger|
| FR-05 | Confirm successful delivery | BR-09 |Parcel 1:M Delivery; Employee 1:M Delivery|delivery.parcel_id FK, employee_id FK, delivery_status, delivery_date, proof_of_delivery; chk_delivery_proof CHECK, chk_delivered_date CHECK |
| FR-06 | Validate special parcel services | BR-04 |Order 1:1 Parcel |parcel.order_id (FK, UNIQUE, NOT NULL), parcel.parcel_type (CHECK), orders.service_type (CHECK); trg_validate_parcel_service, trg_validate_order_service |
| FR-07 | Manage COD transactions | BR-11, BR-12, BR-13 |Order (1) → COD (0..1) |cod.order_id (FK, UNIQUE), cod_amount, collected_amount, settlement_amount, settlement_date, settlement_status (CHECK); trg_cancel_cod_on_failed_delivery; COD Summary JOIN (queries.sql) |
| FR-08 | Apply coupon discounts | BR-14, BR-15 |Coupon (1) → Order (0..*); Order → Coupon (0..1) |orders.coupon_id (FK), orders.membership_discount_amount, coupon.coupon_code (UNIQUE), discount_type, discount_value; Coupon CHECK constraints |
| FR-09 | View employees working at each branch | BR-17 | Branch 1:M Employee | `branch.branch_id` (PK), `employee.branch_id` (FK), `employee.role` (CHECK); Branch–Employee JOIN |
| FR-10 | Record parcel payments | BR-03 | Order 1:M Payment | `payment.payment_id` (PK), `payment.order_id` (FK, NOT NULL), `payment_amount` (CHECK), `payment_method` (CHECK), `payment_status` (CHECK); Order–Payment JOIN |


# Business Rule Table

| Business Rule ID | Category | Business Rule Description |
|---|---|---|
| BR-01 | Order & Parcel | One Order contains one Parcel. |
| BR-02 | Order & Parcel | Each Parcel must have a unique Tracking Number. |
| BR-03 | Shipping | Shipping fees are based on size, weight, destination zone, service type, and additional services. |
| BR-04 | Shipping | Chilled/Frozen parcels require Express Delivery. |
| BR-05 | Pickup | Pickup requests must record appointment date, time, and pickup result. |
| BR-06 | Pickup | Parcel inspection is required before pickup confirmation. |
| BR-07 | Tracking | Parcel status must follow a predefined workflow. |
| BR-08 | Tracking | Every status update must be logged with timestamp, location, and employee information. |
| BR-09 | Delivery | Successful delivery requires a photo or digital signature. |
| BR-10 | Delivery | Unclaimed parcels are stored for up to 7 days before return. |
| BR-11 | COD | COD amount and reimbursement records must be maintained. |
| BR-12 | COD | COD payments must be transferred within 2 business days after successful delivery. |
| BR-13 | COD | Failed deliveries cancel COD transactions. |
| BR-14 | Promotion | Only one coupon can be applied per order. |
| BR-15 | Promotion | Membership discounts can be combined with coupons. |
| BR-16 | Access Control | Customers can access only their own orders. |
| BR-17 | Access Control | Employees have role-based permissions. |

# Entity and Attribute
<img width="1920" height="1080" alt="Laam eXPRESS" src="https://github.com/user-attachments/assets/f402e468-71a1-4492-8c49-2275bc10accd" />

# ER Diagram
<img width="1920" height="1080" alt="Laam eXPRESS (1)" src="https://github.com/user-attachments/assets/cc285f8f-37a7-4602-b788-b6509606e88f" />

