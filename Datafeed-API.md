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

## `/datafeed/controllers`
Returns all controllers of the datafeed. 

Response:
```
{
    data: Array<DatafeedModelController>,
    length: number,
    failed: boolean
}
```

## `/datafeed/pilots`
Returns all pilots of the datafeed. 

Response:
```
{
    data: Array<DatafeedModelPilot>,
    length: number,
    failed: boolean
}
```

## `/datafeed/atis`
Returns all ATIS positions of the datafeed. 

Response:
```
{
    data: Array<DatafeedModelAtis>,
    length: number,
    failed: boolean
}
```

## `/datafeed/servers`
Returns all servers of the datafeed. 

Response:
```
{
    data: Array<DatafeedModelServer>,
    length: number,
    failed: boolean
}
```

## `/datafeed/pilot_ratings`
Returns all pilot ratings of the datafeed.

Response: 
```
{
    data: Array<DatafeedModelPilotRating>
    length: number,
    failed: boolean
}
```

## `/datafeed/military_ratings`
Returns all military ratings of the datafeed.

Response: 
```
{
    data: Array<DatafeedModelMilitaryRating>
    length: number,
    failed: boolean
}
```