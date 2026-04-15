# Graph Builder + Invariant Checker

## Purpose
A lightweight interactive tool for a discrete structures course that helps students experiment with graphs and immediately see key invariants update. The first version is intentionally small and focused so it can be embedded in Canvas, hosted on GitHub Pages, or shared as a single HTML file.

## Audience
Students in an introductory discrete structures course using Levin Chapter 2 (Graph Theory).

## Learning goals
Students should be able to:
- Build simple undirected graphs by adding vertices and edges.
- Interpret degree, edge count, and connectedness.
- Distinguish between a generic graph and a tree.
- Relate visual structure to formal properties.

## Version 1 scope
Included:
- Add vertices by clicking the canvas in **Add Vertex** mode.
- Add edges by selecting two vertices in **Add Edge** mode.
- Drag vertices in **Move** mode.
- Delete vertices or edges in **Delete** mode.
- Live display of:
  - number of vertices
  - number of edges
  - degree sequence
  - connected / disconnected
  - simple / not simple
  - tree / not tree
- Small preset graphs for demonstration.
- Adjacency list display.
- Short explanatory feedback for why a graph is or is not a tree.

Not included in v1:
- directed graphs
- weighted graphs
- adjacency matrix
- graph isomorphism checks
- planarity or coloring
- save/load or export

## Core interactions
### Modes
1. **Move**
   - Drag a vertex to reposition it.
2. **Add Vertex**
   - Click empty space to create a new vertex.
3. **Add Edge**
   - Click one vertex, then another, to create an edge.
   - Clicking the same vertex twice attempts a loop.
4. **Delete**
   - Click a vertex to remove it and all incident edges.
   - Click an edge to remove that edge.

### Presets
- Empty
- Tree
- Cycle
- Disconnected

## Visual layout
### Left panel
- Title and short directions.
- Mode buttons.
- Utility buttons:
  - Clear graph
  - Load preset

### Main area
- SVG graph canvas.
- Vertices drawn as circles with labels.
- Edges drawn as lines.
- Selected source vertex highlighted while adding an edge.

### Right panel
- Invariants summary.
- Degree list.
- Adjacency list.
- Tree explanation.

## Rules used by the checker
### Simple graph
A graph is simple if it contains:
- no loops
- no multiple edges between the same pair of distinct vertices

### Connectedness
For graphs with at least one vertex, connectedness is checked by BFS/DFS from a start vertex.
The empty graph is treated as not connected in this implementation to avoid ambiguity for beginners.

### Tree test
The tool reports **tree** exactly when all of the following are true:
- graph has at least one vertex
- graph is simple
- graph is connected
- number of edges equals number of vertices minus 1

The feedback text explains which condition failed.

## Pedagogical use ideas
### In-class demo
- Build several graphs live and ask students to predict whether each is a tree before revealing the status.

### Guided activity
Prompt students to:
- Make a connected graph with 6 vertices and 5 edges.
- Make a graph with every vertex degree 2.
- Make a connected graph that is not a tree.
- Try to make a disconnected tree and explain why that fails.

### Discussion bridge
Use the live degree sequence and adjacency list to bridge visual graphs with more formal representations.

## Technical notes
- Single HTML file with embedded CSS and JavaScript.
- Uses SVG for the drawing area.
- No external libraries or build process.
- Works well for Canvas embedding through iframe or direct link.

## Follow-up versions
Potential v2 additions:
- adjacency matrix panel
- directed graph toggle
- challenge mode with auto-check prompts
- Euler trail tracer mode
- coloring mode
- export/import graph JSON
