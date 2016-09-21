
### URL

http://api2.tradelab.fr/an_advertisers/{appnexus_advertiser_id}/segments

### Description

Create a segment associated to an advertiser. 

Note the advertiser context is defined by its AppNexus' id instead of its Tradelab's id contrary to the majority of the existing endpoints.

### Note

Due to limitations with the AppNexus API rate, it is required not to request the creation of more than 1 segment at a time and to handle errors if a segment cannot be created at request time.

### Method

POST

### Headers

`X-Access-Token` or `X-Service-Token`

### Parameters

 * `{appnexus_advertiser_id}` (in url) (`integer`)

    Identifier of Appnexus advertiser

 * `short_name` (mandatory) (`string`, encoding `UTF-8`, max-length 255 bytes)

    The name of the segment

 * `code` (facultative, default NULL) (`string`, encoding `UTF-8`, max-length 50 bytes)

    The code associated to the segment

 * `description` (facultative, default "") (`string`, encoding `UTF-8`, max-length 255 bytes)

    The description of the segment

### HTTP error codes

 * 403: The currently logged user cannot access the service.
 * 409: Conflict with an existing segment.
 * 500: Error with database access or other internal issue. In particular it can fail if the segment cannot be created synchronously at the current time.

### Example


```bash
curl -X POST 'http://api2.tradelab.fr/an_advertisers/306682/segments' \
    -H 'X-Service-Token: 0f3bf627a1c395cc97d1f6b37875537d' \
    -d short_name=testsegment
```


```json
{
    "segments": {
        "4620635": {
            "id": 4620635,
            "code": "",
            "state": "active",
            "short_name": "testsegment",
            "description": "",
            "member_id": 1229,
            "category": "",
            "price": 0,
            "expire_minutes": 0,
            "enable_rm_piggyback": "1",
            "max_usersync_pixels": 0,
            "advertiser_id": 45199,
            "last_modified": "2016-02-05 14:47:26",
            "provider": "",
            "parent_segment_id": 0,
            "piggyback_pixels": "",
            "querystring_mapping": "",
            "querystring_mapping_key_value": ""
        }
    }
}
```
