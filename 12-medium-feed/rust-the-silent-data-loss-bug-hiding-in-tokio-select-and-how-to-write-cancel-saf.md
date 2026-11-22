---
title: "Rust: The Silent Data-Loss Bug Hiding in tokio::select! (And How to Write Cancel-Safe Async Code)"
author: "Sopheaktra Yorn"
url: "https://medium.com/@yornsopheaktra/rust-the-silent-data-loss-bug-hiding-in-tokio-select-and-how-to-write-cancel-safe-async-code-99db10e79d95?source=rss------concurrency-5"
published: "Sun, 22 Nov 2026 13:17:22 GMT"
source: "tag:concurrency"
tags: [concurrency, software-engineering, rust, backend-development, programming]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# Rust: The Silent Data-Loss Bug Hiding in tokio::select! (And How to Write Cancel-Safe Async Code)

**Author:** Sopheaktra Yorn
**Published:** Sun, 22 Nov 2026 13:17:22 GMT
**Tags:** concurrency, software-engineering, rust, backend-development, programming
**Source:** tag:concurrency
**URL:** <https://medium.com/@yornsopheaktra/rust-the-silent-data-loss-bug-hiding-in-tokio-select-and-how-to-write-cancel-safe-async-code-99db10e79d95?source=rss------concurrency-5>

## Excerpt

Rust&#x2019;s borrow checker stops data races at compile time &#x2014; but it will happily let tokio::select! drop a half-executed Future in the middle&#x2026; Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
