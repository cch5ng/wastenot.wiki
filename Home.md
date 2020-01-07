Welcome to the wastenot wiki!

## Purpose

Using the wiki to think out the types of logic required (pros/cons or workarounds)

## Storing date timestamps in DB

Seems like the convention is to store time in UTC format

Want to store the time in a standard format but have the capability to get the time in the user's time zone

The postgresql way of doing it seems to be store the date/time using timestamptz format

   * then set the db server timezone `SET timezone = 'America/Los_Angeles';`

   * then when want to get the user's timezone, use given function `timezone(zone, timestamp)`

**Ref**

* https://www.postgresqltutorial.com/postgresql-timestamp/

* https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
