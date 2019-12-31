# Class DGraph 
This class represents a directional weighted graph.
The class supports a large number of nodes. This class is represented by 3 elements; integer counter, and two HashMaps. 
## constructors
public DGraph() 
public DGraph(Map<Integer, node_data> nodeMap,Map<Integer, HashMap<Integer, edge_data>> edgeMap)
public DGraph(DGraph dGraph) 

## functions
public node_data getNode(int key) return the node_data by the node_id.

public edge_data getEdge(int src, int dest) return the data of the edge (src,dest), null if none.

public void addNode(node_data n) add a new node to the graph with the given node_data. This method runs in O(1) time.

public void connect(int src, int dest, double w) Connect an edge with weight w between node src to node dest. This method runs in O(1) time.

public Collection<node_data> getV() This method return a pointer (shallow copy) for the collection representing all the nodes in the graph.This method runs in O(1) time.

public Collection<edge_data> getE(int node_id) This method return a pointer (shallow copy) for the collection representing all the edges getting out of  the given node (all the edges starting (source) at the given node). This method runs in O(1) time.

public node_data removeNode(int key)Delete the node (with the given ID) from the graph and removes all edges which starts or ends at this node. This method runs in O(n), |V|=n, as all the edges should be removed.

public edge_data removeEdge(int src, int dest) Delete the edge from the graph, This method runs in O(1) time.

public int nodeSize() return the number of vertices (nodes) in the graph. This method runs in O(1) time. 

public int edgeSize() return the number of edges (assume directional graph).This method runs in O(1) time.

public int getMC() return the Mode Count - for testing changes in the graph.
