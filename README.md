# 💊 Pharmacy Drug Sales Tracker

### Project Overview

This project is a fully functional database system developed in **Microsoft Access** to manage and track sales, inventory, and supplier information for a pharmacy. It demonstrates practical application of database principles, including relational design, data integrity, and business automation.

### Key Features

- **Relational Database Design**: Four core tables (`Medicines`, `Customers`, `Transactions`, `Suppliers`) with enforced referential integrity to ensure data consistency.
- **Data Validation & Integrity**: Implemented validation rules and lookup constraints to prevent incorrect data entry, such as ensuring `SellingPrice` is always higher than `UnitCost` and flagging expiring products.
- **Automated Sales Form**: A user-friendly sales form that automatically calculates the total price of a transaction and deducts sold quantities from the inventory in real-time using VBA scripting.
- **Dynamic Queries**: Custom queries to provide key business insights, including:
    - **Daily and Monthly Revenue**: Tracks sales performance over time.
    - **Expiry Date Alert**: Identifies medicines expiring within 90 days to manage stock proactively.
- **Professional Reporting**: Generated reports to present data clearly and professionally, such as:
    - **Supplier-wise Product List**: Groups products by supplier for easy inventory management.
    - **Low Stock Report**: Highlights items that are below their reorder level.

### Technology Stack

- **Platform**: Microsoft Access
- **Language**: SQL for queries and VBA (Visual Basic for Applications) for form automation.

### How to Use

1.  **Clone the Repository**: Download the `PharmacySalesTracker.accdb` file from this repository.
2.  **Open with MS Access**: Open the `.accdb` file with Microsoft Access (2013 or newer is recommended).
3.  **Enable Content**: If prompted, click "Enable Content" to allow the forms and VBA scripts to run.
4.  **Explore**: Navigate through the forms, queries, and reports to see how the database functions.



### Author

- **HARIKA DEVI BANDARU** -
