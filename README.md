<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-rs-online"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="RS Online Scraper for Python. Components and categories." width="100%">
  </picture></a>
</p>

# RS Online Scraper for Python

Start from a category URL with `scrape_category` or look up a part with `scrape_search`. For individual parts, supply product URLs.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-rs-online) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/rs-online-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [rs_online.py](rs_online.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_category` | `url` | `max_pages` |
| `scrape_products` | `urls` | None |
| `scrape_search` | `query` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_category '{"url": "URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_category`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": ["string", "null"]},
      "url": {"type": ["string", "null"]},
      "rs_stock_number": {"type": ["string", "null"]},
      "mpn": {"type": ["string", "null"]},
      "price": {"type": ["string", "null"]},
      "currency": {"type": ["string", "null"]},
      "availability": {"type": ["string", "null"]},
      "stock_quantity": {"type": ["integer", "null"]},
      "image": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_products</code> · name, url, rs_stock_number, mpn</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "url": {"type": "string"},
      "rs_stock_number": {"type": "string"},
      "mpn": {"type": ["string", "null"]},
      "brand": {"type": ["string", "null"]},
      "description": {"type": ["string", "null"]},
      "price": {"type": ["string", "null"]},
      "currency": {"type": ["string", "null"]},
      "availability": {"type": ["string", "null"]},
      "stock_quantity": {"type": ["integer", "null"]},
      "image": {"type": ["string", "null"]},
      "specifications": {"type": "object"},
      "compliance": {"type": "array", "items": {"type": "string"}}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · name, url, rs_stock_number, mpn</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "name": {"type": ["string", "null"]},
      "url": {"type": ["string", "null"]},
      "rs_stock_number": {"type": ["string", "null"]},
      "mpn": {"type": ["string", "null"]},
      "price": {"type": ["string", "null"]},
      "currency": {"type": ["string", "null"]},
      "availability": {"type": ["string", "null"]},
      "stock_quantity": {"type": ["integer", "null"]},
      "image": {"type": ["string", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/rs-online-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
