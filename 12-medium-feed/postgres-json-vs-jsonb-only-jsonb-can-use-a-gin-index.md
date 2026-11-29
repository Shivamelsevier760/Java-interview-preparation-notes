---
title: "Postgres JSON vs JSONB: Only JSONB Can Use a GIN Index"
author: "Martin"
url: "https://martin128.medium.com/postgres-json-vs-jsonb-only-jsonb-can-use-a-gin-index-8815cb1e22dc?source=rss------backend-5"
published: "Sun, 29 Nov 2026 01:11:01 GMT"
source: "tag:backend"
tags: [sql, postgresql, backend, programming, database]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# Postgres JSON vs JSONB: Only JSONB Can Use a GIN Index

**Author:** Martin
**Published:** Sun, 29 Nov 2026 01:11:01 GMT
**Tags:** sql, postgresql, backend, programming, database
**Source:** tag:backend
**URL:** <https://martin128.medium.com/postgres-json-vs-jsonb-only-jsonb-can-use-a-gin-index-8815cb1e22dc?source=rss------backend-5>

## Excerpt

Same 100k documents in both columns. jsonb costs a little more disk, but a GIN index takes a key lookup from 7 ms to 0.1 ms, and a json&#x2026; Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
