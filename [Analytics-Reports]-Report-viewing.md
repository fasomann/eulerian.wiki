

### URL

http://api2.tradelab.fr/reports/[job_id]

### Method

GET

### Headers

X-Access-Token

### Example (with default parameters)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: 4dcfdb35a18a8d6da02319c243cba970" "http://api2.tradelab.fr/reports/7fb874ee1e90a030c89874bacf3e3eb9"
```

* **Response**

```json
{
    "items": [],
    "jobId": "8f1ffb8ebe0fcc138a7a6385817ff6c4",
    "status": 3
}
```

### Example (with Custom date range)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: 4dcfdb35a18a8d6da02319c243cba970" "http://api2.tradelab.fr/reports/a3fd4770c7d51e594144e3ea0a5696f7"
```

* **Response**

```json
{
    "items": [
        {
            "clicks": "190",
            "ctr": "0.0257",
            "d": "2013-08-30",
            "ecpa": "3.2795553733783325",
            "ecpc": "2.433775303401815",
            "ecpm": "0.6252405850950399",
            "imps": "739583",
            "spend": "462.41730764634485",
            "total_convs": "141"
        },
        {
            "clicks": "234",
            "ctr": "0.0289",
            "d": "2013-08-31",
            "ecpa": "1.1723212217917485",
            "ecpc": "1.9739083819912346",
            "ecpm": "0.5699263879221428",
            "imps": "810446",
            "spend": "461.8945613859489",
            "total_convs": "394"
        }
    ],
    "jobId": "a3fd4770c7d51e594144e3ea0a5696f7",
    "status": 3
}
```

### Example (with dimension)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: 4dcfdb35a18a8d6da02319c243cba970" "http://api2.tradelab.fr/reports/4b209f46f08b87cb778a4d72bb2de916"
```

* **Response**

```json
{
    "items": [
        {
            "clicks": "1",
            "ctr": "0.0071",
            "d": "2013-08-30",
            "ecpa": "4.375476998167869",
            "ecpc": "4.375476998167869",
            "ecpm": "0.31029551082674056",
            "imps": "14101",
            "size": "120x600",
            "spend": "4.375476998167869",
            "total_convs": "1"
        },
        {
            "clicks": "23",
            "ctr": "0.0300",
            "d": "2013-08-30",
            "ecpa": "2.880828209394622",
            "ecpc": "1.7535476057184654",
            "ecpm": "0.5264533994455646",
            "imps": "76610",
            "size": "160x600",
            "spend": "40.331594931524705",
            "total_convs": "14"
        },
        {
            "clicks": "88",
            "ctr": "0.0359",
            "d": "2013-08-30",
            "ecpa": "3.383857768871104",
            "ecpc": "2.230269893119591",
            "ecpm": "0.8009490350292159",
            "imps": "245039",
            "size": "300x250",
            "spend": "196.26375059452403",
            "total_convs": "58"
        },
        {
            "clicks": "8",
            "ctr": "0.0468",
            "d": "2013-08-30",
            "ecpa": "3.194144549423072",
            "ecpc": "3.593412618100956",
            "ecpm": "1.6823092781371516",
            "imps": "17088",
            "size": "300x600",
            "spend": "28.747300944807648",
            "total_convs": "9"
        },
        {
            "clicks": "70",
            "ctr": "0.0181",
            "d": "2013-08-30",
            "ecpa": "3.2660739013107234",
            "ecpc": "2.752833716819038",
            "ecpm": "0.49825817640954395",
            "imps": "386744",
            "size": "728x90",
            "spend": "192.6983601773327",
            "total_convs": "59"
        },
        {
            "clicks": "0",
            "ctr": "0.0000",
            "d": "2013-08-30",
            "ecpa": null,
            "ecpc": null,
            "ecpm": "0.8239999879151583",
            "imps": "1",
            "size": "970x250",
            "spend": "0.0008239999879151583",
            "total_convs": "0"
        },
        {
            "clicks": "3",
            "ctr": "0.0217",
            "d": "2013-08-31",
            "ecpa": "1.3595821947400508",
            "ecpc": "2.2659703245667515",
            "ecpm": "0.49121403090543064",
            "imps": "13839",
            "size": "120x600",
            "spend": "6.7979109737002545",
            "total_convs": "5"
        },
        {
            "clicks": "50",
            "ctr": "0.0504",
            "d": "2013-08-31",
            "ecpa": "1.2247461494480179",
            "ecpc": "1.1267664574921765",
            "ecpm": "0.5679495430723902",
            "imps": "99196",
            "size": "160x600",
            "spend": "56.33832287460882",
            "total_convs": "46"
        },
        {
            "clicks": "80",
            "ctr": "0.0323",
            "d": "2013-08-31",
            "ecpa": "1.1963911252354145",
            "ecpc": "2.243233359816402",
            "ecpm": "0.7251294776867776",
            "imps": "247485",
            "size": "300x250",
            "spend": "179.45866878531217",
            "total_convs": "150"
        },
        {
            "clicks": "11",
            "ctr": "0.0428",
            "d": "2013-08-31",
            "ecpa": "1.8941126603140652",
            "ecpc": "3.616033260599579",
            "ecpm": "1.5479594437498196",
            "imps": "25696",
            "size": "300x600",
            "spend": "39.77636586659537",
            "total_convs": "21"
        },
        {
            "clicks": "90",
            "ctr": "0.0212",
            "d": "2013-08-31",
            "ecpa": "1.0437352377078004",
            "ecpc": "1.9946940098415742",
            "ecpm": "0.4231734767914067",
            "imps": "424229",
            "size": "728x90",
            "spend": "179.52246088574168",
            "total_convs": "172"
        },
        {
            "clicks": "0",
            "ctr": "0.0000",
            "d": "2013-08-31",
            "ecpa": null,
            "ecpc": null,
            "ecpm": "0.8319999906234443",
            "imps": "1",
            "size": "970x250",
            "spend": "0.0008319999906234443",
            "total_convs": "0"
        }
    ],
    "jobId": "4b209f46f08b87cb778a4d72bb2de916",
    "status": 3
}
```

### Example (with Filter by dimensions and metrics)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: 4dcfdb35a18a8d6da02319c243cba970" "http://api2.tradelab.fr/reports/f95268911a5fc84187d7185c372718c3"
```

