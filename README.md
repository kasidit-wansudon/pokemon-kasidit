# pokemon-kasidit

A practice project from September 2023: showing Pokémon from a public GraphQL API with Apollo Client in the Next.js 13 app directory. It is not maintained.

It started from the CodevoWeb tutorial [How to Setup and Use Apollo Client in Next.js 13 App Directory](https://codevoweb.com/setup-and-use-apollo-client-in-nextjs-13-app-directory/); the Pokémon page was added on top.

## Run

Needs Node.js 18 or newer and Yarn 1. The `pnpm-lock.yaml` is out of date, use Yarn.

```bash
yarn install --frozen-lockfile
yarn dev
```

Open http://localhost:3000. `yarn build` makes the production build.

- `/client-side`: starts at 0; each press on "increment" loads one more Pokémon from https://graphql-pokemon2.vercel.app.
- `/server-side`: does not work. The address in `src/lib/client.ts` is not a GraphQL server.

There are no tests. Next.js 13.4.2 has known security problems, update it before putting this online.
