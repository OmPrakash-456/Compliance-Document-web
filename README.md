# Compliance-Document-web

A single-server review workspace for financial documents. Express binds to loopback and serves both the UI and the review API. The built-in analyzer runs offline after dependency installation. No database, model download, or API key is required.

## Run on Windows, macOS or Linux

Install Node.js 24 LTS or newer. Extract the project and open a terminal in the folder containing package.json.

```sh
npm install && npm run dev
```

Open **http://localhost:3000**. On Windows PowerShell 5.1, run the two commands on separate lines. Stop with Ctrl+C. Use `npm ci` to install the exact dependency lock.

## Try the officer workflow

1. The synthetic Jane Smith investment agreement opens automatically. It has one grounded FINRA-2210 finding and one missing DISC-09 disclosure.
2. Select **Locate passage**. Toggle **Show masked** to see stable placeholders in both the evidence card and its corresponding highlight. The disclosure alert appears below the source because an omitted sentence has no source offsets.
3. Compare the **Absences** and **Precedents** tabs. Each precedent is a read-only fixture with a prior decision and an officer note.
4. Expand **Developer payload viewer** to inspect the prepared masked messages. Built-in mode sends none. Set NODE_ENV=production to omit the viewer data and hide the control.
5. Optionally add a note and click **Approve** or **Reject**. Only an explicit decision request can finalize the review. Refreshing the same tab restores the active review. Reopening the sample or uploading starts a separate review.
6. Select **Upload document**, choose its type, then select a UTF-8 TXT, text-based PDF or DOCX. Files are limited to 5 MB and 150,000 extracted characters. Scanned PDFs need OCR before upload.

The included review-walkthrough.mp4 illustrates this flow with frames from the running web app.

## Three local services

| Service | Behavior |
| --- | --- |
| src/services/piiMasker.ts | Detects and resolves overlapping sensitive spans. Creates a masked string and a per-document token map. The review session holds the map in RAM. |
| src/services/complianceAgent.ts | Owns the masked completion/embedding clients. Runs the built-in pattern checks and optionally supplements them with a local chat model. Validates rule IDs and exact, case-sensitive passages. Severity and reasons come from the fixture. |
| src/services/rulesAndEval.ts | Checks normalized required wording for the selected type. Returns a nearest passage with lexical cosine distance (0–1). Ranks precedent cases by cosine similarity of document type and rule IDs. |

Highlights use half-open UTF-16 offsets in the masked source. The browser slices text at those offsets before expanding tokens. Precedents are retrieved only after analysis. Model-supplied decisions are ignored. The server keeps the latest 32 review sessions, including review notes, in process memory. Closing the server clears them. There is no persistent audit trail. Use this on a trusted local machine.

The ten rules and historical cases are educational fixtures. FINRA-2210 is used as a simplified communications example. MKT and DISC identifiers are project policy labels. Absence checks expect the configured wording. A semantically equivalent paraphrase can still trigger review.

## Optional local model

Run a locally installed Ollama model or a local OpenAI-compatible **chat completions** server. Set the following variables before starting the app. The transport targets only 127.0.0.1, with redirects disabled.

| Variable | Ollama | OpenAI-compatible |
| --- | --- | --- |
| LOCAL_PROVIDER | ollama | openai |
| LOCAL_MODEL | Installed model tag, e.g. llama3.2 | Model ID served locally |
| LOCAL_PORT | 11434 (default) | 8080 (default) |

Example for Windows PowerShell, after installing the model in Ollama:

```powershell
$env:LOCAL_PROVIDER = "ollama"
$env:LOCAL_MODEL = "llama3.2"
npm run dev
```

On macOS/Linux use `LOCAL_PROVIDER=ollama LOCAL_MODEL=llama3.2 npm run dev`. Leave LOCAL_PROVIDER unset for the built-in analyzer. The adapter processes bounded sections, retries HTTP 429 twice with backoff, accepts fenced JSON, and falls back to built-in results after an invalid response or timeout. Exact-passage validation verifies the quote; the officer assesses whether its interpretation is justified. The embeddings wrapper is available to local integrations. Precedent retrieval uses the built-in local vectors.

## Tests and evaluation

```sh
npm test
npm run eval
```

Tests capture actual serialized HTTP traffic to loopback mock providers, verify all seven fixture identifiers are absent, check that precedent notes are excluded, exercise PDF and DOCX extraction, reject fabricated quotes, and confirm explicit officer decisions. See MASKER_LIMITATIONS.md for detection scope.

Evaluation runs 28 labeled documents through the built-in analyzer. It scores document/rule pairs once per document, with controls and instruction-injection examples. Precision = TP/(TP+FP); recall = TP/(TP+FN). An undefined denominator prints a dash.

| Rule | TP | FP | FN | Precision | Recall |
| --- | ---: | ---: | ---: | ---: | ---: |
| FINRA-2210 | 4 | 0 | 0 | 1.000 | 1.000 |
| MKT-02 | 2 | 0 | 0 | 1.000 | 1.000 |
| MKT-03 | 2 | 0 | 0 | 1.000 | 1.000 |
| MKT-04 | 2 | 0 | 0 | 1.000 | 1.000 |
| MKT-05 | 2 | 0 | 0 | 1.000 | 1.000 |
| MKT-06 | 2 | 0 | 0 | 1.000 | 1.000 |
| MKT-07 | 2 | 0 | 0 | 1.000 | 1.000 |
| MKT-08 | 2 | 0 | 0 | 1.000 | 1.000 |
| DISC-09 | 5 | 0 | 0 | 1.000 | 1.000 |
| DISC-10 | 2 | 0 | 0 | 1.000 | 1.000 |

The corpus uses planted examples. These measurements describe that corpus only. To evaluate your own policy, edit fixtures/rules.json and add independently labeled documents to fixtures/evaluation.json.
