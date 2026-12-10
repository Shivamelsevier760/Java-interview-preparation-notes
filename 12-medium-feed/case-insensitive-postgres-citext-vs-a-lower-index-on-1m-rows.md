---
title: "Case-Insensitive Postgres: citext vs a lower() Index on 1M Rows"
author: "Martin"
url: "https://martin128.medium.com/case-insensitive-postgres-citext-vs-a-lower-index-on-1m-rows-7446e4d9a698?source=rss------backend-5"
published: "Thu, 10 Dec 2026 01:11:01 GMT"
source: "tag:backend"
tags: [database, backend, sql, programming, postgresql]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# Case-Insensitive Postgres: citext vs a lower() Index on 1M Rows

**Author:** Martin
**Published:** Thu, 10 Dec 2026 01:11:01 GMT
**Tags:** database, backend, sql, programming, postgresql
**Source:** tag:backend
**URL:** <https://martin128.medium.com/case-insensitive-postgres-citext-vs-a-lower-index-on-1m-rows-7446e4d9a698?source=rss------backend-5>

## Excerpt

Both approaches use an index and answer in well under a millisecond. The real differences show up in ORDER BY, unique constraints, and one&#x2026; Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
