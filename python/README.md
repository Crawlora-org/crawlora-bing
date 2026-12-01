# crawlora-bing — Bing API client for Python

Python client for Crawlora's hosted Bing API. It exposes 5 API endpoints covering web, news, image, and video search plus query suggestions. Requests go to [Crawlora](https://crawlora.net/?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=bing-python-homepage); the package does not run a browser or scrape
Bing locally. A Crawlora account and `CRAWLORA_API_KEY` are required,
and API use is billed under your Crawlora account. Crawlora is independent from and not endorsed by
Bing or its owners.

[Try in Playground](https://crawlora.net/playground/bing-search?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=bing-python-playground) · [Sign up](https://crawlora.net/signup?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=bing-python-signup) · [Get an API key](https://crawlora.net/app/api-keys?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=bing-python-api-keys) · [Pricing](https://crawlora.net/pricing?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=bing-python-pricing)

## Install

```sh
python -m pip install crawlora-bing
```

## Get an API key

Create an account at [crawlora.net](https://crawlora.net/signup?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=bing-python-signup), then open the [Crawlora console](https://crawlora.net/app?utm_source=pypi&utm_medium=referral&utm_campaign=platform-clients&utm_content=bing-python-console) for API-key setup. Set your key in the shell before running the client:

```sh
export CRAWLORA_API_KEY="your-crawlora-api-key"
```

## Use

Save this example as `example.py`, then run `python example.py` after installing the package and setting your API key.

```python
import os

from crawlora_bing import BingClient

api_key = os.environ.get("CRAWLORA_API_KEY")
if not api_key:
    raise RuntimeError("Set CRAWLORA_API_KEY before running this example.")

with BingClient(api_key=api_key) as client:
    result_1 = client.search(q='open source web crawler')
    print(result_1)
    result_2 = client.news(q='technology')
    print(result_2)
```

The package also exports `Client` as an alias for `BingClient`. Operation
methods are available directly in snake_case and through the `bing`
group. The async package client is `AsyncBingClient`; see the [online
endpoint and parameter reference](https://github.com/Crawlora-org/crawlora-bing/blob/main/docs/usage.md) and [runnable example](https://github.com/Crawlora-org/crawlora-bing/blob/main/examples/python.py).

### Async usage

The package also exports `AsyncClient` for asynchronous requests:

```python
import asyncio
import os

from crawlora_bing import AsyncClient

async def main():
    api_key = os.environ.get("CRAWLORA_API_KEY")
    if not api_key:
        raise RuntimeError("Set CRAWLORA_API_KEY before running this example.")
    async with AsyncClient(api_key=api_key) as client:
        result_1 = await client.search(q='open source web crawler')
        print(result_1)

asyncio.run(main())
```

See the [runnable example](https://github.com/Crawlora-org/crawlora-bing/blob/main/examples/python.py) for a complete usage example.

## Track a domain's Bing ranking

The [CSV example](https://github.com/Crawlora-org/crawlora-bing/blob/main/examples/bing_rank_csv.py) checks up to three pages at a fixed country and language. It records the first matching rank, or leaves it blank if the domain is outside the checked results. With the package installed and `CRAWLORA_API_KEY` set, run from the repository root:

```sh
python examples/bing_rank_csv.py 'open source web crawler' example.com > ranking.csv
```

## Supported Bing API endpoints

This package exposes every route below through direct snake_case methods and the `bing` group. See the [endpoint and parameter reference](https://github.com/Crawlora-org/crawlora-bing/blob/main/docs/usage.md) for complete input details.

| Method | Endpoint | API operation | Description |
| --- | --- | --- | --- |
| `GET` | `/bing/images` | `bing-images` | Search Bing image results |
| `GET` | `/bing/news` | `bing-news` | Search Bing news results |
| `GET` | `/bing/search` | `bing-search` | Search Bing web results |
| `GET` | `/bing/suggest` | `bing-suggest` | Suggest Bing search queries |
| `GET` | `/bing/videos` | `bing-videos` | Search Bing video results |

## Configuration

Pass your key through `api_key` or read `CRAWLORA_API_KEY` from the environment.
Keep credentials out of source control and logs. Requests go to Crawlora's
hosted API.
