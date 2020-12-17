# GetUserTimezone (driv_GetUserTimezone)

This API is Bound to the SystemUser Table and will provide easy access to the TimeZone code and TimeZone Standard name of a given user.
This is especially useful in PowerAutomate Flows for date conversion from UTC.

##Parameters
**Bound Table**
SystemUser

**Input Parameters**
*--none--*

**Output Properties**
|**Property**         | **Type** | **Description**                                                                                  | 
|-------------------|-----|-----------------------------------------------------------------------------------------|
| **TimezoneCode**            |  Integer   |  Timezone code                                           |
| **TimezoneName**            |  String   |  Timezone Standard Name (Use this value in Power Automate date conversion                                           |

## Usage

### WebApi:

**Request**
`https://{{baseurl}}/api/data/v9.1/systemusers(00000000-0000-0000-0000-000000000000)/Microsoft.Dynamics.CRM.driv_GetUserTimezone`

**Response**
```
{
    "@odata.context": "https://{{baseurl}}/api/data/v9.1/$metadata#Microsoft.Dynamics.CRM.driv_GetUserTimezoneResponse",
    "TimezoneCode": 35,
    "TimezoneName": "Eastern Standard Time"
}
```

### Power Automate:

![bound-action-trigger](https://github.com/drivardxrm/Dataverse-CustomApis/blob/main/images/bound_action.png)

![GetUserTimezone-Flow-Request](https://github.com/drivardxrm/Dataverse-CustomApis/blob/main/images/GetUserTimezone.png)

![GetUserTimezone-Flow-Response](https://github.com/drivardxrm/Dataverse-CustomApis/blob/main/images/GetUserTimezone_result.png)