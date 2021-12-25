This class represents a single vertex of the graph.

<h3>Node fields:</h3>
<ul>
<li><b>key -</b> the identifier of each node.</li>
<li><b>tag -</b> for algorithms implementation.</li>
<li><b>pos -</b> position of the vertex.</li>
</ul>

<h3>Node methods:</h3>
<ul>
<li><b>get_key() -> int:</b> getter for node_id</li>
<li><b>get_pos() -> tuple:</b> getter for pos</li>
<li><b>get_tag() -> int:</b> getter for tag (temporal marking an node). It used by algorithms.</li>
<li><b>set_tag(t):</b> setter for tag. Allows setting the "tag" value for temporal marking an node -
common practice for marking by algorithms.</li>
<li><b>set_pos(pos):</b> setter tor pos. Allows setting the position of the vertex.</li>
</ul>

Constructor(key, pos) - The constructor get key and position to the new vertex.