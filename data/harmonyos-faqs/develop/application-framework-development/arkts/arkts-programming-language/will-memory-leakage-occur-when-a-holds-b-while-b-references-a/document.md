# Will memory leakage occur when A holds B while B references A?

The memory management and GC of Ark VMs use the root reachability algorithm, which resolves the circular reference problem, avoiding memory leakage in the aforementioned scenario.
