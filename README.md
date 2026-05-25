# go-test2

Go Test

## Run locally

```bash
go run .
```

## Docker

```bash
docker build -t go-test2 .
docker run -p 3000:3000 go-test2
```

## Endpoints

| Method | Path      | Description  |
|--------|-----------|--------------|
| GET    | `/`       | Service info |
| GET    | `/health` | Health check |
