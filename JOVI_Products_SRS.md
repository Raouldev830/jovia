# Software Requirements Specification (SRS)
## JOVI Product Management System

### Version 1.0
### Date: October 22, 2025

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [System Features](#3-system-features)
4. [External Interface Requirements](#4-external-interface-requirements)
5. [Non-Functional Requirements](#5-non-functional-requirements)
6. [Data Requirements](#6-data-requirements)
7. [Appendices](#7-appendices)

---

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) document describes the functional and non-functional requirements for the JOVI Product Management System, which manages two primary product lines: JOVI Bleach and JOVI Liquid Soap.

### 1.2 Scope
The JOVI Product Management System is designed to:
- Manage product information for JOVI Bleach and JOVI Liquid Soap
- Track inventory across different package sizes
- Handle pricing and sales transactions
- Generate reports on product sales and inventory levels
- Support customer order management

### 1.3 Definitions, Acronyms, and Abbreviations
- **SRS**: Software Requirements Specification
- **JOVI**: Brand name for the product line
- **frs**: Currency unit (Francs)
- **L**: Liters

### 1.4 References
- JOVI Product Catalog
- JOVI Pricing Guidelines

### 1.5 Overview
This document provides detailed requirements for the JOVI Product Management System, including product specifications, pricing structures, and packaging options.

---

## 2. Overall Description

### 2.1 Product Perspective
The JOVI Product Management System is a standalone application designed to manage the complete lifecycle of JOVI cleaning products, from inventory management to sales processing.

### 2.2 Product Functions
- Product catalog management
- Inventory tracking and management
- Order processing and sales management
- Pricing management
- Customer relationship management
- Reporting and analytics

### 2.3 User Classes and Characteristics

#### 2.3.1 Administrator
- Full system access
- Manages product information and pricing
- Generates reports
- Manages user accounts

#### 2.3.2 Sales Personnel
- Process customer orders
- View product information and pricing
- Check inventory levels
- Generate sales reports

#### 2.3.3 Inventory Manager
- Track stock levels
- Manage product packaging
- Update inventory records
- Generate inventory reports

#### 2.3.4 Customers
- View product information
- Place orders
- Track order status

### 2.4 Operating Environment
- Web-based application accessible via modern browsers
- Mobile-responsive design
- Cloud-based or on-premise deployment

### 2.5 Design and Implementation Constraints
- Must support multiple package sizes
- Must handle currency in Francs (frs)
- Must track inventory in liters
- Must support bulk ordering (up to 100 liters)

---

## 3. System Features

### 3.1 Product Management

#### 3.1.1 JOVI Bleach Product Specifications

**Description**: Manage JOVI Bleach product information and specifications.

**Functional Requirements**:

**FR-3.1.1.1**: The system shall store the following product information for JOVI Bleach:
- Product name: "JOVI Bleach"
- Product type: Disinfectant solution
- Primary uses:
  - Laundry stain removal
  - Floor disinfection
  - Toilet cleaning and odor removal
  - Stubborn stain removal from fabrics

**FR-3.1.1.2**: The system shall support the following package sizes for JOVI Bleach:
- 1 liter bottles
- 5 liter gallons
- 20 liter containers
- Custom sizes up to 100 liters (based on customer demand)

**FR-3.1.1.3**: The system shall maintain the following pricing structure for JOVI Bleach:
- 1 liter: 1,000 frs
- 5 liters: 4,000 frs
- 20 liters: 16,000 frs
- Custom pricing for bulk orders (>20 liters)

#### 3.1.2 JOVI Liquid Soap Product Specifications

**Description**: Manage JOVI Liquid Soap product information and specifications.

**Functional Requirements**:

**FR-3.1.2.1**: The system shall store the following product information for JOVI Liquid Soap:
- Product name: "JOVI Liquid Soap"
- Product type: Multipurpose liquid detergent (Liquid Omo)
- Primary uses:
  - Laundry
  - Toilet cleaning
  - Floor cleaning
  - Dishwashing
  - General home cleaning
  - Environmental hygiene

**FR-3.1.2.2**: The system shall highlight the following product benefits:
- Best satisfaction for general population during house chores
- Safe for everyday laundry without fabric damage
- Skin-friendly formulation
- Multipurpose cleaning solution

**FR-3.1.2.3**: The system shall support the following package sizes for JOVI Liquid Soap:
- 1 liter bottles (individual)
- 5 liter containers
- 12-bottle cartons (12 x 1 liter)
- Custom sizes up to 100 liters (based on market demand)

**FR-3.1.2.4**: The system shall maintain the following pricing structure for JOVI Liquid Soap:
- 1 liter bottle: 1,000 frs
- 5 liters: 4,500 frs
- 12-bottle carton (12 x 1L): 10,000 frs
- Custom pricing for bulk orders (>12 bottles)

### 3.2 Inventory Management

**FR-3.2.1**: The system shall track inventory levels for each product and package size combination.

**FR-3.2.2**: The system shall support inventory tracking in liters as the base unit.

**FR-3.2.3**: The system shall generate low-stock alerts when inventory falls below predefined thresholds.

**FR-3.2.4**: The system shall support bulk inventory management up to 100 liters per product.

**FR-3.2.5**: The system shall track packaging inventory separately:
- 1 liter bottles
- 5 liter gallons/containers
- Carton boxes (for 12-bottle packs)

**FR-3.2.6**: The system shall record inventory transactions including:
- Date and time
- Transaction type (addition, sale, adjustment)
- Quantity
- User responsible
- Notes/comments

### 3.3 Order Management

**FR-3.3.1**: The system shall allow users to create customer orders with the following information:
- Customer details
- Product selection (JOVI Bleach or JOVI Liquid Soap)
- Package size selection
- Quantity
- Total price calculation
- Order date
- Delivery information

**FR-3.3.2**: The system shall automatically calculate order totals based on:
- Selected products
- Package sizes
- Quantities
- Current pricing structure

**FR-3.3.3**: The system shall support bulk order pricing for quantities exceeding standard package sizes.

**FR-3.3.4**: The system shall track order status:
- Pending
- Confirmed
- In preparation
- Delivered
- Cancelled

**FR-3.3.5**: The system shall validate inventory availability before confirming orders.

### 3.4 Pricing Management

**FR-3.4.1**: The system shall maintain a pricing table for all product-package combinations.

**FR-3.4.2**: The system shall allow authorized users to update pricing.

**FR-3.4.3**: The system shall maintain pricing history for audit purposes.

**FR-3.4.4**: The system shall support promotional pricing and discounts.

**FR-3.4.5**: The system shall calculate unit price per liter for comparison purposes.

### 3.5 Customer Management

**FR-3.5.1**: The system shall maintain customer records including:
- Customer name
- Contact information
- Delivery address
- Order history
- Payment history

**FR-3.5.2**: The system shall track customer purchase patterns.

**FR-3.5.3**: The system shall support customer segmentation (retail, wholesale, bulk).

### 3.6 Reporting and Analytics

**FR-3.6.1**: The system shall generate the following reports:

#### Sales Reports
- Daily sales summary
- Monthly sales summary
- Sales by product
- Sales by package size
- Revenue analysis

#### Inventory Reports
- Current stock levels
- Inventory valuation
- Stock movement history
- Low stock alerts
- Packaging inventory status

#### Customer Reports
- Customer purchase history
- Top customers by volume
- Customer segmentation analysis

**FR-3.6.2**: The system shall allow report export in multiple formats (PDF, Excel, CSV).

**FR-3.6.3**: The system shall provide dashboard visualizations for key metrics.

---

## 4. External Interface Requirements

### 4.1 User Interfaces

**UI-4.1.1**: The system shall provide a responsive web interface accessible on desktop and mobile devices.

**UI-4.1.2**: The system shall display product information clearly with:
- Product images
- Descriptions
- Uses and benefits
- Available package sizes
- Current pricing

**UI-4.1.3**: The system shall provide an intuitive order entry interface with:
- Product selection dropdown
- Package size selection
- Quantity input
- Real-time price calculation
- Inventory availability indicator

**UI-4.1.4**: The system shall provide a dashboard showing:
- Current inventory levels
- Recent orders
- Sales trends
- Low stock alerts

### 4.2 Hardware Interfaces

**HW-4.2.1**: The system shall support standard input devices (keyboard, mouse, touchscreen).

**HW-4.2.2**: The system shall support barcode scanners for inventory management (optional).

### 4.3 Software Interfaces

**SW-4.3.1**: The system shall integrate with standard database systems (MySQL, PostgreSQL, or similar).

**SW-4.3.2**: The system shall support export to common office formats (Excel, PDF).

**SW-4.3.3**: The system may integrate with payment processing systems (future enhancement).

### 4.4 Communications Interfaces

**COM-4.4.1**: The system shall use HTTPS for secure communication.

**COM-4.4.2**: The system shall support email notifications for:
- Order confirmations
- Low stock alerts
- Delivery notifications

---

## 5. Non-Functional Requirements

### 5.1 Performance Requirements

**NFR-5.1.1**: The system shall load pages within 3 seconds under normal network conditions.

**NFR-5.1.2**: The system shall support at least 50 concurrent users.

**NFR-5.1.3**: The system shall process order transactions within 2 seconds.

### 5.2 Security Requirements

**NFR-5.2.1**: The system shall require user authentication for all operations.

**NFR-5.2.2**: The system shall implement role-based access control.

**NFR-5.2.3**: The system shall encrypt sensitive data in transit and at rest.

**NFR-5.2.4**: The system shall maintain audit logs of all transactions.

**NFR-5.2.5**: The system shall automatically log out inactive users after 30 minutes.

### 5.3 Reliability Requirements

**NFR-5.3.1**: The system shall have 99% uptime availability.

**NFR-5.3.2**: The system shall perform daily automated backups.

**NFR-5.3.3**: The system shall implement data validation to prevent incorrect entries.

### 5.4 Usability Requirements

**NFR-5.4.1**: The system shall be intuitive for users with basic computer skills.

**NFR-5.4.2**: The system shall provide helpful error messages and validation feedback.

**NFR-5.4.3**: The system shall support multiple languages (English, French).

**NFR-5.4.4**: The system shall provide online help and user documentation.

### 5.5 Maintainability Requirements

**NFR-5.5.1**: The system shall be built using modular architecture for easy updates.

**NFR-5.5.2**: The system shall maintain comprehensive system logs for troubleshooting.

**NFR-5.5.3**: The system shall support database schema migrations.

---

## 6. Data Requirements

### 6.1 Product Data Model

#### JOVI Bleach
```
Product {
  product_id: String (Primary Key)
  product_name: "JOVI Bleach"
  product_type: "Disinfectant Solution"
  description: String
  uses: Array[String]
  active: Boolean
}

PackageSize {
  package_id: String (Primary Key)
  product_id: String (Foreign Key)
  size_liters: Decimal
  package_type: String (bottle, gallon, container)
  price_frs: Decimal
  active: Boolean
}
```

#### JOVI Liquid Soap
```
Product {
  product_id: String (Primary Key)
  product_name: "JOVI Liquid Soap"
  product_type: "Multipurpose Liquid Detergent"
  description: String
  uses: Array[String]
  benefits: Array[String]
  active: Boolean
}

PackageSize {
  package_id: String (Primary Key)
  product_id: String (Foreign Key)
  size_liters: Decimal
  package_type: String (bottle, container, carton)
  units_per_package: Integer (1 for individual, 12 for carton)
  price_frs: Decimal
  active: Boolean
}
```

### 6.2 Inventory Data Model

```
Inventory {
  inventory_id: String (Primary Key)
  product_id: String (Foreign Key)
  package_id: String (Foreign Key)
  quantity_in_stock: Integer
  quantity_reserved: Integer
  quantity_available: Integer (calculated)
  last_updated: DateTime
  reorder_level: Integer
}

InventoryTransaction {
  transaction_id: String (Primary Key)
  inventory_id: String (Foreign Key)
  transaction_type: Enum (IN, OUT, ADJUSTMENT)
  quantity: Integer
  transaction_date: DateTime
  user_id: String (Foreign Key)
  notes: String
}
```

### 6.3 Order Data Model

```
Order {
  order_id: String (Primary Key)
  customer_id: String (Foreign Key)
  order_date: DateTime
  status: Enum (PENDING, CONFIRMED, IN_PREPARATION, DELIVERED, CANCELLED)
  total_amount_frs: Decimal
  delivery_address: String
  delivery_date: DateTime
  notes: String
}

OrderItem {
  order_item_id: String (Primary Key)
  order_id: String (Foreign Key)
  product_id: String (Foreign Key)
  package_id: String (Foreign Key)
  quantity: Integer
  unit_price_frs: Decimal
  subtotal_frs: Decimal
}
```

### 6.4 Customer Data Model

```
Customer {
  customer_id: String (Primary Key)
  customer_name: String
  contact_phone: String
  contact_email: String
  address: String
  customer_type: Enum (RETAIL, WHOLESALE, BULK)
  registration_date: DateTime
  active: Boolean
}
```

### 6.5 Pricing Data

#### JOVI Bleach Pricing
| Package Size | Price (frs) | Unit Price (frs/L) |
|--------------|-------------|-------------------|
| 1 liter      | 1,000       | 1,000             |
| 5 liters     | 4,000       | 800               |
| 20 liters    | 16,000      | 800               |

#### JOVI Liquid Soap Pricing
| Package Size        | Price (frs) | Unit Price (frs/L) |
|--------------------|-------------|-------------------|
| 1 liter bottle     | 1,000       | 1,000             |
| 5 liters           | 4,500       | 900               |
| 12-bottle carton   | 10,000      | 833.33            |

---

## 7. Appendices

### 7.1 Product Use Cases

#### JOVI Bleach Use Cases
1. **Laundry Stain Removal**: Removing stubborn stains from clothes during laundry
2. **Floor Disinfection**: Disinfecting floors in homes and commercial spaces
3. **Toilet Cleaning**: Cleaning toilets and removing pungent smells
4. **Fabric Stain Treatment**: Treating stubborn stains on various fabrics

#### JOVI Liquid Soap Use Cases
1. **Laundry**: Everyday laundry without fabric damage
2. **Toilet Cleaning**: Maintaining toilet hygiene
3. **Floor Cleaning**: General floor cleaning in homes
4. **Dishwashing**: Washing dishes and kitchenware
5. **General Home Cleaning**: Multipurpose cleaning throughout the home
6. **Environmental Hygiene**: Maintaining cleanliness in the surrounding environment

### 7.2 Packaging Specifications

#### JOVI Bleach Packaging
- **1 Liter**: Single plastic bottle with secure cap
- **5 Liters**: Gallon container with handle
- **20 Liters**: Large container suitable for bulk storage
- **Custom (up to 100L)**: Based on customer requirements

#### JOVI Liquid Soap Packaging
- **1 Liter**: Single plastic bottle with secure cap
- **5 Liters**: Container with handle
- **12-Bottle Carton**: Cardboard carton containing 12 x 1L bottles
- **Custom (up to 100L)**: Based on market demand

### 7.3 Market Positioning

Both JOVI products are positioned as:
- **Affordable**: Competitive pricing for the general population
- **Effective**: High-quality formulations for best results
- **Safe**: Skin-friendly and fabric-safe formulations
- **Versatile**: Multipurpose solutions for various cleaning needs
- **Scalable**: Available in multiple sizes from retail to bulk

### 7.4 Future Enhancements

1. **Mobile Application**: Native mobile app for easier ordering
2. **Online Payment Integration**: Support for digital payments
3. **Delivery Tracking**: Real-time delivery status tracking
4. **Loyalty Program**: Reward system for repeat customers
5. **Subscription Service**: Automated recurring orders
6. **Multi-warehouse Support**: Inventory management across multiple locations
7. **Advanced Analytics**: AI-powered demand forecasting
8. **Customer Portal**: Self-service portal for customers

---

## Document Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| Technical Lead | | | |
| Quality Assurance | | | |
| Stakeholder | | | |

---

**End of Document**
