# Welcome to the FoosballUnity wiki!

Quick introduction / getting started:

1: Use the database setup and XAMPP setup etc from https://github.com/tarcom/NykreditBF/wiki (but rename the database to "nykreditfoosballunity")

2: Get the server up and running by using the TableSoccerREST from the fork on https://github.com/nlkolbe/TableSoccerREST  (see the Wiki on https://github.com/RobbingDaHood/TableSoccerREST/wiki)

3: Be sure that you have NodeJS, NPM etc. running. (Maybe follow the guide on https://angular.io/docs/ts/latest/guide/setup.html to get a simple Angular 2 project up and running)

4: Install Angular-CLI (https://github.com/angular/angular-cli) as described on https://github.com/angular/angular-cli/blob/master/README.md#installation

5: Download this project (FoosballUnity) and get it running by using "ng serve" in a command window. The client will then be accessible on http://localhost:4200/ and can be used, if the database is setup, the rat pack server in running on port 5050 etc. (In some situations Google Chrome may have a problem due to CORS security, but I haven't seen them in a while, so they are probably now relevant anymore).

6: Alter the table tbl_players so it get an extra column, which must be "   `registeredRFIDTag` text NOT NULL   "

(If the instructions above have been followed, but something isn't working, please contact me (Nikolaj))
