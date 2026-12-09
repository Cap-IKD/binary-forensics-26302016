# Binary Format (CIUF)

## Header (16 bytes)
- Bytes 0..3: magic CIUF; bytes 4..5: version 1; bytes 6..7: record_count 20; bytes 8..9: record_size 48; bytes 10..11: header_size 16; bytes 12..13: evidence_no; bytes 14..15: reserved 0.

## Record (48 bytes)
- Bytes 0..1: id (1..999); byte 2: status (0xA1 active, 0xD0 deleted); byte 3: type (1 text, 2 int32 array, 3 two floats); bytes 4..5: data_length; bytes 6..7: checksum; bytes 8..23: filename; bytes 24..47: payload.
