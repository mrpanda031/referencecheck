# ReferenceCheck

A beginner-friendly citation integrity prototype for the Global AI Builder's Challenge.

## Check claims on a webpage

The webpage checker uses Gemini URL Context to read a public page and Google Search grounding to find supporting or conflicting evidence. It reports up to five claim-level assessments as supported, contradicted, mixed, or unable to verify. It does not label the entire page true or false.

A Gemini API key with access to the [Interactions API](https://ai.google.dev/gemini-api/docs/interactions), `gemini-4-hydrogen`, [URL Context](https://ai.google.dev/gemini-api/docs/url-context), and [Google Search grounding](https://ai.google.dev/gemini-api/docs/google-search) is required. Enter the key in the page; it is not saved by this app. The target URL and prompt are sent to Google. Some URLs may be blocked, unavailable, unsupported, or lack independent corroboration. A completed response without citations is explicitly marked as unverified.

The public-page checker does not run a local arbitrary-URL fetcher. It rejects local/private hostnames and IP-literal hosts before sending the request to Gemini. Do not submit private pages, signed links, or URLs containing access tokens.

## Purpose

ReferenceCheck helps students spot references that need human review. It extracts likely references locally, optionally uses Gemini for natural-language extraction, and verifies DOI/bibliographic candidates against Crossref.

## Run locally

Requirements: Windows 10, a modern browser, and internet access.

```powershell
cd "C:\Users\Admin\Desktop\on hack"
py -m http.server 8000
```

Open `http://localhost:8000`.

No package installation is required.

## Features

- Local reference and parenthetical-citation extraction
- DOI record lookup through Crossref
- Conservative title/year/author matching; bibliographic candidates are never labelled verified
- Explicit mismatch warnings when a supplied DOI's title or year conflicts with citation text
- Optional Gemini AI extraction through a session-entered API key
- Claim-level public webpage review using Gemini URL Context and Google Search
- CSV export
- Clear DOI-found, likely-match, ambiguous, mismatch, not-found, unsupported, and error states

## Privacy

- User text is sent to Gemini only when the optional key is provided
- For webpage checks, the entered URL and prompt are sent to Gemini, which retrieves the page and may search the web
- Gemini and Crossref receive the text required to perform verification
- The API key is kept only in the current page session and is never written to local storage or the repository
- Gemini API keys are sent in the request header, not included in the request URL

## Limitations

- Crossref does not contain every book, thesis, preprint, or unpublished work
- A DOI match proves that a record exists, not that the claim supports a passage
- Bibliographic matching is a heuristic and always requires human judgment
- Gemini extraction is optional and may fail; the app falls back to local extraction
- Web claim assessments may be incomplete or wrong; open cited sources and review the underlying evidence

## Test evidence

Add real test records, expected outcomes, actual outcomes, and pass/fail status to `TEST_RESULTS.md` after testing.

## Development disclosure

This project was implemented with AI-assisted coding. Changes should be manually reviewed and tested before submission; pending tests are recorded in `TEST_RESULTS.md`.
