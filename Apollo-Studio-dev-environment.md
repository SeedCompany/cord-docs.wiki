# Setup Apollo Studio to connect to your local dev GraphQL API
1. Go to Apollo Studio [here](https://studio.apollographql.com/org/seed-company/graphs)
2. Click the `+ New Graph` button.
3. Name it `CORD / dev`, click on the `Development` button, then add your local GraphQL url, usually `http://localhost:3000/graphql`. Click `Create Graph`.
4. Run the Session query to grab the token. $sessionBrowser should be falsy.
![Session Query](https://raw.githubusercontent.com/wiki/SeedCompany/cord-api-v3/img/studio-session.png)

5. Add token to a new Header. Your key will be `Authorization` and your value with be `Bearer {token}`.
![Session Token](https://raw.githubusercontent.com/wiki/SeedCompany/cord-api-v3/img/studio-token.png)