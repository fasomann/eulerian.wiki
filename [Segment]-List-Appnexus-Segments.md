
### URL

http://api2.tradelab.fr/an_advertisers/{appnexus_advertiser_id}/segments

### Description

List segments associated to an advertiser. 

Note the advertiser context is defined by its AppNexus' id instead of its Tradelab's id contrary to the majority of the existing endpoints.

### Method

GET

### Headers

`X-Access-Token` or `X-Service-Token`

### Parameters

 * `{appnexus_advertiser_id}` (in url) (`integer`)

    Identifier of Appnexus advertiser

 * psize (facultative, default 20) (`integer` in range 0-100)

    Pagination: the maximum number of results returned in the response.

 * pcursor (facultative, default 0) (`integer`)

    Pagination: the offset of the first result returned in the response.

### HTTP error codes

 * 403: The currently logged user cannot access the service.
 * 500: Error with database access or other internal issue.

### Example

```bash
curl -X GET 'http://api2.tradelab.fr/an_advertisers/306682/segments' \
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
        },
        "1639867": {
            "id": 1639867,
            "name": "Reta Client (achat effectué)",
            "description": "",
            "expire_minutes": 0,
            "isActive": true,
            "category": ""
        }
    },
    "pagination": {
        "size": 20,
        "cursor": 0,
        "prevCursor": null,
        "nextCursor": null,
        "total": 2
    }
}
```
