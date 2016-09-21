

### URL

http://api2.tradelab.fr/dimension/[dimension]?report=appnexus_analytics_display

### Method

GET

### Headers

X-Access-Token

### Parameters required

**dimension**
* line_item
* campaign
* size
* creative_name
* seller_member_name


* insertion_order_name
* publisher_name
* geo_country_name


* placement
* deal

**report**
* appnexus_analytics_display

**advId**
* advertiser id

### Example (Line)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
)
```

* **Execution**

```bash
curl -X GET -H "X-Access-Token: b501726cde4877f4e51dcab1d930e153" "http://api2.tradelab.fr/dimension/line_item?advId=1234&report=appnexus_analytics_display"
```

* **Response**

```json
{
    "items": [
        {
            "name": "--"
        },
        {
            "name": "MaVoiture LA (596282)"
        },
        {
            "name": "MaVoiture MMAA (1062744)"
        },
        {
            "name": "MaVoiture profiling (596279)"
        },
        {
            "name": "MaVoiture prospection (596275)"
        },
        {
            "name": "MaVoiture retargeting (596282)"
        },
        {
            "name": "MaVoiture S\u00e9mantique (954642)"
        }
    ]
}
```

### Example (Campaign)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
)
```

* **Execution**

```bash
curl -X GET -H "X-Access-Token: b501726cde4877f4e51dcab1d930e153" "http://api2.tradelab.fr/dimension/campaign?advId=1234&report=appnexus_analytics_display"
```

* **Response**

```json
{
    "items": [
        {
            "name": "--"
        },
        {
            "name": "Copy Data prop Auto (3275484)"
        },
        {
            "name": "Copy MaVoiture Grapeshot (3275473)"
        },
        {
            "name": "Copy MaVoiture LA long tail 1 to 7 (3340634)"
        },
        {
            "name": "Copy MaVoiture LA safe 7+ (3340635)"
        },
        ...
    ]
}
```

### Example (Size)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
)
```

* **Execution**

```bash
curl -X GET -H "X-Access-Token: b501726cde4877f4e51dcab1d930e153" "http://api2.tradelab.fr/dimension/size?advId=1234&report=appnexus_analytics_display"
```

* **Response**

```json
{
    "items": [
        {
            "name": "120x600"
        },
        {
            "name": "160x600"
        },
        {
            "name": "300x1050"
        },
        {
            "name": "300x250"
        },
        {
            "name": "300x600"
        },
        {
            "name": "336x280"
        },
        {
            "name": "728x90"
        },
        {
            "name": "970x250"
        }
    ]
}
```

### Example (Creative)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
)
```

* **Execution**

```bash
curl -X GET -H "X-Access-Token: b501726cde4877f4e51dcab1d930e153" "http://api2.tradelab.fr/dimension/creative_name?advId=1234&report=appnexus_analytics_display"
```

* **Response**

```json
{
    "items": [
        {
            "name": "Conquete - MyTransport SAS - 120x600 - 107"
        },
        {
            "name": "Conquete - MyTransport SAS - 120x600 - 207+"
        },
        {
            "name": "Conquete - MyTransport SAS - 120x600 - 208"
        },
        {
            "name": "Conquete - MyTransport SAS - 120x600 - 3008"
        },
        {
            "name": "Conquete - MyTransport SAS - 120x600 - 5008"
        },
        ...
    ]
}
```

### Example (Seller)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
)
```

* **Execution**

```bash
curl -X GET -H "X-Access-Token: b501726cde4877f4e51dcab1d930e153" "http://api2.tradelab.fr/dimension/seller_member_name?advId=1234&report=appnexus_analytics_display"
```

* **Response**

```json
{
    "items": [
        {
            "name": "--"
        },
        {
            "name": "123 Media SAS"
        },
        {
            "name": "321 Media Group ABC"
        },
        {
            "name": "A&B&C Media"
        },
        {
            "name": "ABC Ventures abc"
        },
        ...
    ]
}
```




### Example (Insertion Order)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
)
```

* **Execution**

```bash
curl -X GET -H "X-Access-Token: b501726cde4877f4e51dcab1d930e153" "http://api2.tradelab.fr/dimension/insertion_order_name?advId=1234&report=appnexus_analytics_display"
```

* **Response**

```json
{
    "items": [
        {
            "name": "--"
        },
        {
            "name": "IO MaVoiture janv 2014"
        },
        {
            "name": "OI MaVoiture Mai Juin 2014"
        },
        {
            "name": "OI MaVoiture Mars Avril 2014"
        },
        {
            "name": "OI MaVoiture Nov Dec 2013"
        },
        {
            "name": "MaVoiture  - [OI]"
        }
    ]
}
```

