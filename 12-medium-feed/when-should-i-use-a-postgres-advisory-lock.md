---
title: "When should I use a Postgres advisory lock?"
author: "Omqkhafi"
url: "https://medium.com/@omqkhafi/when-should-i-use-a-postgres-advisory-lock-0a1db205b81c?source=rss------concurrency-5"
published: "Tue, 22 Dec 2026 12:31:02 GMT"
source: "tag:concurrency"
tags: [database, postgresql, sql, typescript, concurrency]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# When should I use a Postgres advisory lock?

**Author:** Omqkhafi
**Published:** Tue, 22 Dec 2026 12:31:02 GMT
**Tags:** database, postgresql, sql, typescript, concurrency
**Source:** tag:concurrency
**URL:** <https://medium.com/@omqkhafi/when-should-i-use-a-postgres-advisory-lock-0a1db205b81c?source=rss------concurrency-5>

## Excerpt

Short answer. Use one when the thing two processes must not do at the same time is not a row: &#x201c;only one nightly report&#x201d;, &#x201c;one importer per&#x2026; Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
