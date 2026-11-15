
# Functional Requirement Table


# LAAM Express — Functional Requirements

| ID | Functional Requirement | Related Business Rule | ER Entities / Relationships | Database Implementation |
|---|---|---|---|---|
| FR-01 | Track a parcel using its tracking number | BR-02, BR-07, BR-08 | Parcel (1) → Parcel_Status_History (1..*) |parcel.tracking_number UNIQUE, parcel.current_status, parcel_status_history.parcel_id FK, update_parcel_status(), Tracking JOIN (queries.sql)|
| FR-02 | View scheduled pickup appointments | BR-05 | | |
| FR-03 | Access contact details for assigned deliveries or pickups | BR-17 | | |
| FR-04 | Update parcel delivery status | BR-07, BR-08 | | |
| FR-05 | Confirm successful delivery | BR-09 | | |
| FR-06 | Validate special parcel services | BR-04 | | |
| FR-07 | Manage COD transactions | BR-11, BR-12, BR-13 | | |
| FR-08 | Apply coupon discounts | BR-14, BR-15 | | |
| FR-09 | Manage customer orders | N/A | | |
| FR-10 | Record parcel payments | N/A | | |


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

