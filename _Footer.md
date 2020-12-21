
<h2>our Pokémon Game</h2>
<p>This project illustrates our hard work for the ariel OOP-course, we created a pokemon catching games based on our own written algorithims.</p>
<p>we based our graphs on directed graphs Which will be used a  platform for the game &quot;Find the Pokémon&quot;.</p>
<p>The game is divided into two parts:</p>
<ol>
<li><p>The game platform were we build our arena and place every component</p>
</li>
<li><p>The game run time where we monitor all the agents performance</p>
<p>&nbsp;</p>
<h2>Part 1. The game platform - Directed Weighted Graph</h2>
<p>&nbsp;</p>
</li>

</ol>
<p><strong>In this part you can find algorithms that deal with solving various problems:</strong></p>
<ol>
<li>the fact that a graph is strongly connected.</li>
<li>The length of the shortest path between two nodes( wich is the sum of weights on each edge between the start node and end node).</li>
<li>The list of nodes that are in the shortest path between two nodes which we produce using the same dijekstra algorithim .</li>

</ol>
<p>The classes of the part :</p>
<ol>
<li><strong>DWGraph_DS</strong> which implements the interface : <strong>directed_weighted_graph</strong></li>

</ol>
<figure><table>
<thead>
<tr><th>Data members:</th><th>Description</th></tr></thead>
<tbody><tr><td>_nodes</td><td>representing by HashMap</td></tr><tr><td>_edges</td><td>representing by HashMap of a HashMap</td></tr><tr><td>NumOfEdges</td><td>The number of edges in the graph (int type)</td></tr><tr><td>NumOfNodes</td><td>The number of nodesin the graph (int type)</td></tr><tr><td>mc</td><td>The number of operations performed in the graph (int type)</td></tr></tbody>
</table></figure>
<figure><table>
<thead>
<tr><th>Methods:</th><th>Description</th><th>Time complexity</th></tr></thead>
<tbody><tr><td>DWGraph_DS</td><td>constructor</td><td>O(1)</td></tr><tr><td>getNode</td><td>return an object of type node_data that associated with the initial key</td><td>O(1)</td></tr><tr><td>getEdge</td><td>return an object of type edge_data that associated with the initial keys</td><td>O(1)</td></tr><tr><td>hasNode</td><td>return an Boolean value about if the initial node are in the graph</td><td>O(1)</td></tr><tr><td>addNode</td><td>add a new node to the graph</td><td>O(1)</td></tr><tr><td>Connect</td><td>connect between two nodes in the graph with positive weight</td><td>O(1)</td></tr><tr><td>getV</td><td>return the collection of all nodes in the graph</td><td>O(n)</td></tr><tr><td>getE</td><td>return a collection of all the edges that associated with the initial key.</td><td>O(K)</td></tr><tr><td>removeNode</td><td>remove a node and all the edges that are linked to that node in the graph.</td><td>O(K)</td></tr><tr><td>removeEdge</td><td>remove the edge between two nodes in the graph.</td><td>O(1)</td></tr></tbody>
</table></figure>
<ol start='2' >
<li><strong>DWGraph_Algo</strong> which implements the interface : <strong>dw_graph_algorithms</strong></li>

