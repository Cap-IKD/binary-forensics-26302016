# Design and Algorithm

## Data Structures
- RecordClass enum, PayloadUnion, Record struct, and ReportStats struct in src/main.c.

## Processing Pipeline
1. Open file in rb mode and verify total byte size.
2. Validate the 16-byte CIUF header.
3. Parse raw 48-byte records.
4. Classify, recover, and decode payloads.
5. Write report to stdout and recovery_report.txt.
