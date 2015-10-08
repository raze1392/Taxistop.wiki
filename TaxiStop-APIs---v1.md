This contains a detailed list of all the exposed APIs by Taxistop for consumption by internal or external consumers. The parameters and response of the APIs will be consistent throughout v1

Host: ```http://taxistop.in``` or ```localhost```

Port:
Production: ```80```
Development: ```3000```

Global Request Parameters:
These parameters are available to all the API endpoints
```
parseData : Default is TRUE, in which we parse the API respone and return the result. If it is FALSE, 
then the response of the service API call is returned unparsed
```

------------------------------------------------------------------------------------------------------------------------------------------

# Auth APIs

## API Keys

### API Key Generation

Endpoint: ```/api/generate```

Request Parameters:
```
host : Host which will be used to access the APIs
```

Response
```
The API key generated for the host
```

### API Key Validation

Endpoint: ```/api/validate```

Request Parameters:
```
api : The API key to validate
host : Host for which the API key was generated
```

Response
```
{
    status : TRUE if api key is successfully validated, FALSE otherwise
}
```

------------------------------------------------------------------------------------------------------------------------------------------

## Cab Details

Endpoint: ```/cabs/:cab```

Endpoint Parameters
```
:cab : This can be replaced by any cab service such as [ola, uber, meru, tfs] and 
[all] that returns the aggregated response for all the cab services
```
If ```:cab``` is replaced by ```all```, then the aggregated response for all the cab services is returned. This is currently being used for Taxistop production calls.

If ```:cab``` is replaced by any cab service such as ```ola | uber | tfs | meru```, then the response for that service is returned. Note: This is available only in the development environment and is currently restricted in production.

Request Parameters
```
lat : Latitude;
lng : Location
i : Used for validation, Usage not decided yet :P
```

Respose for individual Service
```
status : TRUE if request succeeds, FALSE otherwise
service : Cab service to which the reponse belongs - [OLA | UBER | MERU | TFS]
cabs : {
    cab_category : [ { 
        lat : Latitude, 
        lng : Longitude 
    }], ...
}, --< Contains array objects where cab_category is the Cab Type - Mini, Sedan etc - Max 5 cabs of each category
cabEstimate : [{
         available : TRUE is available, FALSE otherwise,
         type : cab service name [OLA | UBER | MERU | TFS],
         duration : duration in minutes,
         distance : distance in kms,
         name : Cab Type name, which is one of the cab_categories
    },...
]
```

Response for the ```all``` endpoint is the  aggregated response of all the services in the following format
```
cabs : {
    CAB_SERVICE : {
        CAB_CATEGORY : [
            { 
                lat : Latitude, 
                lng : Longitude 
            }, ...
        ], ...
    } --> CAB_SERVICE is  [OLA | UBER | MERU | TFS]
}, --> Contains array objects where CAB_CATEGORY is the Cab Type - Mini, Sedan etc - Max 5 cabs of each category
cabEstimate : [
    {
         available : TRUE if available, FALSE otherwise,
         type : cab service name [OLA | UBER | MERU | TFS],
         duration : duration in minutes,
         distance : distance in kms,
         name : Cab Type name, which is one of the cab_categories
    }, ...
]
```

------------------------------------------------------------------------------------------------------------------------------------------

## Cab Cost Details

Endpoint: ```/cabs/:cab/cost```

Endpoint Parameters
```
:cab : This can be replaced by any cab service such as [ola, uber, meru, tfs]
```

Request Parameters
```
srcLat : Source Latitude 
srcLng : Source Longitude
destLat : Destination Latitude 
destLng : Destination Longitude
```

Response
Uber - 
```
status : TRUE if request succeeds, FALSE otherwise
service : Cab service to which the reponse belongs - [OLA | UBER | MERU | TFS]
prices : [
    {
        name: Cab Type,
        available: TRUE is available, FALSE otherwise,
        duration: duration in minutes,
        distance: distance in kms,
        multiplier: Peak Time Fare multipler ex. 1.5,
        low_estimate: Lowest fare estimate,
        high_estimate: Highest fare estimate
    }, ...
]
```

------------------------------------------------------------------------------------------------------------------------------------------

## Cab Service Login

Endpoint: ```/login/service/:serviceName```

Endpoint Parameters
```
:serviceName : This can be replaced by the cab service such as [ola, uber, meru, tfs] for logging into that service
```

Request Parameters
```
email : User Email
phone : Users registered phone number
password : Encrypted password of the user - If the service does not require password encryption, 
then for security we will encrypt it in the Client side and decrypt it on the server side
```

Response:
```
status : TRUE if request succeeds, FALSE otherwise
service : Cab service to which the reponse belongs - [OLA | UBER | MERU | TFS]
userId : User Id that will be stored for futture transactions by the user
referralCode : User referral code
walletAmount : Amount stored in User wallet
```

------------------------------------------------------------------------------------------------------------------------------------------

## Booking

Endpoint: ```/booking/:cab/:bookingStatus```

Endpoint Parameters
```
:cab : This can be replaced by any cab service such as [ola, uber, meru, tfs]
:bookingStatus : This can take 2 values - [create | cancel]
```

### Create Booking

Endpoint: ```/booking/:cab/create```

Request Parameters:
```
srcLat : Source Latitude 
srcLng : Source Longitude
srcAddr : Source Address;
destLat : Destination Latitude 
destLng : Destination Longitude
destAddr : Destination Address
carType : Car Type | Mini/Sedan
userId : User Id
```

Response
```
bookingId: Booking Id of the request
```

### Cancel Booking

Endpoint: ```/booking/:cab/create```

Request Parameters:
```
reason : reason for cancelling booking;
bookingId : Booking Id
userId: User Id
```

Response
```
```

------------------------------------------------------------------------------------------------------------------------------------------

## Sample API requests

### Development
```
http://localhost:3000/cabs/tfs?lat=12.909502699999999&lng=77.61117200000001
http://localhost:3000/cabs/uber?lat=12.909502699999999&lng=77.61117200000001
http://localhost:3000/cabs/ola?lat=12.909502699999999&lng=77.61117200000001
http://localhost:3000/cabs/meru?lat=12.909502699999999&lng=77.61117200000001
```

### Production
```
http://localhost:3000/cabs/all?lat=12.909502699999999&lng=77.61117200000001
```