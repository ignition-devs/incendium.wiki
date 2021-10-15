# Description

Get the `OUT[PUT]` parameters from the Stored Procedure.

## Syntax

**get_output_params(stored_procedure, output, database, transaction, params)**

Args:

* stored_procedure (str): The name of the stored procedure to execute.
* output (dict): A Dictionary containing all output parameters.
* database (str): The name of the database connection to execute against. If omitted or "", the project's default database connection will be used. Optional.
* transaction (str): A transaction identifier. If omitted, the call will be executed in its own transaction. Optional.
* params (dict): A Dictionary containing all parameters. Optional.

Returns:

* dict: Result's output_params.

## Recommendations

None.

## Code Examples

The [`incendium.db.check`](https://github.com/thecesrom/incendium/wiki/incendium.db.check) function is the best example of usage.

```python
import system.db
from incendium import db


def check(stored_procedure, params=None):
    """Execute a stored procedure that returns a flag (TRUE or FALSE).

    Args:
        stored_procedure (str): The name of the stored procedure
        params (dict): A Dictionary containing all parameters. Optional.

    Returns:
        bool: The flag.
    """
    output = {"flag": system.db.BIT}
    output_params = db.get_output_params(
        stored_procedure, output=output, params=params
    )

    return output_params["flag"]

```

Another option would be to retrieve a newly inserted identity.

```python
from incendium import db


def save(transaction_id=None):
    """Insert or Update data.

    Args:
        transaction_id (str): A transaction identifier.
    """
    # Initialize INPUT parameters.
    params = {
        "id": [system.db.INTEGER, 1],
        "name": [system.db.VARCHAR, "Name"],
        "created_date": [system.db.TIMESTAMP, system.date.now()],
        "created_t_stamp": [
            system.db.BIGINT,
            system.date.toMillis(system.date.now()),
        ],
    }
    # Stored procedure includes the following parameter:
    # @new_id INT OUTPUT
    # To set @new_id, run this statement:
    # SET @new_id = SCOPE_IDENTITY();
    output = {"new_id": system.db.INTEGER}

    output_params = db.get_output_params(
        "schema.stored_procedure",
        transaction=transaction_id,
        output=output,
        params=params,
    )

    return output_params["new_id"]

```
