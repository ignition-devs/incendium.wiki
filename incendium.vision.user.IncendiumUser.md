# Class IncendiumUser

- [object]
  - incendium.vision.user.IncendiumUser

## Description

Wrapper class for Ignition's [PyUser] object.

## Constructor summary

### IncendiumUser(user)

Args:

- user ([PyUser]): Ignition's user object.

## Properties

- contact_info (`list`[[ContactInfo]]): A sequence of ContactInfo objects.
- email (`list`[`str`]): User's email address(es).
- first_name (`str`): User's first name.
- full_name (`str`): User's full name.
- last_name (`str`): User's last name.
- locale (`str`): User's preferred language.
- roles (`list`[`str`]): A list of roles for this User.
- username (`str`): User's username.

## Methods

- get_emails
- get_user
- get_user_email_address
- get_user_first_name
- get_user_last_name

[ContactInfo]: https://files.inductiveautomation.com/sdk/javadoc/ignition81/8.1.48/com/inductiveautomation/ignition/common/user/ContactInfo.html
[object]: https://docs.python.org/2/reference/datamodel.html#index-0
[PyUser]: https://files.inductiveautomation.com/sdk/javadoc/ignition81/8.1.48/com/inductiveautomation/ignition/common/user/PyUser.html
