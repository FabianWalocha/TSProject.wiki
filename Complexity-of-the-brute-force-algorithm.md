## Idea

The goal of the brute force algorithm of the TSP is to iterate over all possible *different* ways to traverse a graph by not visiting a node twice and returning back to the starting node at the end and select the path with the lowest cost associated to it.

A path P1 is considered *the same* as another path P2 if:
* there exists and index shift such that: P1[i] = P2[mod(i+k,n)] for all i and a fixed k, n being the number of nodes  (i.e. you just rotate the indices in your order)
* there exists an index shift such that P1[1+i] = P2[n+1-i] (i.e. you traverse the path backwards)

In oder to iterate over all possible paths, you can simply count all **drawings without repetition** from the set of nodes. Afterwards, you just have to return to the same node you started from.

=> **O(n! x n)** Comment: You multiply by *n* since you have to calculate the cost in each path anyway.

The starting point can be fixed since it does not matter at which point you start in your loop regarding the overall cost. 
By fixing the first node, we can take it out of the box and avoid the first type of redundancy.

=> **O((n-1)! x n) = O(n!)**

The second type of redundancy can be avoided by halving the number of counted paths (since every path also has a path back).
The only case where the first and second type of redundancy overlap is for n=2 which is a boring case.

=> **O(((n-1)!)/2 x n)** for n>2

## Examples

for a graph of nodes 1,2,3 the complexity is 2!/2 x 3 = 1 x 3 since there is only one way to traverse the graph.

* 1,2,3,1

for a graph of nodes 1,2,3,4 the complexity is 3!/2 x 4 = 3 x 4 since there are three *different* ways to traverse the graph:

* 1,2,3,4,1
* 1,2,4,3,1
* 1,3,2,4,1

for a graph of nodes 1,2,3,4,5 the complexity is 4!/2 x 5 = 12 x 5:

* 1,2,3,4,5,1
* 1,2,3,5,4,1
* 1,2,4,3,5,1
* 1,2,4,5,3,1
* 1,2,5,3,4,1
* 1,2,5,4,3,1
* 1,3,2,4,5,1
* 1,3,2,5,4,1
* 1,3,4,2,5,1
* 1,3,5,2,4,1
* 1,4,2,3,5,1
* 1,4,3,2,5,1

