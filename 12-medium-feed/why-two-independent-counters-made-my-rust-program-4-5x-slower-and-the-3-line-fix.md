---
title: "Why Two Independent Counters Made My Rust Program 4.5x Slower (And the 3-Line Fix)"
author: "SOVANNARO"
url: "https://medium.com/@highsongs2020/why-two-independent-counters-made-my-rust-program-4-5x-slower-and-the-3-line-fix-ed14051084f2?source=rss------concurrency-5"
published: "Tue, 08 Dec 2026 11:01:01 GMT"
source: "tag:concurrency"
tags: [rust, concurrency, programming, software-engineering, performance]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# Why Two Independent Counters Made My Rust Program 4.5x Slower (And the 3-Line Fix)

**Author:** SOVANNARO
**Published:** Tue, 08 Dec 2026 11:01:01 GMT
**Tags:** rust, concurrency, programming, software-engineering, performance
**Source:** tag:concurrency
**URL:** <https://medium.com/@highsongs2020/why-two-independent-counters-made-my-rust-program-4-5x-slower-and-the-3-line-fix-ed14051084f2?source=rss------concurrency-5>

## Excerpt

Two threads, two separate counters, no locks, and still slow. Here&#x2019;s what false sharing is and how a tiny alignment change fixed it. Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
