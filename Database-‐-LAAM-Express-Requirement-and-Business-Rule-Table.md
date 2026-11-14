
# Requirement Table

| Requirement ID | Requirement Description | Related Business Rule | Entity | Relationship | Cardinality |
|---|---|---|---|---|---|
| REQ-01 | The system shall store customer information. | — | TBD | TBD | TBD |
| REQ-02 | The system shall store employee and branch information. | — | TBD | TBD | TBD |
| REQ-03 | The system shall allow customers or counter staff to create orders. | BR-01 | TBD | TBD | TBD |
| REQ-04 | Orders shall contain sender, receiver, and shipment information. | BR-01 | TBD | TBD | TBD |
| REQ-05 | The system shall automatically generate a tracking number when an order is created. | BR-02 (Partial) | TBD | TBD | TBD |
| REQ-06 | Each tracking number shall be unique. | BR-02 | TBD | TBD | TBD |
| REQ-07 | The system shall store parcel information including weight, dimensions, and parcel type. | BR-03, BR-04 | TBD | TBD | TBD |
| REQ-08 | The system shall calculate shipping fees based on weight, dimensions, destination, and service type. | BR-03 | TBD | TBD | TBD |
| REQ-09 | Payment shall be completed before an order is finalized. | — | TBD | TBD | TBD |
| REQ-10 | The system shall store payment information for each order. | — | TBD | TBD | TBD |
| REQ-11 | The system shall support Cash-on-Delivery (COD) services. | BR-11, BR-12, BR-13 | TBD | TBD | TBD |
| REQ-12 | The system shall store COD settlement information. | BR-11, BR-12 | TBD | TBD | TBD |
| REQ-13 | The system shall support parcel pickup requests. | BR-05, BR-06 | TBD | TBD | TBD |
| REQ-14 | The system shall store pickup date, time, and location information. | BR-05 (Partial) | TBD | TBD | TBD |
| REQ-15 | The system shall maintain the current parcel status. | BR-07 | TBD | TBD | TBD |
| REQ-16 | The system shall record parcel status history. | BR-07, BR-08 | TBD | TBD | TBD |
| REQ-17 | Each status update shall include timestamp, location, and employee information. | BR-08 | TBD | TBD | TBD |
| REQ-18 | The system shall store delivery information. | BR-09, BR-10 | TBD | TBD | TBD |
| REQ-19 | Successful deliveries shall require proof of delivery. | BR-09 | TBD | TBD | TBD |
| REQ-20 | The system shall support coupon usage. | BR-14, BR-15 | TBD | TBD | TBD |
| REQ-21 | An order may use at most one coupon. | BR-14 | TBD | TBD | TBD |
| REQ-22 | The system shall support membership discounts. | BR-15 | TBD | TBD | TBD |
| REQ-23 | A customer may place multiple orders. | — | TBD | TBD | TBD |
| REQ-24 | Employees shall have role-based access permissions. | BR-17 | TBD | TBD | TBD |
| REQ-25 | Customers shall access only their own data. | BR-16 (Partial) | TBD | TBD | TBD |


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

