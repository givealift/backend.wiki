# CITY

## GET

### ../city/list
List all cities informations.

## PUT

### ../city/update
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
