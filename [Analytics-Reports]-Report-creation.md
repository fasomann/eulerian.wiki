

### URL

http://api2.tradelab.fr/reports

### Method

POST
  
### Headers

X-Access-Token
  
### Parameters required

**report**
* appnexus_analytics_display

**advId**
* advertiser id

**dateRange**
* lifetime
* yesterday
* last_2_days
* last_7_days
* last_30_days
* current_month
* last_month
* custom

**interval**
* cumulative
* days
* hours

**metrics**
* imps
* imps_viewed
* clicks
* post_view_convs
* post_click_convs
* total_convs
* ctr
* post_view_convs_rate
* post_click_convs_rate
* convs_rate
* spend
* media_cost
* post_view_revenue
* post_click_revenue


* ecpm
* ecpc
* ecpa
* ecpa_pv
* ecpa_pc
* ecpmv
* view_measured_imps
* view_rate
* view_measurement_rate

### Parameters optional

**isReport** (not empty when it is a report asked manually by the user)
* type: _boolean_
* default: _false_

**dateRangeStartsOn** (required when custom date range)
* type: _date (format Y-m-d)_

**dateRangeEndsOn** (required when custom date range)
* type: _date (format Y-m-d)_




**dimensions** (required when cumulative interval)
* insertion_order (only working if advertiser insertion_order_id column is migrated)
* line_item
* campaign
* size
* creative_name
* creative_type
* seller_member_name
* inventory_source_name
* insertion_order_name
* publisher_name
* geo_country_name
* age_bucket
* gender
* is_remarketing

**filterBy** (filter by dimension and metric values)
* Type index contains the type of filter: [dimension, metric]
* Name index contains the name of the dimension or the metric  
For dimension: [insertion_order, line_item, campaign, size, creative_name, creative_type, seller_member_name, inventory_source_name, insertion_order_name, publisher_name, geo_country_name, age_bucket, gender, is_remarketing]  
For metric: [imps, clicks, post_view_convs, post_click_convs, total_convs, ctr, post_view_convs_rate, post_click_convs_rate, convs_rate, spend, media_cost, post_view_revenue, post_click_revenue, total_revenue, ecpm, ecpc, ecpa, ecpa_pv, ecpa_pc]
* Operator index contains the operator used to compare metrics values: [=, !=, <>, <, <=, >, >=]
* Value index contains the value to compare with (string for dimension and numerical for metric)

**pixels**
* list of pixel IDs

### Example (with default parameters)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [isReport] => 1
    [dateRange] => last_30_days
    [interval] => days
    [metrics] => Array
        (
            [0] => imps
            [1] => clicks
            [2] => total_convs
            [3] => ctr
            [4] => spend
            [5] => ecpm
            [6] => ecpc
            [7] => ecpa
        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: e0685f0ab037cc41ef0f2f12c63ead5c" -d '{"advId":1234,"report":"appnexus_analytics_display","isReport":true,"dateRange":"last_30_days","interval":"days","metrics":["imps","clicks","total_convs","ctr","spend","ecpm","ecpc","ecpa"]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "8f1ffb8ebe0fcc138a7a6385817ff6c4",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BAnalytics-Reports%5D-Report-viewing#example-with-default-parameters)**

### Example (with Custom date range)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [isReport] => 1
    [dateRange] => custom
    [interval] => days
    [metrics] => Array
        (
            [0] => imps
            [1] => clicks
            [2] => total_convs
            [3] => ctr
            [4] => spend
            [5] => ecpm
            [6] => ecpc
            [7] => ecpa
        )

    [dateRangeStartsOn] => 2013-08-30
    [dateRangeEndsOn] => 2013-08-31
)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: 4dcfdb35a18a8d6da02319c243cba970" -d '{"advId":1234,"report":"appnexus_analytics_display","isReport":true,"dateRange":"custom","interval":"days","metrics":["imps","clicks","total_convs","ctr","spend","ecpm","ecpc","ecpa"],"dateRangeStartsOn":"2013-08-30","dateRangeEndsOn":"2013-08-31"}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "a3fd4770c7d51e594144e3ea0a5696f7",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BAnalytics-Reports%5D-Report-viewing#example-with-custom-date-range)**

