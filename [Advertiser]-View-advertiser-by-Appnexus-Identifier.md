

### URL

http://api2.tradelab.fr/an_advertisers/{appnexus_id}

### Description

Get the details of an advertiser by his appnexus id.

Note that "activeSince" key corresponds to the oldest start date of advertiser's insertion orders.

Also note that "logo_name" key value is null if the advertiser hasn't a logo.

### Method

GET

### Headers

X-Access-Token

### Query string parameters

 * rf = json_array | json_hash (default to json_array)

    Flavor for response formatting (rf = response format)

### HTTP error codes

 * 403: The currently logged user cannot access the advertiser data.
 * 404: The user/advertiser does not exist.
 * 500: Error with database access or other internal issue.

### Example 1

* **Execution**

```bash
curl -X GET -H "X-Access-Token: 19f1f4630470231899dde21aab3c527f" "http://api2.tradelab.fr/an_advertisers/314520?rf=json_array"
```

* **Response (rf = json_array)**

```json
{
    "advertiser": [
        {
            "id": "528",
            "name": "Hello Bank",
            "timezone": "Europe/Amsterdam",
            "currency":"EUR",
            "logo_name": "http://api2.tradelab.fr/resources/logos/hello_bank_logo.png",
            "appnexus_id": 314520,
            "dbm_id":433332,
            "country": "France",
            "activeSince": "2013-08-29 00:00:00"
        }
    ]
}
```

### Example 2

* **Execution**

```bash
curl -X GET -H "X-Access-Token: 4e83cd6b078bb0a642d71a98994e2c77" "http://api2.tradelab.fr/an_advertisers/314520?rf=json_hash"
```

* **Response (rf = json_hash)**

```json
{
    "advertisers":{
        "528":{
            "id": "528",
            "name": "Hello Bank",
            "timezone": "Europe/Amsterdam",
            "currency":"EUR",
            "logo_name": "http://api2.tradelab.fr/resources/logos/hello_bank_logo.png",
            "appnexus_id": 314520,
            "dbm_id":433332,
            "country": "France",
            "activeSince": "2013-08-29 00:00:00"
        }
    }
}
```

