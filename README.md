# Lerbil Agent: free AI list

The list of AI companies that give free API access, read by [Lerbil Agent](https://github.com/DJteemsta) each time it looks for the best free and paid AI options. Updating this file here updates every copy of the app, with no new download.

## What is in it

[`free-offers.json`](free-offers.json):

- `checked`: the day every company's own pages were last read. The app shows this date, and says the list may be out of date when it is more than 14 days old.
- `offers`: each company with free API access. For each one:
  - which of its models the allowance covers, as a rule over the live model data (`listed` families and model ids, `zero_cost` models, `all`, or `openrouter_free`);
  - its daily request allowance, when published;
  - the allowance in plain words;
  - any strings attached (`trains_on_prompts`, `build_and_test_only`, `non_commercial`, `card_required`);
  - the official pages it was checked against.
- `noFreeApi`: companies checked and found to have no usable free API, with the reason and source.

Prices, models and quality scores are not kept here: the app reads them live from OpenRouter and models.dev. Only what no company publishes in a machine-readable form is kept in this file.

## Rules for changes

- Every fact comes from the company's own pages, listed in `sources`.
- Change `checked` whenever the pages are re-read, even if nothing else changed.
- The app checks the file against its schema (`schema: 1`); a file that does not match is ignored, and the app uses its built-in copy and says so.
