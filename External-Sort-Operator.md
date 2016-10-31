# External Sort Operator

The external operator works like other Drill operators in it's use of an incoming batch, the `next( )` call hierarchy, and that the operator is a record batch for its "output" (downstream, up-the-call-stack) operator. The external sort operator is interesting for two key reasons:

1. It buffers all the incoming rows so that they can be sorted together, and
2. It optionally spills data to disk due to memory pressure.

## General Flow

## Sort Implementation

## Schema Change Handling

PriorityQueueCopier

## Spilling

The operator spills to disk (when)? batch group size? threshold?

## Disk Management

## Open Questions

* MappingSet
* Dir algorithm