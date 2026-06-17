<p align="center">
  <h1 align="center">AI-Based Drone Delivery Route Planner — Jaipur Airspace</h1>
  <p align="center">
    <strong>Conflict-Aware Path Recommendation System for Urban and Rural India</strong>
  </p>
  <p align="center">
    <a href="#-how-to-run-locally">Run Locally</a> •
    <a href="#-project-pipeline-step-by-step">Pipeline</a> •
    <a href="#-algorithms-explained-for-beginners">Learn</a>
  </p>
</p>

---

## What Is This Project?

Imagine you work at a **delivery warehouse in Jaipur, India**. You have **drones** that need to deliver packages to different locations across the city. But here's the problem:

- **No-Fly Zones:** Areas (near airports, military bases) where drones cannot go.
- **Restricted Zones:** Areas (near hospitals, schools) where drones need special permission.
- **Buildings:** Obstacles that drones must fly over or around.
- **Drone Limitations:** Battery limits and payload weight capacity constraints.

**This project solves all of these problems.** It:

1. **Maps the entire Jaipur airspace** with no-fly zones, restricted zones, and buildings.
2. **Finds the safest route** from point A to point B, avoiding all obstacles.
3. **Optimizes a fleet of multiple drones** to deliver to many locations efficiently.
4. **Provides an interactive dashboard** where you can click on a map and see routes instantly.

> **Built by:** Dr. Vipul Sharma, Aditya Acharya, Harphool Singh, Pradeep Kumar, Vishvendra  
> **University:** Gati Shakti Vishwavidyalaya, Vadodara (B.Tech AI&DS)

---

##  Live Demo

**Try it now (no installation needed!):**  
 **https://huggingface.co/spaces/harphool17/drone-route-planner**

---

##  Project Structure — Every File Explained

```
drone_project/
├── app.py                          # Main entry point (switches between Single & Fleet mode)
├── requirements.txt                # Python packages needed to run the project
├── README.md                       # This file — project documentation
│
├── src/                            # All source code (8 Python files)
│   ├── __init__.py                 # Makes 'src' a Python package
│   ├── step1_analyze_map.py        # Step 1: Parse and analyze the GeoJSON airspace map
│   ├── step2_fetch_buildings.py    # Step 2: Download real building data from OpenStreetMap
│   ├── step3_simulate_buildings.py # Step 3: Generate 1,079 simulated buildings using Gaussian clusters
│   ├── step4_merge_master.py       # Step 4: Merge zones + buildings into one master map
│   ├── step5_pathfinder.py         # Step 5: A* pathfinding engine (the brain!)
│   ├── step6_dashboard.py          # Step 6: Interactive single-drone Streamlit dashboard
│   ├── step7_fleet_optimizer.py    # Step 7: Multi-drone fleet optimization using Google OR-Tools
│   └── step8_fleet_dashboard.py    # Step 8: Interactive fleet management dashboard
│
├── data/                           # Input data
│   └── map.geojson                 # Hand-crafted Jaipur airspace classification map
│
├── output/                         # Generated output files
│   ├── buildings_raw.geojson       # Real buildings fetched from OpenStreetMap (Step 2 output)
│   ├── buildings_simulated.geojson # 1,079 simulated buildings (Step 3 output)
│   ├── jaipur_master_map.geojson   # Combined master map — zones + all buildings (Step 4 output)
│   ├── zone_analysis_map.png       # Visual map of zones (Step 1 output)
│   ├── mission_path.csv            # Sample path coordinates (Step 5 output)
│   └── mission_path.geojson        # Sample path as GeoJSON (Step 5 output)
│
└── report/                         # IEEE format LaTeX report
    └── drone_project_report.tex    # Full academic paper
```

---

## Project Pipeline (Step-by-Step)

The project has **8 steps** that run in sequence, like a factory assembly line:

```
Step 1 → Step 2 → Step 3 → Step 4 → Step 5 → Step 6
                                          ↓
                                    Step 7 → Step 8
```

