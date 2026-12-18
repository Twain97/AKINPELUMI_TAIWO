# Akinpelumi_Taiwo

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur) + [TypeScript Vue Plugin (Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.vscode-typescript-vue-plugin).

## Customize configuration

See [Vite Configuration Reference](https://vitejs.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```

### Lint with [ESLint](https://eslint.org/)

```sh
npm run lint
```

## GraphQL schema report

Run a read-only introspection report for the site's GraphQL endpoint:

```sh
npm run graphql:report
```

The default endpoint is `https://www.fisiho.com.mx/api/graphql`. To use another endpoint, set `GRAPHQL_URL`. For an endpoint that requires a bearer token, set `GRAPHQL_TOKEN`; keep tokens out of source control and shell history. HTTP is rejected by default; `GRAPHQL_ALLOW_HTTP=1` explicitly permits it. `GRAPHQL_TIMEOUT_MS` sets the request timeout (default 15000).

The report prints schema type counts, root operation fields, and checkout/payment/storefront/redirect mutation candidates with argument and return types. It only sends an introspection query; it does not call application operations or access records. Schema visibility alone does not establish whether data is exposed.

To run the limited unauthenticated access check, use `npm run graphql:report -- --access-check`. This checks public shop metadata and whether a customer lookup with an empty access token returns a customer. It does not test access to existing customer records, orders, carts, or object-level authorization.