* **Response**

```json
{
    "items": [
        {
            "clicks": "55",
            "ctr": "0.0189",
            "d": "2013-08-30",
            "ecpa": "5.036900479374968",
            "ecpc": "2.5642402440454384",
            "ecpm": "0.4853724387920827",
            "imps": "290567",
            "spend": "141.0332134224991",
            "total_convs": "28"
        },
        {
            "clicks": "39",
            "ctr": "0.0230",
            "d": "2013-09-01",
            "ecpa": "1.1375510427885627",
            "ecpc": "1.9542543555598384",
            "ecpm": "0.4493677729506076",
            "imps": "169607",
            "spend": "76.2159198668337",
            "total_convs": "67"
        },
        {
            "clicks": "26",
            "ctr": "0.0163",
            "d": "2013-09-02",
            "ecpa": "1.1428542808601045",
            "ecpc": "3.2527391070633747",
            "ecpm": "0.529049556057976",
            "imps": "159855",
            "spend": "84.57121678364774",
            "total_convs": "74"
        },
        {
            "clicks": "48",
            "ctr": "0.0276",
            "d": "2013-09-05",
            "ecpa": "1.5501942317591906",
            "ecpc": "2.3898827739620856",
            "ecpm": "0.6605421476168766",
            "imps": "173667",
            "spend": "114.71437315018011",
            "total_convs": "74"
        },
        {
            "clicks": "32",
            "ctr": "0.0181",
            "d": "2013-09-06",
            "ecpa": "1.261704556511894",
            "ecpc": "3.5485440651897022",
            "ecpm": "0.6432819143566835",
            "imps": "176522",
            "spend": "113.55341008607047",
            "total_convs": "90"
        },
        {
            "clicks": "44",
            "ctr": "0.0209",
            "d": "2013-09-07",
            "ecpa": "1.648224568075066",
            "ecpc": "2.8843929941313657",
            "ecpm": "0.6028762676973872",
            "imps": "210513",
            "spend": "126.91329174178009",
            "total_convs": "77"
        },
        {
            "clicks": "37",
            "ctr": "0.0190",
            "d": "2013-09-08",
            "ecpa": "1.4260262310292136",
            "ecpc": "3.1989237074439116",
            "ecpm": "0.6078730493006324",
            "imps": "194712",
            "spend": "118.36017717542472",
            "total_convs": "83"
        },
        {
            "clicks": "29",
            "ctr": "0.0163",
            "d": "2013-09-09",
            "ecpa": "1.0042513469824175",
            "ecpc": "3.7053411767971958",
            "ecpm": "0.6057892328735972",
            "imps": "177380",
            "spend": "107.45489412711868",
            "total_convs": "107"
        },
        {
            "clicks": "30",
            "ctr": "0.0163",
            "d": "2013-09-10",
            "ecpa": "0.8713032835586956",
            "ecpc": "3.572343462590652",
            "ecpm": "0.5807996004688848",
            "imps": "184522",
            "spend": "107.17030387771956",
            "total_convs": "123"
        },
        {
            "clicks": "33",
            "ctr": "0.0190",
            "d": "2013-09-11",
            "ecpa": "0.8822298020758886",
            "ecpc": "3.2348426076115917",
            "ecpm": "0.6161498274268413",
            "imps": "173253",
            "spend": "106.74980605118253",
            "total_convs": "121"
        },
        {
            "clicks": "34",
            "ctr": "0.0207",
            "d": "2013-09-14",
            "ecpa": "0.9154706576333668",
            "ecpc": "3.042593656252072",
            "ecpm": "0.6299749364385265",
            "imps": "164210",
            "spend": "103.44818431257045",
            "total_convs": "113"
        },
        {
            "clicks": "74",
            "ctr": "0.0464",
            "d": "2013-09-29",
            "ecpa": "0.8410834234560493",
            "ecpc": "1.5912389092411743",
            "ecpm": "0.7378988155175676",
            "imps": "159577",
            "spend": "117.7516792838469",
            "total_convs": "140"
        },
        {
            "clicks": "76",
            "ctr": "0.0488",
            "d": "2013-09-30",
            "ecpa": "0.8035592601806992",
            "ecpc": "1.4908138905984025",
            "ecpm": "0.727501786205807",
            "imps": "155741",
            "spend": "113.30185568547859",
            "total_convs": "141"
        }
    ],
    "jobId": "f95268911a5fc84187d7185c372718c3",
    "status": 3
}
```

