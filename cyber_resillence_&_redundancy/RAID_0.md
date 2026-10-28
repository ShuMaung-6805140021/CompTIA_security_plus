RAID 0 — Striping

Definition:
RAID 0 distributes data blocks across multiple physical drives.

Main purpose:

- Improve read/write performance.
- Combine the capacity of multiple drives.

Advantages:

- High performance for suitable workloads.
- Uses approximately the combined capacity of all drives.

Disadvantages:

- No redundancy.
- No fault tolerance.
- If one drive fails, the entire RAID 0 volume is generally unusable.

Example:
Two 1 TB drives in RAID 0 provide approximately 2 TB of usable capacity.

Important:
RAID 0 is not suitable when fault tolerance is required.
It does not replace backups.