### Example (Publisher)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
)
```

* **Execution**

```bash
curl -X GET -H "X-Access-Token: b501726cde4877f4e51dcab1d930e153" "http://api2.tradelab.fr/dimension/publisher_name?advId=1234&report=appnexus_analytics_display"
```

* **Response**

```json
{
    "items": [
        {
            "name": "#Auto-entrepreneur-gratuits"
        },
        {
            "name": "#GameApe"
        },
        {
            "name": "#Prognose-Live"
        },
        {
            "name": "(CC) EXAMPLENEWS.COM"
        },
        {
            "name": "(WP) pseudo-viral"
        },
        ...
    ]
}
```

### Example (Country)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
)
```

* **Execution**

```bash
curl -X GET -H "X-Access-Token: b501726cde4877f4e51dcab1d930e153" "http://api2.tradelab.fr/dimension/geo_country_name?advId=1234&report=appnexus_analytics_display"
```

* **Response**

```json
{
    "items": [
        {
            "name": "--"
        },
        {
            "name": "France"
        }
    ]
}
```




### Example (Placement)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
)
```

* **Execution**

```bash
curl -X GET -H "X-Access-Token: b501726cde4877f4e51dcab1d930e153" "http://api2.tradelab.fr/dimension/placement?advId=1234&report=appnexus_analytics_display"
```

* **Response**

```json
{
    "items": [
        {
            "name": "Hidden Placement (1006163)"
        },
        {
            "name": "Hidden Placement (1007351)"
        },
        {
            "name": "Hidden Placement (1010669)"
        },
        {
            "name": "Hidden Placement (1015315)"
        },
        {
            "name": "Hidden Placement (1016342)"
        },
        ...
}
```

### Example (Deal)

* **Parameters**

```php
Array
(
    [advId] => 1234
    [report] => appnexus_analytics_display
)
```

* **Execution**

```bash
curl -X GET -H "X-Access-Token: b501726cde4877f4e51dcab1d930e153" "http://api2.tradelab.fr/dimension/deal?advId=1234&report=appnexus_analytics_display"
```

* **Response**

```json
{
    "items": [
        {
            "name": "-- (0)"
        },
        {
            "name": "aud_app_tradelab_auto_300x250 - APN-9585-006cd (6092)"
        },
        {
            "name": "aud_app_tradelab_auto_300x600 - APN-9585-006ce (6091)"
        },
        {
            "name": "aud_app_tradelab_auto_728x90 - APN-9585-006cf (6090)"
        },
        {
            "name": "con_app-Tradelab_Sport-Information_atf_300x250 - APN-9585-0051b (3171)"
        },
        {
            "name": "con_app-Tradelab_Sport-Information_atf_300x600 - APN-9585-0051a (3172)"
        },
        {
            "name": "con_app-Tradelab_Sport-Information_atf_728x90 - APN-9585-0051c (3170)"
        },
        {
            "name": "FR / MyShopOnline / Sport / PA / 1 - 290263910022381973 (44397)"
        },
        {
            "name": "FR / MyShopOnline / Vhicules / PA / 1  - 290263910022381942 (44392)"
        },
        {
            "name": "FR_Tradelab_Intention Auto_APN-8100-0030e - APN-8100-0030e (44809)"
        },
        {
            "name": "OAM - auto - 728x90 (2301)"
        },
        {
            "name": "OAM - Tradelab - Sport - banni\u00e8re (31189)"
        },
        {
            "name": "OAM - Tradelab - Sport rectangle (31190)"
        },
        {
            "name": "OAM- Tradelab- HotTire - 728x90 (44774)"
        },
        {
            "name": "SLM_Tradelab_MaVoiture - APN-9528-00074 (53339)"
        },
        {
            "name": "SLM_Tradelab_MaVoiture_300x600 - APN-9528-00075 (53338)"
        },
        {
            "name": "[F8] myTurbo.io_300*250 & 728*90 (32919)"
        },
        {
            "name": "[F8] myTurbo.io_300*600 (32933)"
        },
        {
            "name": "[Pack] Sport - ATF & MTF - 300x250 + 728x90 (6073)"
        },
        {
            "name": "[Pack] Sport - ATF & MTF - 300x600 + 1000x90 (6071)"
        }
    ]
}
```

