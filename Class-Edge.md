# Class Edge	
This class represents the set of operations applicable on a  directional edge(src,dest) in a (directional) weighted graph. It has 5 private elements.	

## constructors

public Edge(int src, int des, double weight, String info, int tag) throws exception if weight is negative.

public Edge(int src, int des,double weight) throws exception if weight is negative.

public Edge(Edge edge)

## functions
public int getSrc()Returns the id of the source node of this edge.

public int getDest()Returns the id of the destination node of this edge

public double getWeight()Returns the weight of this edge (positive value).

public String getInfo()return the remark (meta data) associated with this edge.

public void setInfo(String s) Allows changing the remark (meta data) associated with this edge.

public int getTag() Temporal data which can be used by algorithms 

public void setTag(int t)Allow setting the "tag" value for temporal marking an edge
