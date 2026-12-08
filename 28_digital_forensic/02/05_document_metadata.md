# Document Metadata

**Document Metadata** refers to information stored within a document file that describes details about the document, its creator, modification history, and properties.

Document metadata can be found in file formats such as Microsoft Word (`.docx`), Excel (`.xlsx`), and PDF (`.pdf`).

## 1. What Information Can Document Metadata Include?

**Examples:**

- **Author:** The name of the person who created the document.
- **Creation Date:** The date and time when the document was originally created.
- **Last Modified Date:** The date and time when the document was last modified.
- **Company Name:** The organization associated with the document.
- **Document Title:** The title or name of the document.
- **Software Used:** The application used to create or edit the document.
- **Revision History:** Information about document revisions, when available.

## 2. Example of Document Metadata

```plaintext id="4n2q7m"
File Name:          Security_Report.docx
Author:             John Smith
Company:            ABC Corporation
Document Title:     Security Assessment Report
Created:            2026-12-01 09:30:00
Last Modified:      2026-12-08 14:20:00
Software:           Microsoft Word
Revision Number:    5
```

This information helps an investigator understand who created the document, when it was created, and when it was last modified.

## 3. Why Is Document Metadata Important in Cybersecurity?

| Purpose                      | Explanation                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------ |
| Digital Forensics            | Examine document properties during investigations.                                         |
| Author Identification        | Identify the person associated with a document.                                            |
| Timeline Reconstruction      | Determine when a document was created or modified.                                         |
| Insider Threat Investigation | Identify potentially suspicious document activities.                                       |
| OSINT Investigation          | Discover information about individuals or organizations from publicly available documents. |
| Data Leakage Investigation   | Identify sensitive information accidentally exposed through document metadata.             |

## 4. Practical Cybersecurity Example

Imagine an employee accidentally uploads a confidential company document to a public website.

A security investigator examines the document metadata:

1. **Author:** Identifies the person associated with the document.
2. **Creation Date:** Determines when the document was created.
3. **Last Modified Date:** Checks when the document was last edited.
4. **Company Name:** Identifies the organization associated with the document.
5. **Revision History:** Examines available revision information.

This information can help investigators understand the document's origin and support a data leakage investigation.

## 5. Useful Tools

### 1. ExifTool

ExifTool can extract metadata from many document formats.

```bash
exiftool document.docx
```

### 2. PDFinfo

PDFinfo displays information about PDF files.

```bash
pdfinfo report.pdf
```

### 3. Microsoft Word

You can view document metadata through:

`File → Info → Properties`

## Remember

- **Author:** Who created or is associated with the document.
- **Creation Date:** When the document was created.
- **Last Modified Date:** When the document was last modified.
- **Software Used:** Which application created or edited the document.
- **Revision History:** Information about document changes, when available.

**SOC Analyst Tip:** Document metadata is useful in digital forensics and OSINT investigations. However, metadata can be modified, removed, or inaccurate, so investigators should verify it using other evidence.
