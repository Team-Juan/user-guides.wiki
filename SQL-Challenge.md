## SQL Challenge

Now that you have read the SQL user guide. You may be ready for the SQL challenge.

### Part 1

CREATE challenge:

Create a database named 'MegaCorp'. This database will contain two tables, one named 'Employees' and one named 'Products'. The table structure will consist of the following:

`Employees:`

`eID - The employee's ID, cannot be null and must auto increment in number.`

`fName - The employee's first name, maximum length is 16 and cannot be null.`

`lName - The employee's last name, maximum length is 24 and cannot be null.`

`eTitle - The employee's title, maximum length is 20.`

`eSalary - The employee's salary.`


`Products:`

`pID - The product ID. Cannot be null and must auto increment in number.`

`pName - The product's name, maximum length is 24 and cannot be null.`

`pDesc - The product's description, maximum length is 128.`

`pPrice - The product's price.`

### Part 2

INSERT challenge:

* Insert three rows into each table.

### Part 3

SELECT challenge:

* SELECT all rows from the Employees table.
* SELECT all rows from the Products table.
* SELECT the first and last name of every employee from the Employee table.
* SELECT all employees whose first name begins with 'S'.
* SELECT all products that have a price that is more than $50.

### Part 4

UPDATE challenge:

* One of your employees got married and wants their last name changed to reflect their marriage.
* One of your employees got a promotion and an increase in salary.
* One of your products price increased due to a rise in production costs.
* One of your products has a 10% discount.

### Part 5

DELETE/DROP challenge:

Delete all rows from the Employees and Products tables. Drop both tables. Drop the database.

### Solutions

`/* Part 1 *\`

`CREATE DATABASE MegaCorp;`

`USE MegaCorp;`

`CREATE TABLE Employees(`

`eID int NOT NULL AUTO_INCREMENT,`

`fName varChar(16) NOT NULL,`

`lName varChar(24) NOT NULL,`

`eTitle varChar(20),`

`eSalary int);`


`CREATE TABLE Products(`

`pID int NOT NULL AUTO_INCREMENT,`

`pName varChar(24) NOT NULL,`

`pDesc varChar(128),`

`pPrice int);`


`/* Part 2 *\`

`INSERT INTO Employees(NULL, "John", "Doe", "Developer", 75000);`

`INSERT INTO Employees(NULL, "Jane", "Smith", "Supervisor", 89000);`

`INSERT INTO Employees(NULL, "Steve", "Johnson", "CEO", 125000);`

`INSERT INTO Products(NULL, "Calculator", "Our premier calculator", 50);`

`INSERT INTO Products(NULL, "XL Tablet", "Our biggest tablet yet!", 350);`

`INSERT INTO Products(NULL, "Blue Baseball Cap", "It's so blue!", 10);`


`/* Part 3 *\`

`SELECT * FROM Employees;`

`SELECT * FROM Products;`

`SELECT fName, lName FROM Employees;`

`SELECT * FROM Employees WHERE fName LIKE 'S%';`

`SELECT * FROM Products WHERE pPrice > 50;`


`/* Part 4 *\`

`UPDATE Employees SET lName = 'Doe' WHERE fName = 'Jane' AND lName = 'Smith';`

`UPDATE Employees SET eTitle = 'Developer II', eSalary = '85000' WHERE fName = 'John' AND lName = 'Doe';`

`UPDATE Products SET pPrice = '400' WHERE pName = 'XL Tablet';`

`UPDATE Products SET pPrice = pPrice/10 WHERE pName = 'Calculator';`

`/* Part 5 *\`

`DELETE FROM Employees, Products;`

`DROP TABLE Employees, Products;`

`DROP DATABASE MegaCorp;`