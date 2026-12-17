---
title: "Your Postgres Job Queue Isn’t Parallel: @Lock(PESSIMISTIC_WRITE) Without SKIP LOCKED"
author: "Cem Dırman"
url: "https://medium.com/@cemdrman/your-postgres-job-queue-isnt-parallel-lock-pessimistic-write-without-skip-locked-0c84ac581a8e?source=rss------concurrency-5"
published: "Wed, 16 Dec 2026 19:00:06 GMT"
source: "tag:concurrency"
tags: [spring-boot, postgresql, hibernate, concurrency, java]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# Your Postgres Job Queue Isn’t Parallel: @Lock(PESSIMISTIC_WRITE) Without SKIP LOCKED

**Author:** Cem Dırman
**Published:** Wed, 16 Dec 2026 19:00:06 GMT
**Tags:** spring-boot, postgresql, hibernate, concurrency, java
**Source:** tag:concurrency
**URL:** <https://medium.com/@cemdrman/your-postgres-job-queue-isnt-parallel-lock-pessimistic-write-without-skip-locked-0c84ac581a8e?source=rss------concurrency-5>

## Excerpt

You skipped the message broker. The job table lives in Postgres, a few app instances poll it, and each one claims a batch of PENDING rows&#x2026; Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
