# Trips  
The following API endpoints are called using: `http://localhost:3001`


## Get All of the User's Trips
The following API endpoint gets all trips associated with a particular user.  
Endpoint: `/api/trips`  
Method: `GET`

Request Body:
| Parameter   |    Type     |    Description      |
| ----------- | ----------- |----------------------
| userID      | string      | A string representation of the user's unique id

_Example_  
`GET /api/trips`  

Request Body:  
```json
{
    "userID": "USER2"
}
```

Response:  
`200 OK`
```json
[
    {
        "_id": "6080fa3937162e376c9e7270",
        "title": "USA",
        "stops": [
            {
                "_id": "6080fa3937162e376c9e7271",
                "locationName": "LA",
                "startDate": "2021-12-01T00:00:00.000Z",
                "lat": "34.0522",
                "lng": "-118.2437",
                "timeSpent": 10
            },
            {
                "_id": "6080fa3937162e376c9e7272",
                "locationName": "Las Vegas",
                "lat": "36.1699",
                "lng": "-115.1398",
                "timeSpent": 5
            }
        ],
        "userID": "USER2",
        "__v": 0,
        "createdAt": "2021-04-22T04:23:21.582Z",
        "updatedAt": "2021-04-22T04:23:21.582Z"
    }
]
```

Other Status Codes:  
`401 Unauthorised`: When a user id is not provided  


## Retrieve a Single Trip
The following API endpoint gets one trip associated with a particular user when given a trip id.  
Endpoint: `/api/trips/:id`  
Method: `GET`

Request Body:
| Parameter   |    Type     |    Description      |
| ----------- | ----------- |----------------------
| userID      | string      | A string representation of the user's unique id

_Example_  
`GET /api/trips/6080fa3937162e376c9e7270`  

Request Body:  
```json
{
    "userID": "USER2"
}
```

Response:  
`200 OK`
```json
{
    "_id": "6080fa3937162e376c9e7270",
    "title": "USA",
    "stops": [
        {
            "_id": "6080fa3937162e376c9e7271",
            "locationName": "LA",
            "startDate": "2021-12-01T00:00:00.000Z",
            "lat": "34.0522",
            "lng": "-118.2437",
            "timeSpent": 10
        },
        {
            "_id": "6080fa3937162e376c9e7272",
            "locationName": "Las Vegas",
            "lat": "36.1699",
            "lng": "-115.1398",
            "timeSpent": 5
        }
    ],
    "userID": "USER2",
    "__v": 0,
    "createdAt": "2021-04-22T04:23:21.582Z",
    "updatedAt": "2021-04-22T04:23:21.582Z"
}
```

Other Status Codes:  
`401 Unauthorised`: When a user id is not provided  
`404 Not Found`: When a trip with a given id does not exist  
`400 Bad Request`: When the trip id is invalid

## Delete a Trip
The following API endpoint deletes a user's trip when given a trip id.  
Endpoint: `/api/trips/:id`  
Method: `DELETE`

Request Body:
| Parameter   |    Type     |    Description      |
| ----------- | ----------- |----------------------
| userID      | string      | A string representation of the user's unique id

_Example_  
`DELETE /api/trips/6080fa3937162e376c9e7270`  

Request Body:  
```json
{
    "userID": "USER2"
}
``` 

Response:  
`204 No Content`

Other Status Codes:  
`401 Unauthorised`: When a user id is not provided  
`400 Bad Request`: When the trip id is invalid 

## Update a Trip
The following API endpoint updates a trip then given a trip id.  
Endpoint: `/api/trips/:id`  
Method: `PUT`

Request Body:
| Parameter   |    Type     |    Description      |
| ----------- | ----------- |----------------------
| userID      | string      | A string representation of the user's unique id
| trip      | Trip     | A JSON Object representing a Trip

_Example_  
`PUT /api/trips/6080fa3937162e376c9e7271`  

Request Body:  
```json
{
    "userID": "USER2",
    "trip": {
        "title": "Trip 1",
        "description": "First ever trip",
        "stops": [
            {
                "locationName": "Sky City",
                "startDate": "2021-04-01T00:00:00.000Z",
                "lat": "-36.8488",
                "lng": "174.7617",
                "timeSpent": 5
            },
            {
                "locationName": "UOA",
                "lat": "-36.8523",
                "lng": "174.7691",
                "timeSpent": 1
            }
        ],

}
```

Response:  
`204 No Content`

Other Status Codes:    
`401 Unauthorised`: When a user id is not provided  
`404 Not Found`: When a trip with a given id does not exist  
`400 Bad Request`: When the trip id is invalid  

## Create a Trip
The following API endpoint creates a new trip.  
Endpoint: `/api/trips/`  
Method: `POST`

Request Body:
| Parameter   |    Type     |    Description      |
| ----------- | ----------- |----------------------
| userID      | string      | A string representation of the user's unique id
| trip      | Trip     | A JSON Object representing a Trip

_Example_  
`POST /api/trips/`

Request Body:  
```json
{
    "userID": "USER2",
    "trip": {
        "title": "Trip 2",
        "description": "Adding a new Trip",
        "stops": [
            {
                "locationName": "Sky City",
                "startDate": "2021-04-01T00:00:00.000Z",
                "lat": "-36.8488",
                "lng": "174.7617",
                "timeSpent": 5
            },
            {
                "locationName": "UOA",
                "lat": "-36.8523",
                "lng": "174.7691",
                "timeSpent": 1
            }
        ],

}
```  

Response:  
`201 Created`

Other Status Codes:      
`401 Unauthorised`: When a user id is not provided   
  

 