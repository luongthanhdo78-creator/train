| No. | Class Name       | Responsibility / Description                                                                 | Processing Location |
|----|------------------|-----------------------------------------------------------------------------------------------|---------------------|
| 1  | Product          | Stores common product attributes such as ID, name, price, and stock quantity. Provides basic getters, setters, and display methods. | src/ folder |
| 2  | IPhone           | Represents iPhone products. Extends Product and adds iPhone-specific attributes such as storage capacity and color. | src/ folder |
| 3  | MacBook          | Represents MacBook products. Extends Product and stores hardware specifications such as CPU, RAM, and SSD. | src/ folder |
| 4  | Customer         | Manages customer information including ID, name, phone number, and email. Supports updating and displaying customer data. | src/ folder |
| 5  | Employee         | Stores common employee information such as ID, name, and base salary. Provides methods for salary calculation and information display. | src/ folder |
| 6  | SalesEmployee    | Represents sales staff. Extends Employee and calculates salary based on sales revenue and commission rate. | src/ folder |
| 7  | Order            | Represents a customer order. Stores order information, manages a list of ordered products, and calculates the total order value. | src/ folder |
| 8  | OrderDetail      | Stores detailed information for each product in an order, including product reference, quantity, and purchase price. | src/ folder |
| 9  | Payment          | Defines the payment interface and declares payment-related methods to be implemented by concrete payment classes. | src/ folder |
| 10 | CashPayment     | Implements the Payment interface to handle cash-based payment processing and confirmation. | src/ folder |
