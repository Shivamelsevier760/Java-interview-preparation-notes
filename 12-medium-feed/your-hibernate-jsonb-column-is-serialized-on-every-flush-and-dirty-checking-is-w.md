---
title: "Your Hibernate JSONB Column Is Serialized on Every Flush, and Dirty Checking Is Why"
author: "Cem Dırman"
url: "https://medium.com/@cemdrman/your-hibernate-jsonb-column-is-serialized-on-every-flush-and-dirty-checking-is-why-9803be656c85?source=rss------spring_boot-5"
published: "Sun, 20 Dec 2026 09:11:10 GMT"
source: "tag:spring-boot"
tags: [spring-boot, postgresql, jpa, hibernate, java]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# Your Hibernate JSONB Column Is Serialized on Every Flush, and Dirty Checking Is Why

**Author:** Cem Dırman
**Published:** Sun, 20 Dec 2026 09:11:10 GMT
**Tags:** spring-boot, postgresql, jpa, hibernate, java
**Source:** tag:spring-boot
**URL:** <https://medium.com/@cemdrman/your-hibernate-jsonb-column-is-serialized-on-every-flush-and-dirty-checking-is-why-9803be656c85?source=rss------spring_boot-5>

## Excerpt

You mapped a JSONB column the modern way: @JdbcTypeCode(SqlTypes.JSON) on a field, no third-party library, no custom UserType. It works&#x2026; Continue reading on Medium »

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
