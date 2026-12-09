# Testing and Validation

## Build Command
gcc -Wall -Wextra -std=c11 -o forensics src/main.c

## Evidence Run
Command: .\forensics.exe evidence\evidence.bin
Result: Parsed 976-byte file (16-byte header + 20 records of 48 bytes). Found 14 VALID_ACTIVE, 3 RECOVERED, and 3 invalid records (ID-285 BAD_CHECKSUM, ID-591 INVALID_LENGTH 182, ID-675 DAMAGED_STATUS 0xD1). Also generated recovery_report.txt.
