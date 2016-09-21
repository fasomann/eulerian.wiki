
### URL

http://api2.tradelab.fr/an_advertisers/{appnexus_advertiser_id}/segments/{segment_id}

### Description

View a segment associated to an advertiser. 

Note the advertiser context is defined by its AppNexus' id instead of its Tradelab's id contrary to the majority of the existing endpoints.

### Method

GET

### Headers

`X-Access-Token` or `X-Service-Token`

### Parameters

 * `{appnexus_advertiser_id}` (in url) (`integer`)

    Identifier of Appnexus advertiser

 * `{segment_id}` (in url) (`integer`)

    Identifier of Appnexus segment

### HTTP error codes

 * 403: The currently logged user cannot access the service.
 * 500: Error with database access or other internal issue.

### Example

```bash
curl -X GET 'http://api2.tradelab.fr/an_advertisers/306682/segments/1639866' \
    -H 'X-Service-Token: 0f3bf627a1c395cc97d1f6b37875537d'
```

```json
{
    "segments": {
        "1639866": {
            "id": 1639866,
            "name": "Reta ALL",
            "description": "",
            "expire_minutes": 0,
            "isActive": true,
            "category": ""
        }
    }
}
```
