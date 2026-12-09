# Problem Analysis

## Objective
Parse and validate CIUF binary forensic files, classify records, decode recovered payloads, and write output to stdout and recovery_report.txt.

## Key Challenges and Edge Cases
- Little-endian decoding for u16, u32, i32, and float values.
- Catching invalid headers, file sizes, status/type/ID/length values, bad checksums, and duplicate IDs.
- Recovering and decoding deleted records (status 0xD0) that pass all checks.
