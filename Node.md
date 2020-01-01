# Class Node 
This class represents the set of operations applicable on a node (vertex) in a (directional) weighted graph. Has two constructors, a default constructor and a constructor that’s gets all the elements in Node including the key. It has 5 private elements.

 
## **Constructors**
•	`public Node() `

•	`public Node(int key, Point3D location, double weight, String info, int tag)` 
## **Functions**
* `public String toString()` This method returns a String which represents a Node.

* `public int getKey()` Return the key (id) associated with this node.

* `public Point3D getLocation()` Return the location (of applicable) of this node.

* `public void setLocation(Point3D p)` Allows changing this node's location.

* `public double getWeight()` Return the weight associated with this node.

* `public void setWeight(double w)` Allows changing this node's weight.

* `public String getInfo()` return the remark (meta data) associated with this node

* `public void setInfo(String s)` Allows changing the remark (meta data) associated with this node.

* `public int getTag()` Temporal data which can be used by algorithms 

* `public void setTag(int t)` Allow setting the "tag" value for temporal marking an node - common 

* `public boolean equals(Object object)` Checks if an Object is a node_data and if its equal to our node(this).
