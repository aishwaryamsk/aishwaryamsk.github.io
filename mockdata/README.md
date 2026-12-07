# mockdata

Mock API data for frontend interview practice. Hosted on GitHub Pages from this repo, so every file in this folder is a live, fetchable URL.

## Endpoints

### GET /mockdata/calls.json

Full URL: https://aishwaryamsk.github.io/mockdata/calls.json

Returns a JSON array of 12 call records in the shape of a voice-AI platform's call list (Retell-style). Fields per call: call_id, agent_name, status (ended | ongoing | error), direction (inbound | outbound), from_number, to_number, start_timestamp (epoch ms), duration_ms, disconnection_reason, call_analysis { call_summary, user_sentiment, call_successful }, transcript (array of turns with role, content, and words with start/end seconds).

## Example fetch

const res = await fetch("https://aishwaryamsk.github.io/mockdata/calls.json");
const calls = await res.json();

## Notes

- Static hosting: the whole file is returned every time; filtering and sorting happen in client code.
- GitHub Pages sends Access-Control-Allow-Origin: *, so fetches from CoderPad and localhost work.
- Pages caches for ~10 minutes; append ?v=2 to bust the cache after edits.
- All data is fictional.
