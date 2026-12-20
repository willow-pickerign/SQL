# Objects
The main objects in SQL are tables that store data in rows and columns. Tables are usually named with a capital letter. Views are virtual tables that can present data from multiple tables at once. Stored procedures and functions are also objects in SQL, even if they don’t seem like it. Objects in SQL store or define data.

While the last module discussed UDF (User Defined Functions), I’d like to emphasize that built in functions are a big part of SQL. For example, UPPER() makes the text value all uppercase. [Here's a resource from MySQL.com]([url](https://dev.mysql.com/doc/refman/8.0/en/built-in-function-reference.html)) that lists all the built in functions of MySQL and what they do.


# Inheritance
SQL does not have a direct inheritance tool, but if you want to show that some tables have a higher hierarchical position than others, you can use single table inheritance, class table inheritance, and/or concrete table inheritance. The single table inheritance uses a special table (a discriminator) to tell the difference between different types, and you can query the child tables within the special table. For the class table inheritance technique, the child tables reference the parent table with a foreign key. Lastly, you can implement concrete table inheritance, which includes all the categories of data from the parent and child tables, making it so you don’t need a parent table.

If 2 or more procedures share the same name (this is called “overloading”), SQL has 3 substitution rules to help figure out which procedure to use.

- If only the parameters are different, SQL uses the procedure that has the closest match in parameters and matches the level of inheritance
- If it’s too hard to tell which method is better to use and some of the arguments seem closer, SQL spews out an error
- An error will also occur if the parameters differ in their position within the hierarchy and the other parameters are different data types
Since SQL is more of a declarative language than an object-oriented language, it’s better to keep it simple and clear when it comes to procedure names and how you structure the inheritance.

# References

- [https://dev.mysql.com/doc/refman/8.0/en/built-in-function-reference.html](url) 
- [https://www.geeksforgeeks.org/sql-server/sql-server-database-objects/ ](url)
- [https://www.geeksforgeeks.org/sql/sql-functions/](url)
- [https://www.baeldung.com/sql/database-inheritance](url)
- [https://docs.oracle.com/en/database/oracle/oracle-database/19/adobj/use-of-overloading-in-plsql-with-inheritance.html ](url)
