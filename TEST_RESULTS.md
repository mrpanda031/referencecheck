# Test Record

| ID | Case | Expected result | Actual result | Pass/Fail | Notes |
|---|---|---|---|---|---|
| T01 | DOI known to Crossref (`10.1038/nature11234`) | DOI record found, without claiming the source is verified | Live browser test returned DOI Found and the correct registered title | Pass | |
| T02 | Fake DOI (`10.9999/this-does-not-exist`) | Not found status | Live Crossref browser test showed Not Found | Pass | |
| T03 | Ordinary bibliographic reference | Likely match only with strong title agreement; otherwise ambiguous | Live Crossref search returned Likely Match — Review for the matching title, author, and year | Pass | This is explicitly heuristic, not verified |
| T04 | Second different ordinary reference | Likely match or ambiguous | Live Crossref browser test returned Likely Match — Review for a second article | Pass | |
| T05 | Repeat one ordinary reference | Consistent status and matching result | Two consecutive live Crossref checks returned Likely Match — Review | Pass | |
| T06 | Empty input | Clear prompt, no API call | "Enter some text or references first." | Pass | |
| T07 | Unknown text | No reference detected or not found | Browser test showed “No likely references or citations were detected.” | Pass | |
| T07b | Bare journal homepage (`https://journal.cisse.info/jcisse`) | Unsupported, with prompt to add title/author/year/DOI | Browser rerun: 1 unsupported; no DOI or unrelated candidate | Pass | False-match bug fixed |
| T07c | Google search URL | Unsupported Google-link warning | Browser rerun: unsupported with target hint | Pass | Search links are not citations |
| T07d | Prefixed Google search text (`Google search: https://www.google.com/search?q=test`) | Extract URL and show Google-link warning | Browser reproduction now returns Unsupported with target hint | Pass | Fixed line-level URL extraction |
| T08 | Network unavailable | Error state explaining failure | Browser request-abort test returned Error and kept the action usable | Pass | See Q05 |
| T09 | Invalid Gemini key | AI failure message and local fallback | Mocked 403 fell back to Crossref; final status retained the fallback warning | Pass | |
| T10 | No Gemini key | Local extraction and Crossref only | Live Crossref DOI cases passed without a key | Pass | |
| T11 | DOI with matching citation text | Likely match, not a bare “verified” claim | Live Crossref browser test displayed Likely Match — Review with matching title/year | Pass | |
| T12 | DOI with conflicting citation title or year | Explicit mismatch warning | Browser test showed DOI / Citation Mismatch for unrelated title/year | Pass | |
| T13 | Bibliographic query with weak title overlap | Ambiguous, never verified | Weak-overlap case still pending | Pending | |
| U01 | Public HTTPS URL with no Gemini key | Clear message that key is required; no request sent | Browser test showed key-required message | Pass | |
| U02 | Private/raw-IP URL (`http://127.0.0.1`) | Reject before calling external API | Browser test showed private/local URL warning | Pass | |
| U03 | Public article URL with valid Gemini key | Claim-level review with linked citations | Mocked browser response rendered the claim and clickable citation correctly | Partial | Real Gemini call still requires a valid key and remains untested |
| U04 | URL page inaccessible or unsupported | Explicit error/Unable to verify, no fabricated claims | Not run | Pending | |
| Q01 | Crossref metadata containing HTML/script-like text | Render as text, never execute markup | Mocked browser response rendered `<img>`/`<svg>` payloads as text; no elements created | Pass | |
| Q02 | Gemini API key in citation extraction request | Key sent in header, absent from URL | Mocked browser request had `x-goog-api-key`; secret absent from URL | Pass | |
| Q03 | Gemini HTTP error during webpage analysis | Show explicit error and re-enable button | Mocked 403 shown; button re-enabled | Pass | |
| Q04 | Browser JavaScript runtime errors | None in tested flows | No page errors during live and mocked browser tests | Pass | |
| Q05 | Crossref network failure | Show an error and re-enable check action | Browser request-abort test showed Error; button remained usable | Pass | |
| Q06 | Gemini response with no citation annotations | Display report but mark as unverified due to absent sources | Mocked response showed “No source citations were returned. Treat the assessment as unverified.” | Pass | |
| Q07 | Malformed webpage URL | Explain required URL format | Browser test showed complete-URL validation | Pass | |
| Q08 | CSV export after a successful check | Trigger a downloadable CSV file | Browser download event received `reference-check-results.csv` after attaching the anchor and delaying URL revocation | Pass | |
