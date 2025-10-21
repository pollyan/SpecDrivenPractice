# Quickstart: Like Products (client-side default)

1. Ensure dependencies are installed:

```bash
npm install
```

2. Initialize the database (no server-side likes by default):

```bash
npm run init-db
```

3. Run tests:

```bash
npm test
```

4. Start the app:

```bash
npm start
```

5. Open http://localhost:3000 and try the Like button on any product. Anonymous likes are stored
   in localStorage under the key `productlist.likes` by default (client-side behavior).

6. To later switch to server-side persistent likes, pick Clarification Q1:A and see `data-model.md`
   for migration notes and the `contracts/openapi-like-products.yaml` for endpoint examples.
