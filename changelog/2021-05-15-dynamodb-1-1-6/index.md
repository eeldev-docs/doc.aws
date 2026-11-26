---
title: "DynamoDB 1.1.6"
slug: dynamodb-1-1-6
tags: ["DynamoDB"]
---

## **General**

- Client Objects are now constructed **asynchronously**, projects should no longer “hang” for several seconds due to slow DNS resolving. However, you must **wait** until the **Client object has been constructed!** See included image below for an example.
- AWS SDK libs are now Release built instead of Release+Debug to reduce it’s size

![](<./01-5f58008090ee0c8e7bb362a78a5c4c8a-2.png>)
