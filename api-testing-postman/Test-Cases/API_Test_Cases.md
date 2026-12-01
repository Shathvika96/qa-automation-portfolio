# API Test Cases – Restful Booker

**Project:** Restful Booker API Testing  
**Tool:** Postman  
**Base URL:** https://restful-booker.herokuapp.com  
**Test Type:** Functional, Positive, Negative, and API Response Validation

## 1. GET – Retrieve Bookings

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| GET_001 | Retrieve all bookings | API returns 200 OK and a JSON array containing booking IDs | 200 OK; JSON array returned | Pass |
| GET_002 | Retrieve booking using a valid ID | API returns 200 OK with booking details | 200 OK; booking details returned | Pass |
| GET_003 | Retrieve booking using a non-existing ID | API returns 404 Not Found | 404 Not Found | Pass |
| GET_004 | Verify booking response fields and data types | Response contains required fields with appropriate data types | Required fields and types validated | Pass |
| GET_005 | Verify a newly created booking | API returns the newly created booking details | 200 OK; booking details matched | Pass |

## 2. POST – Create Booking and Authentication

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| POST_001 | Create a booking with valid data | API creates booking and returns a booking ID and booking details | 200 OK; booking ID and details returned | Pass |
| POST_002 | Create booking without firstname | API should handle missing required data gracefully with an appropriate client error | 500 Internal Server Error observed | Observed |
| POST_003 | Generate authentication token using valid credentials | API returns 200 OK and an authentication token | 200 OK; token returned and saved automatically | Pass |

## 3. PUT – Full Booking Update

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| PUT_001 | Update an existing booking with valid data and authentication | API returns 200 OK with updated booking details | 200 OK; updated details returned | Pass |
| PUT_002 | Update booking using an invalid or missing authentication token | API rejects the request with an authorization error | 403 Forbidden observed during testing | Observed |

## 4. PATCH – Partial Booking Update

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| PATCH_001 | Update selected booking fields | API returns 200 OK with updated values | 200 OK; updated values returned | Pass |
| PATCH_002 | Verify fields not included in PATCH remain unchanged | Unmodified fields retain their original values | Unmodified fields verified | Pass |

## 5. DELETE – Delete Booking

| Test Case ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| DELETE_001 | Delete an existing booking with valid authentication | API successfully deletes the booking | Successful deletion observed | Pass |
| DELETE_002 | Retrieve a booking after deletion | API returns 404 Not Found | 404 Not Found | Pass |
| DELETE_003 | Delete an already deleted booking | API should reject the repeated deletion appropriately | 405 Method Not Allowed observed in one execution | Observed |

## 6. Test Execution Summary

| Category | Number of Test Cases |
|---|---:|
| GET | 5 |
| POST | 3 |
| PUT | 2 |
| PATCH | 2 |
| DELETE | 3 |
| **Total** | **15** |

**Note:** The test results represent observed behavior during execution against a publicly available practice API. Results may vary between executions.

The `Observed` status identifies behavior that was encountered and documented but should not automatically be treated as a confirmed defect. Expected behavior should be checked against the API contract before raising a defect.