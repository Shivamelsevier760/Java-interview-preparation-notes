---
title: "RestClient.Builder Is Not Thread-Safe: A Race Condition I Found on CI pipeline"
author: "Sivakorn Wongponkanan"
url: "https://medium.com/ascend-developers/restclient-builder-is-not-thread-safe-a-race-condition-i-found-on-ci-pipeline-e34d5b390884?source=rss------concurrency-5"
published: "Fri, 04 Dec 2026 08:52:26 GMT"
source: "tag:concurrency"
tags: [spring-boot-3, linearizability, asynchronous-programming, rest-client, concurrency]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# RestClient.Builder Is Not Thread-Safe: A Race Condition I Found on CI pipeline

**Author:** Sivakorn Wongponkanan
**Published:** Fri, 04 Dec 2026 08:52:26 GMT
**Tags:** spring-boot-3, linearizability, asynchronous-programming, rest-client, concurrency
**Source:** tag:concurrency
**URL:** <https://medium.com/ascend-developers/restclient-builder-is-not-thread-safe-a-race-condition-i-found-on-ci-pipeline-e34d5b390884?source=rss------concurrency-5>

## Excerpt

How a shared builder bean caused a race condition when calling build() concurrently Continue reading on Ascend Developers »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
