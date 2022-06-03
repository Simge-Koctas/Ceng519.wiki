# Delete Edge to Minimize Subtree Sum Difference

## Algorithm
In order to find the minimum subtree sum difference in an undirected graph, the sum of the weights' of vertexes need to be compared. In the graph, every vertex is associated with a weight. By iterating through the elements of the graph, we are comparing the total sum of the weights of the whole tree with the summation of each subtree by doing DFS in each node. By selecting the subtree summation that gives the minimum difference between the summation of the remaining subtree, we can find the subtree sum difference. 

![image](https://user-images.githubusercontent.com/96001598/169532948-211fe6d3-6eea-427f-99ab-032edfb41116.png)

In the image, before starting the DFS in each mode, we need to compute the summation of weights of the whole tree which becomes 23 (2 + 4 + 1 + 6 + 3 + 5 + 2). Then, we are starting from the node 0 which has a weight of 4 and its subtree summation becomes 21. After that, by doing DFS in each node from the node 0, first we calculate the subtree having the root node of 1, having both a vertex weight and subtree summation of 2 because it is a leaf node. Subtacting the subtree sum from the summation of the other subtree, we are getting 19 (21 - 2). Next, according to DFS, the other subtree becomes the tree which has the root of node 2. This subtree has a summation of 9. The remaining subtree has a summation of 14 (2, 4, 6, 2). The subtree sum difference becomes 5 which becomes the minimum subtree sum difference that we can get from this graph. The algorithm continues until reaching to the last subtree having only the node 6. 

## Implementation 
In my implementation, firstly, in order to create a tree structure, I used networkx library's balanced_tree method, initially having both the height and branching factor as 2. Then, I created a 'weights' list that contains the weights of the vertexes of the tree. Weights of the tree nodes are randomly generated. Next, in terms of preparing the inputs to the EVA program which needs to be large (4096 bytes is selected), I padded the weights list with 0.0's. Then, in the EVA program, by using the encrypted 'weights' vector, I calculated the totalSum of the vertexes' of the whole tree which is going to become an input to the DFS method. The totalsum can be found by left shifting the elements of the 'weights' vector until all the elements are added with eachother. In the end of the iteration, totalSum vector is created that contains the total sum of the tree in each of its index.

Later, before calling the DFS function, because the edges of the networkx balanced tree method is predictable, I created a 2D list called 'edges' that stores the edges information of the generated tree. Then, the 'weights' and 'totalSum' encrypted vectors become inputs to the DFS function. DFS starts from the node 0 and because it does not have parent, -1 is given as the parent index to the DFS method. 

Inside the DFS method, fşrstly, another 'edge' list is created by simplfying the 'edges' list that stores the edge information of each node seperately. The 'edge' list contains the edge information of the nodes associated with the index number of the list. Because the operations that can be done on encrypted data is limited in EVA/CKKS, I created 2D supporting identity and rev_identity lists that is similar to identity matrices in order to perform arithmatic operations on 'weigths' and 'totalSum' inputs. For example, 

identity[0] = [1, 0, 0, 0, 0, 0, 0],
identity[1] = [0, 1, 0, 0, 0, 0, 0],
identity[2] = [0, 0, 1, 0, 0, 0, 0],
...

and
rev_identity[0] = [0, 1, 1, 1, 1, 1, 1],
rev_identity[1] = [1, 0, 1, 1, 1, 1, 1],
rev_identity[2] = [1, 1, 0, 1, 1, 1, 1],
...

Both the identity and rev_identity lists are padded with extra 0.0's in order to perform addition, multiplication and extraction with the 'totalSum' and 'Sum' vectors. In each iteration of DFS, the subtree summation is calculated and stored in 'Sum' vector. In order to edit the values of 'Sum' vector, the above operation is used:

![dfs3](https://user-images.githubusercontent.com/96001598/171865540-d05b9593-4644-4f0a-9f7d-ffa8b2257d0d.PNG)

By multiplying the ’weights’ vector with the identity[v] which contains 1 in its vth positionand ’v’ becomes the index number of the child node, finding the total sum of the ’Mul’ vector is going to give us the total sum of the subtree which has the root node ’u’.

Later, in order to find the weights’ summation of the current nodes’ children, we can use the following solution:

![dfs4](https://user-images.githubusercontent.com/96001598/171865796-6b11b6be-f926-4b7d-a4fd-0d2111800d12.PNG)

We can multiply ’weights’ vector with rev-identity[u] which contains 0 in its uth position so that, by multiplying with rev-identity[u], we are making the uth position of the ’weights’ vector as 0. Then, by multiplying the ’Sum’ vector with identity[u], we are editing the uth position of the ’Sum’ vector and make it 0. Later, by summing ’Mul’ and ’temp’, we are updating the weights vector’s uth position with a new value that is going to be stored in ’Sum’ vector. Thus, ’weights’ vector’s uth position now contains the current nodes weight.

Finally, the subtree sum differences need to be compared. In order to compare the differences, we are going to store all the ’totalSum – 2*Sum’ values which gives the subtree sum differences inside a global variable and the dfs function returns when the recursive call return back to the node 0 which is the starting node of the dfs function. The comparison can be seen above:

![dfs5](https://user-images.githubusercontent.com/96001598/171866206-4e360532-f304-4470-adf6-015e6353508d.PNG)