### Step 1: Map Analysis (`step1_analyze_map.py`)

**What it does:** Reads the `data/map.geojson` file and analyzes the Jaipur airspace.

**Input:** `data/map.geojson` — a GeoJSON file containing polygon shapes for:
- **Red Zones (No-Fly):** 12 areas (airports like Jaipur International, military bases, government buildings) where drones can never fly. Each red zone is stored with `height: 500` meters (artificially high so the pathfinder always avoids it).
- **Yellow Zones (Restricted):** 20 restricted areas (hospitals, schools, temples). Drones can fly here only if the operator gives explicit permission.
- **Boundary:** A 20×20 km operational area boundary (latitude 26.757°–26.937°N, longitude 75.701°–75.901°E).

**Output:** `output/zone_analysis_map.png` — a visual map showing all zones color-coded.

**Key concepts:**
- **GeoJSON** is a standard file format for geographic data. It stores shapes (polygons, lines, points) with their coordinates and properties.
- Each polygon has properties like `name`, `zone_type` (Red/Yellow/Boundary), and `height` (how tall the obstacle is).

---

### Step 2: Fetch Real Buildings (`step2_fetch_buildings.py`)

**What it does:** Downloads real building footprints from **OpenStreetMap** using the `OSMnx` library.

**How it works:**
1. Connects to the OpenStreetMap (OSM) API.
2. Queries for all buildings within the Jaipur boundary (20×20 km).
3. Extracts each building's polygon shape (footprint on the ground).
4. Assigns heights to buildings (from OSM data if available, otherwise random 30–60m).
5. Saves everything as a GeoJSON file.

**Output:** `output/buildings_raw.geojson` — real building footprints with heights.

