# Bookmarks API

A simple REST API built using Go and the Gin web framework. This project is part of my learning journey with Go, where I explore backend development by building a functional bookmarks management system.

The API supports basic CRUD operations, allowing users to create, view, update, and delete bookmarks.

## Technologies Used

- Go
- Gin Web Framework
- JSON

## Features

- Create a new bookmark
- Get all bookmarks
- Get a bookmark by ID
- Update an existing bookmark
- Delete a bookmark
- Validate request data using struct tags
- Handle HTTP requests and responses

## Getting Started

Clone the repository:

```bash
git clone <repository-url>
cd bookmarks_api
```

Install dependencies:

```bash
go mod tidy
```

Run the application:

```bash
go run .
```

The server will start at:

```text
http://localhost:8080
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /bookmarks | Get all bookmarks |
| GET | /bookmarks/:id | Get a bookmark by ID |
| POST | /bookmarks | Create a bookmark |
| PUT | /bookmarks/:id | Update a bookmark |
| DELETE | /bookmarks/:id | Delete a bookmark |

## What I Learned

- Basics of Go backend development
- Working with the Gin framework
- Creating and handling REST API routes
- Handling JSON data
- Validating request data using struct tags
- Implementing CRUD operations

## Learning Resource

Codynn – Go Backend Development Tutorial

## Author

Sanith R Shetty

GitHub: https://github.com/sanithrshetty15