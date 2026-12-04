# Vatly Python SDK

> **Alpha — under active development. Every alpha release may include breaking changes. Lock the version you install and review the release notes before upgrading.**

Python SDK for Vatly, the European Merchant of Record for AI, software and digital products.
Python 3.10+, Pydantic v2 models, and pooled httpx sync/async clients. All 50 production
OpenAPI operations are covered.

## Installation

```bash
pip install --pre vatly-api-python
```

`--pre` installs the latest alpha release.

For local development: `uv sync --locked`.

## Quick start

Get a test or live API key from [the dashboard](https://my.vatly.com), under Settings > API.
Keep keys server-side. The client reads `VATLY_API_KEY` by default.

```python
from vatly import VatlyClient
from vatly.models import CreateCheckoutRequest

with VatlyClient() as vatly:
    checkout = vatly.checkouts.create(
        CreateCheckoutRequest(
            redirect_url_success="https://example.com/success",
            redirect_url_canceled="https://example.com/canceled",
            products=[{"id": "subscription_plan_abc123", "quantity": 1}],
        )
    )
    print(checkout.links.checkout_url.href)
```

```python
from vatly import AsyncVatlyClient


async def read_orders():
    async with AsyncVatlyClient() as vatly:
        async for order in vatly.orders.list_all({"limit": 100}):
            print(order.id, order.total)
```

Pydantic models use snake_case attributes and accept Vatly's camelCase aliases.
Dictionary inputs use **wire-format camelCase keys**. Request models and dictionaries are
validated against the pinned specification before sending, then sent with aliases and
only the fields you set. Fields the specification does not define are dropped, and
`None` is sent as JSON null only where the specification allows null; elsewhere the
field is omitted.
Money values remain decimal **strings**, never floats.

## Configuration and reliability

```python
from vatly import VatlyClient, RequestOptions

with VatlyClient(timeout=30, max_retries=2) as vatly:
    page = vatly.customers.list({"limit": 25}, options=RequestOptions(timeout=10))
```

Timeouts are **seconds per httpx network phase per attempt**, not a total request deadline;
zero disables timeouts. Default base URL: `https://api.vatly.com/v1`.
`base_url`, `default_headers`, and `transport` (an httpx transport) can be overridden.
`mode` exposes `test` or `live`. Test helpers reject live keys before sending.

POST/PATCH/PUT/DELETE receive a UUID idempotency key, reused across retries.
Set `RequestOptions(idempotency_key="your-operation-id")` to reuse a business-operation key
across separate SDK calls. Set `idempotency_key_generator=None` to disable auto-keys.
GETs and keyed mutations retry 429, 5xx, timeouts and connection errors with exponential
backoff (250ms to 8s plus jitter), honoring numeric or HTTP-date `Retry-After`.
A `503` with `code: service_unavailable` is answered before Vatly processes the request,
so it is retried for every request, unkeyed mutations included, with the same key.
Keyed 409 retries **only** `details.idempotency_outcome == "in_progress"`.
Never blindly retry an `unknown` idempotency outcome: read/reconcile the resource first.
Unkeyed mutations do not retry. Redirects are not followed.

`Vatly-Client-Info` identifies SDK/runtime/OS/architecture. Pass
`client_info={"app": "MyApp/1.0", "framework": "Django/5"}` to add sanitized identifiers,
or `client_info=False` to suppress the SDK-generated header.

The `User-Agent` names every package involved, one `vendor/package/version` token each,
starting with `vatly/vatly-api-python/<version> Python/<version> httpx/<version>`.
A package or integration built on the SDK appends its own token once, on the client it
uses, so Vatly sees the whole chain:

```python
client.add_version_string("vatly/vatly-fluent-python/0.1.0a4")
# User-Agent: vatly/vatly-api-python/0.1.0a6 Python/3.12.8 httpx/0.28.1 vatly/vatly-fluent-python/0.1.0a4
```

Use your PyPI package name and its version constant. Whitespace in a token becomes `-`,
and adding a token already present does nothing. A `User-Agent` in `default_headers`
replaces the whole chain.

## Errors

All API/transport errors extend `VatlyError`, with `status`, `body`, `url`, `method`,
`details`, `errors`, `code` and `retry_after`. `code` is Vatly's machine-readable error
code, such as `service_unavailable`, or `None`; new values may appear. Network errors retain the httpx exception as `__cause__`.

| Status | Error |
| --- | --- |
| 401 | `VatlyAuthError` |
| 403 | `VatlyForbiddenError` |
| 404 | `VatlyNotFoundError` |
| 409 | `VatlyConflictError` |
| 422 | `VatlyValidationError` |
| 429 | `VatlyRateLimitError` |
| 503 | `VatlyServiceUnavailableError` (a `VatlyApiError`) |
| Other / invalid response | `VatlyApiError` |
| Network / timeout | `VatlyConnectionError` / `VatlyTimeoutError` |

```python
from vatly import VatlyClient, VatlyValidationError

with VatlyClient() as vatly:
    try:
        customer = vatly.customers.create({"email": "buyer@example.com"})
    except VatlyValidationError as error:
        print(error.errors)
```

See [getting started and resource guides](docs/README.md), the generated
[method inventory](docs/API.md), [webhook guide](docs/Webhooks.md), and
[production API reference](https://docs.vatly.com/api-reference).

## Development

Run `.agents/setup` in a fresh orb. It installs uv if missing, provisions Python 3.12,
syncs locked dependencies and runs an import sanity check. Warm runs reuse uv's caches.

```bash
uv run python scripts/generate.py --check
uv run ruff check .
uv run ruff format --check .
uv run mypy
uv run pytest
uv build
uv run twine check dist/*
```

See [maintainer notes](docs/Development.md) for spec regeneration, docs sync, and trusted publishing.
