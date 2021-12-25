This class implements graphInterface interface.
It represents a directed weighted graph.

<h4>DiGraph fields:</h4>
<ul>
<li><b>nodes -</b> A dictionary that contains all the vertexes in the graph.</li>
<li><b>outEdges -</b> A dictionary that contains all the edges that started from keys.</li>
<li><b>inEdges -</b> A dictionary that contains all the edges that ended with keys.</li>
<li><b>edgesCount -</b> Number the edges in the graph.</li>
<li><b>mc -</b> Current version of this graph - mode counter.</li>
</ul>

<h4>DiGraph methods:</h4>
<ul>
<li><b>v_size() -> int:</b> Returns the number of vertices in this graph.</li>
<li><b>e_size(self) -> int:</b> Returns the number of edges in this graph.</li>
<li><b>get_all_v(self) -> dict:</b> Returns a dictionary of all the nodes in the Graph.
Each node is represented using a pair (node_id, node_data).</li>
<li><b>all_in_edges_of_node(self, id1: int) -> dict:</b> Returns a dictionary of all the nodes connected to (into) node_id (id1).
Each node is represented using a pair (other_node_id, weight).</li>
<li><b>all_out_edges_of_node(self, id1: int) -> dict:</b> Return a dictionary of all the nodes connected from node_id (id1).
Each node is represented using a pair (other_node_id, weight).</li>
<li><b>get_mc(self) -> int:</b> Returns the current version of this graph, the number of the changes made to the graph (mode-counter).</li>
<li><b>add_node(self, node_id: int, pos: tuple) -> bool:</b> Adds a node to the graph with given key (node_id) wnd given position (pos).
Returns True if the node was added successfully, False if not.</li>
<li><b>add_edge(self, id1: int, id2: int, weight: float) -> bool:</b> Adds a weighted edge from id1 node to id2 node with given weight to the graph.
Returns True if the edge was added successfully, False if not.</li>
<li><b>remove_node(self, node_id: int) -> bool:</b> Removes a node with the given node_id from the graph.
Returns True if the node was removed successfully, False if not.</li>
<li><b>remove_edge(self, node_id1: int, node_id2: int) -> bool:</b>##  Removes an edge from the graph that connected between node_id1 to node_id2.
Returns True if the edge was removed successfully, False if not.</li>
</ul>


