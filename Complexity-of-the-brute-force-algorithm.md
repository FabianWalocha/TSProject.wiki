The goal of the brute force algorithm of the TSP is to iterate over all possible *different* ways to traverse a graph by not visiting a node twice and returning back to the starting node at the end and select the path with the lowest cost associated to it.

A path P1 is considered *the same* as another path $P_2$ if:
* there exists and index shift such that: P1[i] = P2[mod(i+k)] for all i and a fixed k, n being the number of nodes 
* there exists an index shift such that P1[i] = P2[n+1-i] (i.e. you traverse the path backwards)

The starting point can be fixed since it does not matter at which point you start in your loop regarding the overall cost. We can fix the point for all loops to $A_1$ so we don't have to care about the first possible problem anymore.

In oder to iterate over all possible paths, you can simply count all drawings without repitition from the set of nodes. Afterwards, you just have to return to the same node you started from.

=> *O(n!)*

By fixing the first node, we can take it out of the box to avoid repitions.

=> *O((n-1)!)*

The second type of redundancy can be avoided by halving the number of counted paths (since every path also has a path back).
The only case where the first and second type of redundacy overlaps is for n=2 which is a boring case.

=> *O(((n-1)!)/2)* for n>2


