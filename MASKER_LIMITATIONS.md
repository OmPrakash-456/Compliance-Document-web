# Masking scope and limitations

The built-in detector uses ordered regular expressions and case heuristics. The zero-PII integration test means zero occurrences of the seven known fixture identifiers in captured HTTP payloads. Arbitrary documents can contain identifying details outside that coverage.

| Category | Covered examples | Boundary |
| --- | --- | --- |
| Names | Jane Smith, a name following “Client:” | Single names in prose, initials, capitalization variants and non-Latin names may be missed. Title-case organizations can be overmasked. |
| Email | jane.smith@example.test | Obfuscation, inserted whitespace and internationalized addresses may evade detection. |
| Phone | (415) 555-0199, contiguous ten digits | International grouping, extensions and OCR errors require review. |
| Street address | 123 Main Street, common English street suffixes | Apartment suffixes, rural addresses and many non-US formats are incomplete. |
| SSN | 987-65-4321, nine digits after SSN label | Context-free bare digits and alternate separators are ambiguous. |
| Account | #AC-99120, account-labeled digit strings | Unusual identifiers, IBANs, and account numbers separated by layout or punctuation may be missed. |
| Dollars | $25,000, $1.25 million | All recognized dollar values are masked conservatively, including market-wide figures. Written-out amounts and other currencies need additional rules. |

FINRA-2210 and S&P 500 are preserved in the test. The mapper skips literal token names already present in the source, reuses tokens for identical values in one document, and resolves overlaps by detector priority. A partial recognition can leave surrounding details visible. Unicode confusables, zero-width characters and line breaks can defeat recognition. Structured redaction of PDFs or DOCX files themselves is outside this workflow.

Only extracted text enters the model pipeline. PDF extraction follows the text layer; images, embedded files and OCR are excluded. DOCX extraction reads body, header and footer text. Comments, tracked deletions, embedded spreadsheets and images may contain information absent from the review. The original uploaded file remains unchanged.

The browser receives the mapping because an officer needs to read the original passages. The masked view changes presentation only. The review includes local personal data in browser and process memory. Server application logs omit file bodies, mappings, filenames, and notes. A separately operated local model server controls its own logging. Use the built-in analyzer when no model request should be made.
