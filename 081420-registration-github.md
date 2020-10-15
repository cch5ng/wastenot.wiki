## requirements

### 3rd party

* passport

   * use the newer library: https://github.com/cfsghost/passport-github#readme

   * http://www.passportjs.org/docs/configure/

   * https://github.com/cfsghost/passport-github/blob/master/examples/login/app.js

   * older one was updated about 3 yrs ago vs 6 months ago

* github

   * need credentials to be able to access github resources (settings > developer ...)

### backend

   * create endpoint that will be consumed by FE, integrating passport

   * create endpoint to handle the cb used by github

   * update env vars

### frontend

   * add a button/section to the login page 