-- get count of records for all tables in the application under test database.

    EXEC [DBToolShed].[dbo].[get_table_counts]
	'Adv%' , -- application database name. % wild card accepted
	'',	 -- reason for the count. free text. example: 'before'
	'Y',	 -- set to Y if you want to delete the previous history of counts for this application
	'%',	 -- filter displayed results. if needed, add table name keywords to limit results, like %water%
	'Y'	 -- query only, if Y then don't add more counts, just return existing previously gathered counts.
