
As part of the evaluation process, the candidate is asked to work with **two database scripts attached at the end of this message** (one in SQL Server and one in MySQL), which represent a **simplified model of an e-commerce workflow**.

The objective of this exercise is not only to validate SQL syntax knowledge, but also to e**valuate the candidate’s reasoning**, their ability to understand a domain, analyze data, design useful queries, and discuss potential improvements or real-world scenarios.
________________________________________
**Model Context**
The model represents a basic sales workflow and is composed of the following entities:

* **Customers**: Basic customer information.
* **Products**: Product catalog, including price, stock, and category.
* **Orders**: Order headers, associated with customers and including an order type.
* **OrderLines**: Order details, including quantities and unit prices.

________________________________________
**Main Relationships:**

* A customer can have multiple orders.
* An order can have multiple order lines.
* Each line corresponds to a product in the catalog.
* Orders can be of type **ECOMMERCE** or **RETAIL**, with different behaviors in terms of volume and quantities.

The scripts already include:

* Consistent sample data.
* Implicit business rules (for example, differences between ECOMMERCE and RETAIL orders).
* Properly defined relationships using foreign keys.
________________________________________
**Part 1 – Queries and Analysis**
The candidate must present at least three queries or processes they consider essential within this model.
For each query, they are expected to briefly explain:

* What problem it is trying to solve.
* Why they consider it relevant in a real-world context.
* What information it provides to the business or operations.

Some possible examples of queries (for reference only, not mandatory):

1. Query of orders per customer including the total monetary value of each order.
2. Detection of discrepancies between ordered quantities and available product stock.
3. Report of best-selling products within a date range.
4. Comparison of behavior between ECOMMERCE and RETAIL orders.
5. Sales analysis by product category.

The candidate is free to propose any other query they consider relevant.
________________________________________
**Part 2 – Hypothetical Questions and Discussion**
In addition to the practical demonstration, **hypothetical questions** based on the same model will be asked during the interview.

These questions are not intended to have a single correct answer, but rather to understand **how the candidate reasons through real-world scenarios**.

Some example discussion topics:

* How would you scale this model if the data volume increased significantly?
* What changes would you make if the business introduced new order types or rules?

During the interview, a **technical discussion based on the model and the queries presented by the candidate** will take place.

This session aims to understand:

* How the candidate reasons about model design.
* How they interpret implicit rules in the data.
* How they explain or defend their technical decisions.
* How they would approach improvements, changes, or adjustments to the model from a conceptual standpoint.

There is no expectation of a single correct solution or fixed answers; **clarity of explanation, technical judgment, and analytical ability** will be especially valued.
________________________________________
**Scope and Expectations**
* Perfect or highly optimized code is not expected.
* Greater value is placed on **clarity, technical judgment, and the ability to explain decisions**.
* The exercise is designed to be completed and discussed within an approximately 30-minute interview.
[S2G-Interview.DB.Scripts.V2.sql](https://github.com/user-attachments/files/25608361/S2G-Interview.DB.Scripts.V2.sql)
[S2G-Interview.DB.Scripts.V2.-.MySQL.sql](https://github.com/user-attachments/files/25608362/S2G-Interview.DB.Scripts.V2.-.MySQL.sql)

