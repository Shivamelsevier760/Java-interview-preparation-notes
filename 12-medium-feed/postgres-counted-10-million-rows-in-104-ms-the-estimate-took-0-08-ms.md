---
title: "Postgres Counted 10 Million Rows in 104 ms. The Estimate Took 0.08 ms"
author: "Martin"
url: "https://martin128.medium.com/postgres-counted-10-million-rows-in-104-ms-the-estimate-took-0-08-ms-c4f8a7fa07b7?source=rss------backend-5"
published: "Tue, 15 Dec 2026 12:11:01 GMT"
source: "tag:backend"
tags: [postgresql, sql, programming, backend, database]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# Postgres Counted 10 Million Rows in 104 ms. The Estimate Took 0.08 ms

**Author:** Martin
**Published:** Tue, 15 Dec 2026 12:11:01 GMT
**Tags:** postgresql, sql, programming, backend, database
**Source:** tag:backend
**URL:** <https://martin128.medium.com/postgres-counted-10-million-rows-in-104-ms-the-estimate-took-0-08-ms-c4f8a7fa07b7?source=rss------backend-5>

## Excerpt

On a 10 million row table, SELECT COUNT(*) does a full scan, while pg_class.reltuples answers in well under a millisecond, as long as&#x2026; Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
