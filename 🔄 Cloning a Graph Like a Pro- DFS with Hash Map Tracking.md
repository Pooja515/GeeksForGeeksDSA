## 01. 🔄 Cloning a Graph Like a Pro: DFS with Hash Map Tracking

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/clone-graph/1?source=gfg-160-problems)

### Problem Description

**Task:** Given a reference to a node in a connected undirected graph, create a deep copy of the graph and return the reference to the cloned graph.Each graph node is represented as:class Node {
public:
int val;
vector < Node* > neighbors;
};where:val is the unique value of the node.neighbors stores pointers to all adjacent nodes.A cloned graph must satisfy the following:Every node in the cloned graph must be a newly created node.Each cloned node must have the same value as its corresponding original node.The adjacency relationships in the cloned graph must be identical to those in the original graph.No cloned node should reference any node from the original graph.Complete the function cloneGraph() which takes the reference to any node of the original graph and returns the reference to the corresponding node in the cloned graph.Note: The driver code constructs the graph from the given adjacency list and passes a reference to the node with value 0 as the starting node. It verifies whether the returned graph is a valid deep copy. If the cloned graph is correct, the driver prints true; otherwise, it prints false.Examples :Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3], [2]]

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** As the cloned graph is identical to the original one the driver code will print true.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-24 22:18:29
- **Status:** Correct
- **Marks:** 4

```java
/*
    class Node{
        int val;
        ArrayList<Node> neighbors;
        public Node(){
            val = 0;
            neighbors = new ArrayList<>();
        }

        public Node(int val){
            this.val = val;
            neighbors = new ArrayList<>();
        }

        public Node(int val, ArrayList<Node> neighbors){
            this.val = val;
            this.neighbors = neighbors;
        }
    }
*/
class Solution {
      HashMap<Node,Node> map = new HashMap<>();
    public Node cloneGraph(Node node) {
       
        //step 1 : handle null
        
        if(node == null) return null;
        
        //step 2 : check cloned duplicate 
        if(map.containsKey(node)){
            return map.get(node);
        }
        
        // step 3 : create clone 
        Node clone = new Node(node.val);
        map.put(node,clone);
        
        //step4 : explore neighbors
        
        for(Node neigh : node.neighbors){
            Node cloneneigh = cloneGraph(neigh);
            clone.neighbors.add(cloneneigh);
        }
        
        return clone;
    }
}
```

*Generated on: 24/12/2026, 22:19:08*