The ``Comment`` interface represents a TOML comment. All
[values](Values) have an attached ``Comments`` object that can be used to
read and modify its attached comments. Each ``Comment`` has an associated
position and value.

``Comments#all()`` can be used to list all of the stored comments. These are sorted by
position and then by insertion order.

``Comments#add()`` and variants can be used to add comments. Comments in the ``PRE`` and
``POST`` positions are placed after existing siblings. Comments in the ``INLINE``
position are mutually exclusive and replace eachother.

## Positions
- ``CommentPosition.PRE`` - The comment is placed on the line(s) before the associated
  value
- ``CommentPosition.INLINE`` - The comment is placed on the same line as (directly after)
  the associated value
- ``CommentPosition.POST`` - The comment is placed on the line(s) after the associated value


