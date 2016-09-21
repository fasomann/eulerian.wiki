

### URL

http://api2.tradelab.fr/reports/[job_id]

### Method

GET
  
### Headers

X-Access-Token

### Optionnal parameters

* **noitems** (integer `0` or `1`) (default to `0`)

     Indicate if item data are returned or not (by default, data are returned). If you just want to know if the report is ready but you don't want to actually get the items, you can add `noitems=1` to the request.


* **outputFormat** : "json", "csv", "xlsx" (default "json")

    The format of the report to get. Default to `json`. If `json` the report will be sent back in the HTTP response. If `csv`, the report will be sent back in the HTTP response as a file to download. If `xlsx` the report will be sent back in the HTTP response as a file to download if it not too big, otherwise will trigger a 202 response with a json body {"status":"File too big"}

### Example (Impressions)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" "http://api2.tradelab.fr/reports/9f156fd9f5fa6515bef123138363abc0"
```

* **Response**

```json
{
    "items": [
        {
            "d": "2014-09-05",
            "imps": "241251"
        },
        {
            "d": "2014-09-06",
            "imps": "231902"
        },
        {
            "d": "2014-09-07",
            "imps": "155605"
        },
        {
            "d": "2014-09-08",
            "imps": "219298"
        },
        {
            "d": "2014-09-09",
            "imps": "197634"
        },
        {
            "d": "2014-09-10",
            "imps": "194671"
        }
    ]
}
```

### Example (Clicks)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" "http://api2.tradelab.fr/reports/ad4f13f0714f63499a84aacc0cf464dc"
```

* **Response**

```json
{
    "items": [
        {
            "clicks": "301",
            "d": "2014-09-05"
        },
        {
            "clicks": "321",
            "d": "2014-09-06"
        },
        {
            "clicks": "188",
            "d": "2014-09-07"
        },
        {
            "clicks": "273",
            "d": "2014-09-08"
        },
        {
            "clicks": "227",
            "d": "2014-09-09"
        },
        {
            "clicks": "211",
            "d": "2014-09-10"
        }
    ]
}
```

### Example (Conversions)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" "http://api2.tradelab.fr/reports/1110f561e3bc87d3a66e1799b6afbd3e"
```

* **Response**

```json
{
    "items": [
        {
            "d": "2014-09-05",
            "total_convs": "134"
        },
        {
            "d": "2014-09-06",
            "total_convs": "135"
        },
        {
            "d": "2014-09-07",
            "total_convs": "119"
        },
        {
            "d": "2014-09-08",
            "total_convs": "132"
        },
        {
            "d": "2014-09-09",
            "total_convs": "130"
        },
        {
            "d": "2014-09-10",
            "total_convs": "134"
        }
    ]
}
```

### Example (Spend)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" "http://api2.tradelab.fr/reports/4369be3dff2d6ba69fdd82a62f136874"
```

* **Response**

```json
{
    "items": [
        {
            "d": "2014-09-05",
            "spend": "141.30710452719723"
        },
        {
            "d": "2014-09-06",
            "spend": "142.9423099650503"
        },
        {
            "d": "2014-09-07",
            "spend": "125.83701362273314"
        },
        {
            "d": "2014-09-08",
            "spend": "134.5306179566869"
        },
        {
            "d": "2014-09-09",
            "spend": "135.98140119006712"
        },
        {
            "d": "2014-09-10",
            "spend": "147.4846275607806"
        }
    ]
}
```

### Example (Evolution > Spend and eCPA)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" "http://api2.tradelab.fr/reports/15119761fa5271efe0df22ae8cdf3f92"
```

* **Response**

```json
{
    "items": [
        {
            "d": "2014-09-05",
            "ecpa": "1.0545306307999793",
            "spend": "141.30710452719723"
        },
        {
            "d": "2014-09-06",
            "ecpa": "1.0588319256670393",
            "spend": "142.9423099650503"
        },
        {
            "d": "2014-09-07",
            "ecpa": "1.057453895989354",
            "spend": "125.83701362273314"
        },
        {
            "d": "2014-09-08",
            "ecpa": "1.019171348156719",
            "spend": "134.5306179566869"
        },
        {
            "d": "2014-09-09",
            "ecpa": "1.0460107783851316",
            "spend": "135.98140119006712"
        },
        {
            "d": "2014-09-10",
            "ecpa": "1.1006315489610494",
            "spend": "147.4846275607806"
        }
    ]
}
```

### Example (Evolution > Conversions per hour)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" "http://api2.tradelab.fr/reports/4352c2fca6dc94affaab0ee54c09f54c"
```

* **Response**

```json
{
    "items": [
        {
            "h": "0",
            "total_convs": "31"
        },
        {
            "h": "1",
            "total_convs": "34"
        },
        {
            "h": "2",
            "total_convs": "80"
        },
        {
            "h": "3",
            "total_convs": "35"
        },
        {
            "h": "4",
            "total_convs": "25"
        },
        {
            "h": "5",
            "total_convs": "20"
        },
        {
            "h": "6",
            "total_convs": "25"
        },
        {
            "h": "7",
            "total_convs": "35"
        },
        {
            "h": "8",
            "total_convs": "32"
        },
        {
            "h": "9",
            "total_convs": "38"
        },
        {
            "h": "10",
            "total_convs": "44"
        },
        {
            "h": "11",
            "total_convs": "47"
        },
        {
            "h": "12",
            "total_convs": "30"
        },
        {
            "h": "13",
            "total_convs": "25"
        },
        {
            "h": "14",
            "total_convs": "24"
        },
        {
            "h": "15",
            "total_convs": "35"
        },
        {
            "h": "16",
            "total_convs": "46"
        },
        {
            "h": "17",
            "total_convs": "16"
        },
        {
            "h": "18",
            "total_convs": "43"
        },
        {
            "h": "19",
            "total_convs": "36"
        },
        {
            "h": "20",
            "total_convs": "20"
        },
        {
            "h": "21",
            "total_convs": "20"
        },
        {
            "h": "22",
            "total_convs": "21"
        },
        {
            "h": "23",
            "total_convs": "22"
        }
    ]
}
```

