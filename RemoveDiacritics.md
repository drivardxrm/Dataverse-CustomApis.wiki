# RemoveDiacritics (driv_RemoveDiacritics)

This API is used to remove diacritics (accents) on a given string. (Ex. Héllö => Hello)
Can be very useful for string comparison or sorting.
 

## Parameters
**Input Parameters**
| **Parameter**         | **Type**   |**Description**                                                                                  | **Required**     |
|-------------------|------   |----------------------------------------------------------------------------------------|----------   |
| **InputString**               |String|String to process                                            |    X         |



**Output Properties**
|**Property**         | **Type** | **Description**                                                                                  | 
|-------------------|-----|-----------------------------------------------------------------------------------------|
| **OutputString**            |  String|  Processed string                                          |


## Usage

### WebApi:
**Request**
`https://{{baseurl}}/api/data/v9.1/driv_RemoveDiacritics`
```
{
    "InputString": "Héllô"
}
```

**Response**
```
{
    "@odata.context": "https://{{baseurl}}/api/data/v9.1/$metadata#Microsoft.Dynamics.CRM.driv_RemoveDiacritics",
    "OutputString": "Hello"
}
```

### Power Automate:

