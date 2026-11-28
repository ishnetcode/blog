---
title: "From C# Tech Lead to Forward Deployed Engineer: Day 5 - Timed coding practice, and the C# habits that slowed me down"
description: "Three interview-style Python problems against the clock. I ran out of time on all three, and learned more from that than from any tutorial."
pubDate: 2026-11-28
draft: false
---

[Days 1 to 4](./csharp-to-python-day-4) were guided learning: Pydantic, FastAPI, testing. Day 5 was different: **three interview-style problems, 30 minutes each, no AI help**, as practice for the live coding round in FDE interviews.

I'll be honest up front: I didn't finish any of them in 30 minutes. This post is about why, because the reasons were very specific, and fixable.

## First: making the repo look like a real project

Before starting, I reorganised the repo. Everything had been in one flat folder: app code, tests and experiments together. The standard Python layout splits them, much like a .NET solution with a main project and a test project:

```text
fde-practice/
├── src/fde_practice/    ← application code, as one package
├── tests/               ← all tests (shared fixtures in conftest.py)
├── demos/               ← experiments that aren't part of the app
└── pyproject.toml
```

Things I learned along the way:

- **Tag before moving files.** My earlier blog posts linked to files at the repo root. `git tag day-4` creates a permanent snapshot, so links can point at `/blob/day-4/...` and never break.
- **Use `git mv`** rather than moving files by hand, so Git keeps each file's history.
- **Imports use the package name, never the folder path:** `from fde_practice.errors import AppError`, not `from src.fde_practice...`. uv installs the project into `.venv` in editable mode, which works like a .NET project reference. Mixing the two forms can load the same module twice under different names, which silently breaks things like FastAPI's `dependency_overrides`, because they compare functions by identity.
- **Run every command from the repo root.** I ran `pytest` from inside `src/fde_practice` and got `collected 0 items`, because `testpaths = ["tests"]` only applies from the root.
- **`conftest.py`** is loaded automatically by pytest, so fixtures defined there are available to every test file, like a shared xUnit collection fixture.

I also turned off AI suggestions for the exercises. `"editor.inlineSuggest.enabled": false` in `.vscode/settings.json` removes the ghost-text completions from every provider at once. Pylance stays on, since its completions come from type information, not AI.

## Problem 1: normalising UK postcodes

The task: turn messy input like `"  sw1a1aa "` into `"SW1A 1AA"`, or return `None` if it can't be a valid postcode.

My first attempt:

```python
class PostCodeNormaliser:
    def normalise_postcode(raw: str) -> str | None:
        return raw.strip().upper()

    if __name__ == "__main__":
        print(normalise_postcode("nr1 3ns"))
```

Three C# habits in five lines.

**1. A class around a plain function.** In C#, everything lives in a class. In Python, a function can live directly in a file, and for a utility like this it should. The rule of thumb I took away: **use a class when you need to keep data together with behaviour** (like a store holding its records); otherwise, use a function.

**2. `self` is the object to the left of the dot.** Methods need `self` as their first parameter. When you call `normaliser.normalise_postcode("nr1")`, Python actually runs `PostCodeNormaliser.normalise_postcode(normaliser, "nr1")`. It's C#'s `this`, made explicit. Interestingly, `self` isn't even a keyword; it's just the conventional name for that first parameter.

**3. Indentation is structure.** My `if __name__ == "__main__":` was indented, so it was **inside the class body**. Unlike a C# class, a Python class body is code that runs, top to bottom, when Python reaches it. My test code ran during class definition and only appeared to work by accident.

### Breaking the problem down

The real blocker wasn't Python. It was going from the problem to a plan. The approach that worked was writing the steps in plain English before writing any code:

1. Remove all spaces and uppercase.
2. Check the length is 5–7.
3. Split into outward code (everything but the last 3) and inward code (the last 3).
4. The inward code is a digit followed by two letters.
5. The outward code starts with a letter, and is all letters or digits.
6. Join them with a single space.

### Slicing traps

I hard-coded `cleaned[3:6]` for the inward code, assuming it covered positions 3 to 6. **Python slices stop before the end index**, so `[3:6]` is positions 3, 4 and 5. That's the same as C#'s `[3..6]`, but I'd got it wrong anyway. Worse, the fixed indexes only worked for one postcode length.

The fix was **negative indexes**, which count from the end:

```python
outward = cleaned[:-3]   # everything except the last 3   (C#: cleaned[..^3])
inward = cleaned[-3:]    # the last 3, whatever the length (C#: cleaned[^3..])
```

### Allow-list, not block-list

My first outward-code check was `if outward[0].isdigit(): return None`. That rejects digits but lets `-`, `@` and anything else through. The better habit is to **check for what's allowed**:

```python
if not (inward[0].isdigit() and inward[1:].isalpha()):
    return None
if not (outward[0].isalpha() and outward.isalnum()):
    return None
```

A point worth raising in an interview: `isdigit()` and `isalpha()` accept **any Unicode** digit or letter (`"²".isdigit()` is `True`). For strict ASCII validation, add `isascii()` or use a regex.

### Tests that pass for the wrong reason

At one stage, `"12345"` correctly returned `None`, but because the inward-code rule rejected it, not the outward-code rule it was meant to test. The lesson, again: **each rule needs an input that only that rule can reject.**

### `[Theory]` in pytest

xUnit's `[Theory]` with `[InlineData]` is `@pytest.mark.parametrize`:

```python
@pytest.mark.parametrize(
    ("raw", "expected"),
    [
        ("nr1 3ab", "NR1 3AB"),
        ("  SW1A1AA ", "SW1A 1AA"),
        ("12345", None),
        ("NR1-3AB", None),
    ],
)
def test_normalise_postcode(raw: str, expected: str | None):
    assert normalise_postcode(raw) == expected
```

Each row is reported as its own test case.

## Problem 2: summarising claims by policy

The task: from a list of claim records, total the approved and paid claims per policy, with a count and the largest single claim.

I couldn't come up with a plan. Then came the trick that unlocked it: **solve it in C# first.** In LINQ I'd write:

```csharp
claims
    .Where(c => c.Status.ToLower() is "approved" or "paid")
    .GroupBy(c => c.PolicyId)
    .ToDictionary(g => g.Key, g => new {
        Total = g.Sum(c => c.Amount), Count = g.Count(), Largest = g.Max(c => c.Amount) });
```

The plan was there all along: filter, group, summarise. The gap was seeing its shape in Python. In Python, the idiomatic version is a single loop that builds the result as it goes:

```python
def summarise_claims(claims: list[dict[str, str]]) -> dict[str, dict]:
    result = {}
    for claim in claims:
        if claim["status"].lower() not in ("approved", "paid"):
            continue
        amount = Decimal(claim["amount"])
        policy_id = claim["policy_id"]

        if policy_id not in result:
            result[policy_id] = {"total": Decimal("0"), "count": 0, "largest": Decimal("0")}

        summary = result[policy_id]
        summary["total"] += amount
        summary["count"] += 1
        summary["largest"] = max(summary["largest"], amount)

    return result
```

What tripped me up along the way:

- **The input was a list of dicts, not a dict.** I'd planned to "sort the dictionary by keys", but there was no dictionary yet. Building it was the task.
- **`result["total"]` looks in the wrong dictionary.** The outer dict is keyed by policy id, so it's `result["P1"]["total"]`: first the policy, then the field.
- **Python has no `? :` ternary.** It's `a if condition else b`, and for "the bigger of two", `max(a, b)` is simpler.
- **Update in place, don't rebuild.** I tried to rebuild the whole summary dict on one line every time. Changing one field at a time was far easier to get right.

Two things about how Python handles objects also became clearer:

- **Dicts are reference types**, like C# classes. `summary = result[policy_id]` doesn't copy anything; changing `summary` changes what's in `result`.
- **Numbers and strings are immutable.** `total = summary["total"]; total += amount` creates a *new* `Decimal` and rebinds `total`, leaving the dict untouched.

And for testing, comparing the **entire** result in one assert checks every policy that should be there *and* proves nothing extra is. Dict equality also ignores key order:

```python
assert result == {
    "P1": {"total": Decimal("1450.50"), "count": 2, "largest": Decimal("1200.50")},
    "P2": {"count": 1, "largest": Decimal("980.00"), "total": Decimal("980.00")},
}
```

## Problem 3: parsing a broker's policy file

