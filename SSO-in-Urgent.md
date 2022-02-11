The Urgent application uses the industry standard – Security Assertion Markup Language (SAML)  to allow Single Sign On.
 
This process is detailed here - [https://developers.onelogin.com/saml](https://developers.onelogin.com/saml)
 
To access this, the developers of the third party identity provider would need to follow the process above and construct a SAML request that is sent to Urgent containing the following attributes -

| Attribute Name | Mandatory | Explanation                                                                                      |
|----------------|-----------|--------------------------------------------------------------------------------------------------|
| loginName      | Yes       | The unique identifier for the user in the external system (e.g. their username)                  |
| emailAddress   | No        | The email address to use when sending user-specific notifications                                |
| country        | Yes       | The Id used to identify the client in the Urgent application.  This would be provided by Urgent. |
| userId         | No        | UserId from the external system (if different from Urgent)                                       |
| userName       | Yes       | User's full name (e.g. John Smith)                                                               |
| siteList       | Yes       | The list of Site unique identifiers that the user should have access to                          |
| accessRight    | Yes       | The Urgent application security profile to assign to the user                                    |


The URLs to use when submitting the SAML request to the Urgent platform are –
 
* https://{INSTANCE}/Account/SingleSignOn/ROSI
* https://{INSTANCE}/Account/SingleSignOnAuthenticate/ROSI
* https://{INSTANCE}/Account/SingleSignOnLogout
 
The SAML module in the Urgent platform can also perform some additional functions when a user logs in, including –
* Create Users
* Update Users
* Update Site Mappings
* Update Roles
 
