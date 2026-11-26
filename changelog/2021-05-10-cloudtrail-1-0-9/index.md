---
title: "CloudTrail 1.0.9"
slug: cloudtrail-1-0-9
tags: ["CloudTrail"]
---

## **General**

- Client Objects are now constructed **asynchronously**, projects should no longer “hang” for several seconds due to slow DNS resolving. However, you must **wait** until the **Client object has been constructed!** See included image below for an example.

![](<./01-5f58008090ee0c8e7bb362a78a5c4c8a-1.png>)