</ol>
<figure><table>
<thead>
<tr><th>Data members</th><th>Description</th></tr></thead>
<tbody><tr><td>g</td><td>an object (directed_weighted_graph) that represents a graph</td></tr><tr><td>_paths</td><td>HashMap of Array lists that contains all paths combinations</td></tr><tr><td>t</td><td>hashmap that is used for geniric purposes</td></tr></tbody>
</table></figure>
<figure><table>
<thead>
<tr><th>Methods:</th><th>Description</th><th>Time complexity</th></tr></thead>
<tbody><tr><td>init</td><td>initialize the graph</td><td>O(1)</td></tr><tr><td>getGraph</td><td>return a graph object</td><td>O(1)</td></tr><tr><td>Copy</td><td>return a deep copy of graph object</td><td><img src="https://camo.githubusercontent.com/9a8e653df4fb157f321f251832ccd619e1099ef1c24774ab8eb9cfdc53c085d7/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f61376366333137666265333936356165333136346632386331663638353836393661646232336634" style="zoom:%;" /></td></tr><tr><td>isConnected</td><td>return true or false if the graph is a strongly connected. this method use Kosaraju&#39;s algorithm.</td><td><a href='https://camo.githubusercontent.com/9a8e653df4fb157f321f251832ccd619e1099ef1c24774ab8eb9cfdc53c085d7/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f61376366333137666265333936356165333136346632386331663638353836393661646232336634'><img src="https://camo.githubusercontent.com/9a8e653df4fb157f321f251832ccd619e1099ef1c24774ab8eb9cfdc53c085d7/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f61376366333137666265333936356165333136346632386331663638353836393661646232336634" referrerpolicy="no-referrer" alt="img"></a></td></tr><tr><td>copy_opposite</td><td>copies flipped  directed wighted graph</td><td>O(V)</td></tr><tr><td>shortestPathDist</td><td>return the length (int) of the shortest path between two nodes this method use Dijkstra&#39;s algorithm.</td><td><a href='https://camo.githubusercontent.com/08a6b9eea3147d57cf08a7a8cb4f2c3255694d82081bcc6ba26dcedf8b6ce5d4/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f65323231363262653835643036623334366633623766376161643937343664613063313031396339'><img src="https://camo.githubusercontent.com/08a6b9eea3147d57cf08a7a8cb4f2c3255694d82081bcc6ba26dcedf8b6ce5d4/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f65323231363262653835643036623334366633623766376161643937343664613063313031396339" referrerpolicy="no-referrer" alt="img"></a></td></tr><tr><td>shortestPath</td><td>return a collection that contains all the nodes in the path between two nodes. this method us Dijkstra&#39;s algorithm.</td><td><a href='https://camo.githubusercontent.com/08a6b9eea3147d57cf08a7a8cb4f2c3255694d82081bcc6ba26dcedf8b6ce5d4/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f65323231363262653835643036623334366633623766376161643937343664613063313031396339'><img src="https://camo.githubusercontent.com/08a6b9eea3147d57cf08a7a8cb4f2c3255694d82081bcc6ba26dcedf8b6ce5d4/68747470733a2f2f77696b696d656469612e6f72672f6170692f726573745f76312f6d656469612f6d6174682f72656e6465722f7376672f65323231363262653835643036623334366633623766376161643937343664613063313031396339" referrerpolicy="no-referrer" alt="img"></a></td></tr><tr><td>save</td><td>graph object serialization (to JSON file)</td><td>&nbsp;</td></tr><tr><td>load</td><td>graph object deserialization (from JSON file)</td><td>&nbsp;</td></tr></tbody>
</table></figure>
<p>	3. <strong>Nodes</strong> which implements the interface : <strong>node_data</strong></p>
<figure><table>
<thead>
<tr><th>Data members</th><th>Description</th></tr></thead>
<tbody><tr><td>p</td><td>represent the location of the node (geo_location)</td></tr><tr><td>key</td><td>represent the key of each node (Integer)</td></tr><tr><td>tag</td><td>represent a generic integer for node </td></tr><tr><td>weight</td><td>represent the weight of each node (Double)</td></tr><tr><td>info</td><td>represent the info of each node (String)</td></tr></tbody>
</table></figure>
<figure><table>
<thead>
<tr><th>Methods:</th><th>Description</th><th>Time complexity</th></tr></thead>
<tbody><tr><td>Nodes</td><td>constructor</td><td>O(1)</td></tr><tr><td>Nodes</td><td>copy constructor</td><td>O(1)</td></tr><tr><td>getLocation and SetLocation</td><td>return or set the location(geo_Location) that assoiciated with the node</td><td>O(1)</td></tr><tr><td>getKey and setKey</td><td>return or set the key (int) that associated with the node</td><td>O(1)</td></tr><tr><td>getInfo and setInfo</td><td>return or set the info (String) that associated with the node</td><td>O(1)</td></tr><tr><td>getTag and setTag</td><td>return or set the geniric integer that is associated with the node</td><td>O(1)</td></tr><tr><td>getWeight and setWeight</td><td>return or set the weight (Double) that assoiciated with the node</td><td>O(1)</td></tr><tr><td>hasNieh and set Neigh</td><td>checks if two nodes are connected and the other connects them</td><td>O(1)</td></tr></tbody>
</table></figure>
<p>	3.1  <strong>GeoLoc</strong> which implements the interface : <strong>geo_location</strong></p>
<figure><table>
<thead>
<tr><th>Data members</th><th>Description</th></tr></thead>
<tbody><tr><td>x,y,z</td><td>represents the location of the node  )</td></tr></tbody>
</table></figure>
<figure><table>
<thead>
<tr><th>Methods:</th><th>Description</th><th>Time complexity</th></tr></thead>
<tbody><tr><td>GeoLocation</td><td>defult constructor nad constructor using geo_location object and constructor using a string</td><td>O(1)</td></tr><tr><td>x</td><td>return the value of x cordinate</td><td>O(1)</td></tr><tr><td>y</td><td>return the value of y cordinate</td><td>O(1)</td></tr><tr><td>z</td><td>return the value of z cordinate</td><td>O(1)</td></tr><tr><td>distance</td><td>returns the disnatce between two nodes</td><td>O(1)</td></tr></tbody>
</table></figure>
<p>	4. <strong>EdgeData</strong> which implements the interface : <strong>edge_data</strong></p>
<figure><table>
<thead>
<tr><th>Data members</th><th>Description</th></tr></thead>
<tbody><tr><td>src</td><td>represent the key of the source node (Integer)</td></tr><tr><td>dest</td><td>represent the key of the destination node (Integer)</td></tr><tr><td>weight</td><td>represent the weight of the edge (Double)</td></tr></tbody>
</table></figure>
<figure><table>
<thead>
<tr><th>Methods:</th><th>Description</th><th>Time complexity</th></tr></thead>
<tbody><tr><td>Edgedata</td><td>constructor</td><td>O(1)</td></tr><tr><td>Edgedata</td><td>copy constructor</td><td>O(1)</td></tr><tr><td>getSrc and getSource</td><td>return the value of the source node or the node itself.</td><td>O(1)</td></tr><tr><td>getDest and getDestination</td><td>return the value of the destination node or the node itself.</td><td>O(1)</td></tr><tr><td>getWeight and setWeight</td><td>return or set the weight (Double) that assoiciated with the edge</td><td>O(1)</td></tr></tbody>
</table></figure>
<p>&nbsp;</p>
<h2>Part 2. The game constructor </h2>
<blockquote><p><strong>This part repersents the second part where run the game and run the login GUI</strong> :</p>
</blockquote>
<p>&nbsp;</p>
<h3><strong>Game user interface - Using the classes JFRAME &amp; JPanel</strong> </h3>
<ol>
<li><strong>MyFrame</strong> which extends the class : <strong>JFrame</strong></li>

