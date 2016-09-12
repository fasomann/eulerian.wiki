

# HTTP Response codes for `/reports` API

## Response codes for `POST /reports` API

 - `403` : Permissions missing
 - `400` : Advertiser does not exist
 - `400` : Incorrect parameters for report generation
 - `404` : Insertion order does not exist (patch OI only - temporary)
 - `404` : No appnexus data for the advertiser: cannot create report
 - `500` : Server error, cannot create report task
 - `200` : Status and jobId of the task report

## Reponse codes for `GET /reports/{jobId}` API

 - `403` : Permissions missing
 - `404` : The task does not exist (unknown jobId)
 - `500` : The report generation failed several times and won't be returned
 - `200` : Status of the task
 - `200` : report content

