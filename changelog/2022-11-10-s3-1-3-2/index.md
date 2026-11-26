---
title: "S3 1.3.2"
slug: s3-1-3-2
tags: ["S3"]
---

## **GENERAL**

- **GetObject** function will now append data when writing to disk if a file already exists, make sure you **delete** old existing files as it will no longer **overwrite** the file. This is useful when trying to download large files as chunks
- New utility function “**File Size on Disk**“
- New utility function “**ToString** (int64)
- [New Downloading Large Files example](<https://eeldev.com/index.php/docs/s3/getting-started/downloading-files/>)

![](<./01-screenshot-2022-11-10-191504.png>)

![](<./02-screenshot-2022-11-10-191520.png>)

ToString
