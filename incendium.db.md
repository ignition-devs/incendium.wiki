# Description

Stored procedure helpers for Ignition databases.

This module wraps the `system.db` stored procedure functions behind a
small, uniform API for checking flags, running non-query statements,
fetching result sets, OUTPUT parameters, and return values. It also
provides the `InParam` and `OutParam` parameter descriptors, the
`DisposableConnection` context manager for enabling and disabling a
connection, and the `TransactionManager` for wrapping work in a database
transaction.

For running queries and prepared statements, refer to Ignition's
`system.db.run*` functions. [Click here for details].

## Classes

- [DisposableConnection](incendium.db.DisposableConnection)
- [InParam](incendium.db.InParam)
- [OutParam](incendium.db.OutParam)
- [TransactionManager](incendium.db.TransactionManager)

## Functions

- [check](incendium.db.check)
- [execute_non_query](incendium.db.execute_non_query)
- [get_data](incendium.db.get_data)
- [get_output_params](incendium.db.get_output_params)
- [get_return_value](incendium.db.get_return_value)
- [o_execute_non_query](incendium.db.o_execute_non_query)
- [o_get_data](incendium.db.o_get_data)

[Click here for details]: https://docs.inductiveautomation.com/docs/8.3/appendix/scripting-functions/system-db
