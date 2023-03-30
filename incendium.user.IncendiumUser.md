# Description

Wrapper class for Ignition's [PyUser](https://files.inductiveautomation.com/sdk/javadoc/ignition81/8.1.26/com/inductiveautomation/ignition/common/user/PyUser.html) object.

## Constructor summary

### Incendium(user)

Args:

* user ([PyUser](https://files.inductiveautomation.com/sdk/javadoc/ignition81/8.1.26/com/inductiveautomation/ignition/common/user/PyUser.html)): Ignition's user object.

## Properties

* contact_info (list[[ContactInfo](https://files.inductiveautomation.com/sdk/javadoc/ignition81/8.1.26/com/inductiveautomation/ignition/common/user/ContactInfo.html)]): A sequence of ContactInfo objects.
* email (list[str]): User's email address(es).
* first_name (`str`): User's first name.
* full_name (`str`): User's full name.
* last_name (`str`): User's last name.
* locale (`str`): User's preferred language.
* roles (list[str]): A list of roles for this User.

## Methods

* get_emails
* get_user
* get_user_email_address
* get_user_first_name
* get_user_last_name
