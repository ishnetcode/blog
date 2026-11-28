---
title: "From C# Tech Lead to Forward Deployed Engineer: Day 4 - Testing in Python, and the bug my green tests missed"
description: "pytest for a .NET developer: fixtures, dependency overrides, fakes, MockTransport, domain exceptions and ruff. Plus the day every test passed while production returned 500."
pubDate: 2026-11-17
draft: false
---

[Day 3](./csharp-to-python-day-3) ended with a FastAPI CRUD API. Day 4 was meant to be "add some tests". It turned into the most useful day so far, because the tests taught me as much through what they **missed** as through what they caught.

## pytest for an xUnit developer

```bash
uv add --dev pytest
```

`--dev` marks pytest as a development-only dependency. It ends up under `[dependency-groups]` in `pyproject.toml`, and `uv sync --no-dev` leaves it out of production images. It's `devDependencies` in npm, or packages referenced only by a .NET test project.

```python
from fastapi.testclient import TestClient
from api import app

client = TestClient(app)

def test_create_quote_returns_201_and_id():
    response = client.post("/quotes", json=VALID_PAYLOAD)

    assert response.status_code == 201
    assert response.json()["quote_id"] == 1
```

| xUnit / ASP.NET Core | pytest / FastAPI |
| --- | --- |
| `[Fact]` attribute | Function name starting with `test_` |
| `Assert.Equal(201, ...)` | Plain `assert` (pytest shows both sides on failure) |
| `WebApplicationFactory.CreateClient()` | `TestClient(app)` |
| `PostAsJsonAsync` | `client.post(url, json=...)` |

## Bug 1: tests that depend on each other

With a third test added, one test failed:

```text
assert 2 == 1
```

`client = TestClient(app)` at module level meant every test shared **one app and one in-memory store**. Another test had created a quote first, so mine got id 2. That's a classic flaky test: it passes alone and fails as part of the suite.

The fix is a **fixture**, pytest's version of setup and teardown:

```python
@pytest.fixture
def client():
    fresh_store = QuoteStore()
    app.dependency_overrides[get_quote_store] = lambda: fresh_store
    yield TestClient(app)
    app.dependency_overrides.clear()

def test_create_quote_returns_201_and_id(client):   # requested by parameter name
    ...
```

- `dependency_overrides` replaces a dependency for the test, like `ConfigureTestServices` in ASP.NET Core.
- `yield` splits the fixture in two: setup before it, teardown after the test, like a constructor and `Dispose()`.
- Tests ask for fixtures **by parameter name**. It's dependency injection by name.

### Bug 2: an override nothing ever used

My first fixture still failed with `2 == 1`:

```python
app.dependency_overrides[lambda: QuoteStore()] = lambda: fresh_store   # wrong key
```

`dependency_overrides` is a dictionary, and the key must be **the exact function** the endpoints depend on (`get_quote_store`). A new `lambda` is a different function object, and Python compares functions by identity, not by behaviour. The override was registered under a key nobody looked up. The C# equivalent is registering a test double for an interface no class ever requests.

## Faking an external API

