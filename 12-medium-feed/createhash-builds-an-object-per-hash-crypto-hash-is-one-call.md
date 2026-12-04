---
title: "createHash Builds an Object Per Hash. crypto.hash Is One Call"
author: "Martin"
url: "https://martin128.medium.com/createhash-builds-an-object-per-hash-crypto-hash-is-one-call-8105b4ca0e86?source=rss------backend-5"
published: "Fri, 04 Dec 2026 12:11:01 GMT"
source: "tag:backend"
tags: [backend, software-development, nodejs, programming, javascript]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# createHash Builds an Object Per Hash. crypto.hash Is One Call

**Author:** Martin
**Published:** Fri, 04 Dec 2026 12:11:01 GMT
**Tags:** backend, software-development, nodejs, programming, javascript
**Source:** tag:backend
**URL:** <https://martin128.medium.com/createhash-builds-an-object-per-hash-crypto-hash-is-one-call-8105b4ca0e86?source=rss------backend-5>

## Excerpt

Hashing a million short strings, the one-shot crypto.hash ran about 2.4x faster than createHash().update().digest(), because it skips the&#x2026; Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
