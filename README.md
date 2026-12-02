# Hash and XOF KAT

## Single claim

Byte-for-byte match against the supplied NIST oracles for SHA2-512/256, SHA3-224, SHAKE-128, and SHAKE-256.

## Contents

- `SHA2-512-256-1.0__internalProjection.json` — AFT (1024 cases), MCT, and LDT groups with multi-gigabyte repeating messages up to 68 GB.
- `SHA3-224-2.0__internalProjection.json` — AFT cases plus LDT groups with the same large-message expansion technique.
- `SHAKE-128-FIPS202__internalProjection.json` — variable-length output XOF vectors.
- `SHAKE-256-FIPS202__internalProjection.json` — variable-length output XOF vectors, sample set.

## Notes

LDT (Large Data Test) cases use an 8-byte repeating pattern expanded to full lengths of 8 GB, 16 GB, 32 GB, and 64 GB. A conforming implementation must hash the expanded message, not the seed alone.
