JSON/JS object

* name (str)
* refrigerator expiration (str, # of days)
* refrigerator expiration integer (int, # of days)
* freezer expiration (str, # of months or number of days and convert to months on display?)
* ? freezer expiration integer (int, # of days); right now not handling this

------

Questions

* how to differentiate between whether a food gets stored in refrigerator vs freezer

------

expiration dates sometimes are a date range and so should be stored as strings(?)

this adds another layer of complication because it would require conversion from string to a number value in order to calculate the expiration date/time stamp