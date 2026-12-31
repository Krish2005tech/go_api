# go_api

A small calculator API in Go, built to learn `net/http`. The arithmetic is simple on purpose. The interest is in what surrounds it: middleware, structured logging, CORS and rate limiting.

## Run it

Needs [Go](https://go.dev/dl/) 1.24.3 or newer.

```sh
git clone https://github.com/Krish2005tech/go_api.git
cd go_api
go run server.go
```

The server listens on http://localhost:8080.

## Endpoints

Every endpoint takes a `GET` request with a JSON body.

| Path | Body |
|---|---|
| `/add`, `/subtract`, `/multiply`, `/divide` | `{"a": 10, "b": 4}` |
| `/calculate` | `{"a": 10, "b": 4, "op": "add"}` |

`op` is `add`, `subtract`, `multiply` or `divide`.

```sh
curl -X GET http://localhost:8080/calculate -d '{"a": 10, "b": 4, "op": "multiply"}'
```

```json
{"result":40}
```

In Windows Command Prompt, write the body as `"{\"a\": 10, \"b\": 4, \"op\": \"multiply\"}"`.

| Status | When |
|---|---|
| 400 | Invalid JSON, a missing or unknown `op`, or division by zero |
| 405 | Any method other than `GET` |
| 429 | Too many requests |

## How it works

Each request passes through three layers before its handler:

1. **Rate limiter:** a token bucket per client, with a burst of 5 and then one request every 5 seconds. Clients idle for 3 minutes are forgotten.
2. **Logger:** writes the method, path and IP address to `server.log` using `log/slog`.
3. **CORS:** allows every origin.

All the code is in `server.go`. My notes on `net/http` are in `notes.txt`.

## Known limits

- Numbers are integers, so `10 / 4` gives `2`.
- `GET` requests with a body are unusual, and browsers' `fetch` cannot send them. `POST` would be the better choice.
- Without an `X-Forwarded-For` header, the rate limiter identifies a client by address and port, so each new connection gets a fresh allowance. It also trusts that header, which a client can fake.
