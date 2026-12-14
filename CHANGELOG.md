# CHANGELOG

## 5.0.3 (2026-12-14)

- (Chore) Upgrading `zapier-platform-core` from 19.1.0 to 19.4.0 and `zapier-platform-cli` from 19.0.0 to 19.4.0
- (Chore) Requiring Node 22+ (the CLI requires it since 19.3.0) and running the CI tests on Node 22 only
- (Fix) Updating the README, which still referenced the non-existent `zapier test` / `zapier push` commands

## 5.0.2 (2026-11-03)

- (Fix) Restoring the raw-JSON inputs of Generate Document to `text` fields so data from previous steps can be mapped into them again (the `code` field introduced in 5.0.0 has no mapping button)

## 5.0.1 (2026-08-26)

- (Fix) Generating a real Document when testing Generate Document in the Zap editor instead of returning the static demo sample. The Zap editor never resumes a callback during setup, so the sample run waits for the generation by polling — budgeted at 25s, within Zapier's 30s `perform` limit — and returns the finished DocumentCard; live Tasks keep using the callback
- (Chore) Upgrading `zapier-platform-core` from 19.0.0 to 19.1.0

## 5.0.0 (2026-07-26)

- (Chore) Upgrading `zapier-platform-core` from 16.3.1 to 19.0.0 and pinning the Node engine to 20+
- (Improvement) Switching the Generate Document toggles to native boolean checkboxes and the raw-JSON inputs to a multi-line `code` field; legacy `Yes`/string values from existing Zaps are still accepted
- (Chore) Extracting the duplicated document meta/payload parsing into a shared `lib/cleanup-document` helper and standardizing on `z.JSON.parse`
- (Improvement) Surfacing a readable error when a Generate Document JSON payload or line item can't be parsed, instead of a raw `SyntaxError`
- (Feature) Making the Generate Document action asynchronous through a Zapier callback so it no longer hits the 30-second limit on slow or large documents
- (Chore) Registering a per-run, channel-scoped webhook instead of busy-polling the document status
- (Breaking) Dropping the `parsedPayload` output from Generate Document: the callback returns a DocumentCard, which does not carry the payload

## 4.1.2 (2025-04-25)

- (Fix) Enforcing the same behavior around meta parsing between test and actual run in trigger

## 4.1.1 (2025-04-04)

- (Fix) Introducing the instant trigger as a new trigger instead of replacing the old one

## 4.1.0 (2025-04-04)

- (Feature) Making the Document Generated trigger instant instead of using polling
- (Chore) Setting up Prettier

## 4.0.1 (2022-07-07)

- (Fix) Skipping pagination when loading templates

## 4.0.0 (2022-02-27)

- (Breaking) Renaming App to Workspace everywhere
- (Breaking) Switching from calling /documents to /document_cards in the document-generated endpoint

## 3.2.0 (2021-11-23)

- (Add) Exposing the Public Share Link attribute for documents

## 3.1.1 (2021-09-14)

- (Fix) Force the pagination to load 100 records

## 3.0.1 (2021-07-07)

- (Fix) Boolean fields checks (`'Yes'` instead of `true`)