### Example (with dimension)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [isReport] => 1
    [dateRange] => custom
    [interval] => days
    [metrics] => Array
        (
            [0] => imps
            [1] => clicks
            [2] => total_convs
            [3] => ctr
            [4] => spend
            [5] => ecpm
            [6] => ecpc
            [7] => ecpa
        )

    [dateRangeStartsOn] => 2013-08-30
    [dateRangeEndsOn] => 2013-08-31
    [dimensions] => Array
        (
            [0] => size
        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: 4dcfdb35a18a8d6da02319c243cba970" -d '{"advId":1234,"report":"appnexus_analytics_display","isReport":true,"dateRange":"custom","interval":"days","metrics":["imps","clicks","total_convs","ctr","spend","ecpm","ecpc","ecpa"],"dateRangeStartsOn":"2013-08-30","dateRangeEndsOn":"2013-08-31","dimensions":["size"]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "4b209f46f08b87cb778a4d72bb2de916",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BAnalytics-Reports%5D-Report-viewing#example-with-dimension)**

### Example (with Filter by dimensions and metrics)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [isReport] => 1
    [dateRange] => custom
    [interval] => days
    [metrics] => Array
        (
            [0] => imps
            [1] => clicks
            [2] => total_convs
            [3] => ctr
            [4] => spend
            [5] => ecpm
            [6] => ecpc
            [7] => ecpa
        )

    [dateRangeStartsOn] => 2013-08-30
    [dateRangeEndsOn] => 2013-09-30
    [filterBy] => Array
        (
            [0] => Array
                (
                    [type] => dimension
                    [name] => creative_name
                    [value] => MyBiker Conquête 107 728x90
                )

            [1] => Array
                (
                    [type] => dimension
                    [name] => creative_name
                    [value] => MyBiker Conquête 208 728x90
                )

            [2] => Array
                (
                    [type] => dimension
                    [name] => creative_name
                    [value] => MyBiker Conquête 5008 728x90
                )

            [3] => Array
                (
                    [type] => metric
                    [name] => imps
                    [operator] => >=
                    [value] => 155741
                )

            [4] => Array
                (
                    [type] => metric
                    [name] => imps
                    [operator] => <=
                    [value] => 290567
                )

            [5] => Array
                (
                    [type] => metric
                    [name] => ctr
                    [operator] => >=
                    [value] => 0.0143
                )

            [6] => Array
                (
                    [type] => metric
                    [name] => ctr
                    [operator] => <=
                    [value] => 0.0543
                )

        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: 4dcfdb35a18a8d6da02319c243cba970" -d '{"advId":1234,"report":"appnexus_analytics_display","isReport":true,"dateRange":"custom","interval":"days","metrics":["imps","clicks","total_convs","ctr","spend","ecpm","ecpc","ecpa"],"dateRangeStartsOn":"2013-08-30","dateRangeEndsOn":"2013-09-30","filterBy":[{"type":"dimension","name":"creative_name","value":"MyBiker Conqu\u00eate 107 728x90"},{"type":"dimension","name":"creative_name","value":"MyBiker Conqu\u00eate 208 728x90"},{"type":"dimension","name":"creative_name","value":"MyBiker Conqu\u00eate 5008 728x90"},{"type":"metric","name":"imps","operator":">=","value":"155741"},{"type":"metric","name":"imps","operator":"<=","value":"290567"},{"type":"metric","name":"ctr","operator":">=","value":"0.0143"},{"type":"metric","name":"ctr","operator":"<=","value":"0.0543"}]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "f95268911a5fc84187d7185c372718c3",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BAnalytics-Reports%5D-Report-viewing#example-with-filter-by-dimensions-and-metrics)**

### Example (with pixels)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [isReport] => 1
    [dateRange] => custom
    [interval] => days
    [metrics] => Array
        (
            [0] => imps
            [1] => clicks
            [2] => total_convs
            [3] => ctr
            [4] => spend
            [5] => ecpm
            [6] => ecpc
            [7] => ecpa
        )

    [dateRangeStartsOn] => 2013-08-30
    [dateRangeEndsOn] => 2013-09-30
    [pixels] => Array
        (
            [0] => 102200
            [1] => 104525
            [2] => 104526
            [3] => 104527
            [4] => 104530
            [5] => 109669
            [6] => 132531
            [7] => 132533
            [8] => 132534
            [9] => 134678
        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: 7f4f1102bfa5501a2c868f4326d7a109" -d '{"advId":1234,"report":"appnexus_analytics_display","isReport":true,"dateRange":"custom","interval":"days","metrics":["imps","clicks","total_convs","ctr","spend","ecpm","ecpc","ecpa"],"dateRangeStartsOn":"2013-08-30","dateRangeEndsOn":"2013-09-30","pixels":["102200","104525","104526","104527","104530","109669","132531","132533","132534","134678"]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "69d0827de1151ca2d043d34614f0a0d2",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BAnalytics-Reports%5D-Report-viewing#example-with-pixels)**

### Example (with Filter by dimensions creative_type)

* **Parameters**

```php
Array
(
    [advId] => 4321
    [report] => appnexus_analytics_display
    [isReport] => 1
    [dateRange] => last_7_days
    [interval] => days
    [metrics] => Array
        (
            [0] => imps
            [1] => clicks
            [2] => spend
        )
    [filterBy] => Array
        (
            [0] => Array
                (
                    [type] => dimension
                    [name] => creative_type
                    [value] => standard
                )

            [1] => Array
                (
                    [type] => dimension
                    [name] => creative_type
                    [value] => video
                )

        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: 96565b22ce59dea55e13db6526c5398d" -d '{"advId":4321,"report":"appnexus_analytics_display","isReport":true,"dateRange":"last_7_days","interval":"days","metrics":["imps","clicks","spend"],"filterBy":[{"type":"dimension","name":"creative_type","value":"standard"},{"type":"dimension","name":"creative_type","value":"video"}]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "b3cef016e0406addb336f080ee1107c2",
    "status": 3,
    "emailExpected": false,
    "rows": 12,
    "items": [
        {
            "d": "2016-06-24",
            "creative_type": "standard",
            "imps": "655695",
            "clicks": "246",
            "spend": "1261.0602069689085"
        },
        {
            "d": "2016-06-24",
            "creative_type": "video",
            "imps": "38450",
            "clicks": "37",
            "spend": "551.8154348323005"
        },
        {
            "d": "2016-06-25",
            "creative_type": "standard",
            "imps": "702602",
            "clicks": "273",
            "spend": "1402.6698807171215"
        },
        {
            "d": "2016-06-25",
            "creative_type": "video",
            "imps": "37217",
            "clicks": "26",
            "spend": "553.9572286680341"
        },
        {
            "d": "2016-06-26",
            "creative_type": "standard",
            "imps": "706357",
            "clicks": "287",
            "spend": "1415.0438146971555"
        },
        {
            "d": "2016-06-26",
            "creative_type": "video",
            "imps": "34140",
            "clicks": "27",
            "spend": "506.5845808121376"
        },
        {
            "d": "2016-06-27",
            "creative_type": "standard",
            "imps": "760005",
            "clicks": "292",
            "spend": "1423.01530160742"
        },
        {
            "d": "2016-06-27",
            "creative_type": "video",
            "imps": "5",
            "clicks": "0",
            "spend": "0.0686410004273057"
        },
        {
            "d": "2016-06-28",
            "creative_type": "standard",
            "imps": "1175555",
            "clicks": "437",
            "spend": "2015.7513507604308"
        },
        {
            "d": "2016-06-28",
            "creative_type": "video",
            "imps": "0",
            "clicks": "0",
            "spend": "0"
        },
        {
            "d": "2016-06-29",
            "creative_type": "standard",
            "imps": "617185",
            "clicks": "233",
            "spend": "1247.7737932631953"
        },
        {
            "d": "2016-06-29",
            "creative_type": "video",
            "imps": "0",
            "clicks": "0",
            "spend": "0"
        }
    ]
}
```

