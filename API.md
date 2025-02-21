### API

The script supports both APIs:
- The Jamf Pro API

When the script is executed, it first determines which API is being used.

### 1 Jamf Pro API
When using the new API, the system first checks whether a force date has already been set. If no date has been set, this is done first. If the command has been sent via the new API, the plan is then checked to see whether it has been successfully sent to the client or whether it has failed because, for example, no Bootstrap token is stored in Jamf. Only when the plan has been successfully set is the user informed that an update is available.

### 2 Jamf Pro API - Permissions

To ensure the macOS system works successfully without user interaction and password entry, the API users need specific authorizations.

This script relies on the new Jamf Pro API Roles and Clients. For the creation of the API user and the necessary authorizations, refer to the current Jamf Pro documentation: [Jamf Pro Documentation](https://learn.jamf.com/bundle/jamf-pro-documentation-current/page/API_Roles_and_Clients.html)

The required authorizations can be found in the current documentation. Please compare these with: [Privileges and Deprecations](https://developer.jamf.com/jamf-pro/docs/privileges-and-deprecations)

To use the script, the following authorizations are required

* Read Computers
* Send Computer Remote Command to Download and Install OS X Update
* Read Managed Software Updates
* Create Managed Software Updates


The text that is displayed to the user is also distributed via the configuration profile. Examples of the texts can be found here: [link to the examples](https://github.com/avogel-mac/Update_macOS_DDM/blob/main/Examples_for_the_texts.txt).
