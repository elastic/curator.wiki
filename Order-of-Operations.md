# Order of operations.

## Summary
There is a specific order of operations.  The reasoning being, why [[disable bloom filter cache]] or [[close]] an index I'm about to delete anyway?  I should [[delete]] first, then perform those operations on remaining indices.  Likewise, in some cases you'd want to [[optimize]] an index before re-routing it (though perhaps not in others).  

This is the order of operations:

   0. [[Show indices]] [exit immediately after showing] (pending in v1.1.0)
   1. [[Delete]] (by space) [exit immediately after delete by space]
   1. [[Delete]]
   1. [[Close]]
   1. [[Disable bloom filter cache]]
   1. [[Optimize]]
   1. [[Routing allocation]] (`--require`) (pending in v1.1.0)
   1. Delete snapshot (pending in v1.1.0)
   1. Create snapshot (pending in v1.1.0)