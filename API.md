# ROUTE

## GET ../route/list
List all routes.


## GET ../route/search?from=CITY_ID$to=CITY_ID&date=yyyy-MM-dd

### example
```
../route/search?from=2&to=4&date=2018-04-10
```

List all routes from city `from` to city `to` on date `date`.


## POST ../route/add
__body__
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
### example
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
Adds route to database.



# CITY

## GET ../city/search/{name}
List cities which starts with _{name}_ ordered by city population.

## GET ../city/list
List all cities informations.

## GET ../city/generate
Generates all cities.

## PUT ../city/update
__body__
```
[
    {
        "name": "CITY_NAME",
        "country": "COUNTRY_NAME",
        "province": "PROVINCE_NAME",
        "cityInfo": {
            "population": POPULATION,
            "citySize": CITY_SIZE_IN_KM_2
        }
    },
    ...
]
```
Updates cities in database.

# User
## POST api/user/signup
`{
  "username":"admin",
  "password":"admin"   
} ` 

## POST api/authenticate
`{
  "username":"admin",
  "password":"admin"   
}`  
_zwraca token_

Header do wszystkich zapytań po zalogowaniu: 
`Authorization : Bearer _TOKEN_ `


## GET  api/facebook/url
_zwraca url pod którego należy przekierować użytkownika przy logowaniu_


