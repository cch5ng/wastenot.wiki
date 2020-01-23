brainstorm of possibilities

* use react select/creatable option so when a user starts to input a shopping list item, it is going to offer up the closest options by default but the user can still type something new inside

   * possibly set up a training test where the user inputs a sample shopping list or 2 at the very beginning and then goes through a mapping/training validation process

      * enter the shopping list item and there should be a react select component for that row which automatically selects the best match but the user can change it and save the mapping or user can select no match or user can set a manual expiration date?

      * if this method is used, then probably mappings need to be saved to the database; would that also mean that the expiration dates need to be saved to the database

   * what if there is a partial match but it is still not accurate? should the user need to validate that?

   * what if majority of what they buy doesn't have a substring match with expiration rule but there are still mappings? how to deal with that

* highest substring match

* highest number of common words match

* there should be an alternative matching method like maybe I should store a list of alternate keywords

   * so the matching algorithm should first do highest substring match and if there is no match, then do a keywords match (substring on keywords)

   * but if each expiration category has its own array of keyWords, this is not really an efficient method of lookup; I feel like I need another data structure with just a flat array of keywords to do a faster lookup against the expiration categories; not sure if this should be in a database or in something more static like redis

   * look a little into: https://stackoverflow.com/questions/10558465/memcached-vs-redis

   * https://devcenter.heroku.com/articles/heroku-redis

   * https://elements.heroku.com/addons/heroku-redis

   * https://redis.io/

* also want to consider how to allow matching for frozen items vs refrigerated items

