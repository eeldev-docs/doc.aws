---
title: "Polly 1.1.5"
slug: polly-1-1-5
tags: ["Polly"]
---

## **General**

- You have to Construct a **Polly Audio object** and pass this into the Request information before calling “**Synthesize Speech**“
- You must now call “**Destroy Polly Audio**” to mark the audio object for deletion, otherwise it will **not be garbage collected**
- You can now get the duration of the audio in seconds using “**GetDuration**” function
- Polly Client Objects are now constructed **asynchronously**, projects should no longer “hang” for several seconds due to slow DNS resolving. However, you must **wait** until the **Client object has been constructed!**

![](<./01-dcd89ecf3de9ab00ebc5b6a1ddd4b035.png>)

![](<./02-5ffab54faa417a70e7a27e38065d2bcb.png>)
