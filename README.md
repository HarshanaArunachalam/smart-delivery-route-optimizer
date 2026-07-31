# Smart Delivery Route Optimizer

## Overview

The Smart Delivery Route Optimizer is a Python-based project that uses Dijkstra's algorithm to determine optimal delivery routes between locations based on distance, travel time, and cost.

The system represents delivery locations as a weighted graph, compares routes across multiple optimization criteria, and visualizes the delivery network for easier interpretation.

## Objectives

- Model delivery locations and routes using a weighted graph.
- Optimize delivery routes based on distance, time, and cost.
- Apply Dijkstra's shortest-path algorithm to identify efficient routes.
- Compare different routing criteria to understand trade-offs.
- Visualize the delivery network and route information.

## Algorithm Used

### Dijkstra's Algorithm

Dijkstra's algorithm is used to determine the optimal path between a starting location and a delivery destination in a weighted graph.

Each connection in the delivery network contains three weights:

- **Distance (km)**
- **Travel Time (min)**
- **Delivery Cost (₹)**

The algorithm is executed separately for each weight, allowing the system to determine the shortest, fastest, and lowest-cost routes.

## Technologies Used

- Python
- NetworkX
- Matplotlib
- PrettyTable
- Jupyter Notebook

## How It Works

1. The user enters the delivery locations.
2. Direct routes between locations are added with distance, time, and cost values.
3. The user selects a starting point and delivery destination.
4. Dijkstra's algorithm calculates the optimal route for each criterion.
5. The results are displayed in a comparison table.
6. The complete delivery network is visualized as a weighted graph.

## Sample Network

The sample demonstration uses five delivery locations:

- Warehouse
- Gandhipuram
- RS_Puram
- Peelamedu
- Singanallur

Multiple direct routes connect these locations, with each route containing its own distance, travel time, and cost.

## Output

The system provides:

- Optimal route based on distance
- Optimal route based on travel time
- Optimal route based on delivery cost
- Total value for each optimization criterion
- Computation time for route calculation
- Route optimization summary table
- Visual representation of the delivery network

## Project Structure

```text
smart-delivery-route-optimizer/
├── smart_delivery_route_optimizer.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone or download the repository.
2. Install the required Python packages:

```bash
pip install -r requirements.txt
```

3. Open `smart_delivery_route_optimizer.ipynb` using Jupyter Notebook or VS Code.
4. Run the notebook.
5. Enter the requested delivery locations, routes, distance, time, and cost values.
6. Enter the starting point and delivery destination.
7. View the optimized routes and network visualization.

## Applications

This approach can be adapted for applications such as delivery planning, logistics, transportation networks, warehouse distribution, and other route-optimization problems.