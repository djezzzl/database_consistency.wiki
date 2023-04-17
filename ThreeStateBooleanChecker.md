Avoid using three-state boolean columns, as they can lead to unexpected behavior, subtle bugs, and complications in your SQL queries.

This checker ensures that boolean columns have a `NOT NULL` constraint.