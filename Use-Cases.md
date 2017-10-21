Use Cases for the DB Tool Shed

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