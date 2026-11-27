---
title: "SQL Server Table Compression"
author: "Alexander Obregon"
url: "https://medium.com/@AlexanderObregon/sql-server-table-compression-eabc9459c3de?source=rss-4f9731d3205------2"
published: "Thu, 26 Nov 2026 19:46:01 GMT"
source: "author:@AlexanderObregon"
tags: [data-science, sql, database, software-development, programming]
rating:        # fill in 1–5 after you read it
read: false    # flip to true when done
notes: ""      # your one-liner takeaway
---

# SQL Server Table Compression

**Author:** Alexander Obregon
**Published:** Thu, 26 Nov 2026 19:46:01 GMT
**Tags:** data-science, sql, database, software-development, programming
**Source:** author:@AlexanderObregon
**URL:** <https://medium.com/@AlexanderObregon/sql-server-table-compression-eabc9459c3de?source=rss-4f9731d3205------2>

## Excerpt

Image Source As more records are added to a database, tables naturally grow and take up more storage space. This can also mean SQL Server has more data to read when running queries, which can affect performance. Compression helps reduce the amount of space that data occupies without changing the values stored in the table. SQL Server offers two methods for rowstore tables and indexes, row compression and page compression. Row compression reduces the space needed to store individual values, while page compression goes further by finding repeated information across rows on the same page. Both…

## My notes

_(write your takeaways here after reading — questions this article could be asked
about in interviews, code snippets to remember, follow-up topics)_
