# Facility Routing Engine - Deep Dive

## What It Does
The Facility Routing Engine (Map-Maker) is a web-based application designed to digitally map building interiors and calculate optimal paths between any two points within the facility. It provides an intuitive **Editor** to construct the facility's graph (floors, rooms, corridors, stairs, elevators, etc.), and a **Navigation** module to find paths safely and efficiently.

It is particularly powerful because it can account for dynamic hazards (e.g., active fires, medical emergencies) and adjust its routing to avoid danger zones, even preferring specific vertical transit methods (like stairs instead of elevators during a fire).

## How It Works

### Architecture
The project is built using:
* **Next.js** & **React** for the frontend UI and rendering.
* **Zustand** for state management, specifically separated into two stores:
  * `editorStore.ts`: Manages the building's structural data (floors, nodes, edges).
  * `navigationStore.ts`: Manages pathfinding state, start/end points, and active emergencies.
* **Tailwind CSS** for styling the interface.

### Data Model
The building is represented as a mathematical graph containing:
1. **Nodes (`MapNode`)**: Represent physical locations. Each node has a `type` (room, corridor, stair, elevator, entry, exit, door), `(x, y)` coordinates, and belongs to a specific `floorId`.
2. **Edges (`MapEdge`)**: Represent valid paths between nodes. Edges have a `weight` (distance/cost) and can cross floors (e.g., stairs or elevators).
3. **Floors (`Floor`)**: A collection of nodes and intra-floor edges.
4. **Building (`Building`)**: A collection of floors and inter-floor edges (crossFloorEdges).

## Algorithms

The routing engine uses classic pathfinding algorithms to determine the shortest path. When emergency features are enabled, these algorithms dynamically skip nodes marked as hazardous or apply heavy penalties.

### 1. Dijkstra's Algorithm
`dijkstra.ts` implements the standard Dijkstra algorithm.
* **How it works**: It explores outward from the starting node uniformly in all directions, guaranteeing the shortest path possible.
* **Use Case**: Best for finding paths when you don't have a specific heuristic for the end goal or when you are exploring open networks.

### 2. A* (A-Star) Algorithm
`astar.ts` implements the A* algorithm.
* **How it works**: Similar to Dijkstra, but it uses a **heuristic** to guide the search towards the destination. Our heuristic calculates the straight-line distance (`Math.sqrt(dx^2 + dy^2)`) between a node and the destination, plus a significant floor penalty (`Math.abs(floorDiff) * 15`) to account for floor changes.
* **Use Case**: A* is generally faster than Dijkstra for point-to-point navigation because it prioritizes exploring nodes that are geographically closer to the target.

### Dynamic Graph Construction (`buildGraph.ts`)
Before running either algorithm, the engine compiles the building data into an adjacency list (the unified graph).
* **Avoiding Danger**: If `avoidDanger` is active, edges or nodes marked with inherent danger are excluded.
* **Emergency Zones**: Nodes matching `avoidNodeIds` (like active fires) and their connecting edges are excluded entirely.
* **Stair Preference During Fires (`preferStairsOnFire`)**: If a fire is detected anywhere in the building, elevators become unsafe. The graph builder dynamically applies massive cost penalties to elevator edges, practically forcing the algorithm to route via stairs.

## Importance & Use Cases
Indoor navigation in complex structures (hospitals, schools, corporate campuses, airports) is a critical challenge. The Facility Routing Engine is important for:
1. **Emergency Evacuation**: Providing real-time, safe evacuation routes for building occupants during dynamic hazards like fires or chemical spills where normal exits may be blocked.
2. **Smart Buildings**: Integrating with IoT fire alarms or security systems to automatically guide people away from danger.
3. **Logistics & Maintenance**: Guiding facility staff, delivery personnel, or robots efficiently through complex, multi-story buildings.
4. **Accessibility**: Future enhancements can easily use this graph structure to prioritize elevators for wheelchair users, avoiding stairs entirely.
