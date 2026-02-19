# Install standard gateway
[Install standard gateway](https://go.microsoft.com/fwlink/?LinkId=2116849&clcid=0x409)  
use username@domain.com
name it: DataGatewayName  
recovery key:  
9 numerical charackers

Default the gateway is run by this service account:  
**NT SERVICE\PBIEgwService**


# Create Local User  
## Step 1: 
Create a new local user account  
You can do this through Settings or Computer Management.  
Using Settings:  
Go to Start > Settings > Accounts > Family & other users.  
Under "Other users," click Add someone else to this PC.  
In the Microsoft account window, click I don't have this person's sign-in information.  
On the next screen, click Add a user without a Microsoft account.  


Enter a username and a password, then click Next.  
Using Computer Management:  
Right-click the Start button and select Computer Management.  
Navigate to System Tools > Local Users and Groups > Users.  
Right-click in the right-hand pane and select New User.  
Fill in the user details, set a password, and deselect "User must change password at next logon".  
Click Create, then Close.   
## Step 2: 
Grant the "Log on as a service" right  
Search for and open Local Security Policy.  
In the left pane, go to Local Policies > User Rights Assignment.  
In the right pane, double-click Log on as a service.  
Click Add User or Group.  
In the dialog box, type the name of the user account you just created, click Check Names, and then click OK.  
Click OK in the "Log on as a service Properties" window to save the changes.  

## Add user to Admin Group
<img width="395" height="450" alt="AddLocalUserToAdminGroup2" src="https://github.com/user-attachments/assets/cf51e3bf-9d81-4861-a366-a26903aa74cf" />


# Create Folder and Share it
Share this folder C:\GatewayFolder  
And give the user GatewayService read and write access to the folder  
\\\\LENOVO\GatewayFolder  
<img width="355" height="484" alt="ShareFolderSecurity2" src="https://github.com/user-attachments/assets/d6693c50-aa5b-46b1-a0c0-cc8cf08e061a" />


# Power Platform Create Connection
Now you can Create connection in the Power Platform,  
use the File System connector and the gateway DataGatewayName  
LENOVO\GatewayService  
password  
<img width="1018" height="828" alt="GatewayFileSystemConnector" src="https://github.com/user-attachments/assets/a6814460-719a-42b7-80ad-3abd67bc0a82" />


# Add Rest API to you Local IIS
<img width="1219" height="683" alt="IISRestAPI2" src="https://github.com/user-attachments/assets/50359a1c-d635-46f2-b552-9146f43a8326" />

In Power Platform create new Custom connector   
<img width="681" height="707" alt="CustomConnector1" src="https://github.com/user-attachments/assets/43a6244d-34af-43dd-8760-20791e1b1c4b" />

No Authentication in this Rest API  
In Definition +New Action give it Summary, Description and Operation ID.    
<img width="1007" height="1200" alt="CustomConnector2" src="https://github.com/user-attachments/assets/16e0c0b5-83ef-4a6f-80a5-88f2cc80127c" />

In the Request click +Import from sample, paste the url choose the Verb like GET and add headers if needed.   
<img width="446" height="455" alt="CustomConnector4" src="https://github.com/user-attachments/assets/2d9990a7-203c-4003-bfab-df6c5af35737" />

Not using any code  


<img width="993" height="1179" alt="CustomConnector3" src="https://github.com/user-attachments/assets/3c293dbc-fa97-4690-a310-2ce6e80fea7d" /> 

When you save the CustomConnector it creates the connection.  
Some times there is an error When saving, you can switch to Swagger editor and fix it by adding forward slash in the line that has the error.   
<img width="1200" height="660" alt="CustomConnector5" src="https://github.com/user-attachments/assets/5997cbf0-71eb-4d9c-af7b-b99a576959de" />


# Other notes:
## not used:   


AzureAD\UserName  
.\GatewayService


## Links
https://learn.microsoft.com/en-us/data-integration/gateway/service-gateway-install  
https://www.youtube.com/watch?v=dz4bM_NzQQg