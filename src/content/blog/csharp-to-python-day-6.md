---
title: "From C# Tech Lead to Forward Deployed Engineer: Day 6 - Building a policy ingest service end to end"
description: "File uploads, SQLModel, Postgres, Docker, pandas and Testcontainers: turning a Day 5 parser into a small production-shaped service, and the design decisions along the way."
pubDate: 2026-11-02
draft: false
---

[Day 5](./csharp-to-python-day-5) ended with a function that parses a broker's policy file and collects an error for every bad line. Day 6 turned it into a real service: brokers upload a file, valid policies go into Postgres, and every rejected line comes back with a reason.

It's the kind of small, complete thing a Forward Deployed Engineer builds in a customer's first week, and nearly every step involved a design decision rather than just code.

## The upload endpoint

FastAPI's `UploadFile` is ASP.NET Core's `IFormFile`:

```python
@app.post("/ingest/policies", response_model=IngestResult)
async def ingest_policies(file: UploadFile, response: Response):
    content = await file.read()
    text = content.decode("utf-8")
    records, errors = parse_policy_lines(text)

    if not records and errors:
        response.status_code = 422

    return IngestResult(accepted=len(records), rejected=len(errors), errors=errors)
```

The Day 5 parser plugged in without changes. Because it knew nothing about HTTP, it was easy to reuse. That's the payoff of keeping business logic separate from the framework.

### Decision 1: what status code for a file with nothing valid?

A file with *some* good lines clearly gets 200. But what if **every** line fails? I went with **422**: nothing was stored, and client systems that only check status codes will notice the total failure. The trade-off is that the status now depends on the data, so clients still need to check `rejected` for partial failures. The documented rule: *200 if at least one policy was accepted; 422 if none were.*

Declaring a `response: Response` parameter lets you change the status code while still returning the same body, so the broker always gets the full error list.

`if not records and errors` was new to me. In Python, empty collections count as `False`, and `not` binds tighter than `and`, so it reads as `records.Count == 0 && errors.Count > 0`.

### Decision 2: what if someone uploads a PDF?

`content.decode("utf-8")` raises `UnicodeDecodeError` on binary data. Nothing caught it, so a broker's mistake came back as a **500**, which tells them the server is broken. There are two checks, from cheapest to most thorough:

```python
if file.content_type not in ALLOWED_TYPES:
    raise HTTPException(status_code=415, detail="Unsupported file type ...")

try:
    text = content.decode("utf-8")
except UnicodeDecodeError:
    raise HTTPException(status_code=422, detail="File is not valid UTF-8 text.") from None
```

The declared content type comes from the client and can be wrong: anyone can rename `data.xlsx` to `data.txt`. So it gives a fast, friendly error for the common case, and decoding is the check that can't be bypassed.

Uploading a file in tests uses `files=`, like `MultipartFormDataContent`:

```python
client.post("/ingest/policies", files={"file": ("policies.txt", content, "text/plain")})
```

## Storing policies with SQLModel

SQLModel combines Pydantic and SQLAlchemy, so one class is both the DTO and the EF Core entity:

```python
class PolicyRecord(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    policy_id: str = Field(index=True, unique=True)
    holder: str
    premium: Decimal = Field(max_digits=10, decimal_places=2)
    start_date: date
```

- `DATABASE_URL` comes from an environment variable, with a SQLite file as the default, like reading a connection string from configuration.
- `SQLModel.metadata.create_all(engine)` is `EnsureCreated()`. It creates missing tables but **never alters existing ones**. Real schema changes need migrations, and Alembic is Python's equivalent of EF migrations.
- A **`lifespan`** function runs startup code once, like the setup in `Program.cs` before `app.Run()`.

### `yield` isn't C#'s `yield return`

```python
def get_session():
    with Session(engine) as session:
        yield session
```

My first guess was that this returns rows one at a time, as `yield return` would in C#. It doesn't. FastAPI runs the function up to the `yield`, passes the session into the endpoint, **pauses** until the request finishes, then resumes, and the `with` block closes the session. One session per request, closed at the end: that's `AddScoped` for a `DbContext`.

