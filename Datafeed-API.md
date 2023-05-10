Every response includes an extra flag `failed` which indicates whether the last update made by the server was successful, or whether the datafeed failed to update. If `failed` is true, then the previously cached datafeed is returned as the response in `data`. All responses return the latest (cached) version of the Datafeed!

## `/datafeed`
Returns the entire datafeed. 

Response:
```
{
    data: DatafeedModel,
    failed: boolean
}
```

## `/datafeed/general`
Returns the general section of the datafeed. 

Response:
```
{
    data: DatafeedModelGeneral,
    controller_length: number,
    pilots_length: number,
    atis_length: number,
    failed: boolean
}
```