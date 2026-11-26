---
title: "GAMELIFT CLIENT 1.4.1"
slug: gamelift-client-1-4-1
tags: ["GameLift"]
---

## **GENERAL**

- Fixed result values from “**Describe Fleet Attributes**” function not being set correctly *Thanks to Rei for finding and reporting this bug*
- Added two new utility functions **GetLogFilePathName** **GetGamePortFromWorld** *Thanks to Untraceable Smurf for these great additions*

**Get Game Port from World** can be used to get the current server port, this will be the port that the NetDriver is currently bound to

![](<./01-screenshot-2022-11-23-005931.png>)

**Get Log File Path Name** will get Path, Filename and Extension of the games current logfile, by default is in your projects Saved dir

![](<./02-screenshot-2022-11-23-010954.png>)