Saving looks like EF Core:

```python
session.add_all([PolicyRecord(**record) for record in records])   # AddRange
session.commit()                                                   # SaveChanges
```

`**record` unpacks a dict into named arguments: `PolicyRecord(**{"policy_id": "P1", ...})` is `PolicyRecord(policy_id="P1", ...)`.

### The bug: no commit

My first version returned `accepted: 2`, but `GET /policies` came back empty. I'd forgotten `session.commit()`, so the staged rows were thrown away when the session closed. It's the same as forgetting `SaveChanges()`: no error, no data. It's also a reminder that **tests should check what ends up in the database, not just the response.**

### Tests get their own database

My tests were writing to the real `policies.db` file. The fix was the Day 4 pattern again, `dependency_overrides`, this time with an in-memory SQLite database:

```python
engine = create_engine(
    "sqlite://",                  # in memory: gone when the engine is
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,         # one shared connection, or each gets its own empty database
)
SQLModel.metadata.create_all(engine)
ingest_app.dependency_overrides[get_session] = get_test_session

with TestClient(ingest_app) as client:    # `with` is needed for lifespan to run
    yield client
```

## Decision 3: duplicate policies

Uploading the same file twice stored everything twice. My first idea was to make `policy_id` the primary key. A better version is to keep a surrogate `id` and add a **unique constraint** on `policy_id`, because in some insurers' systems a renewal or mid-term adjustment reuses the policy number. Whether a policy number is unique is **a question for the business**, not a technical decision.

Then the behaviour has to be chosen:

| Option | Fits when |
| --- | --- |
| Reject duplicates, keep the rest | Brokers re-send overlapping files |
| Reject the whole file (409) | Files must be imported exactly once |
| Update existing (upsert) | The file is the latest truth |

I chose the first. The service asks the database which ids already exist (one query with `IN`), catches repeats within the same file using a `set`, and saves only the new ones. The unique constraint stays as a **safety net**: if two uploads arrive at the same moment, both can pass the check in code, so the database raises an `IntegrityError`, which becomes a **409** asking the broker to retry rather than a 500.

One bug slipped in: my 422 rule still checked `records` (what was **parsed**) instead of `new_records` (what was **saved**), so a file that was entirely duplicates returned 200. The test I wrote for it caught exactly that.

## Postgres in Docker

Switching databases really was configuration only: a `compose.yaml` with `postgres:17`, the `psycopg` driver, and a new `DATABASE_URL`.

My first connection failed with *password authentication failed*. The two usual causes on Windows:

1. **A locally installed Postgres already using port 5432**, so the app connects to the wrong server. Mapping the container to `5433:5432` avoids it.
2. **The credentials only apply the first time a volume is created.** `docker compose down -v` resets it.

### `localhost` inside a container

When the app runs on my machine, the URL uses `localhost`. When the app itself runs in a container, it has to be `db`, the Compose service name. **Inside a container, `localhost` is the container itself**, not your computer. Compose gives every service a DNS name on a shared network, the same idea as Kubernetes Service names on EKS.

| App runs... | Host | Port |
| --- | --- | --- |
| On my machine | `localhost` | the host port (5432 or 5433) |
| In a container | `db` | the container port (5432) |

### The Dockerfile

```dockerfile
FROM python:3.13-slim
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/
WORKDIR /app
COPY pyproject.toml uv.lock README.md ./
RUN uv sync --frozen --no-dev --no-install-project
COPY src ./src
RUN uv sync --frozen --no-dev
CMD ["uv", "run", "--no-sync", "fastapi", "run", "src/fde_practice/ingest_api.py", "--host", "0.0.0.0", "--port", "8000"]
```