### Example (with pixels)

* **Execution**

```bash
curl -X GET -H "X-Access-Token: 7f4f1102bfa5501a2c868f4326d7a109" "http://api2.tradelab.fr/reports/69d0827de1151ca2d043d34614f0a0d2"
```

* **Response**

```json
{
    "items": [
        {
            "clicks": "190",
            "ctr": "0.0257",
            "d": "2013-08-30",
            "ecpa": "3.2795553733783325",
            "ecpa_102200": null,
            "ecpa_104525": null,
            "ecpa_104526": null,
            "ecpa_104527": null,
            "ecpa_104530": null,
            "ecpa_109669": null,
            "ecpa_132531": null,
            "ecpa_132533": null,
            "ecpa_132534": null,
            "ecpa_134678": null,
            "ecpc": "2.433775303401815",
            "ecpm": "0.6252405850950399",
            "imps": "739583",
            "spend": "462.41730764634485",
            "total_convs": "141",
            "total_convs_102200": "0",
            "total_convs_104525": "0",
            "total_convs_104526": "0",
            "total_convs_104527": "0",
            "total_convs_104530": "0",
            "total_convs_109669": "0",
            "total_convs_132531": "0",
            "total_convs_132533": "0",
            "total_convs_132534": "0",
            "total_convs_134678": "0"
        },
        {
            "clicks": "234",
            "ctr": "0.0289",
            "d": "2013-08-31",
            "ecpa": "1.1723212217917485",
            "ecpa_102200": null,
            "ecpa_104525": null,
            "ecpa_104526": null,
            "ecpa_104527": null,
            "ecpa_104530": null,
            "ecpa_109669": null,
            "ecpa_132531": null,
            "ecpa_132533": null,
            "ecpa_132534": null,
            "ecpa_134678": null,
            "ecpc": "1.9739083819912346",
            "ecpm": "0.5699263879221428",
            "imps": "810446",
            "spend": "461.8945613859489",
            "total_convs": "394",
            "total_convs_102200": "0",
            "total_convs_104525": "0",
            "total_convs_104526": "0",
            "total_convs_104527": "0",
            "total_convs_104530": "0",
            "total_convs_109669": "0",
            "total_convs_132531": "0",
            "total_convs_132533": "0",
            "total_convs_132534": "0",
            "total_convs_134678": "0"
        },
        {
            "clicks": "184",
            "ctr": "0.0370",
            "d": "2013-09-01",
            "ecpa": "0.655424335731919",
            "ecpa_102200": null,
            "ecpa_104525": null,
            "ecpa_104526": null,
            "ecpa_104527": null,
            "ecpa_104530": null,
            "ecpa_109669": null,
            "ecpa_132531": null,
            "ecpa_132533": null,
            "ecpa_132534": null,
            "ecpa_134678": null,
            "ecpc": "1.5316981758952455",
            "ecpm": "0.567017134025811",
            "imps": "497044",
            "spend": "281.8324643647252",
            "total_convs": "430",
            "total_convs_102200": "0",
            "total_convs_104525": "0",
            "total_convs_104526": "0",
            "total_convs_104527": "0",
            "total_convs_104530": "0",
            "total_convs_109669": "0",
            "total_convs_132531": "0",
            "total_convs_132533": "0",
            "total_convs_132534": "0",
            "total_convs_134678": "0"
        },
        {
            "clicks": "166",
            "ctr": "0.0390",
            "d": "2013-09-02",
            "ecpa": "0.5553523357872946",
            "ecpa_102200": null,
            "ecpa_104525": null,
            "ecpa_104526": null,
            "ecpa_104527": null,
            "ecpa_104530": null,
            "ecpa_109669": null,
            "ecpa_132531": null,
            "ecpa_132533": null,
            "ecpa_132534": null,
            "ecpa_134678": null,
            "ecpc": "1.6292565513759787",
            "ecpm": "0.6357566189911649",
            "imps": "425409",
            "spend": "270.45658752841246",
            "total_convs": "487",
            "total_convs_102200": "0",
            "total_convs_104525": "0",
            "total_convs_104526": "0",
            "total_convs_104527": "0",
            "total_convs_104530": "0",
            "total_convs_109669": "0",
            "total_convs_132531": "0",
            "total_convs_132533": "0",
            "total_convs_132534": "0",
            "total_convs_134678": "0"
        },
        {
            "clicks": "124",
            "ctr": "0.0297",
            "d": "2013-09-03",
            "ecpa": "0.4854537608450374",
            "ecpa_102200": null,
            "ecpa_104525": null,
            "ecpa_104526": null,
            "ecpa_104527": null,
            "ecpa_104530": null,
            "ecpa_109669": null,
            "ecpa_132531": null,
            "ecpa_132533": null,
            "ecpa_132534": null,
            "ecpa_134678": null,
            "ecpc": "2.2393512193819465",
            "ecpm": "0.6644180021088782",
            "imps": "417929",
            "spend": "277.67955120336137",
            "total_convs": "572",
            "total_convs_102200": "0",
            "total_convs_104525": "0",
            "total_convs_104526": "0",
            "total_convs_104527": "0",
            "total_convs_104530": "0",
            "total_convs_109669": "0",
            "total_convs_132531": "0",
            "total_convs_132533": "0",
            "total_convs_132534": "0",
            "total_convs_134678": "0"
        },
        ...
    ],
    "jobId": "69d0827de1151ca2d043d34614f0a0d2",
    "status": 3
}
```

