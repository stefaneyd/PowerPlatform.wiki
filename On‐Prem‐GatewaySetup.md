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
![alt AdminGroup](file:Images/AddLocalUserToAdminGroup.png)


# Create Folder and Share it
Share this folder C:\GatewayFolder  
And give the user GatewayService read and write access to the folder  
\\\\LENOVO\GatewayFolder  
![alt FolderSecurity](file:Images/ShareFolderSecurity.png)

# Power Platform Create Connection
Now you can Create connection in the Power Platform,  
use the File System connector and the gateway DataGatewayName  
LENOVO\GatewayService  
password  
![alt ConnectionRef](file:Images/GatewayFileSystemConnector.png){ width=600px }

# Add Rest API to you Local IIS
![alt IISRestAPI](file:Images/IISRestAPI.png){ width=800px }  
In Power Platform create new Custom connector  
![alt IISRestAPI](file:Images/CustomConnector1.png){ width=800px }  
No Authentication in this Rest API  
In Definition +New Action give it Summary, Description and Operation ID.  
![alt IISRestAPI](file:Images/CustomConnector2.png){ width=800px }  
In the Request click +Import from sample, paste the url choose the Verb like GET and add headers if needed.  
![alt IISRestAPI](file:Images/CustomConnector4.png)  
Not using any code  

![alt IISRestAPI](file:Images/CustomConnector3.png){ width=800px }  
When you save the CustomConnector it creates the connection.  
Some times there is an error When saving, you can switch to Swagger editor and fix it by adding forward slash in the line that has the error.  
![alt IISRestAPI](file:Images/CustomConnector5.png){ width=800px } 

# Other notes:
## not used:   
AzureAD\UserName  
.\GatewayService


## Links
https://learn.microsoft.com/en-us/data-integration/gateway/service-gateway-install  
https://www.youtube.com/watch?v=dz4bM_NzQQg