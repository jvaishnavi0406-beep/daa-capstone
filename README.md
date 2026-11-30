# Mini-Courier Planner 🚚
**Course:** Design & Analysis of Algorithms (ETCCDA302)  
**Programme:** B.Tech CSE & Specializations  
**University:** K.R. Mangalam University  

[![GitHub Pages](https://img.shields.io/badge/Web%20Report-Live%20Demo-blue?style=flat&logo=github)](https://vaishnavi-jha.github.io/daa-capstone/)
[![Language](https://img.shields.io/badge/Python-3.9%2B-brightgreen?style=flat&logo=python)](https://www.python.org/)

---

## 📖 Project Overview
**Mini-Courier Planner** is an algorithmic courier planning system that solves multi-objective delivery optimization. Given a list of parcel requests and a weighted road network graph, the system:
1. Sorts and prioritizes parcels based on delivery urgency and deadlines.
2. Selects the optimal subset of packages to maximize parcel value without exceeding vehicle weight capacity (0/1 Knapsack).
3. Computes all-pairs shortest paths using Dijkstra's algorithm.
4. Generates an efficient delivery tour starting and ending at the warehouse using the Nearest Neighbor Travelling Salesperson approximation.

🌐 **Live Interactive Report & Visualization:**  
Explore the full interactive report, performance charts, and Viva Q&A at:  
👉 **[https://vaishnavi-jha.github.io/daa-capstone/](https://vaishnavi-jha.github.io/daa-capstone/)** (or open `index.html` locally).

---

## 🧠 Algorithms & Complexity Analysis

| Component | Algorithm | Objective | Time Complexity | Auxiliary Space |
| :--- | :--- | :--- | :--- | :--- |
| **Parcel Prioritization** | **Merge Sort** | Sort by descending priority, ascending deadline | $O(n \log n)$ | $O(n)$ |
| **Vehicle Packing** | **0/1 Knapsack (DP)** | Maximize value within weight capacity $W$ | $O(nW)$ | $O(nW)$ |
| **Shortest Paths** | **Dijkstra's Algorithm** | Compute shortest distance between nodes | $O(V^2 + E)$ | $O(V)$ |
| **Route Planning** | **Nearest Neighbor (TSP)** | Approximate optimal delivery sequence | $O(V^3 + VE)$ | $O(V)$ |

*Where $n$ = parcel count, $W$ = vehicle capacity, $V$ = number of locations (vertices), $E$ = road connections (edges).*

---

## 📁 Repository Structure

```text
├── index.html                   # Interactive web report & Chart.js runtime graphs
├── main.py                      # Main application logic & CLI runner
├── benchmark.py                 # Benchmarking experiments for Merge Sort & DP
├── report.md                    # Detailed documentation and phase-wise report
├── data/
│   └── sample_data.json         # Parcels, capacity limit, depot & road network
├── results/
│   ├── benchmark_results.json   # Recorded runtime metrics across input sizes
│   ├── latest_result.json       # Latest execution output snapshot
│   ├── sample_console_output.txt# Terminal execution log sample
│   └── runtime_chart.png        # Benchmark plot
├── choice.png                   # Execution options screenshot
└── image.png                    # Project visualization snapshot
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9 or higher
- Optional: `matplotlib` (only if you wish to re-generate static PNG plots via `benchmark.py`)

```bash
pip install matplotlib
```

### Running the Planner
1. Clone this repository:
   ```bash
   git clone https://github.com/Kartikey-srivastava/daa-capstone.git
   cd daa-capstone
   ```
2. Run the main CLI:
   ```bash
   python main.py
   ```
3. Menu options:
   - Enter `1` to run the full planning workflow (Sorting → Knapsack Packing → Route Planning).
   - Enter `2` to view algorithm complexity breakdowns.
   - Output and route logs are saved automatically to `results/latest_result.json`.

### Running Benchmarks
To measure execution runtimes across varying input sizes:
```bash
python benchmark.py
```

---

## 📊 Input Data Format (`data/sample_data.json`)

```json
{
  "vehicle_capacity_kg": 25,
  "depot": "Warehouse",
  "parcels": [
    {
      "id": "P01",
      "name": "Medical Supplies",
      "weight": 5,
      "value": 100,
      "priority": 5,
      "deadline": "10:00",
      "destination": "Hospital"
    }
  ],
  "road_network": [
    ["Warehouse", "Sector_A", 4],
    ["Sector_A", "Hospital", 6]
  ]
}
```

---

## 🎯 Key Assumptions & Verification
- **Graph Topology:** Road distances are non-negative and edges are undirected.
- **Integer Capacities:** Parcel weights and vehicle capacity are integer values for the DP matrix.
- **Disconnected Nodes:** Unreachable destinations raise explicit validation errors rather than generating invalid routes.
- **Heuristic Tour:** Nearest Neighbor provides an approximate tour in polynomial time.

---

## 🎓 Academic Viva Questions (Quick Reference)
- **Why Merge Sort?** Offers guaranteed $O(n \log n)$ worst-case performance and stable ordering for multi-key sorting.
- **Why Knapsack DP?** Exploits optimal substructure and overlapping subproblems to guarantee the global optimum value.
- **Why Nearest Neighbor?** TSP is NP-Hard; Nearest Neighbor provides a fast polynomial-time heuristic for real-time dispatching.

---

## 👤 Author
- **Vaishnavi Jha** — B.Tech CSE, K.R. Mangalam University
- Repository: [github.com/Vaishnavi-Jha/daa-capstone](https://github.com/Vaishnavi-Jha/daa-capstone)