</ol>
<figure><table>
<thead>
<tr><th>Data members:</th><th>Description</th></tr></thead>
<tbody><tr><td>_ar</td><td>represent all the charecters that use in the game</td></tr><tr><td>_w2f</td><td>inner frame that running every graphic object </td></tr></tbody>
</table></figure>
<figure><table>
<thead>
<tr><th>Methods:</th><th>Description</th></tr></thead>
<tbody><tr><td>MyFrame</td><td>constructor</td></tr><tr><td>Update</td><td>updates the main frame and the arena</td></tr><tr><td>updateFrame</td><td>updates all the components </td></tr><tr><td>paint</td><td>paints all components </td></tr><tr><td>paintComponents</td><td>upaints all components </td></tr><tr><td>drawGraph</td><td>draws all nodes and edges</td></tr><tr><td>drawpokemons</td><td>draw all pokemons</td></tr><tr><td>drawAgents</td><td>draws all agents</td></tr><tr><td>drawNode</td><td>draws a single node</td></tr><tr><td>drawEdge</td><td>draws a single edge</td></tr></tbody>
</table></figure>
<p>1.1 <strong>GUI</strong> which extends the class : <strong>JFrame</strong></p>
<figure><table>
<thead>
<tr><th>Data members:</th><th>Description</th></tr></thead>
<tbody><tr><td>frame</td><td> main frame for the GUI</td></tr><tr><td>id_feild</td><td>Text feild for id</td></tr><tr><td>level_field</td><td>Test feild for level</td></tr><tr><td>button</td><td>button to start game</td></tr></tbody>
</table></figure>
<figure><table>
<thead>
<h3>Game Client  </h3>
<p>The classes diagram :</p>
</ol>
<h3>Ex2  - class that represents the game strategy</h3>
<figure><table>
<thead>
<tr><th>Data members:</th><th>Description</th></tr></thead>
<tbody><tr><td>_win</td><td>represent the frame of the game</td></tr><tr><td>_game</td><td>represent the game client</td></tr><tr><td>scenario_num</td><td>repersent the game level that taken from the server</td></tr><tr><td>ID</td><td>id of the client</td></tr><tr><td>_ar</td><td>the arena</td></tr></tbody>
</table></figure>
<figure><table>
<thead>
<tr><th>Methods:</th><th>Description</th></tr></thead>
<tbody><tr><td>login</td><td>a login system</td></tr><tr><td>run</td><td>override the run method from the Thread class , this method tun the game and also move the agents in the graph</td></tr><tr><td>loadGraph</td><td>loads the graph from the server</td></tr><tr><td>init</td><td>init the game - first get the pokemons from the server and put the agent in a strategic location</td></tr><tr><td>moveAgents</td><td>moves the agents on the graph</td></tr><tr><td>nextNode</td><td>find the shortest path from agent to pokemon using the Dijkstra algorithm</td></tr></tbody>
</table></figure>
<p>&nbsp;</p>
<p>&nbsp;</p>
`