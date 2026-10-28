- RAID 1 stores identical copies of data on two or more drives. This technique is called mirroring.

- The main purpose of RAID 1 is to provide redundancy and improve data availability when a drive fails.

- Unlike RAID 0, RAID 1 duplicates data rather than splitting it across drives without a backup copy.

1. How does RAID 1 work?

- Imagine you have two hard drives, each with 1 TB of storage.
- When you save a file to Drive 1, the RAID system also writes the same data to Drive 2.
- If Drive 1 fails, Drive 2 still contains the file.
- The RAID system can continue providing access to the data while the failed drive is replaced and the mirror is rebuilt, assuming the remaining drive and RAID configuration are healthy.

2. Why is RAID 1 useful?

- There are three important points to understand.

## Redundancy

- The same data exists on more than one drive. If one drive fails, another copy remains available.

## Availability

- The system can often continue operating after one drive fails, reducing interruption while the drive is replaced.

## Data protection against drive failure

- Mirroring helps protect against the loss of a single drive, but it does not protect against every cause of data loss.

3. How much storage capacity does RAID 1 provide?

- With two equal-sized drives, the usable capacity is approximately the size of one drive, because the second drive stores a duplicate copy.
