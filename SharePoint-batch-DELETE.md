
<img width="774" height="1146" alt="Isavia_SharePointDeleteBatch(2)" src="https://github.com/user-attachments/assets/fe368ccf-c966-41aa-9200-079a810626f1" />  
   
  
<img width="701" height="437" alt="Isavia_SharePointDeleteBatch4" src="https://github.com/user-attachments/assets/d77626ae-5eb8-41a0-829d-d471f1609597" />

  
{  
  "siteAddress": "https://tenantname.sharepoint.com/sites/sitename",  
  "listName": "ListName"  
}  
  
  
Template:
{
    "inputs": "--changeset_@{actions('settings')?['trackedProperties']['changeSetGUID']}\nContent-Type: application/http\nContent-Transfer-Encoding: binary\n\nDELETE @{outputs('settings')['siteAddress']}/_api/web/lists/getByTitle('@{outputs('settings')?['listName']}')/items(|ID|) HTTP/1.1\nContent-Type: application/json;odata=verbose\nAccept: application/json;odata=verbose\nIF-MATCH: *\n",
    "metadata": {
        "operationMetadataId": "72fdfdba-6ab2-4886-b5e1-27e0cc649391"
    }
}
  
  
  
--changeset_@{actions('settings')?['trackedProperties']['changeSetGUID']}  
Content-Type: application/http  
Content-Transfer-Encoding: binary  
  
DELETE @{outputs('settings')['siteAddress']}/_api/web/lists/getByTitle('@{outputs('settings')?['listName']}')/items(|ID|) HTTP/1.1  
Content-Type: application/json;odata=verbose  
Accept: application/json;odata=verbose  
IF-MATCH: *  
  

<img width="692" height="640" alt="Isavia_SharePointDeleteBatch2" src="https://github.com/user-attachments/assets/d6f7d431-d8f1-42d1-858c-0dbad266735e" />
  
  
length(body('Get_items')['value'])  
  
 
<img width="729" height="1085" alt="Isavia_SharePointDeleteBatch3" src="https://github.com/user-attachments/assets/e37a8c51-634f-426d-9950-1946eea91b67" />
  
  
Select:
{
    "inputs": {
        "from": "@outputs('Get_items')?['body/value']",
        "select": "@replace(outputs('Template'), '|ID|', string(item()['Id']))"
    },
    "metadata": {
        "operationMetadataId": "GUID"
    }
}
    
  
BatchDelete:
{
    "inputs": "@join(body('Select'), decodeUriComponent('%0A'))",
    "metadata": {
        "operationMetadataId": "GUID"
    }
}
  
  ============================================  
Send_an_HTTP_request_to_SharePoint:
{
    "inputs": {
        "host": {
            "connectionName": "shared_sharepointonline",
            "operationId": "HttpRequest",
            "apiId": "/providers/Microsoft.PowerApps/apis/shared_sharepointonline"
        },
        "parameters": {
            "dataset": "@outputs('settings')?['siteAddress']",
            "parameters/method": "POST",
            "parameters/uri": "/_api/$batch",
            "parameters/headers": {
                "X-RequestDigest": "digest",
                "Content-Type": "multipart/mixed; boundary=batch_@{actions('settings')?['trackedProperties']['batchGUID']}"
            },
            "parameters/body": "--batch_@{actions('settings')?['trackedProperties']['batchGUID']}\nContent-Type: multipart/mixed; boundary=changeset_@{actions('settings')?['trackedProperties']['changeSetGUID']}\nContent-Length: @{variables('ItemCount')}\nContent-Transfer-Encoding: binary\n\n@{outputs('BatchDelete')}\n\n--changeset_@{actions('settings')?['trackedProperties']['changeSetGUID']}--\n--batch_@{actions('settings')?['trackedProperties']['batchGUID']}--"
        },
        "authentication": {
            "type": "Raw",
            "value": "@json(decodeBase64(triggerOutputs().headers['X-MS-APIM-Tokens']))['$ConnectionKey']"
        }
    },
    "metadata": {
        "operationMetadataId": "403b1052-3b0f-4c54-9e3a-9d9732eeceba"
    }
} 
  
  
  base64ToString(body('Send_an_HTTP_request_to_SharePoint')['$content'])
  
  
  
  
  Links:  
  https://tachytelic.net/2021/06/power-automate-delete-sharepoint-items/  
  https://www.codesharepoint.com/sharepoint-tutorial/batch-crud-operation-using-sharepoint-rest-api  
  
  