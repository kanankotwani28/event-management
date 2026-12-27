# Event Booking Backend with Rate Limiting

A FastAPI service for creating events and booking seats. It never sells more seats than an event has, even when many requests arrive at once, and it limits how fast one client can book.

## Architecture

```mermaid
flowchart TD
    C[Client] --> M{Rate limit middleware<br/>token bucket per IP}
    M -- "/bookings, bucket empty" --> R[429 Too Many Requests]
    M -- allowed --> A[FastAPI routes<br/>main.py]
    A --> S[SQLAlchemy session]
    S --> D[(SQLite by default<br/>PostgreSQL via DATABASE_URL)]
```

## How a booking works

```mermaid
sequenceDiagram
    participant C as Client
    participant API
    participant DB
    C->>API: POST /bookings {event_id, seat_count}
    API->>DB: begin, then read the event with FOR UPDATE
    alt event missing, bad count or too few seats
        API-->>C: 404 or 400
    else seats available
        API->>DB: lower available_seats, insert booking, commit
        API-->>C: 200 Booking_successful
    end
```

## Design decisions

**No overbooking.** The check and the update happen in one transaction.

- On **SQLite** every transaction starts with `BEGIN IMMEDIATE`, so writers take turns. WAL mode and a 5 second busy timeout let waiting requests queue. SQLite ignores `FOR UPDATE`.
- On **PostgreSQL** the session runs at `SERIALIZABLE` isolation and the event row is locked with `FOR UPDATE`.

**Token bucket.** Each client IP gets 5 tokens, refilled at 1 per second. Only `/bookings` is limited.

## Data model

```mermaid
erDiagram
    EVENT ||--o{ BOOKING : has
    EVENT {
        int id
        string name
        int total_seats
        int available_seats
    }
    BOOKING {
        int id
        int event_id
        int seat_count
    }
```

## API

| Method | Endpoint | Body | Description |
|---|---|---|---|
| POST | `/events` | `{"name": "Concert", "total_seats": 100}` | Create an event |
| GET | `/events` | | List events |
| POST | `/bookings` | `{"event_id": 1, "seat_count": 2}` | Book seats (rate limited) |
| GET | `/events/{id}/bookings` | | Bookings for an event |

Interactive docs are at `http://127.0.0.1:8000/docs`.

## Run it

Python 3.13 or newer.

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

## Tests

```bash
python test_concurrency.py   # 500 requests for 100 seats
python stress_test.py        # five capacity and concurrency scenarios
```

On SQLite, all scenarios (up to 1,000 requests from 100 threads) finished with **zero oversold seats**. These scripts call the database layer directly, not the HTTP API, and speed depends on the machine. A burst of 50 booking requests through the API let 5 through and rejected 45.

## Project layout

```
main.py                routes
database.py            engine and isolation settings
model.py               Event and Booking tables
schemas.py             request bodies
rate_limiter.py        token bucket middleware
test_concurrency.py    load test
stress_test.py         scenario sweep
```

## Limitations

- Rate limit buckets live in memory: they reset on restart and are not shared between workers.
- A `SERIALIZABLE` conflict on PostgreSQL is not retried, and no PostgreSQL driver is listed in the requirements. The tests above ran on SQLite only.
- There is no authentication.
