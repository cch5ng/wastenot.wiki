## data issues

* I'm unaware of comprehensive free resources to create the dictionary of food category/food item to expiration dates

   * the info sources I am aware of are kind of proprietary I think

* the current working dictionary of food category to expiration date is too small to be of practical use

* would like to prioritize adding data in the order (most expensive to least expensive; then most popular to least popular)

## programming issues

* sometimes the mapping that occurs in the setup process is not actually the best mapping

   * utils > map_expiration_dates > getExpirationCategory() is faulty

   * maybe allow for multiple matches but also have something like most popular sorting order for overlapping categories (like raw eggs vs boiled eggs)

   * or just focus on raw, uncooked food expiration dates for this time

* would like to modify the last step of the setup mapping process so that if the match is not great, try to filter the options the users would see

* how to handle the case where the mapping might fail bc the user's terminology might not match the category by any words; but there should still be a relationship there? (edge?)

## ui or usability issues

* the mapping setup process is probably not really clear to the user (what is going on and why is it needed/beneficial)

* the alerts list could get really cluttered so try to think about how to minimize or sort or filter the content for max usefulness