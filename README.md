# Simple Books API tests

[![API tests](https://github.com/ashifReza/simplebookapi-apiTesting-postman/actions/workflows/api-tests.yml/badge.svg)](https://github.com/ashifReza/simplebookapi-apiTesting-postman/actions/workflows/api-tests.yml)

A Postman collection that tests the [Simple Books API](https://github.com/vdespa/introduction-to-postman-course/blob/main/simple-books-api.md), run from the command line with Newman and on every push with GitHub Actions.

## What it checks

| Folder | Coverage |
| --- | --- |
| Status and authentication | The API is up, a client can register, and repeated or invalid emails are refused |
| Books | Fields and types of every book, filters, one book in detail, and unknown or invalid values |
| Order lifecycle | Create, read, list, update and delete an order, reading it back after each change |
| Order errors | No token, no book, and a sold-out book |

Every response is also checked for speed and, when it has a body, for JSON.

Each run registers its own client with a throwaway `example.com` address and picks a book that is in stock, so there is nothing to set up.

## Run it

You need [Node.js](https://nodejs.org).

```sh
npx newman run apifolder/bookapi.json
```

Or import `apifolder/bookapi.json` into Postman and run the whole collection in order.
