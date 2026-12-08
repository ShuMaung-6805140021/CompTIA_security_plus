# Logical Access Logs

**Logical Access Logs** track activities performed by users on digital systems, applications, databases, and network resources.

They help investigators understand **who accessed a digital resource, what they accessed, and what actions they performed.**

## Examples of Logical Access Logs

| System         | Example of Activity             | What the Log Records                                                      |
| -------------- | ------------------------------- | ------------------------------------------------------------------------- |
| **File Share** | Opening a shared network folder | Who accessed the folder, when, and which files they opened                |
| **Database**   | Running a SQL query             | Who executed the query, when it was executed, and what data was requested |
| **SharePoint** | Accessing a sensitive folder    | Which user accessed the folder and when                                   |
| **CRM**        | Pulling a customer record       | Which employee viewed or retrieved a customer's information               |

## Practical Examples

### 1. File Share

An employee opens a shared folder:

```plaintext
User: John
Resource: \\FileServer\Finance
Action: Opened confidential.xlsx
Time: 10:15 AM
```

### 2. Database

An employee runs a SQL query:

```sql
SELECT * FROM customers;
```

The database log might record:

```plaintext
User: admin
Database: CustomerDB
Action: Executed SQL query
Time: 10:30 AM
```

### 3. SharePoint

An employee accesses a sensitive folder:

```plaintext
User: Sarah
Resource: SharePoint/HR/Employee_Records
Action: Accessed folder
Time: 11:00 AM
```

### 4. CRM (Customer Relationship Management)

An employee retrieves a customer's record:

```plaintext
User: David
System: CRM
Action: Viewed customer record
Customer ID: C1025
Time: 11:30 AM
```

## Why Are Logical Access Logs Important?

1. **Detect unauthorized access:** Identify users accessing resources without permission.
2. **Investigate data breaches:** Determine whether someone viewed or retrieved sensitive information.
3. **Monitor user activities:** Understand how employees use systems and applications.
4. **Support compliance:** Provide records for security audits and investigations.

## Remember for Exams

| Term                    | Meaning                                       |
| ----------------------- | --------------------------------------------- |
| **Logical Access Logs** | Track access to digital systems and resources |
| **File Share**          | Accessing shared network folders or files     |
| **Database**            | Running queries or accessing database records |
| **SharePoint**          | Accessing documents and folders               |
| **CRM**                 | Viewing or retrieving customer records        |

**Easy way to remember:** Logical Access Logs answer:

- **WHO** accessed the resource?
- **WHAT** resource did they access?
- **WHEN** did they access it?
- **WHAT ACTION** did they perform?

**Important distinction:** Authentication logs record login attempts, while logical access logs record what users access after they have authenticated.

-

###

## Window Event ID

- 4624 = successful login
- 4625 = failed login
- 4672 = special privileges assigned to a new login

## Linux

- /var/log/auth.log
- /var/log/secure
