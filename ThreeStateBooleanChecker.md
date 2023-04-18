Avoid using three-state boolean columns, as they can lead to unexpected behavior, subtle bugs, and complications in your SQL queries.

This checker ensures that boolean columns have a `NOT NULL` constraint.

Resources:
- https://rails.rubystyle.guide/#three-state-boolean
- https://thoughtbot.com/blog/avoid-the-threestate-boolean-problem
