# A list of ENV vars used by the app

Var name | Example | Description
--- | --- | ---
`githubToken` | `token shfiu232340798fhsf7wf` | Used to authorise API requests to GitHub
`serviceToken` | `let-apps-be-safe` | Used to authorise some requests to the app (PUT, POST, DELETE)
`GITHUB_CLIENT_ID` | `c50f8973h63c802d5b8e8` | Used for oauth2
`GITHUB_CLIENT_SECRET` | `9205fb7723h8dj7cdba0a627978c85565f2d30e35` | Used for oauth2
`DSN` | `https://1892d:219fda@sentry.io/131144` | Used for Sentry integration
`NODE_ENV` | `dev|production|test` | Used to enable advanced logging
`mlabUrl` | `mongodb://localhost:2707/redportal` | Used for mongodb connection with Mongoose`