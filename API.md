# ROUTE

## GET ../route/list
List all routes.

## POST ../route/add
__body__
```
{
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