**Key concepts:**
- **OSMnx** is a Python library that downloads geographic data (streets, buildings, parks) from OpenStreetMap.
- **Building footprint** = the shape of a building when viewed from above (like a bird's eye view).

---

### Step 3: Simulate Buildings (`step3_simulate_buildings.py`)

**What it does:** Generates **1,079 additional simulated buildings** to create a realistic urban density.

**Why?** OpenStreetMap doesn't have ALL buildings mapped. To test our drone navigation properly, we need a dense city environment with many obstacles.

**How it works — Gaussian Cluster Model:**

1. Pick **8 random cluster centers** across Jaipur (these represent dense neighborhoods).
2. For each cluster, generate buildings around it using a **Gaussian (bell curve) distribution**:
   ```
   P(x,y) = (w / 2πσ²) × exp(-(x-μ)² + (y-μ)²) / 2σ²)
   ```
   - `μ` (mu) = cluster center position
   - `σ` (sigma) = how spread out the cluster is (larger σ = more spread)
   - `w` = weight (how many buildings in this cluster)
3. Each building gets a **random height** from a normal distribution: mean=45m, std=10m, clamped to [30m, 60m].
4. Each building gets a **random square footprint** (20–40m per side).
5. **Collision check:** If a new building overlaps with an existing one (gap < 18m), it's rejected and regenerated.

**Output:** `output/buildings_simulated.geojson` — 1,079 buildings with positions, shapes, and heights.

**Key concepts:**
- **Gaussian distribution** (bell curve) = most buildings cluster near the center, fewer at the edges. This mimics how real cities work — dense in the middle, sparse at the outskirts.
- **Truncated normal** = we cut off the distribution at [30, 60]m so no building is too short or unrealistically tall.

---

### Step 4: Merge Master Map (`step4_merge_master.py`)

**What it does:** Combines everything into ONE file: zones (Step 1) + real buildings (Step 2) + simulated buildings (Step 3).

**How it works:**
1. Load `data/map.geojson` (zones).
2. Load `output/buildings_raw.geojson` (real buildings from OSM).
3. Load `output/buildings_simulated.geojson` (simulated buildings).
4. Give each feature a `height` attribute:
   - Red zones → height = 500m (guaranteed avoidance)
   - Yellow zones → height = 400m (avoidable if not permitted)
   - Buildings → their actual height (30–60m)
5. Save combined file.

**Output:** `output/jaipur_master_map.geojson` — the SINGLE file that the A* pathfinder uses.

**Why one file?** The pathfinder needs to check "is this cell blocked?" thousands of times per second. Having ONE file makes this fast.

---

### Step 5: A* Pathfinding Engine (`step5_pathfinder.py`)

>  **This is the BRAIN of the entire project.**

**What it does:** Given a start point and end point, finds the **shortest safe path** that avoids all obstacles (buildings, no-fly zones, restricted zones).

**Input:** Start coordinates (lat, lon), end coordinates (lat, lon), drone parameters.  
**Output:** A list of waypoints (lat, lon) forming the safe path + distance/time metrics.

#### How A* Works (Explained Simply):

Imagine you're in a maze. You want to find the shortest path from START to GOAL.

**Dumb approach (brute force):** Try every possible path. Too slow for a 160,000-cell grid!

**Smart approach (A*):** Use a combination of two things:
1. **g(n)** = How far have I traveled from START to reach this cell? (actual cost)
2. **h(n)** = How far do I THINK it is from here to the GOAL? (estimated cost = heuristic)
3. **f(n) = g(n) + h(n)** = Total estimated cost through this cell.

**The algorithm always expands the cell with the LOWEST f(n) first.** This means it prioritizes cells that are both:
- Close to where it started (low g)
- Close to the goal (low h)

This is much faster than exploring every cell randomly!

#### Step-by-step A* in our project:

```
1. Create a 401×400 GRID covering the 20×20 km area.
   Each cell is ~50m × 50m. Total: 160,400 cells.

2. Mark cells as BLOCKED or FREE:
   - BLOCKED if cell is inside a Red zone
   - BLOCKED if cell is inside a Yellow zone (and not permitted)
   - BLOCKED if the building height at that cell ≥ (drone_altitude - safety_margin)
   - FREE otherwise

3. Start A*:
   a. Put START cell in a priority queue (sorted by f value)
   b. Take the cell with LOWEST f from the queue
   c. If it's the GOAL → done! Trace back the path.
   d. Otherwise, look at its 8 neighbors (up, down, left, right, and 4 diagonals)
   e. For each free neighbor, calculate f(neighbor) = g(current) + step_cost + h(neighbor)
   f. Add neighbor to the priority queue
   g. Repeat from (b)

4. Once path is found, apply STRING-PULLING to smooth it
```

#### What is the Octile Heuristic?

Our grid allows 8-directional movement (N, S, E, W, NE, NW, SE, SW).

The **octile distance** estimates the distance from any cell to the goal:
```
h(n) = max(Δx, Δy) + (√2 - 1) × min(Δx, Δy)
```

Why this formula? You move diagonally as much as possible (cost = √2 ≈ 1.414), then go straight for the remaining distance (cost = 1.0). This gives the shortest path on an 8-direction grid.

This heuristic is **admissible** (never overestimates) and **consistent**, which GUARANTEES that A* finds the optimal path.

#### What is String-Pulling?

Raw A* output looks like a staircase because it follows grid cells:
```
Before: ┌─┐─┐─┐─┐─┐  (156 waypoints, jagged)
After:  ╲────────────╲  (6 waypoints, smooth)
```

**String-pulling algorithm:**
1. Start from waypoint 1.
2. Try drawing a straight line to waypoint 156 (the last one).
3. Does the line cross any obstacle? YES → try waypoint 155... 154... 153...
4. Finally, waypoint 50 is visible without crossing obstacles.
5. Jump directly from waypoint 1 to waypoint 50 (skip 2–49).
6. Repeat from waypoint 50.

Result: **96% fewer waypoints** (156 → 6 on average). The drone flies in efficient straight lines instead of zig-zagging.

#### Altitude-Aware Navigation:

Not all buildings block the drone! A drone flying at **60m altitude** with **10m safety margin** has a threshold of **50m**:
- Building height 40m → drone flies OVER it (40 < 50) 
- Building height 55m → drone must fly AROUND it (55 ≥ 50) 

This means higher drone altitude = fewer obstacles = shorter paths (but may violate altitude regulations).

---

### Step 6: Single Drone Dashboard (`step6_dashboard.py`)

**What it does:** An interactive web dashboard (built with Streamlit) where you can:
- Set **pickup** and **drop** locations by clicking the map OR typing coordinates.
- Adjust drone parameters (altitude, speed, safety margin, building buffer).
- Select which **yellow zones** to permit or block.
- Click **"Compute Route"** to see the safe path.
- View the path on a **2D map** (Folium) and **3D map** (PyDeck).
- See metrics: distance, time, battery usage, compliance report.

**Key technologies:**
- **Streamlit** = Python framework for building web apps. Write Python functions → get a website automatically.
- **Folium** = Creates interactive maps (based on Leaflet.js). Shows zones, buildings, and paths on a real map.
- **PyDeck** = 3D map visualization. Shows buildings as 3D columns with the drone path floating above.

---

### Step 7: Fleet Optimizer (`step7_fleet_optimizer.py`)

**What it does:** When you have **multiple drones** and **multiple delivery locations**, this step figures out which drone should go where to minimize total distance.

This is called the **Vehicle Routing Problem (VRP)** — one of the most famous problems in computer science and logistics!

#### VRP Explained Simply:

Imagine you have:
- **1 warehouse** (where all drones start and return to)
- **6 delivery locations** (each with a package weight)
- **3 drones** (each can carry max 2.5kg)

Question: **Which drone delivers to which locations?**

Bad solution: Send Drone 1 to all 6 locations (wastes battery, exceeds capacity).
Good solution: Split deliveries among 3 drones, minimizing total flight distance.

#### How Our VRP Solver Works:

**Phase 1: Build the Cost Matrix (The Most Important Step!)**

Before OR-Tools can optimize anything, it needs to know: **"How far is it from every location to every other location?"**

This information is stored in a **cost matrix** — a table where each cell `C[i][j]` holds the distance from location `i` to location `j`.

>  **Critical:** We do NOT use straight-line (Haversine) distances! We use **A\*-safe distances** — the actual path length AROUND all obstacles. This is what makes our system unique.

**Let's walk through a complete example:**

Suppose we have:
- **WH** = Warehouse at (26.920°N, 75.780°E)
- **D1** = Drop 1 at (26.880°N, 75.790°E) — a pharmacy
- **D2** = Drop 2 at (26.850°N, 75.810°E) — a hospital delivery
- **D3** = Drop 3 at (26.900°N, 75.850°E) — a home delivery

That's **4 locations total** (1 warehouse + 3 drops).

**Step 1: How many A\* runs do we need?**

We need the distance between every PAIR of locations. The formula is:
```
Number of pairs = C(N, 2) = N! / (2! × (N-2)!) = 4! / (2! × 2!) = 6 pairs
```

The 6 pairs are: (WH→D1), (WH→D2), (WH→D3), (D1→D2), (D1→D3), (D2→D3)

**Step 2: Run A\* for each pair**

For each pair, we run the A* pathfinder from Step 5. Here's what happens:

```
Pair 1: WH → D1
  - Straight-line distance (Haversine): 4.53 km
  - A* finds a path that goes AROUND a Red zone (airport)
  - A*-safe distance: 5.70 km (1.26× longer — but safe!)

Pair 2: WH → D2  
  - Straight-line distance: 8.31 km
  - A* avoids 3 building clusters + a Yellow zone
  - A*-safe distance: 9.80 km

Pair 3: WH → D3
  - Straight-line distance: 7.12 km
  - Direct path is mostly clear, only minor detour
  - A*-safe distance: 7.50 km

Pair 4: D1 → D2
  - Straight-line distance: 3.80 km
  - Path goes through dense buildings
  - A*-safe distance: 6.40 km (1.68× — lots of detour!)

Pair 5: D1 → D3
  - Straight-line distance: 6.20 km
  - A*-safe distance: 8.20 km

Pair 6: D2 → D3
  - Straight-line distance: 5.10 km
  - A*-safe distance: 6.30 km
```

**Step 3: Fill the Cost Matrix**

Now we arrange these distances into a symmetric table (C[i][j] = C[j][i] because the path is the same in both directions):

```
COST MATRIX (all values in km):

              WH       D1       D2       D3
  WH      0.00     5.70     9.80     7.50
  D1      5.70     0.00     6.40     8.20
  D2      9.80     6.40     0.00     6.30
  D3      7.50     8.20     6.30     0.00
         ─────────────────────────────────
         ↑ Always 0 on diagonal (distance to yourself = 0)
```

**Why is it symmetric?** Because `C[WH][D1] = C[D1][WH] = 5.70 km`. The safe path from warehouse to Drop 1 is the same length as Drop 1 back to warehouse (just reversed).

**Step 4: Compare with straight-line distances**

```
HAVERSINE (straight-line) vs A*-SAFE distances:

              WH→D1    WH→D2    WH→D3    D1→D2    D1→D3    D2→D3
Haversine:    4.53     8.31     7.12     3.80     6.20     5.10  km
A*-Safe:      5.70     9.80     7.50     6.40     8.20     6.30  km
Detour:       1.26×    1.18×    1.05×    1.68×    1.32×    1.24×
```

Notice how D1→D2 has the HIGHEST detour (1.68×) because the direct path goes through a dense building cluster. Meanwhile WH→D3 has almost no detour (1.05×) because the path is mostly clear.

**Step 5: Pass to OR-Tools**

OR-Tools receives this 4×4 matrix and uses it to decide the optimal assignment:

```python
# OR-Tools reads the cost matrix like this:
# "If I send Drone 1 from WH to D1, it costs 5.70 km"
# "If Drone 1 then goes from D1 to D2, it costs 6.40 km more"
# "Total for route WH→D1→D2→WH = 5.70 + 6.40 + 9.80 = 21.90 km"

# OR-Tools tries ALL possible assignments and finds:
# BEST: Drone 1: WH→D1→D3→WH (5.70+8.20+7.50 = 21.40 km)
#       Drone 2: WH→D2→WH     (9.80+9.80      = 19.60 km)
#       TOTAL:                                   = 41.00 km  ← MINIMUM!
```

**Here is the actual code that builds the cost matrix** (from `step7_fleet_optimizer.py`):

```python
def build_cost_matrix(locations, permitted_yellow, ...):
    n = len(locations)                      # 4 locations
    cost_matrix = np.zeros((n, n))          # 4x4 empty matrix
    
    # Build obstacle map ONCE (shared for all A* runs)
    obs_map = ObstacleMap(MASTER_MAP_FILE, permitted_yellow, ...)
    pathfinder = AStarPathfinder(obs_map)
    
    for i in range(n):                      # 0, 1, 2, 3
        for j in range(i + 1, n):           # Only upper triangle (avoid duplicates)
            lat1, lon1 = locations[i]
            lat2, lon2 = locations[j]
            
            # Run A* — this is where the SAFE distance is computed!
            result = pathfinder.find_path(lon1, lat1, lon2, lat2)
            
            if result["status"] == "SUCCESS":
                dist_km = result["metrics"]["path_distance_km"]
                cost_matrix[i][j] = dist_km      # WH→D1 = 5.70
                cost_matrix[j][i] = dist_km      # D1→WH = 5.70 (symmetric!)
            else:
                cost_matrix[i][j] = 99999        # No path found → very high cost
                cost_matrix[j][i] = 99999        # OR-Tools will avoid this pair
    
    return cost_matrix
```

**Key takeaways about the Cost Matrix:**
-  It's always **N×N** where N = total locations (warehouse + drops)
-  It's always **symmetric** (`C[i][j] = C[j][i]`)
-  Diagonal is always **zero** (`C[i][i] = 0`)
-  All distances are **A\*-safe** (obstacles avoided)
-  Safe distances are always **≥ Haversine** (straight-line never possible in real world)
-  For N=7: needs 21 A* runs. For N=10: needs 45 A* runs.

**Phase 2: Solve with Google OR-Tools**

[Google OR-Tools](https://developers.google.com/optimization) is an open-source optimization library by Google. It solves combinatorial optimization problems (like VRP, job scheduling, bin packing).

Our setup:
```python
# Create routing model
manager = RoutingIndexManager(n_locations, n_drones, depot=0)
routing = RoutingModel(manager)

# Add constraints:
# 1. CAPACITY: each drone's total package weight ≤ 2.5kg
# 2. BATTERY: each drone's total distance ≤ 300km (100% × 3 km/%)
# 3. Each location visited exactly once
# 4. All drones start and return to warehouse

# Solve with metaheuristic:
# First: PATH_CHEAPEST_ARC (greedy — always go to nearest unvisited)
# Then:  GUIDED_LOCAL_SEARCH (improve by swapping stops between drones)
# Time limit: 10 seconds
```

**What is PATH_CHEAPEST_ARC?** A greedy algorithm that builds initial routes by always choosing the cheapest (nearest) next stop. Fast but not optimal.

**What is GUIDED_LOCAL_SEARCH?** A metaheuristic that improves the solution by:
1. Taking the initial solution.
2. Trying small changes (swap two stops, move a stop to another drone).
3. If the change reduces total distance → keep it.
4. If stuck in a **local minimum** (no single swap helps), temporarily penalize the most-used edges to force exploration of new solutions.
5. Repeat for 10 seconds, keep the best solution found.

**Output for each drone:**
- Which drops it visits (in what order)
- Total distance (km)
- Total weight carried (kg)
- Battery used (%)
- Full safe-path coordinates for map visualization

---

### Step 8: Fleet Dashboard (`step8_fleet_dashboard.py`)

**What it does:** Interactive dashboard for managing multiple drones:
- Set **warehouse** location (click map or type coordinates).
- Add **multiple drop points** (each with a name and package weight).
- Configure **fleet size** and **drone capacity**.
- Click **"Optimize Fleet Routes"** to run the VRP solver.
- View **color-coded routes** per drone on 2D and 3D maps.
- See per-drone metrics: drops assigned, distance, weight, battery.
- View the full **cost matrix** (A* distances between all locations).

---

### `app.py` — Main Entry Point

This is the file that runs on Hugging Face Spaces. It:
1. Sets up the Streamlit page configuration.
2. Shows a **mode selector** in the sidebar: "Single Drone" or "Multi-Drone Fleet".
3. Imports and runs the appropriate dashboard (Step 6 or Step 8).

---

## Algorithms Explained (For Beginners)

### A* Search Algorithm

**Category:** Graph search / pathfinding  
**Invented:** 1968 by Peter Hart, Nils Nilsson, and Bertram Raphael  
**Time complexity:** O(b^d) worst case, but much faster in practice with a good heuristic  
**Space complexity:** O(b^d) — stores all explored nodes

**In simple words:**  
A* is like Google Maps for drones. It finds the shortest path between two points on a grid while avoiding obstacles.

**Why A* and not simpler algorithms?**
| Algorithm | Optimal? | Speed | Why not? |
|-----------|----------|-------|----------|
| **BFS** (Breadth-First) | Yes | Slow | Explores in all directions equally (no sense of "goal direction") |
| **Dijkstra** | Yes | Medium | Same as BFS but with weights. No heuristic → explores 3-5× more cells |
| **Greedy Best-First** | No | Fast | Rushes toward goal but can miss shorter paths around obstacles |
| **A*** | Yes | Fast | Best of both: optimal like Dijkstra + fast like Greedy |

### Vehicle Routing Problem (VRP)

**Category:** Combinatorial optimization  
**Difficulty:** NP-hard (no known polynomial-time algorithm)  
**First studied:** 1959 by Dantzig and Ramser

**In simple words:**  
Given a warehouse and multiple delivery points, how should trucks (or drones) be routed so that every customer is served, while minimizing total travel distance?

**Real-world examples:**
- Amazon delivery trucks
- Food delivery apps (Zomato, Swiggy)
- School bus routing
- Garbage truck routes

**Why is it hard?**  
For 6 delivery points, there are 6! = 720 possible orderings. For 20 points, there are 20! = 2.4 × 10^18 possible orderings. You can't try all of them!

**Our approach:** Use Google OR-Tools with a two-phase strategy:
1. **Phase 1:** Quick greedy solution (not perfect but fast).
2. **Phase 2:** Improve it using Guided Local Search for 10 seconds.

### Google OR-Tools

**What:** An open-source optimization library by Google.  
**Used for:** Vehicle routing, scheduling, bin packing, and other optimization problems.  
**Language:** C++ core with Python/Java/C# interfaces.  
**License:** Apache 2.0 (free for commercial use).

### String-Pulling Smoothing

**Category:** Path post-processing  
**Also known as:** Funnel algorithm, line-of-sight simplification

**In simple words:**  
After A* gives us a path with 156 grid-aligned waypoints, string-pulling removes unnecessary waypoints by checking if we can draw straight lines between distant points without hitting obstacles.

### GeoJSON

**What:** A standard file format for encoding geographic features.  
**File extension:** `.geojson`  
**Structure:**
```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Polygon",
        "coordinates": [[[lon1, lat1], [lon2, lat2], ...]]
      },
      "properties": {
        "name": "Jaipur Airport",
        "zone_type": "Red",
        "height": 500
      }
    }
  ]
}
```

---

## Data Files Explained

| File | Size | What's Inside |
|------|------|---------------|
| `data/map.geojson` | 120 KB | 33 polygons: 12 Red zones + 20 Yellow zones + 1 boundary. Hand-crafted based on real Jaipur locations. |
| `output/buildings_raw.geojson` | 44 KB | Real building footprints from OpenStreetMap. Each has shape + height. |
| `output/buildings_simulated.geojson` | 497 KB | 1,079 procedurally generated buildings. Gaussian-clustered, heights 30–60m. |
| `output/jaipur_master_map.geojson` | 578 KB | **The master file.** All zones + all buildings merged. This is what the A* engine reads. |
| `output/zone_analysis_map.png` | 315 KB | Visual map of Jaipur showing Red, Yellow, and Green (safe) areas. |
| `output/mission_path.csv` | 295 B | Sample path coordinates from a test A* run. |
| `output/mission_path.geojson` | 1.7 KB | Same sample path in GeoJSON format for map visualization. |

---

##  Configurable Parameters

The operator can adjust these via the dashboard sidebar:

| Parameter | Range | Default | What It Controls |
|-----------|-------|---------|-----------------|
| **Altitude** | 20–120m | 60m | Drone cruise height. Higher = fewer building obstacles |
| **Speed** | 10–100 km/h | 50 km/h | Used to estimate flight time |
| **Vertical Safety Margin** | 0–30m | 10m | Gap above buildings. 10m means buildings up to (altitude-10)m are obstacles |
| **Building Buffer** | 0–20m | 3m | Horizontal gap around buildings. 3m means paths stay 3m away from building walls |
| **Drone Capacity** | 0.5–20 kg | 2.5 kg | Maximum payload per drone (fleet mode) |
| **Battery Rate** | Fixed | 3 km/% | How far the drone flies per 1% battery. 100% = 300 km range |

---

##  How to Run Locally

### Prerequisites
- Python 3.10+
- pip (Python package manager)

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/drone-route-planner.git
cd drone-route-planner

# 2. Create virtual environment (recommended)
python -m venv venv
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
streamlit run app.py
```

The app will open at `http://localhost:8501`.

### Run Individual Steps

```bash
# Run each step independently:
python src/step1_analyze_map.py        # Analyze zones
python src/step2_fetch_buildings.py    # Fetch buildings (needs internet + OSMnx)
python src/step3_simulate_buildings.py # Generate simulated buildings
python src/step4_merge_master.py       # Create master map
python src/step5_pathfinder.py         # Test pathfinder
python src/step7_fleet_optimizer.py    # Test fleet optimizer

# Or run individual dashboards:
streamlit run src/step6_dashboard.py   # Single drone dashboard
streamlit run src/step8_fleet_dashboard.py  # Fleet dashboard
```

---

## Performance Results

### Pathfinding Speed

| Mission | Direct Distance | Safe Path | Detour | Compute Time |
|---------|----------------|-----------|--------|-------------|
| North → South | 8.12 km | 9.47 km | 1.17× | 47 ms |
| East → West | 5.63 km | 6.21 km | 1.10× | 32 ms |
| Cross-city | 12.45 km | 15.83 km | 1.27× | 89 ms |
| Dense area | 3.21 km | 4.56 km | 1.42× | 28 ms |

**Average detour:** 1.24× (24% extra distance for obstacle avoidance)  
**All routes computed in under 100ms** — fast enough for real-time interactive use.

### Fleet Optimization (3 Drones, 6 Drops)

| Drone | Drops Assigned | Distance | Weight | Battery Used |
|-------|---------------|----------|--------|-------------|
| D1 | D2, D5 | 22.31 km | 2.3 kg | 7.4% |
| D2 | D1, D3, D6 | 28.14 km | 2.1 kg | 9.4% |
| D3 | D4 | 19.34 km | 1.5 kg | 6.4% |
| **Total** | **6/6** | **69.79 km** | **5.9 kg** | — |

---

##  Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Language | Python 3.13 | Core programming language |
| GIS | GeoPandas, Shapely, PyProj | Geographic data processing |
| Building Data | OSMnx | Download real buildings from OpenStreetMap |
| Pathfinding | Custom A* with heapq | Safe route computation |
| Fleet Optimization | Google OR-Tools 9.15 | Multi-drone VRP solver |
| Dashboard | Streamlit 1.45 | Interactive web interface |
| 2D Maps | Folium 0.15 | Leaflet-based interactive maps |
| 3D Maps | PyDeck 0.8 | 3D extruded building visualization |
| Math | NumPy, SciPy | Array operations, distance calculations |
| Deployment | Hugging Face Spaces | Free cloud hosting |

---

## License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

### Academic Disclaimer
This software was developed as part of the B.Tech (AI&DS) program at **Gati Shakti Vishwavidyalaya, Vadodara**. It is intended for academic research, simulation, and educational purposes under the guidelines of the university.

---

##  References

1. Hart, P.E., Nilsson, N.J., Raphael, B. — *A formal basis for the heuristic determination of minimum cost paths.* IEEE, 1968.
2. Dijkstra, E.W. — *A note on two problems in connexion with graphs.* Numerische Mathematik, 1959.
3. Dantzig, G.B., Ramser, J.H. — *The truck dispatching problem.* Management Science, 1959.
4. Google OR-Tools — https://developers.google.com/optimization
5. DGCA India — *The Drone Rules, 2021.* Ministry of Civil Aviation.
6. Karaman, S., Frazzoli, E. — *Sampling-based algorithms for optimal motion planning.* IJRR, 2011.

---

<p align="center">
  <strong>Developed for Jaipur Airspace, India</strong>
</p>
