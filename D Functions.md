# Preface
In MySQL, functions return a value, but they don’t alter the table. That’s a job for procedures. To decide which one you want to use, consider their characteristics:

Function characteristics:
- You want to compute and return a single value
- Can’t modify data
- Only uses IN parameters

Procedure characteristics:
- Perform actions like inserting data, updating records, generating reports
- Can return multiple values
- No direct return value, have to use IN, OUT, and INOUT for parameters

# Functions
## Declaring a function syntax
CREATE function function_name(parameter datatype)
BEGIN
<function activity>
END

## Calling a function syntax. (This will give you the query result.)
SELECT function_name(parameter datatype) AS column_name;

## Recursive functions??
In SQL, you can have temporary recursive functions called Common Table Expressions or CTE for short. It’s a little different from other functions because recursive CTE must start with WITH RECURSIVE. The subquery within the function has a SELECT <returning initial row set> followed by a UNION ALL or UNION[DISTINCT] and then a SELECT<return additional row sets>. Below is an example from MySQL.com.

WITH RECURSIVE cte (n) AS (
	SELECT 1
	UNION ALL
	SELECT n + 1 FROM cte WHERE n < 5)
	SELECT * FROM cte;


This code will give a single column of numbers 1 through 5 in the category n.

## How do I establish a function?
You can run a function as a query and have it saved on your MyWebSQL.

## I know functions can only return 1 value, but what about parameters?
There are many built-in functions in MySQL that take a limited amount of parameters. However, if you want to make your own function (User-Defined Functions, AKA UDFs), you can put in multiple parameters of different data types. You have to define what data type it is after you name it, though. For example, if you’re declaring a function that wants to find your age using your birth year and birth month, you’d write

CREATE FUNCTION calcAge (birthYear INT, birthMonth VARCHAR) RETURNS INT...


# Procedures
## Declaring a procedure syntax
CREATE PROCEDURE procedureName(PARAMETER_TYPE argumentName <datatype>)
BEGIN

procedureName doing its thing

END

## Calling a procedure syntax. (Refresh your table to see how it’s been altered.)
CALL procedure_name();

# IN, INOUT, OUT Parameters & What They Reveal About SQL

SQL can pass-by reference and value, depending on how you write it. Functions are always pass-by reference because they make a copy of the parameter, but you can make procedures pass-by value because they can change the parameter value in the table.

Parameters in SQL are categorized as IN, INOUT, and OUT. The default type is IN. Functions only use IN parameters while procedures can use all 3.

IN Parameters: This is passing by value. It’s calling an argument into the stored procedure/function. Even if you change the value of the parameter inside the procedure/function, the original value is unchanged in the table (the procedure uses a copy of the actual value).

OUT Parameters: This is passing by reference. These parameters can be changed in the procedure and used to update the value in the table.

INOUT Parameters: This is passing by reference. You call in the argument you want, alter it within the procedure, and return the updated value back in the table.

To declare what type of parameter you want to use in a procedure, type it as all-caps, replacing PARAMETER_TYPE
CREATE PROCEDURE procedureName(PARAMETER_TYPE argumentName <datatype>)

BEGIN
procedureName doing its thing
END

## Where’s Everything Stored? What About the Scope? Are There Side-Effects?

MySQL stores arguments, parameters, and local variables in a MEMORY storage engine (formerly, a HEAP). Since arguments, parameters, and local variables are temporary, the MEMORY storage engine creates special, temporary tables that store these components during execution. The table can grow to the size that the max heap table size system variable (a global variable) determines.

Local variables exist in the scope of the BEGIN and END block where it’s declared and executed. 

Since local variables only exist during runtime, they are not stored on a stack or heap. They exist temporarily in the MEMORY storage engine.

While there aren’t typical side-effects with using SQL, it’s best practice to use a procedure if you want to change a value in a table, instead of a function. Also, make sure that you label the function as DETERMINISTIC so that it always returns the same result for the same input values.

# References
- [https://mariadb.com/docs/server/reference/sql-statements/data-definition/create/create-function](url)
- [https://dev.mysql.com/doc/refman/8.4/en/with.html#common-table-expressions-recursive](url)
- [https://www.geeksforgeeks.org/mysql/mysql-creating-stored-function/](url)
- [https://www.w3tutorials.net/blog/mysql-procedure-vs-function-which-would-i-use-when/](url)
- [https://www.mysqltutorial.org/mysql-stored-procedure/stored-procedures-parameters-in-mysql/](url)
- [https://dev.mysql.com/doc/refman/9.7/en/memory-storage-engine.html](url)
- [https://dev.mysql.com/doc/refman/8.4/en/stored-program-variables.html](url)
