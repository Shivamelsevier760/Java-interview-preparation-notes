---
title: "The Classloader Leak That Killed Our Service After Every Seventh Deploy"
author: "Naveen Metta"
url: "https://naveen-metta.medium.com/the-classloader-leak-that-killed-our-service-after-every-seventh-deploy-c38d4bc6968e?source=rss------jvm-5"
published: "Wed, 23 Dec 2026 03:31:01 GMT"
source: "tag:jvm"
tags: [jvm, java, classloading, production, memory-leak]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# The Classloader Leak That Killed Our Service After Every Seventh Deploy

**Author:** Naveen Metta
**Published:** Wed, 23 Dec 2026 03:31:01 GMT
**Tags:** jvm, java, classloading, production, memory-leak
**Source:** tag:jvm
**URL:** <https://naveen-metta.medium.com/the-classloader-leak-that-killed-our-service-after-every-seventh-deploy-c38d4bc6968e?source=rss------jvm-5>

## Excerpt

Metaspace kept growing by 90 MB per hot reload, and the culprit was a single ThreadLocal nobody remembered writing. Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
