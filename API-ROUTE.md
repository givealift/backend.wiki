
***
# POST ../api/route

## Description:
Adds route to database. Returns response with header: `Location:ADDED_ROUTE_LOCATION`.
## Body:
```
{
       "ownerId" : CURRENT_LOGGED_USER_ID,
        "from" : {
		"city" : {
			"cityId" : CITY_ID
		},
		"street" : "STREET_NAME",
		"buildingNumber" : BUILDING_NAME
	},
	"to" : {
		"city" : {
			"cityId" : CITY_ID
		},
		"street" : "STREET_NAME",
		"buildingNumber" : BUILDING_NAME
	}
	"departureTime" : "yyyy-MM-dd HH:mm"
	"numberOfSeats" : NO_SEATES,
	"numberOfOccupiedSeats" : NO_OF_OCCUPIED_SEATES,
	"price" : PRICE_DOUBLE
	
}
```
## Example:
http://localhost:8080/api/route/
```
{
  	"ownerId" :1, 
        "from" : {
		"city" : {
			"cityId" : 2
		},
		"street" : "street 12",
		"buildingNumber" : 2
	},
	"to" : {
		"city" : {
			"cityId" : 4
		},
		"street" : "street 2",
		"buildingNumber" : 5
	},
	"departureTime" : "2018-04-10 21:30",
  	"numberOfSeats" : 3,
	"numberOfOccupiedSeats" : 0,
	"price" : 40.0
}
```

***

# GET ../api/route/search?from=CITY_ID$to=CITY_ID&date=yyyy-MM-dd

## Description:
List all routes from city `from` to city `to` on date `date`.
## Example:
http://localhost:8080/api/route/search?from=2&to=4&date=2018-04-10


***

# GET ../api/route/ID

## Description:
Returns route with _ID_.
## Example:
http://localhost:8080/api/route/202


***

