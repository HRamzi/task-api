# Task Management API

A RESTful API built with Laravel 13 and Sanctum authentication.

## Features
- User registration and login with token authentication
- Full CRUD for tasks
- Users can only access their own tasks
- Input validation and error handling
- API Resources for clean JSON responses

## Tech Stack
- Laravel 13
- PHP
- Sanctum
- MySQL

## Endpoints
- POST /api/register
- POST /api/login
- GET /api/tasks
- POST /api/tasks
- GET /api/tasks/{id}
- PUT /api/tasks/{id}
- DELETE /api/tasks/{id}
