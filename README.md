# SocialAI

SocialAI is a Go backend from the bootcamp SocialAI project. It supports user authentication, media post upload, post search, and post deletion using Elasticsearch and Google Cloud Storage.

## Features

- User signup and signin
- JWT-protected APIs
- Media upload endpoint
- Search posts by user or keyword
- Delete posts by id
- Elasticsearch persistence
- Google Cloud Storage media storage
- CORS support

## Tech Stack

- Go
- Gorilla Mux
- JWT middleware
- Elasticsearch
- Google Cloud Storage
- Google App Engine flexible environment

## Configuration

Update `constants/constants.go` before running against real cloud services:

```go
ES_URL = "https://YOUR_GCE_INTERNAL_IP_ADDRES:9200"
ES_USERNAME = "YOUR_ELASTICSEARCH_USERNAME"
ES_PASSWORD = "YOUR_ELASTICSEARCH_PASSWORD"
GCS_BUCKET = "socialai-laura-storage"
```

You also need Google Cloud credentials available in your local or deployment environment for GCS access.

## Run Locally

Install dependencies:

```bash
go mod download
```

Build:

```bash
go build ./...
```

Run:

```bash
go run main.go
```

The server runs on `http://localhost:8080`.

## API Endpoints

- `POST /signup`
- `POST /signin`
- `POST /upload`
- `GET /search`
- `DELETE /post/{id}`
