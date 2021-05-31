MongoDB is a NoSQL database. Each database has collections, and in those collections are documents. There is only one collection for Star Sandwich: "stars". There was really no need to have a separate collection for constellations since there are only 88 of them, I just hard coded a map of abbreviations to names in one of the data transformation classes.

A basic repository pattern is used. Services perform business logic on the data the repository fetches from the database. There are two repositories:
* [Repositories](https://github.com/joshrap67/StarSandwich/wiki/Repositories)
* [Services](https://github.com/joshrap67/StarSandwich/wiki/Services)