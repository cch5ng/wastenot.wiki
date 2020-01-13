JSON/JS object

* name (str)
* refrigerator expiration (str, # of days)
* freezer expiration (str, # of months or number of days and convert to months on display?)

------

expiration dates sometimes are a date range and so should be stored as strings(?)

this adds another layer of complication because it would require conversion from string to a number value in order to calculate the expiration date/time stamp