## How we implemented our algorithms:


🎮 [Dijkstra:](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) We created this algorithm in order to implement the next functions more efficiently. Dijkstra's algorithm is an algorithm for finding the shortest paths between nodes in a graph. Given a node ID, we iterated over all of its neighbors and found the lowest edge weight between the node and its neighbors. We then continue doing this for every node and its neighbors until we've visited them all. The function returns a list of node IDs. In the i'th place, is the ID of the node that will come before reaching i, in the shortest path from the source. It also returns a list of floats, each representing the shortest path's distance between the source and i.

🎮 [Shortest path:](https://en.wikipedia.org/wiki/Dijkstra's_algorithm) Searching for the shortest path existing between two given nodes, we run the Dijkstra function on the source. We then track the route between the source and the destination by iterating over Dijkstra's result, until reaching the destination. We also add the weights between the nodes in the path to find its length.

🎮 [TSP:](https://en.wikipedia.org/wiki/Travelling_salesman_problem) Similarly to our previous assignment, we find the shortest path between the relevant nodes and continue until we've gone through all the nodes in the graph and have reached the node we started in.

🎮 Agent - pokemon allocation algorithm: In order to make the best matches between every agent and a pokemon, we used the shortest path function we had built. We iterate through all the agents and find the pokemon whose shortest path is closest to that agent and then delegate them to one another. We then 'tell' the agent to go to the first node in the shortest path algorithm path result.
