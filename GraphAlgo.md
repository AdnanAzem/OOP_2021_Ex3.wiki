This class implements graphAlgoInterface interface.
It represents a directed weighted graph Theory algorithms.

<h4>GraphAlgo fields:</h4>
<ul>
<li><b>graph -</b> the graph on which the algorithm works on.</li>
</ul>

<h4>GraphAlgo methods:</h4>
<ul>
<li><b>def get_graph() -> GraphInterface:</b> Returns the graph.</li>
<li><b>def shortest_path(id1: int, id2: int) -> (float, list):</b> Return the distance of the path (infinite if None),
and a list of the nodes ids that the path goes through (empty list if None).
using Dijkstra's algorithm.</li>
<li><b>def load_from_json(self, file_name: str) -> bool:</b> Loads a graph from a given file in a JSON format. Returns True if the loading was successful, False if not.</li>
<li><b>def save_to_json(self, file_name: str) -> bool:</b> Saves the graph in JSON format to a given file. Returns True if the loading was successful, False if not.</li>
<li><b>def plot_graph(self) -> None:</b> Plots the graph. using matplotlib library.</li>
<li><b>def centerPoint(self) -> (int, float):</b> Finds the node that has the shortest distance to it's farthest node,assuming the graph is strongly connected.<br>
return: The nodes id, min-maximum distance</li>
<li><b>def TSP(self, node_lst: List[int]) -> (List[int], float):</b> Finds the shortest path that visits all the nodes in the list:param node_lst: A list of nodes id's.<br>
return: A list of the nodes id's in the path, and the overall distance</li>
<li><b>def max_shortest_path(self, key) -> float:</b> This method finds the shortest paths from given node to all other nodes in the graph using dijkstra algorithm. The method return the maximum shortest path it finds.</li>
<li><b>def reset_tags(self):</b> This method reset all the graph's Node's tags to 0 -> NOT VISITED YET</li>

</ul>

