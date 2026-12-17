# Selection, Loops, and Conditionals

## How to Write Basic Conditionals
In SQL, the official conditional statements for SQL are IF, ELSEIF, and ELSE. There are also WHERE clauses that are used for AND and OR statements for more complicated conditions. To contain each code block under each condition, if the code is longer than a line, (the logic continues past the first semicolon), SQL uses BEGIN and END to sandwich the code.The syntax for a simple 1-conditional statement is:

IF condition THEN statement_list
END IF

SQL doesn’t have an inherent && or || to represent “and” or “or” respectively, so you have to use a WHERE clause. These are used in a select, insert, update, or delete statement. The syntax for multiple conditional statements is

BEGIN
WHERE condition1
AND condition2
...
OR condition_n;
END


Here’s a more complex outline of a if/elseif/else code block:

IF condition1 THEN
   {...statements to execute when condition1 is TRUE...}

[ ELSEIF condition2 THEN
   {...statements to execute when condition1 is FALSE and condition2 is TRUE...} ]

[ ELSE
   {...statements to execute when both condition1 and condition2 are FALSE...} ]

## How to Set Boundaries with Conditions
With SQL, you don’t have to worry about nested if statements and the dangling else problem because SQL sets clear delimiters with CASE, BEGIN and END to be your boundaries for the IF, ELSEIF, and ELSE statements.

## Case Statements
SQL doesn’t use switch-case statements, but it does use similar CASE statements. For case statements, you have to have an END statement at the end of the code block to get out. You can’t break out of case statements before the program fully evaluates the conditions. There also has to be an ELSE clause or else the code will break because there is no place for the runner to go. Logically, it goes through line by line, so you don’t need to prompt the reader to “continue”.

## How to Use Booleans
In SQL, Boolean values aren’t a specific datatype. Instead, a TINYINT(1) datatype represents true, and 0 represents false. Many people name their Boolean columns as “BOOL” or “BOOLEAN” for clarity. Also, all “true”, “True”, and “TRUE” are valid.

## Does SQL Short-Circuit?
Since SQL is a declarative language, it does not guarantee that it uses short-circuit logic. Most SQL databases use short-circuit logic, but MySQL does not assure it, so don’t rely on the order of if statements for steady results. Below is an example of a list not short-circuiting (borrowed from https://medium.com/practical-coders-chronicles/your-sql-condition-is-wrong-it-will-short-circuit-no-it-wont-f2b04681f174) 

SELECT country_name, year
FROM americas
WHERE country_name NOT IN (‘Canada’, ‘United States’, ‘Mexico’)
	OR (country_name IN (‘Canada’) AND population_count > 35)
ORDER BY population_count

It doesn’t short circuit because the OR condition is combined with the IN and NOT IN clause. If it was AND or OR, it would’ve short circuited. However, with IN and NOT IN, MySQL has to evaluate the entire set to see if it exists.

## Resources
- [https://medium.com/practical-coders-chronicles/your-sql-condition-is-wrong-it-will-short-circuit-no-it-wont-f2b04681f174](url)
- [https://mariadb.com/docs/server/reference/sql-statements/programmatic-compound-statements](url)
- [https://www.mysqltutorial.org/mysql-basics/mysql-boolean/](url)
- [https://mariadb.com/docs/server/reference/sql-statements/programmatic-compound-statements/case-statement](url)
- [https://www.techonthenet.com/mariadb/and_or.php](url)
- [https://mariadb.com/docs/server/reference/sql-statements/programmatic-compound-statements/if](url)
