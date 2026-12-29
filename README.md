# Restful Booker API Testing

## About the project

I tested the Restful Booker API using Postman. I performed manual testing first and then wrote automated tests using JavaScript in Postman.

API: https://restful-booker.herokuapp.com

[API documentation](https://restful-booker.herokuapp.com/apidoc/index.html)

## Test cases

| Test ID | Test case                               | Method | Expected status |
| ------- | --------------------------------------- | ------ | --------------- |
| API-001 | Get all booking IDs                     | GET    | 200             |
| API-002 | Get booking by ID                       | GET    | 200             |
| API-003 | Get booking by nonexistent ID           | GET    | 404             |
| API-004 | Filter bookings by first name           | GET    | 200             |
| API-005 | Create booking                          | POST   | 200             |
| API-006 | Get created booking                     | GET    | 200             |
| API-007 | Create authentication token             | POST   | 200             |
| API-008 | Authentication with invalid credentials | POST   | 200             |
| API-009 | Update booking                          | PUT    | 200             |
| API-010 | Get updated booking                     | GET    | 200             |
| API-011 | Partially update booking                | PATCH  | 200             |
| API-012 | Delete booking                          | DELETE | 201             |
| API-013 | Verify deleted booking                  | GET    | 404             |

## What I tested

- HTTP status codes, response messages and JSON data.
- Creating, retrieving, updating and deleting bookings.
- Valid and invalid authentication.
- Filtering bookings by first name.
- Collection variables to reuse the booking ID and token.
- Verifying the booking before updating or deleting it.

## Test results

I ran all 13 requests together using the Postman Collection Runner.

- Tests passed: 38 out of 38
- Failed: 0
- Errors: 0
- Skipped: 0

![Collection run results](evidence/Collection_Run_All_Tests_Passed.png)

My first collection run had one failed test because the name I was filtering by no longer existed in the shared test data. I resolved this by using a newly created booking to test the filter and verifying that it appeared in the results.

Restful Booker is a shared testing API, so its data can change. Test results and test counts may vary between runs.

## How to run

1. Download and import the [Postman collection](collections/Restful_Booker_API_Testing.postman_collection.json) into Postman.
2. Check that the collection variable `baseUrl` is set to the API URL above. Leave `bookingId` and `token` empty.
3. Open the Collection Runner and run all 13 requests in their saved order.

## Test evidence

[Manual and automated testing screenshots](evidence/)

## Tools used

- Postman
- JavaScript (Postman test scripts)

## Author

Ibtesam Bashir
