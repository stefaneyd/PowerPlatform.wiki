# Power Automate Related rows

<img width="299" height="179" alt="PowerAutomateRelatedRows1" src="https://github.com/user-attachments/assets/fa78e50c-cb96-4d5c-86c5-ff9550d62762" />

### Trigger:
Change type: Added  
Table name: Contacts  
Scope: Organization  
Filter rows: st2_admin eq true  
    
<img width="601" height="636" alt="PowerAutomateRelatedRows2(2)" src="https://github.com/user-attachments/assets/73873ee2-ab57-41ff-8fb6-36b3f7b36a49" />

  
### HTTP - Check if User Guest Exists
Method: GET   
URI: https://graph.microsoft.com/v1.0/users?$filter=mail eq '@{triggerOutputs()?['body/emailaddress1']}'&$select=id  
Headers:  
-	Content-type: application/json  

Authentication: Active Directory OAuth  
Tenant: GUID 
Audience: https://graph.microsoft.com  
Client ID: @{parameters('ClientID (st2_ClientID)')}  
Credential Type: Secret  
Secret: @{parameters('Secret (st2_Secret)')}  
  
Check entity json:  
https://orgID.crm4.dynamics.com/api/data/v9.2/EntityDefinitions?$filter=LogicalName eq 'mspp_webrole'  
https://orgID.crm4.dynamics.com/api/data/v9.2/EntityDefinitions?$filter=LogicalName eq 'powerpagecomponent_mspp_webrole_contact'  

Get Row by ID json object for Account, you can get the API URL
"@odata.context": "https://orgID.crm4.dynamics.com/api/data/v9.1/$metadata#accounts/$entity",
  
Account:  
outputs('Get_a_row_by_ID')?['body/st2_accounttype@OData.Community.Display.V1.FormattedValue']  
for the account type Ráðgjaf or Verktaki  
  
<img width="319" height="233" alt="PowerAutomateRelatedRows3" src="https://github.com/user-attachments/assets/b27c3082-2f4e-4fe5-8ce8-5cb6f7b4f0ad" />  

  
### Web Roles
Filter rows: mspp_name eq 'Tengilliður ráðgjafa'  
or mspp_name eq 'Tengilliður verktaka'  
  
### WebRoleID:  
first(outputs('List_rows')?['body/value'])?['mspp_webroleid']  
  
<img width="304" height="122" alt="PowerAutomateRelatedRows4" src="https://github.com/user-attachments/assets/399b6907-76f1-428b-89cc-6b053708f5ba" />  

  
### Relate rows  
Table name: Contacts  
Row ID: Contact  
Relationship: Contact - powerpagescomponent_mspp_webrole_contact  
Relate with: https://orgID.crm4.dynamics.com/api/data/v9.1/mspp_webroles(@{variables('WebRole')})  
  
https://orgID.crm4.dynamics.com/api/data/v9.1/mspp_webroles(GUID)  
  
API can be v9.1 or 9.2


<img width="601" height="739" alt="PowerAutomateRelatedRows5(2)" src="https://github.com/user-attachments/assets/f20ae0d9-f799-4a2b-9827-6f4aef8be38f" />

  
### HTTP - Add Guest User
Method: POST  
URI: https://graph.microsoft.com/v1.0/invitations  
Headers:  
- Content-type: application/json  

Body:  
{  
  "invitedUserDisplayName": @{triggerOutputs()?['body/fullname']},  
  "invitedUserEmailAddress": @{triggerOutputs()?['body/emailaddress1']},  
  "sendInvitationMessage": true,  
  "inviteRedirectUrl": "@{parameters('PP URL (st2_PPURL)')}"  
}  

Authentication: Active Directory OAuth  
Tenant: GUID 
Audience: https://graph.microsoft.com  
Client ID: @{parameters('ClientID (st2_ClientID)')}  
Credential Type: Secret  
Secret: @{parameters('Secret (st2_Secret)')} 


### Other
https://login.microsoftonline.com/common/oauth2/authorize?resource=orgID.crm4.dynamics.com  
https://orID.crm4.dynamics.com/main.aspx?settingsonly=true#208777931  
https://orgID.crm4.dynamics.com/api/data/v9.2/EntityDefinitions?$filter=LogicalName eq 'powerpagecomponent_mspp_webrole_contact'  
GET /api/data/v9.2/powerpagecomponent_mspp_webroles?$filter=mspp_name eq 'Authenticated Users'  
https://orgID.crm4.dynamics.com/api/data/v9.2/EntityDefinitions?$filter=LogicalName eq 'powerpagecomponent_mspp_webrole'  


powerpagecomponent_mspp_webrole_contact  
powerpagecomponentid eq 'GUID'  

https://learn.microsoft.com/en-us/power-automate/dataverse/relate-unrelate-rows