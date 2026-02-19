# Power Automate Related rows

<img width="299" height="179" alt="PowerAutomateRelatedRows1" src="https://github.com/user-attachments/assets/fa78e50c-cb96-4d5c-86c5-ff9550d62762" />

### Trigger:
Change type: Added  
Table name: Contacts  
Scope: Organization  
Filter rows: st2_admin eq true  
  
![alt Trigger](file://Images/PowerAutomateRelatedRows2.png)  
  
### HTTP - Check if User Guest Exists
Method: GET   
URI: https://graph.microsoft.com/v1.0/users?$filter=mail eq '@{triggerOutputs()?['body/emailaddress1']}'&$select=id  
Headers:  
-	Content-type: application/json  

Authentication: Active Directory OAuth  
Tenant: 917bb986-2f2c-42c2-863e-7ccab03cc630  
Audience: https://graph.microsoft.com  
Client ID: @{parameters('ClientID (st2_ClientID)')}  
Credential Type: Secret  
Secret: @{parameters('Secret (st2_Secret)')}  
  
Check entity json:  
https://orgb6f8f23d.crm4.dynamics.com/api/data/v9.2/EntityDefinitions?$filter=LogicalName eq 'mspp_webrole'  
https://orgb6f8f23d.crm4.dynamics.com/api/data/v9.2/EntityDefinitions?$filter=LogicalName eq 'powerpagecomponent_mspp_webrole_contact'  

Get Row by ID json object for Account, you can get the API URL
"@odata.context": "https://orgb6f8f23d.crm4.dynamics.com/api/data/v9.1/$metadata#accounts/$entity",
  
Account:  
outputs('Get_a_row_by_ID')?['body/st2_accounttype@OData.Community.Display.V1.FormattedValue']  
for the account type Ráðgjaf or Verktaki  

![alt Trigger](file://Images/PowerAutomateRelatedRows3.png)  
  
### Web Roles
Filter rows: mspp_name eq 'Tengilliður ráðgjafa'  
or mspp_name eq 'Tengilliður verktaka'  
  
### WebRoleID:  
first(outputs('List_rows')?['body/value'])?['mspp_webroleid']  
  
![alt Trigger](file://Images/PowerAutomateRelatedRows4.png)
  
### Relate rows  
Table name: Contacts  
Row ID: Contact  
Relationship: Contact - powerpagescomponent_mspp_webrole_contact  
Relate with: https://orgb6f8f23d.crm4.dynamics.com/api/data/v9.1/mspp_webroles(@{variables('WebRole')})  
  
https://orgb6f8f23d.crm4.dynamics.com/api/data/v9.1/mspp_webroles(GUID)  
  
API can be v9.1 or 9.2


![alt Trigger](file://Images/PowerAutomateRelatedRows5.png)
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
Tenant: 917bb986-2f2c-42c2-863e-7ccab03cc630  
Audience: https://graph.microsoft.com  
Client ID: @{parameters('ClientID (st2_ClientID)')}  
Credential Type: Secret  
Secret: @{parameters('Secret (st2_Secret)')} 


### Other
https://login.microsoftonline.com/common/oauth2/authorize?resource=orgb6f8f23d.crm4.dynamics.com  
https://orgb6f8f23d.crm4.dynamics.com/main.aspx?settingsonly=true#208777931  
https://orgb6f8f23d.crm4.dynamics.com/api/data/v9.2/EntityDefinitions?$filter=LogicalName eq 'powerpagecomponent_mspp_webrole_contact'  
GET /api/data/v9.2/powerpagecomponent_mspp_webroles?$filter=mspp_name eq 'Authenticated Users'  
https://orgb6f8f23d.crm4.dynamics.com/api/data/v9.2/EntityDefinitions?$filter=LogicalName eq 'powerpagecomponent_mspp_webrole'  

https://veitur-dev-radgjafamat.powerappsportals.com  

powerpagecomponent_mspp_webrole_contact  
powerpagecomponentid eq '55cd95eb-e7d9-f011-8544-000d3a44bfb0'  

https://learn.microsoft.com/en-us/power-automate/dataverse/relate-unrelate-rows