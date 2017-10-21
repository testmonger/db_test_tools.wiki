Welcome to the db_test_tools wiki!
This project presents concepts and working examples of useful SQL for database analysis and verification. The examples were created using Microsoft SQL Server 2016.

* Easy to use tools for application database analysis, verification and comparison.
* Hide the complexity from the user and maintain the tools in a common place.
* Keep a history of analyses in a common location.

Some example use cases are listed here: 
Use Cases:
1. Get a count of the records in all the tables in the database under test.
   - Get the counts
   - Perform an action in the application like run a nightly batch job to delete old data 
   - Get the counts again
   - Display the counts before and after

2. Search for entities by keyword.
   - Business requires a new field on the invoice called Emergency Contact
   - Search the metadata for the application under test by keywords to see related entities
   - Display any table or column which matches the search term

3. Verify that the metadata for an application update matches a new install.
   - Create a new application database install.
   - Perform an update from the previous release on an existing application database.
   - Display any differences in metadata between the two databases.

Access to these tools could be provided in many way ways, but this article uses a simple approach which assumes the user has access to a database query client like SQL Server Management Studio. The user then opens a new query window and pastes the query from a wiki page. Alternatively, the queries could be stored in sql files which the user could open and run. The user must also be granted read and execute permissions to the central DB Tool Shed database. Here is an example of the query [get table counts](https://github.com/testmonger/db_test_tools/wiki/exec_get_table_counts)


The table below lists the current collection of tools in the DB Tool Shed.
<!-- execute gethelp and paste the query output below -->

<h2>The SQL Tool Shed - A Common Place to Get Tools for the Job</h2></p>
<table style="width:80%" cellpadding="2" cellspacing="2" border="1"><tr><th>Tool Name</th><th>Purpose</th><th>Link</th><th>Type</th><th>Made On</th><th>Made By</th></tr> <tr><td>update_tool_shed</td><td>display all the tools in the tool shed, as html</td><td><a href="">update_tool_shed</a></td><td>stored procedure</td><td>Aug 27 2017</td><td>dbo</td><td></td></tr><tr><td>gethelp</td><td>display all the tools in the tool shed, as html</td><td><a href="">gethelp</a></td><td>stored procedure</td><td>Aug 27 2017</td><td>dbo</td><td></td></tr><tr><td>sp_drop_table</td><td>display all the tools in the tool shed, as html</td><td><a href="">sp_drop_table</a></td><td>stored procedure</td><td>Aug 27 2017</td><td>dbo</td><td></td></tr><tr><td>get_table_counts</td><td>display all the tools in the tool shed, as html</td><td><a href="">get_table_counts</a></td><td>stored procedure</td><td>Aug 27 2017</td><td>dbo</td><td></td></tr><tr><td>TableCountHistory</td><td>display all the tools in the tool shed, as html</td><td><a href="">TableCountHistory</a></td><td>table</td><td>Aug 27 2017</td><td>dbo</td><td></td></tr><tr><td>ToolShed</td><td>display all the tools in the tool shed, as html</td><td><a href="">ToolShed</a></td><td>table</td><td>Aug 27 2017</td><td>dbo</td><td></td></tr><tr><td>strip_brackets</td><td>display all the tools in the tool shed, as html</td><td><a href="">strip_brackets</a></td><td>function</td><td>Aug 27 2017</td><td>dbo</td><td></td></tr></table>
