# API Testing Demo: Postman + Newman

REST API test suite for the public [Restful-Booker](https://restful-booker.herokuapp.com/apidoc/index.html) service. The tests are a Postman collection, run headless with Newman locally and in GitHub Actions.

## What is covered

| Area | Checks |
| --- | --- |
| Health | `GET /ping` returns 201 |
| Auth | Token is issued for valid credentials; bad credentials return no token |
| Create | `POST /booking` returns an id, echoes the payload, responds in under 3 s |
| Read | `GET /booking/{id}` matches the created data, JSON content type, expected field set |
| List | `GET /booking` includes the new id |
| Update | `PUT` (full) and `PATCH` (partial) change only what they should |
| Authorization | `PUT` without a token returns 403 |
| Delete | `DELETE` returns 201, then `GET` returns 404 |

The requests run in order and share state through collection variables (`token`, `bookingId`), so each run creates and removes its own booking.

## Run it

```bash
npm install
npm test
```

A JUnit report is written to `reports/junit.xml`. Base URL and credentials live in `environments/restful-booker.postman_environment.json`.

You can also import `collections/restful-booker.postman_collection.json` into Postman.

## CI

`.github/workflows/api-tests.yml` runs the suite on every push and pull request and uploads the JUnit report as an artifact.

## Notes

- The target is a shared public sandbox, so occasional slowness or resets are possible. The suite creates its own data and does not depend on existing bookings.
- Restful-Booker returns HTTP 200 with a `reason` field for bad credentials instead of 401. The test documents that behavior.

## Stack

Postman collection (v2.1), Newman, Node.js 20, GitHub Actions.
