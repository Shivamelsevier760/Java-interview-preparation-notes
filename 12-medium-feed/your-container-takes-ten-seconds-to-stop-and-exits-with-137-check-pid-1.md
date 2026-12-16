---
title: "Your Container Takes Ten Seconds to Stop and Exits With 137. Check PID 1."
author: "Architecture Unfiltered | By Devrim"
url: "https://medium.com/engineering-playbook/your-container-takes-ten-seconds-to-stop-and-exits-with-137-check-pid-1-e5dd0aa26575?source=rss------java-5"
published: "Tue, 15 Dec 2026 21:23:00 GMT"
source: "tag:java"
tags: [devops, backend-development, kubernetes, java, docker]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# Your Container Takes Ten Seconds to Stop and Exits With 137. Check PID 1.

**Author:** Architecture Unfiltered | By Devrim
**Published:** Tue, 15 Dec 2026 21:23:00 GMT
**Tags:** devops, backend-development, kubernetes, java, docker
**Source:** tag:java
**URL:** <https://medium.com/engineering-playbook/your-container-takes-ten-seconds-to-stop-and-exits-with-137-check-pid-1-e5dd0aa26575?source=rss------java-5>

## Excerpt

When a shell runs as PID 1, SIGTERM never reaches the JVM, graceful shutdown never runs, and docker stop ends in SIGKILL. Exec form, exec&#x2026; Continue reading on ProdRescue Engineering Mastery »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
