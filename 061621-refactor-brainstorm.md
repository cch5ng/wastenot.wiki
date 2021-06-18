## everything that could be refactored

* modern redux

* typescript

* component library (skim emotion to see what it looks like)

* tests (try to learn cypress since it seems more popular than react testing library or similar in concept)


## what should be refactored first

* clean up components that are unnecessary (think the template concept is redundant since it is possible to copy existing lists)

* decide which components should be broken out

* use redux for app store (rather than context)

   * this may require upgrading to another version react/redux


## what should take some time to figure out

* category mapping to expiration

* I don't remember where the default drop down list options are coming from the new shopping list form (think it is saved in case the user runs the mapping test)

   * test what happens if the mapping test is never run

