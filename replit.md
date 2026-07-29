# Request Header Parser Microservice

A freeCodeCamp API project built with Node.js and Express.

## How to run

The app starts automatically via the **Start application** workflow (`PORT=5000 node index.js`).

## Endpoints

| Route | Description |
|---|---|
| `GET /` | Landing page with usage instructions |
| `GET /api/hello` | Sample hello endpoint |
| `GET /api/whoami` | Returns the caller's IP address, preferred language, and user-agent string |

### Example `/api/whoami` response

```json
{
  "ipaddress": "::ffff:159.20.14.100",
  "language": "en-US,en;q=0.5",
  "software": "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:50.0) Gecko/20100101 Firefox/50.0"
}
```

## Stack

- **Runtime:** Node.js 20
- **Framework:** Express 4
- **Other:** `cors`, `dotenv`

## User preferences

_None recorded yet._
