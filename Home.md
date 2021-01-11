# Welcome to the directed-weighted-graph wiki!

Here we will explain the methods used behind the ideas of the algorithms in the directed weighted graph implementation.
In addition, down below are graph that show the run time of different algorithms in this python implementation and comparisons to their directed weighted graph counterparts - In Java, and using the NetworkX library.
  
  
To properly compare the algorithms, we ran tests on different types of graphs in different sizes that are loaded from a JSON type format.
These types of graphs include nodes without a geo position, nodes with a random position, and nodes positioned in a circular fashion.
  
  
## Algorithms:
Given that all the graphs are directed and weighted, we needed to implement a function that solves the [Shortest Path Problem](https://en.wikipedia.org/wiki/Shortest_path_problem) and to find all the [strongly connected components] (https://en.wikipedia.org/wiki/Strongly_connected_component). 
  
  
Save: Using the JSON library in python we were able to easily dump the graph data into a JSON format and save it.
Load: Using the JSON library in python we were able to load the graph from a JSON file (in a certain format) and replicate the graph and initialize it.
Shortest Path: Using Dijkstra's algorithm, we solved the shortest path problem in the graph in a precise and productive manner - returning a tuple containing both the sum weight of the traversal, and a list containing all the nodes visited in the traversal.
Connected Component: 
Connected Components:
Plot Graph: Using the Matplotlib library, we created a method that plots the graph and shows it including the directed edges between the nodes.
*Additional small helper methods were created, such as generating a random position if a node doesn't have one, finding the x and y limits of the graph, and grabbing all the node positions in the graph.*
  
<p>&nbsp;</p>  
  
## Running the algorithms:
Clone the repository using: `git clone https://github.com/alonfirestein/directed-weighted-graph.git`
  
Open the project using your favourite IDE, and either use an existing main class or create your own, either way make sure that the graph and graph algorithm methods are imported as needed.

<p>&nbsp;</p>  

Below we will show an example for running several of the different algorithms:
`algo = GraphAlgo()
 # Loading the graph:
 algo.load_from_json("../data/A5")
 graph = algo.get_graph()
 # Shortest Path:
 print(algo.shortest_path(7, 15))
 # Connected Components of node with 8 as its id:
 print(algo.connected_component(8))
 # All connected components in the graph:
 print(algo.connected_components())
 #Plotting the graph:
 algo.plot_graph()`
  
<p>&nbsp;</p>  

  
  
## Run Time Comparisons:
### Each comparison plot was created using Matplotlib, and it shows the run time of each algorithm (in seconds) on the different graphs received in different sizes (graph sizes located as each subplot title), and compares the different implementations: Python, Java, and NetworkX.  
<p>&nbsp;</p>  

##### Graphs on circle folder:
![Comparison2](https://user-images.githubusercontent.com/57404551/104229234-a8bee180-5454-11eb-96b3-2f0d5fd80a60.png)
  
<p>&nbsp;</p>  

##### Graphs with no position folder:
![Comparison1](https://user-images.githubusercontent.com/57404551/104229279-bbd1b180-5454-11eb-9415-38a7292eeb54.png)
  
<p>&nbsp;</p>  

##### Graphs with random position folder:
![Comparison3](https://user-images.githubusercontent.com/57404551/104229323-cd1abe00-5454-11eb-9458-dc930f5b86cc.png)

<p>&nbsp;</p>  







Thanks for reading!   
    
Have a great day