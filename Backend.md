Star Sandwich's backend is a Node.js (14) API running on AWS lambda (routed via API Gateway REST, proxy). Typescript is used as the language, and it is bundled using webpack (webpack.config.js is where the magic happens).

MongoDB is used to host the data. The free tier is sufficient since there is no user data stored and only the database of the stars which is unchanging.

* [Architecture](https://github.com/joshrap67/StadSandwich/wiki/Architecture)