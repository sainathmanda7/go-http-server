# Go HTTP Server

A simple REST API built using Go's net/http package.

## Features

- Create Post (POST /posts)
- Get All Posts (GET /posts)
- Get Single Post (GET /posts/{id})
- Delete Post (DELETE /posts/{id})

## Tech Used

- Go
- net/http
- encoding/json
- sync.Mutex (for concurrency safety)

## How to Run

```bash
go run main.go
