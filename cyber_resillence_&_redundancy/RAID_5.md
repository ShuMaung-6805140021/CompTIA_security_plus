RAID 5 — Striping with Distributed Parity

Definition:
RAID 5 combines data striping with distributed parity across
at least three physical drives.

Main purposes:

- Improve read performance for suitable workloads.
- Use storage capacity efficiently.
- Provide redundancy and tolerate one drive failure.

How it works:

1. Data is split into blocks.
2. Data blocks are distributed across drives.
3. Parity information is calculated and distributed across drives.
4. If one drive fails, parity helps reconstruct the missing data.

Capacity formula:
Usable capacity = (Number of drives - 1) x Capacity per drive

Example:
Three 1 TB drives provide approximately 2 TB of usable capacity.

Advantages:

- Better capacity efficiency than mirroring in many configurations.
- Can tolerate one drive failure.
- Provides redundancy through parity.

Disadvantages:

- Requires at least three drives.
- Writes can be slower because parity must be calculated and updated.
- Cannot tolerate two drive failures in the same RAID 5 array.
- Rebuilding can take time.

Important:
RAID 5 is not a replacement for independent backups.
