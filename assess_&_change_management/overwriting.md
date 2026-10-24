Replacing the existing data on a storage device with random bits of information to ensure that the original data is obscured

Overwriting is a data sanitization technique that writes new data over existing data on a storage device to make the original information difficult or infeasible to recover.

In cybersecurity, overwriting is commonly associated with the Clear sanitization method when an appropriate, validated technique is used.

1. How does overwriting work?

- A storage device contains old data, such as confidential company files.
- A sanitization tool writes new data over the locations containing the old data.
- The original data is replaced or obscured by the new data.
- The result is verified to ensure the sanitization process was successful.

The new data may consist of zeros, ones, or patterns of bits; it does not always have to be random.

2. Example

- A company wants to reuse an old hard drive that contains employee records.
- Instead of simply deleting the files, the IT team uses an appropriate overwriting method to replace the existing data. The team then verifies the result before reusing the drive.

- Important: Overwriting can work well for many traditional hard drives, but it may not reliably sanitize every area of an SSD because of wear leveling and internal storage management. An appropriate device-specific sanitization method should be selected.
