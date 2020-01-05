# Class GraphAlgo
This class represents the "regular" Graph Theory algorithms including:
 *  clone();
 *  init(String file_name)
 *  save(String file_name)
 *  isConnected()
 *  double shortestPathDist(int src, int dest)
 *  List<Node> shortestPath(int src, int dest)


 ## functions
public void init(graph g)Init this set of algorithms on the parameter - graph

public graph copy()Compute a deep copy of this graph.

public void init(String file_name)Init a graph from file

public void save(String file_name) Saves the graph to a file.

public boolean isConnected() Returns true if there is a valid path from every node to each other node. 
NOTE assume directional graph - a valid path (a-->b) does NOT imply a valid path (b-->a).

public double shortestPathDist(int src, int dest) returns the length of the shortest path between src to dest

public List<node_data> shortestPath(int src, int dest) returns the the shortest path between src to dest - as an ordered List of nodes: src > n1 >n2 >...dest

public List<node_data> TSP(List<Integer> targets) computes a relatively short path which visit each node in the targets List.
as you can visit a node more than once, and there is no need to return to source node.

private boolean firmlyConnected(List<Integer> targets) this method checks if the list containing int whom represents nodes represent a connected graph returns true if connected

### _****note****_  
can"t insert a list with the same nodes nexto each other for example [4,4,1,3,1,5] is not valid but [4,5,6,2,4] is ok.

### _****note****_ 
in TSP if the graph is not connected and the nodes that are represented in the integer list arn't connected than the function will return null even though theoretically it might have a path through all of them.

public boolean isSrcConnected(int src, int key, HashSet keySet)This recursive method returns true if a src node is connected to a dest or if one of its edges is connected to the dest and so on. This method foolows these rules:
1.	Mark your selected initial node with a current distance of 0 and the rest with infinity.
2.	Set the non-visited node with the smallest current distance as the current node C.
3.	For each neighbour N of your current node C: add the current distance of C with the weight of the edge connecting C-N. If it's smaller than the current distance of N, set it as the new current distance of N.
4.	Mark the current node C as visited.
5.	If there are non-visited nodes, go to step 2.