To practise mocking, I added a feature that needed a real dependency: converting a premium into another currency using the free [Frankfurter](https://frankfurter.dev) API (European Central Bank rates).

```python
class RateClient:
    BASE_URL = "https://api.frankfurter.dev/v1/latest"

    async def get_rate(self, from_currency: str, to_currency: str) -> Decimal:
        async with httpx.AsyncClient(timeout=10) as client:
            response = await client.get(
                self.BASE_URL, params={"base": from_currency, "symbols": to_currency}
            )
            response.raise_for_status()
        return Decimal(str(response.json()["rates"][to_currency]))
```

(`Decimal(str(x))` rather than `Decimal(x)`: JSON numbers arrive as floats, and going through `str` avoids carrying float noise like `1.16999999...` into money calculations.)

Why not call the real API in tests?

1. **Cost:** this API is free, but the next ones in my plan are LLMs, which charge per token.
2. **Non-deterministic data:** rates change daily, so there's no fixed expected value to assert.
3. **Network and CI:** tests fail when the service is down, even though the code is fine.
4. **Speed:** real calls turn seconds into minutes.
5. **Failure paths:** you can't make the real API fail on demand.

The fake doesn't inherit from anything:

```python
class FakeRateClient:
    def __init__(self, rate: Decimal):
        self.rate = rate
        self.calls: list[tuple[str, str]] = []

    async def get_rate(self, from_currency: str, to_currency: str) -> Decimal:
        self.calls.append((from_currency, to_currency))
        return self.rate
```

That's **duck typing**: Python doesn't need an `IRateClient` interface. If the object has an awaitable `get_rate`, the endpoint can use it. `self.calls` lets a test verify how it was called, like Moq's `Verify()`. And `__init__` is just the constructor, one of the "dunder" methods Python calls for you, alongside `__str__` (`ToString`), `__eq__` (`Equals`) and `__len__` (`Count`).

## Testing the failure path

My first failure-path test passed for the wrong reason. It requested a quote id that didn't exist, so the endpoint returned 404 **before** it ever reached the failing fake. When I fixed that, the test crashed instead of asserting:

```text
>       raise httpx.ConnectError("API unavailable")
E       httpx.ConnectError: API unavailable
```

By default, `TestClient` **re-raises** unhandled server exceptions into the test, which is more useful than a bare 500. I also learned to read Python tracebacks properly: they say *"most recent call last"*, so you read them **from the bottom up**, which is the opposite of a C# stack trace. Skip the `site-packages` frames and look for your own files.

(One more self-inflicted bug: a leftover second `client.get(...)` line reassigned `response`, so my assertion checked the wrong call.)

## Choosing the right status code

My first fix mapped every `httpx` error to 503. That's too blunt: a broker who mistyped a currency code would be told to "try again later" for ever. The status code should describe what happened **from the client's point of view**:

| What failed | Status |
| --- | --- |
| Can't reach the rate service | 503 Service Unavailable |
| Rate service too slow | 504 Gateway Timeout |
| Rate service returned 5xx | 502 Bad Gateway |
| Rate service rejected an unknown currency | **400**: the client's input was wrong |

And you should never pass upstream codes straight through: if the provider returned 401 because *our* API key expired, forwarding a 401 would tell our client *they* aren't authenticated.

## One translator, one handler, no try/except in endpoints

Instead of repeating `except` blocks in every endpoint, I split the responsibilities.

**Domain exceptions** carry their own status code:

```python
class AppError(Exception):
    status_code: int = 500
    detail: str = "Internal error"

class UnsupportedCurrencyError(AppError):
    status_code = 400
    def __init__(self, currency: str):
        super().__init__(f"Unsupported currency: {currency}")
```

**One translator** in the infrastructure layer, using Python's `match` statement (a C# `switch` with type patterns):

```python
def translate_http_error(error: httpx.HTTPError, currency: str) -> AppError:
    match error:
        case httpx.TimeoutException():
            return RateServiceTimeoutError()
        case httpx.HTTPStatusError() if 400 <= error.response.status_code < 500:
            return UnsupportedCurrencyError(currency)
        case httpx.HTTPStatusError():
            return RateServiceBadResponseError()
        case _:
            return RateServiceUnavailableError()
```

**One global handler**, the equivalent of ASP.NET exception middleware:

```python
@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return JSONResponse(status_code=exc.status_code, content={"detail": exc.detail})
```

Endpoints now contain no error handling at all, and `api.py` no longer imports `httpx`. Infrastructure exceptions don't leak into the API layer, which is Clean Architecture in about 40 lines.

The refactor also exposed something about fakes: my failing fake still raised `httpx.ConnectError`, which the real client no longer let escape. **When the real contract changes, the fakes have to change with it.**

## Concurrency with gather, and a test for an assumption

A broker wanting premiums in several currencies maps naturally onto `asyncio.gather`, Python's `Task.WhenAll`:

```python
rate_list = await asyncio.gather(*(rates.get_rate("GBP", code) for code in codes))
premiums = {code: (premium * rate).quantize(Decimal("0.01")) for code, rate in zip(codes, rate_list)}
```

There's one important difference from C#. A C# `Task` starts running as soon as it's created ("hot"). A Python coroutine does nothing until it's awaited or passed to `gather`. If you forget to `await`, Python only warns: `coroutine was never awaited`.

`zip` assumes `gather` returns results **in the order they were passed in**, not the order they finished. It does, like `Task.WhenAll`. (`asyncio.as_completed` is the completion-order version.) Rather than trusting that, I wrote a test that makes EUR deliberately slower than USD, so the calls finish out of order, and checks each rate still lands on the right currency.

## ruff: the linter that caught Day 3's bug

```bash
uv add --dev ruff
uv run ruff check .
uv run ruff format .
```

ruff is Roslyn analysers, StyleCop and `dotnet format` in one fast tool. Among its findings:

- **`ASYNC251`: async function calls `time.sleep`.** It found my deliberate Day 3 demo of blocking inside `async def`. In real code, this rule catches the "waiter stuck at the hatch" bug before it ships.
- **`B008`: function call in an argument default** (`= Depends(...)`). It's a false positive for FastAPI, but the modern style is cleaner anyway:

  ```python
  StoreDep = Annotated[QuoteStore, Depends(get_quote_store)]

  def get_quote(quote_id: int, store: StoreDep): ...
  ```

  This immediately ran into a Python rule shared with C#: **parameters without defaults must come before parameters with defaults.**
- **`RUF012`: mutable class attribute.** A dict at class level is shared by every instance, like a `static` field. Marking it with `ClassVar` makes clear that's intended.

pytest also surprised me by "collecting" my `timing_test.py` script. pytest treats both `test_*.py` and `*_test.py` as test files, and importing the script ran its network calls. The `if __name__ == "__main__":` guard from Day 3 fixed it, and so did a better file name.

## The bug my green tests missed

Then everything passed, and the real endpoint returned **500**. `get_rate` had lost its `return` statement during the refactor:

```python
async def get_rate(...) -> Decimal:
    try:
        ...
    except httpx.HTTPError as e:
        raise translate_http_error(e, to_currency) from e
    # no return: the function returns None
```

The type hint said `Decimal`; the function returned `None`; `premium * None` raised a `TypeError`. Every test was green **because every test replaced `RateClient` with a fake**. Fakes only test the code *around* the thing they replace.

| Layer | How it's tested |
| --- | --- |
| Endpoints | `TestClient` + fake client |
| **The real client** | **Real client + fake network** (this was missing) |
| The external API itself | A real call, run separately |
| Types | Pylance / mypy, which would have flagged this without running anything |

The fix was httpx's **`MockTransport`**, the equivalent of a fake `HttpMessageHandler` in .NET. A small design change let `RateClient` accept a transport:

```python
class RateClient:
    def __init__(self, transport: httpx.AsyncBaseTransport | None = None):
        self._transport = transport
```

Then tests can run the **real** parsing and error translation against canned responses:

```python
def client_returning(status_code: int, json_body: dict | None = None) -> RateClient:
    def handler(request: httpx.Request) -> httpx.Response:
        return httpx.Response(status_code, json=json_body)
    return RateClient(transport=httpx.MockTransport(handler))

@pytest.mark.anyio
async def test_returns_rate_as_decimal():
    client = client_returning(200, {"base": "GBP", "rates": {"EUR": 1.17}})
    assert await client.get_rate("GBP", "EUR") == Decimal("1.17")

@pytest.mark.anyio
async def test_4xx_from_service_becomes_unsupported_currency():
    client = client_returning(404, {"message": "not found"})
    with pytest.raises(UnsupportedCurrencyError):      # Assert.ThrowsAsync
        await client.get_rate("GBP", "XYZ")
```

The first of those tests would have caught the missing `return` immediately.

## What I learned

- pytest finds tests by name; fixtures with `yield` give setup and teardown; tests request fixtures by parameter name.
- Module-level state makes tests order-dependent. Isolate each test with fixtures and `dependency_overrides`.
- `dependency_overrides` keys must be the exact provider function, because functions are compared by identity.
- Duck typing means a fake needs the right methods, not a shared interface.
- Read Python tracebacks from the bottom up.
- Map failures to status codes from the client's point of view.
- Domain exceptions + one translator + one global handler keep endpoints clean.
- `gather` returns results in input order, and assumptions deserve tests that would break if they stopped holding.
- ruff catches real bugs, including blocking calls inside `async def`.
- **Green tests aren't proof.** Fakes don't test the thing they replace, so test every layer.

## Next

Day 5: timed Python coding problems, 30 minutes each, as practice for the live coding round in FDE interviews.

Code for this post:

- [api.py](https://github.com/ishnetcode/fde-practice/blob/day-4/api.py)
- [rate_client.py](https://github.com/ishnetcode/fde-practice/blob/day-4/rate_client.py)
- [errors.py](https://github.com/ishnetcode/fde-practice/blob/day-4/errors.py)
- [test_api.py](https://github.com/ishnetcode/fde-practice/blob/day-4/test_api.py)
- [test_rate_client.py](https://github.com/ishnetcode/fde-practice/blob/day-4/test_rate_client.py)
