# wanted
Get listing of wanted people

```Python
from fbi import wanted
from pprint import pprint

for result in wanted(page_size=10, page=1, sort_order="asc"):
    pprint(result)
```

## Parameters
* `page_size` (int) Number of items to return.
* `page` (int) Page of result listing.
* `sort_order` (str) Valid options; desc, asc
* `person_classification` (str) Valid options; Main, Victim, Accomplice (default: None)

## Returns
a list of result dictionaries
***

# wanted_person
Retrieve information on wanted person

```Python
from pprint import pprint
from fbi import wanted_person

person_info = wanted_person(person_id=<person_id>)
pprint(person_info)
```

## Parameters
* `person_id` (str) ID of wanted person

## Returns
a dictionary of person's information
***

# art_crimes
Get listing of national art theft

```Python
from pprint import pprint
from fbi import art_crimes

for crime in art_crimes(page_size=10, page=1, sort_order="desc"):
    pprint(crime)
```

## Parameters
* `page_size` (int) Number of items to return.
* `page` (int) Page of result listing.
* `sort_order` (str) Valid options; desc, asc

## Returns
a list of result dictionaries
***

# art_crime
Retrieve information on an art crime
```Python
from pprint import pprint
from fbi import art_crime

crime = art_crime(crime_id=<crime_id>)
pprint(crime)
```

## Parameters
* `crime_id` (str) ID of an art crime

## Returns
dictionary of an art crime's information