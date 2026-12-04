---
title: "restic in docker run — rm: why every backup re-reads everything (we reproduced it)"
author: "Rozoom News"
url: "https://medium.com/@rozoomnews/restic-in-docker-run-rm-why-every-backup-re-reads-everything-we-reproduced-it-a6265d68b264?source=rss------docker-5"
published: "Fri, 04 Dec 2026 09:02:49 GMT"
source: "tag:docker"
tags: [docker, linux, backup, devops, self-hosting]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# restic in docker run — rm: why every backup re-reads everything (we reproduced it)

**Author:** Rozoom News
**Published:** Fri, 04 Dec 2026 09:02:49 GMT
**Tags:** docker, linux, backup, devops, self-hosting
**Source:** tag:docker
**URL:** <https://medium.com/@rozoomnews/restic-in-docker-run-rm-why-every-backup-re-reads-everything-we-reproduced-it-a6265d68b264?source=rss------docker-5>

## Excerpt

A fresh container gets a random hostname, restic finds no parent snapshot and hashes every file again. We reproduced it on a small&#x2026; Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
