# Delete Edge to Minimize Subtree Sum Difference

## Algorithm
In order to find the minimum subtree sum difference in an undirected graph, the sum of the weights' of vertexes need to be compared. In the graph, every vertex is associated with a weight. By iterating through the elements of the graph, we are comparing the total sum of the weights of the whole tree with the summation of subtrees by doing DFS in each node. By selecting the subtree summation that gives the minimum difference between the summation of the weights' of the wole tree, we can find the subtree sum difference. 

![image](https://user-images.githubusercontent.com/96001598/169532948-211fe6d3-6eea-427f-99ab-032edfb41116.png)

In the image, before starting the DFS in each mode, we compute the summation of weights of the whole tree which becomes 23 (2 + 4 + 1 + 6 + 3 + 5 + 2). Then, we are starting from the node 0 which has a weight of 4 and its subtree summation becomes 21. After that, by doing DFS in each node from node 0, first we calculate the subtree having the root of node 1, having both a vertex weight and subtree summation of 2 because it is a leaf node. Subtacting the subtree sum from the summation of the other subtree tree, we are getting 19 (21 - 2). Next, according to DFS, the other subtree becomes the tree which has the root of node 2. This subtree has a summation of 9. The remaining subtree has a summation of 14 (2, 4, 6, 2). The subtree sum difference becomes 5 and the algorithm continues until reaching to the last subtree having only the node 6. 

## Implementation 
In my implementation, firstly, in order to create a tree structure, I used networkx library's balanced_tree method, initially having both the height and branching factor as 2. Then, I created a weights list that contains the weights of the vertexes of the tree. Weights of the tree nodes are randomşy selected. Next, in terms of preparing the inputs to the EVA program which needs to be large, I padded the weights list with 0.0's. Then, in the EVA program, by using the encrypted weights vector, I calculated the totalSum of the vertexes' of the whole tree which is going to become an input to the DFS method. Later, inside the DFS function, because the edges of the tree structure don't change, I created a 2d list called 'edges' that stores the edges information of the whole tree. Moreover, another edge list is created by simplfying the 'edges' list that stores the edge information of each node seperately. Because the operators are limited in EVA/CKKS, I created 2d identity and rev_identity lists that is similar to identity matrices in order to perform arithmatic operations on weigths and totalSum inputs. For example, 
identity[0] = [1, 0, 0, 0, 0, 0, 0],
identity[1] = [0, 1, 0, 0, 0, 0, 0],
identity[2] = [0, 0, 1, 0, 0, 0, 0],

and
rev_identity[0] = [0, 1, 1, 1, 1, 1, 1],
rev_identity[1] = [1, 0, 1, 1, 1, 1, 1],
rev_identity[2] = [1, 1, 0, 1, 1, 1, 1],

Both the identity and rev_identity lists are padded with extra 0.0's in order to do computations as well. In each iteration of DFS, the subtree summation is calculated and then compared with the other subtree summation. The results are then checked after decrypting the DFS output. 

