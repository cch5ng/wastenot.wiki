* try connection uri; think something is wrong with connection attempt


* old

   * currently missing the seed_db.js file; is this necessary? 

```
  "scripts": {
    "start": "node ./bin/server",
    "dev": "nodemon ./bin/server",
    "configure": "./bin/configure_db.sh && node seed_db.js",
    "configure-dev": "npm run configure && npm run dev",
    "test": "jest"
  },

```

* issue with current dev environment

   * doesn't work well bc the edb postgres install does not provide a simple way to use psql with a user other than postgres user...

   * for now build the tables manually; this should not be an issue on heroku bc the hosted postgresql would be able to run the scripts OK; but then I'm not testing the scripts locally... (maybe try)

* clean up .env files

   * PGUSER is used by the pg library (node-postgres)

   * not sure why I have dupe server properties like DB_USER and PG_USER; possibly the format like PG_USER is used by heroku's postgresql instance but I don't see the var being used in the code currently

* component library

* typescript

* find additional source(s) for data mapping

* start to research nlp or something similar to teach the system to better map common shopping list items to standard food categories for data mapping

------

client

```
npm WARN deprecated chokidar@2.1.8: Chokidar 2 will break on node v14+. Upgrade to chokidar 3 with 15x less dependencies.
npm WARN deprecated fsevents@1.2.13: fsevents 1 will break on node v14+ and could be using insecure binaries. Upgrade to fsevents 2.
npm WARN deprecated resolve-url@0.2.1: https://github.com/lydell/resolve-url#deprecated
npm WARN deprecated urix@0.1.0: Please see https://github.com/lydell/urix#deprecated

npm notice created a lockfile as package-lock.json. You should commit this file.
npm WARN notsup Unsupported engine for watchpack-chokidar2@2.0.0: wanted: {"node":"<8.10.0"} (current: {"node":"14.4.0","npm":"6.14.5"})
npm WARN notsup Not compatible with your version of node/npm: watchpack-chokidar2@2.0.0

```

------

server

```
npm WARN deprecated chokidar@2.1.8: Chokidar 2 will break on node v14+. Upgrade to chokidar 3 with 15x less dependencies.
npm WARN deprecated request@2.88.2: request has been deprecated, see https://github.com/request/request/issues/3142
npm WARN deprecated fsevents@1.2.13: fsevents 1 will break on node v14+ and could be using insecure binaries. Upgrade to fsevents 2.
npm WARN deprecated har-validator@5.1.5: this library is no longer supported
npm WARN deprecated left-pad@1.3.0: use String.prototype.padStart()
npm WARN deprecated resolve-url@0.2.1: https://github.com/lydell/resolve-url#deprecated
npm WARN deprecated urix@0.1.0: Please see https://github.com/lydell/urix#deprecated
```