

### URL

http://api2.tradelab.fr/reports

### Method

POST
  
### Headers

X-Access-Token

### General Parameters

 * **report**

    The report type requested. Either 'appnexus_analytics_display', 'appnexus_conversions', 'domain', 'domainits', 'its', 'tubemogul' or 'video'.

 * **advId**

    The advertiser whose report creation is requested for.

 * **dateRange**

    The date range relative to the request time. Either 'yesterday', 'last_2_days', 'last_7_days', 'last_30_days', 'current_month' (from the 1st day of the current month to the current day), 'last_month' (from the 1st day of the previous month to the last day of the previous month), 'lifetime' or 'custom'. When 'custom' is provided, **dateRangeStartsOn** and **dateRangeEndsOn** must be provided with date in format 'YYYY-MM-DD'.

 * **interval**

    Indicate how to group data. Either 'days', 'hours', 'weeks', 'months' or 'cumulative'.

     'cumulative' with no dimension filter will implies a single row result.

 * **metrics**

    An array of metrics to include in the report.

### Optionnal Parameters


 * **filterBy**

 * **emailCreateAfter**

    Define if an email have to be sent when the report is generated. If -1 (default), nothing will be sent. Otherwise  if x >= 0 the email will be sent only if it took more than x seconds. Choose 0 to send whatever the generation duration.

 * **emailCreateType**

    If an email is sent according to **emailCreateAfter**, define in which format the report will be sent. Either csv or xlsx.

 * **emailCreateRecipient** (facultative)

    If an email is sent according to **emailCreateAfter**, define the email adress the report will be sent to. If not defined, it default to the user's `usr_email_contact` for a client or to `usr_email` for an admin.

 * **emailCreateSubject** (facultative)

    If an email is sent according to **emailCreateAfter**, define the email subject. If not defined, a default subject is set.

### Example (Impressions)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [dateRange] => last_7_days
    [interval] => days
    [metrics] => Array
        (
            [0] => imps
        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" -d '{"advId":"1234","report":"appnexus_analytics_display","dateRange":"last_7_days","interval":"days","metrics":["imps"]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "9f156fd9f5fa6515bef123138363abc0",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BDashboard%5D-Report-viewing#example-impressions)**

### Example (Clicks)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [dateRange] => last_7_days
    [interval] => days
    [metrics] => Array
        (
            [0] => clicks
        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" -d '{"advId":"1234","report":"appnexus_analytics_display","dateRange":"last_7_days","interval":"days","metrics":["clicks"]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "ad4f13f0714f63499a84aacc0cf464dc",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BDashboard%5D-Report-viewing#example-clicks)**

### Example (Conversions)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [dateRange] => last_7_days
    [interval] => days
    [metrics] => Array
        (
            [0] => total_convs
        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" -d '{"advId":"1234","report":"appnexus_analytics_display","dateRange":"last_7_days","interval":"days","metrics":["total_convs"]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "1110f561e3bc87d3a66e1799b6afbd3e",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BDashboard%5D-Report-viewing#example-conversions)**

### Example (Spend)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [dateRange] => last_7_days
    [interval] => days
    [metrics] => Array
        (
            [0] => spend
        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" -d '{"advId":"1234","report":"appnexus_analytics_display","dateRange":"last_7_days","interval":"days","metrics":["spend"]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "4369be3dff2d6ba69fdd82a62f136874",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BDashboard%5D-Report-viewing#example-spend)**

### Example (Evolution > Spend and eCPA)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [dateRange] => last_7_days
    [interval] => days
    [metrics] => Array
        (
            [0] => spend
            [1] => ecpa
        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" -d '{"advId":"1234","report":"appnexus_analytics_display","dateRange":"last_7_days","interval":"days","metrics":["spend","ecpa"]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "15119761fa5271efe0df22ae8cdf3f92",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BDashboard%5D-Report-viewing#example-evolution--spend-and-ecpa)**

### Example (Conversions per hour)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
    [dateRange] => last_7_days
    [interval] => hours
    [metrics] => Array
        (
            [0] => total_convs
        )

)
```

* **Execution**

```bash
curl -X POST -H "Content-Type: application/json" -H "X-Access-Token: c35524382c15470f06ce905f0f6836c6" -d '{"advId":"1234","report":"appnexus_analytics_display","dateRange":"last_7_days","interval":"hours","metrics":["total_convs"]}' "http://api2.tradelab.fr/reports"
```

* **Response**

```json
{
    "jobId": "4352c2fca6dc94affaab0ee54c09f54c",
    "status": 0
}
```

* **[Result](https://github.com/fasomann/eulerian/wiki/%5BDashboard%5D-Report-viewing#example-evolution--conversions-per-hour)**

