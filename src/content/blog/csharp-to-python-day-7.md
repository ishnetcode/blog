---
title: "From C# Tech Lead to Forward Deployed Engineer: Day 7 - Week 1 retrospective"
description: "One week from C# to Python: what transferred, what didn't, what's still slow, and what changes for Week 2 when the LLM work starts."
pubDate: 2026-12-02
draft: false
---

Day 7 of my plan was meant to be three more timed problems and a review of the week. I set the problems aside, for reasons I'll come to, so this post is the review: an honest look at Week 1 before the AI-specific work starts.

## What Week 1 produced

Starting from no Python, the week ended with:

- a FastAPI quote API with response models, dependency injection, domain exceptions and an external exchange-rate client;
- a policy ingest service with file uploads, Postgres, duplicate handling, a pandas summary, Docker Compose and a README written as a case study;
- test suites using fixtures, fakes, `MockTransport`, parametrised tests and Testcontainers;
- three interview-style exercises, each with tests;
- six blog posts, including the mistakes.

That's a lot for a week. But "a week" was really two and a half weeks of evenings, which matters for planning the rest.

## What transferred straight from C#

More than I expected. The concepts barely changed; the syntax did.

| C# / .NET | Python | Verdict |
| --- | --- | --- |
| ASP.NET Core minimal APIs | FastAPI | Almost one to one |
| Model binding + `ModelState` | Pydantic | Same idea, better errors |
| `AddScoped` / `AddSingleton` | `Depends` with providers | No container, same lifetimes |
| xUnit `[Theory]` | `@pytest.mark.parametrize` | Same idea |
| `WebApplicationFactory` + `ConfigureTestServices` | `TestClient` + `dependency_overrides` | Same idea |
| Fake `HttpMessageHandler` | `httpx.MockTransport` | Same idea |
| EF Core entity + DTO | SQLModel | One class for both |
| `Task.WhenAll` | `asyncio.gather` | Same, but tasks start "cold" |
| LINQ | Comprehensions, pandas | Different shape, same thinking |

Eighteen years of design habits (Clean Architecture, separating infrastructure from business logic, thinking about status codes and failure modes) were the most useful thing I brought. Most of the good decisions in the ingest service came from experience, not from Python.

## What didn't transfer

The things that cost me the most time were all **runtime behaviours C# protects you from**:

- **Type hints aren't enforced.** `"lots" * 2` is `"lotslots"`, with no error.
- **Files run top to bottom**, and importing a file runs it.
- **Indentation is structure**: an `if` indented one level too far ended up inside a class body.
- **Async runs on one thread.** A blocking call in `async def` stalls every request, and C#'s thread pool had always hidden this from me.
- **Functions are compared by identity**, so a test override registered under a new `lambda` was silently never used.

And a long list of small habits: `{}` is a dict, not a list; `.count` is a method, not `.Count`; no `? :`; string concatenation doesn't convert types; slices stop before the end index.

The common thread is that **most of my bugs didn't crash.** A missing `return`, a forgotten `commit()`, a 422 rule checking the wrong list: each produced plausible-looking wrong output. That's why I now value tests that check outcomes (what's in the database, what the real client parses) over tests that check responses.

## What's still slow: coding under time pressure

The guided work went well. The timed exercises didn't: problem 3 on Day 5 took about an hour against a 30-minute target. The gap wasn't Python knowledge; it was going from a problem statement to a plan quickly, in a language that doesn't yet feel natural.

Two things helped:

1. **Write the plan as numbered comments before any code.** By the third problem, my plan was complete within 15 minutes.
2. **When stuck, sketch it in C# first.** The claims summary was a five-line LINQ query in my head; the hard part was seeing its shape in Python.

I set Day 7's three problems aside rather than rushing them. I'll come back to them before applying for roles, because the live coding round is where I'm weakest. They're good practice if you want to try them yourself:

- **Top brokers by premium:** total per broker, sort by premium descending, break ties alphabetically.
- **Merge cover periods:** merge overlapping and back-to-back date ranges into continuous cover.
- **Which endpoint is slow?** Parse an access log, group by endpoint (replacing numeric ids with `{id}`), and report requests, server errors and average latency.

## What changes for Week 2

- **Realistic pacing.** My original plan assumed a fixed number of hours a day. I'm going to plan by outcome instead of by date.
- **Timed practice stays in the plan**, in short blocks, rather than full days of it.
- **Testing outcomes, not just responses**, carries straight into LLM work, where outputs are non-deterministic and evaluation matters more than ever. I've added promptfoo to the plan for evals and red-teaming.

Week 2 starts the part of this I'm most interested in: calling LLMs from Python, structured outputs, tool use, and building something an insurance customer would actually use.

Code so far: [github.com/ishnetcode/fde-practice](https://github.com/ishnetcode/fde-practice)
