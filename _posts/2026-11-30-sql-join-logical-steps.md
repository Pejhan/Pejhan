---
title: "The logical steps behind SQL joins"
description: "A video walkthrough of Cartesian products, ON conditions, and how outer joins preserve unmatched rows, with examples in PostgreSQL."
date: "2026-11-30T12:42:12.458Z"
tags: ["sql", "postgresql"]
image: "/assets/images/blog/sql-join-logical-steps/cover.jpg"
image_width: 1280
image_height: 720
image_alt: "SQL joins cover showing Customers and Orders tables connected to a joined result"
source_url: "https://www.linkedin.com/feed/update/urn:li:activity:7533148378063568896/"
---

We use joins all the time to bring related rows together. But what happens inside a join, logically?

In this video, I walk through the steps behind `CROSS JOIN`, `INNER JOIN`, and outer joins, then try the same ideas in PostgreSQL. Thinking through these steps helps explain results that a Venn diagram alone can leave unclear.

<figure class="post-video">
  <video controls preload="none" playsinline width="1280" height="720" aria-label="The logical steps behind SQL joins" poster="{{ '/assets/images/blog/sql-join-logical-steps/cover.jpg' | relative_url }}">
    <source src="{{ '/assets/videos/sql-join-logical-steps.mp4' | relative_url }}" type="video/mp4">
    <track kind="captions" src="{{ '/assets/videos/sql-join-logical-steps.en.vtt' | relative_url }}" srclang="en" label="English" default>
    <a href="{{ '/assets/videos/sql-join-logical-steps.mp4' | relative_url }}">Download the video</a>.
  </video>
</figure>

## Three logical steps

1. **Form a Cartesian product.** Pair every row from the left table with every row from the right table. A `CROSS JOIN` returns this result.
2. **Apply the join condition.** Keep pairs for which the `ON` condition evaluates to `TRUE`. An `INNER JOIN` returns the result through this step.
3. **Preserve unmatched rows.** An outer join adds back rows with no match from the preserved side: the left table, the right table, or both. Columns from the missing side contain `NULL`.


