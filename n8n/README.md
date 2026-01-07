# n8n Extraction Agent Network

This folder contains an n8n workflow that runs two parallel extraction agents per event page—one for event metadata and one for speakers—and writes the results into a shared Postgres database.

## Files

- `workflows/event_speaker_extraction.json`: n8n workflow with parallel extraction agents and database writes.
- `schema.sql`: Postgres schema for events, speakers, and the junction table.

## Workflow Overview

1. **Seed Sources** (Code node) emits a list of event URLs.
2. **Split Sources** fans out URLs one by one.
3. **Fetch Event Page** downloads HTML for each event.
4. **Extract Event Agent** and **Extract Speakers Agent** run in parallel and return JSON.
5. **Upsert Event** writes event data into `events`.
6. **Split Speakers** iterates speaker entries and upserts them to `speakers`.
7. **Link Event Speaker** inserts into `event_speakers` for the shared database.

## Setup

1. Import `workflows/event_speaker_extraction.json` into n8n.
2. Create a Postgres credential named **Shared Postgres**.
3. Run `schema.sql` against the target database.
4. Set `OPENAI_API_KEY` in your n8n environment (used by the HTTP Request agent calls).
5. Update the URL list in the **Seed Sources** node (or replace it with a Webhook trigger for dynamic input).

## Notes

- The workflow uses OpenAI chat completions with JSON responses. Adjust the model name or prompts as needed.
- The `external_id` fields should be stable identifiers (e.g., hashed name + date + source URL) to support upserts.