- Dependencies are installed **before** copying the source, so Docker caches that slow layer, the same reason .NET Dockerfiles run `dotnet restore` before `COPY . .`.
- `--host 0.0.0.0` is essential. The default, `127.0.0.1`, only accepts connections from inside the container.
- `.dockerignore` keeps the Windows `.venv` out of the Linux image.
- In Compose, `depends_on` with `condition: service_healthy` makes the app wait for Postgres's healthcheck.

## A pandas summary, and when not to use pandas

`GET /policies/summary` returns the policy count and total premium per start month. A pandas DataFrame is an in-memory table, like a `DataTable` with LINQ built in:

```python
df = pd.DataFrame([policy.model_dump() for policy in policies])
df["month"] = pd.to_datetime(df["start_date"]).dt.strftime("%Y-%m")
df["premium_pence"] = df["premium"].map(lambda premium: int(premium * 100))

grouped = df.groupby("month", as_index=False).agg(
    policy_count=("policy_id", "count"),
    premium_pence=("premium_pence", "sum"),
)
```

Two lessons:

- **pandas is built around floats, and money mustn't be a float.** Working in integer minor units (pence) keeps totals exact, which is what payment systems do. A test checks that `0.10 + 0.20` comes out as exactly `0.30`.
- **NumPy types leak out.** `numpy.int64` looks like an int, but FastAPI can't serialise it to JSON. Convert at the boundary with `int(...)`.

The honest answer, though: **in production this summary belongs in SQL.** The data is already in Postgres and the aggregation is simple, so the database should do it instead of pulling every row into the app's memory. pandas earns its place for data from files or several sources, complex reshaping, and exploratory analysis.

## Testing against real Postgres

The fast tests use SQLite, but SQLite and Postgres differ in types, decimals and constraint behaviour. Even formatting a date as `"2026-09"` uses `strftime` in one and `to_char` in the other. So a few integration tests run against a real Postgres container using **Testcontainers**:

```python
@pytest.fixture(scope="session")          # one container for the whole run
def postgres_url():
    with PostgresContainer("postgres:17", driver="psycopg") as postgres:
        yield postgres.get_connection_url()
```

Each test drops and recreates the tables, so tests stay independent while sharing one container. A pytest marker lets the slow tests be skipped:

```bash
uv run pytest -v -m "not integration"   # fast feedback while coding
```

## The README as a case study

The last step was a README written for a customer rather than a developer: the problem, what the service does, **every design decision with its reason**, how to run and test it, and what I'd do next (structured errors instead of strings, Alembic migrations, moving the summary into SQL, streaming large uploads). In an interview, the design decisions are what get discussed, so they need to be written down and explainable.

## What I learned

- Keep business logic free of framework code, and reuse comes for free.
- Status codes are a design decision: describe the outcome from the client's point of view.
- Client-supplied metadata like content type is a hint, not a guarantee.
- SQLModel is DTO plus entity; a `yield` provider gives a session per request, like a scoped `DbContext`.
- Forgetting `commit()` fails silently, so tests should check the database.
- Uniqueness rules are business questions; database constraints are the safety net.
- Inside a container, `localhost` means the container.
- Cache dependency layers in Dockerfiles, and bind to `0.0.0.0`.
- Keep money out of floats, and convert NumPy types at the boundary.
- Compute where the data lives, and test on the engine you run in production.

## Next

Week 2: calling LLM APIs from Python, starting with system prompts, tokens, stop reasons and cost.

Code for this post:

- [ingest_api.py](https://github.com/ishnetcode/fde-practice/blob/day-6/src/fde_practice/ingest_api.py)
- [database.py](https://github.com/ishnetcode/fde-practice/blob/day-6/src/fde_practice/database.py)
- [compose.yaml](https://github.com/ishnetcode/fde-practice/blob/day-6/compose.yaml)
- [Dockerfile](https://github.com/ishnetcode/fde-practice/blob/day-6/Dockerfile)
- [tests/](https://github.com/ishnetcode/fde-practice/tree/day-6/tests)
- [README](https://github.com/ishnetcode/fde-practice/blob/day-6/README.md)
