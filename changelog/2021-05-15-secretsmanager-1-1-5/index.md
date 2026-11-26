---
title: "SecretsManager 1.1.5"
slug: secretsmanager-1-1-5
tags: ["Secrets Manager"]
---

## **General**

- Client Objects are now constructed **asynchronously**, projects should no longer “hang” for several seconds due to slow DNS resolving. However, you must **wait** until the **Client object has been constructed!** See included image below for an example.
- AWS SDK libs are now Release built instead of Release+Debug to reduce it’s size

![](<./01-5f58008090ee0c8e7bb362a78a5c4c8a-2.png>)
