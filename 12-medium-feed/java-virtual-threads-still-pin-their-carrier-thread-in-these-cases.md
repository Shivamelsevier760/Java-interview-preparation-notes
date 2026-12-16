---
title: "Java Virtual Threads Still Pin Their Carrier Thread in These Cases"
author: "Sohail Saifi"
url: "https://towardsdev.com/java-virtual-threads-still-pin-their-carrier-thread-in-these-cases-7ad83bef45c0?source=rss------concurrency-5"
published: "Tue, 15 Dec 2026 19:51:01 GMT"
source: "tag:concurrency"
tags: [concurrency, programming, java, jvm, software-engineering]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# Java Virtual Threads Still Pin Their Carrier Thread in These Cases

**Author:** Sohail Saifi
**Published:** Tue, 15 Dec 2026 19:51:01 GMT
**Tags:** concurrency, programming, java, jvm, software-engineering
**Source:** tag:concurrency
**URL:** <https://towardsdev.com/java-virtual-threads-still-pin-their-carrier-thread-in-these-cases-7ad83bef45c0?source=rss------concurrency-5>

## Excerpt

Put a Thread.sleep inside a static initializer, run it on a virtual thread under JDK 26, and the carrier thread stays stuck until the&#x2026; Continue reading on Towards Dev »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
