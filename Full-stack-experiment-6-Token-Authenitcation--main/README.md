## Middleware Implementation for Logging and Bearer Token Authentication
# Overview

This project demonstrates how to build and integrate custom middleware functions in an Express.js application. It focuses on implementing a global request logger and securing specific routes using Bearer token authentication. The implementation helps in understanding middleware flow, request validation, and secure route handling in a Node.js backend.

# Objective

Implement middleware for logging HTTP requests with method, URL, and timestamp.

Develop middleware for Bearer token authentication.

Apply the logging middleware globally across all routes.

Create both public and protected routes to demonstrate authentication behavior.

Test the implementation using curl or Postman.

# Implementation Details
# 1. Logging Middleware

This middleware logs details of every incoming request:

HTTP method

Request URL

Timestamp

It runs globally and executes before all route handlers.

# 2. Authentication Middleware

This middleware checks the Authorization header for a valid Bearer token.
Only requests containing the token mysecrettoken are allowed to access protected routes.
Invalid or missing tokens result in an appropriate error response.

# 3. Routes
Public Route: Accessible without authentication.

Protected Route: Requires the correct Bearer token (mysecrettoken).

# Testing
# Using curl

# Public Route:

curl http://localhost:3000/public


# Protected Route without Token:

curl http://localhost:3000/protected


Protected Route with Token:

curl -H "Authorization: Bearer mysecrettoken" http://localhost:3000/protected

# Using Postman

Send a GET request to /public – should return success without any token.

Send a GET request to /protected – should return 401 Unauthorized if no token is provided.

Add a header Authorization: Bearer mysecrettoken – should grant access.

Public Route: Accessible without authentication.

Protected Route: Requires the correct Bearer token (mysecrettoken).
