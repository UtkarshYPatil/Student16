# Student 16 - FSD-II Practical Exam

## Program 1 (E03): Display and Search Student Records Using JDBC

Folder: `Student16_P1`

Develop a JDBC console program that retrieves all records from a Student table and displays them in a readable format. Add an option to search for a student by roll number using PreparedStatement and ResultSet. If no matching record exists, display an appropriate message. Use try-with-resources for JDBC resources and handle SQL exceptions.

Console app: open the folder in IntelliJ as a Maven project and run the class that has `main()`.

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.

## Program 2 (H07): Employee Directory Web Application Using Servlet and JDBC

Folder: `Student16_P2`

Create a web-based Employee Directory using JSP, Servlet, JDBC and MySQL. Implement add employee, view all employees, search by employee ID, update employee details and delete an employee. Use a model class and DAO for database operations, PreparedStatement for SQL, and JSP pages for forms and tabular output. Validate salary and required fields, handle duplicate IDs and missing records, and display operation-specific success/error messages. Keep JDBC code out of JSP pages.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.
