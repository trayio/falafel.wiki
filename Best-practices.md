## All messages (folders) should be snake cased

Examples:

* "Send message" > `send_message`
* "Get a user" > `get_user`
* "Create/update lead" > `create_update_lead`

## Dynamic lookup (DDL) messages should end with `_ddl`

Examples:

* List Asana users > `list_asana_users_ddl`
* List Salesforce record types > `list_salesforce_record_types_ddl`


## All connectors should have a `help.md` file

This is used to generate the `help` property in `connectors.json`. It's parsed as markdown, and what shows in the top right above the connector operations dropdown & authentication.

The goal of this property is to guide the user to understand what the connector does, how it works, and how to get started using it. 

## All connector operations should have a `description`

That explains what the operation does.

## All connector operation properties should have a `description`

That explains what the property is & does.