The task: parse pipe-separated lines into records, collecting a `"line N: reason"` error for every bad line rather than stopping at the first one.

This time I wrote a plan in about 15 minutes, which was real progress. The code was where C# habits showed up, all on the first attempt:

| What I wrote | What it does in Python | What I meant |
| --- | --- | --- |
| `policies = [{}]` | A list containing one empty dict | `[]` |
| `errors = {}` | An empty **dict** | `[]` |
| `text.splitlines('\n')` | Keeps the line endings (the argument means `keepends`) | `text.splitlines()` |
| `line.split('\|').count != 4` | Compares the **method** `count` with 4, so always "not equal" | `len(fields) != 4` |
| `errors("...")` | Calls the list like a function: `TypeError` | `errors.append("...")` |
| `"Line" + {counter} + "..."` | `{counter}` is a **set**, and `str + int` fails anyway | `f"line {counter}: ..."` |

### Line numbers and `enumerate`

The rules said N is the line's number in the original file, counting the header and blank lines, like the line numbers in a text editor. My first plan filtered out the header and blank lines *before* looping, which renumbers everything. My next attempt decremented the counter on blank lines, which was also wrong.

The idiomatic answer is `enumerate`, which hands you the position and the item together:

```python
for line_number, line in enumerate(text.splitlines(), start=1):
    if line_number == 1 or not line.strip():
        continue
```

It's `Select((line, i) => ...)` in C#, built in. And because the number comes from the line's position rather than my own arithmetic, the counter bug couldn't happen.

### The rest of the parser

```python
    fields = [field.strip() for field in line.split("|")]
    if len(fields) != 4:
        errors.append(f"line {line_number}: expected 4 fields")
        continue
    policy_id, holder, premium_text, date_text = fields

    try:
        premium = Decimal(premium_text)
    except InvalidOperation:
        errors.append(f"line {line_number}: invalid premium")
        continue
    if premium <= 0:
        errors.append(f"line {line_number}: invalid premium")
        continue

    try:
        start_date = datetime.strptime(date_text, "%d/%m/%Y").date()
    except ValueError:
        errors.append(f"line {line_number}: invalid start date")
        continue

    policies.append({...})
```

- **`Decimal("abc")` raises `decimal.InvalidOperation`, not `ValueError`.** Reading the docs before writing the `except` mattered.
- **Never use a bare `except:`.** It catches everything, including Ctrl+C.
- **`continue` after every error.** I left one out, so an invalid date appeared as both an error and a valid record.
- **`.date()`** turns the `datetime` from `strptime` into a plain date, like `DateOnly.FromDateTime` in C#.
- **Unpacking** (`policy_id, holder, premium_text, date_text = fields`) replaces repeated `line.split('|')[0]`, `[1]`, and so on.

For tests, one test compares the full output of the example, and a parametrised test checks each error reason on its own, including a premium of exactly `0`, the boundary where `<` vs `<=` bugs hide.

## What Day 5 taught me

- **The hard part wasn't Python syntax. It was going from problem to plan.** Writing the plan as numbered comments first made a clear difference by problem 3.
- **When stuck, solve it in C# first, then translate.** It's a legitimate interview technique, and saying it out loud shows how you think.
- **Most of my bugs were C# habits:** `{}` vs `[]`, `.count` vs `len()`, string concatenation vs f-strings, `? :`, classes around functions. Each only needs fixing once.
- **Indentation is structure** in Python, and slices stop before the end index.
- **Check for what's allowed, not what isn't.**
- **I'm not at interview speed yet.** The target was 30 minutes per problem, and problem 3 took about an hour. That's what the timed practice later in the plan is for.

## Next

Day 6: a mini-project. An ingest service with FastAPI, Postgres and Docker, built on top of the parser from problem 3.

Code for this post:

- [postcode_normaliser.py](https://github.com/ishnetcode/fde-practice/blob/main/src/fde_practice/postcode_normaliser.py)
- [claims.py](https://github.com/ishnetcode/fde-practice/blob/main/src/fde_practice/claims.py)
- [policy_parser.py](https://github.com/ishnetcode/fde-practice/blob/main/src/fde_practice/policy_parser.py)
- [tests/](https://github.com/ishnetcode/fde-practice/tree/main/tests)
