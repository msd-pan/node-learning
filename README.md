# Express storefront exercises

This repository follows the development of a server-rendered shop. The default branch covers products, a shopping cart, accounts, orders and PDF invoices. The other branches contain separate experiments with REST, testing, React and TypeScript.

## Follow a request

1. [app.js](app.js) connects Express to MongoDB and registers sessions and routes.
2. [Shop routes](routes/shop.js) dispatch requests to the [shop controller](controllers/shop.js).
3. [Models](models/) describe the data. [EJS views](views/shop/) render the results.

## Local setup

Read the code first. This is a historical course exercise with older dependencies and an unfinished checkout. Keep it off the public internet and use only disposable test data.

- Install the locked dependencies with `npm ci`. The manifest records the original Node version.
- Copy [.env.example](.env.example) to `.env`. Set a MongoDB connection string for an isolated database and a fresh random session secret.
- Configure a Postmark test server and sender, and a matching pair of Stripe test keys. Startup checks for missing values before connecting.
- Run `npm start` from this directory. The default port is 3000. The sample HTTP listener has no TLS termination.

Keep credentials, certificates and generated invoices out of Git. Never reuse values from historical revisions. Treat the checkout code as an integration exercise and do not submit real payments.
