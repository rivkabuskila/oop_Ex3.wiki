# oop_Ex3#
* shortest_path: <br />
returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm <br />
We used this function in Dijkstra We sent the src node to Dijkstra and according to the parents dict we received we went <br />
from the destination node to reach the source and returned the weight of the node and the and list of the route. <br />
If there is no route, we returned an empty list and infinite. <br />
* TSP: <br />
finds the shortest path that visits all the nodes in the list <br />
In this function we checked the short path between all 2 vertices if the short path contains all the vertices in the list and is the minimum we returned this path, <br />  
and the minimum distance. If it did not exist, we checked for every 2 consecutive vertices in the list the short route between them and returned the short route and the minimum distance  <br />  
* centerPoint:
finds the node that has the shortest distance to it's farthest node. <br />
This function we used a Dijkstra We sent each a node to Dijkstra and checked what the maximum distance is for each nodes and we checked if this distance is the    <br />
minimum and we returned from all the maximum distances the minimum distance and the nodes that holds it. <br />
If there is a node from which the Dijkstra returned an empty dict, that is, there is no way to reach it from other nodes, that is, the graph is not linked. We returned -1 and infinity       <br />      
*Dijkstra:<br />
We implemented the Dijkstra algorithm the algorithm gets a nodes src and updates שccording to the algorithm the weight of <br />                                                 each nodes the minimum distance from src to the node,the algorithm returns a dictionary representing for each nodes  <br />                                                       the node that preceding in the path from the src to the node.<br />




