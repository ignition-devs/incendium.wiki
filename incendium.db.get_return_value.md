# Description
Gets the Return Value from the Stored Procedure.

## Syntax
**get_return_value(stored_procedure, return_type_code, database, params, transaction)**

Args:
* stored_procedure (str): The name of the stored procedure to execute.
* return_type_code (int): The Type Code of the Return Value.
* database (str): The name of the database connection to execute against. If omitted or "", the project's default database connection will be used. Optional.
* params (dict): A Dictionary containing all parameters. Optional.
* transaction (str): A transaction identifier. If omitted, the call will be executed in its own transaction. Optional.

Returns:
* int: The return value.

## Recommendations
For Microsoft SQL Server, the return type is `INT`. See: [Return Types](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/return-transact-sql?view=sql-server-2017#return-types), and [Returning status codes](https://docs.microsoft.com/en-us/sql/t-sql/language-elements/return-transact-sql?view=sql-server-2017#b-returning-status-codes).

## Code Examples
```python
# Imports.
from java.lang import Exception as JException
from incendium import db

# Stored procedure:
# USE AdventureWorks2012;
# GO
# CREATE PROCEDURE dbo.checkstate @param varchar(11)
# AS
# IF (SELECT StateProvince FROM Person.vAdditionalContactInfo WHERE ContactID = @param) = 'WA'
#     RETURN 1  
# ELSE
#    RETURN 2;  
# GO  
def check_state():
    try:
        # Initialize INPUT parameters.
        params = {
            'param': [system.db.VARCHAR, 'WA']
        }
        return db.get_return_value('dbo.checkstate',
                                   return_type_code=system.db.INTEGER,
                                   params=params)
    except JException as e: # system.db functions throw java.lang.Exception
        # TODO: Handle exception.
        print `e`
```