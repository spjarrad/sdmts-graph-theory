# San Diego MTS Network Analysis Using Graph Theory

## Project Overview

This project applies graph theory, spatial analysis, and statistical
methods to investigate the connectivity, passenger demand, and
structural resilience of the San Diego Metropolitan Transit System (MTS).

Using historical GTFS and stop-level ridership data covering the same
reporting period (September 1, 2024 - January 25, 2025), the transit
network was modeled as a directed graph containing 4,283 vertices
and 4,734 directed transit edges.

![San Diego MTS Transit Network](Images/baseline_network.png)

## Research Objectives

1. Determine how geographic proximity and candidate walking
   connections influence network connectivity.
2. Identify connectivity bottlenecks and investigate targeted
   improvements.
3. Evaluate the relationship between network centrality and
   passenger demand.
4. Assess structural resilience through simulated vertex removal.

## Network Model & Terminology

The transit network is represented as a directed graph, where
vertices represent transit stops and directed edges represent
scheduled travel between consecutive stops.

- **Strongly Connected Component (SCC):** A maximal group of
  vertices in which every vertex is reachable from every other
  vertex by following directed edges.

- **Weakly Connected Component (WCC):** A maximal group of
  vertices that are connected when edge direction is disregarded.

- **SCC Coverage:** The percentage of all network vertices
  belonging to the largest strongly connected component.

### Candidate Walking Edges

Candidate walking edges are hypothetical bidirectional connections
between geographically proximate transit stops, identified using
Haversine distance and a specified walking radius.

The term *candidate* is used because geographic proximity does
not guarantee pedestrian accessibility. Sidewalks, crossings,
elevation, physical barriers, and existing pedestrian infrastructure
were not evaluated.

These connections represent opportunities for further investigation
rather than verified walking routes or proposed infrastructure.

## Key Findings

### Targeted Connectivity Optimization

Two strategically selected bidirectional candidate walking connections
near UCSD Central Campus Station and Gilman Drive achieved **100%
modeled strong connectivity** from the 0.05-mile baseline, requiring
99.87% fewer additional candidate connections than uniform radius
expansion to 0.10 miles.

<!-- INSERT TARGETED CONNECTIVITY OPTIMIZATION MAP HERE -->

![Targeted Connectivity Optimization](Images/targeted_optimization.png)

### Network Connectivity

Introducing candidate walking connections within 0.05 miles increased
largest SCC coverage from 92.34% to 99.72%. Complete modeled strong
connectivity was achieved at 0.10 miles, with no further improvement
at larger radii tested through 0.50 miles.

| Walking Radius | Largest SCC Coverage |
|---|---:|
| Transit only | 92.34% |
| 0.05 miles | 99.72% |
| 0.10 miles | 100.00% |
| 0.50 miles | 100.00% |

<!-- INSERT WALKING RADIUS VS SCC COVERAGE CHART HERE -->

![Walking Radius vs. SCC Coverage](Images/walking_radius_coverage.png)

### Network Structure & Passenger Demand

Degree and betweenness centrality exhibited weak positive Spearman
correlations with reported weekday boardings.

| Centrality Metric | Spearman Correlation |
|---|---:|
| Degree | 0.2603 |
| Betweenness | 0.1444 |

Passenger demand was highly concentrated, with approximately
1% of stops with available boarding data accounting for 52.23%
of reported weekday boardings.

These findings suggest that structural importance and passenger
demand should be evaluated as complementary planning metrics.

![Betweenness Centrality vs. Weekday Boardings](Images/betweenness_boardings.png)

### Network Resilience

Simulating the removal of College Av & Alvarado Rd, a stop with
zero reported boardings, caused 23 additional stops to leave
the largest strongly connected component.

These stops collectively account for 662 source-reported average
weekday boarding and alighting events, approximately half of which
occur at College Av & SDSU Transit Center.

This identifies a potential structural vulnerability that warrants
further investigation into network redundancy.

## Geospatial Analysis with QGIS

The Python-based network analysis was extended into QGIS
to examine the geographic context of the identified
connectivity bottlenecks near UCSD.

The GIS workflow included:

- Integration of GTFS data and Python-generated analytical layers
- Coordinate reprojection from EPSG:4326 to EPSG:32611
- Spatial data storage using GeoPackage
- Attribute queries and categorized symbology
- Spatial buffer analysis at 0.05-mile and 0.10-mile radii
- Projected distance calculations for candidate connections
- Cartographic visualization using OpenStreetMap

![QGIS Connectivity Analysis](Images/qgis_connectivity_map.png)

The spatial analysis provides geographic context for the
candidate connections without assuming pedestrian accessibility.

[View the full-resolution map (PDF)](GIS/qgis_connectivity_map.pdf)

## Recommendations

- Prioritize pedestrian accessibility and GTFS transfer representation
  reviews near UCSD Central Campus Station and Gilman Drive.
- Evaluate structural importance alongside passenger demand when
  identifying transportation planning priorities.
- Investigate network redundancy along the corridors affected by
  the simulated College Avenue disruption.
- Incorporate realistic pedestrian accessibility and time-dependent
  network information into future connectivity studies.

## Methodology

- Directed graph construction using historical GTFS data
- Formal mathematical proof of largest SCC coverage monotonicity
  under increasing walking radius
- Haversine distance implementation and BallTree spatial indexing
- Mathematical property testing and computational validation
- Walking-radius sensitivity analysis
- Targeted connectivity optimization
- Centrality analysis and Spearman correlation
- Percentile-based structural-demand anomaly investigation
- Network resilience simulation through vertex removal

## Tools & Technologies

- Python
- Jupyter Notebook
- NetworkX
- Pandas
- NumPy
- Scikit-learn
- SciPy
- Matplotlib
- QGIS
- GeoPackage
- OpenStreetMap

## Data Sources

Both datasets cover September 1, 2024 – January 25, 2025.

| Dataset | Source |
|---|---|
| Historical MTS GTFS Schedule | [Mobility Database](https://mobilitydatabase.org/feeds/gtfs/mdb-13) |
| Average Daily Stop Ridership | [Cal-ITP Stop-Level Ridership Dataset](https://github.com/cal-itp/transit-ridership-analytics) |
| GTFS Documentation | [General Transit Feed Specification](https://gtfs.org/) |

The ridership dataset was filtered to San Diego MTS weekday
observations. Complete boarding and alighting data were available
for 97.20% of modeled stops.

## Methodological Limitations

- Geographic proximity does not establish pedestrian accessibility.
- The walking radius constrains individual connections rather
  than cumulative journey distance.
- The static network model does not account for schedules, service
  frequency, waiting times, or transfer feasibility.
- Station hierarchies, designated transfers, and boarding
  restrictions are not explicitly modeled.
- Centrality measurements represent network topology rather than
  observed passenger movement.
- Aggregate source-reported boardings exceed published system-wide
  figures. This discrepancy remains unresolved, and ridership-related
  findings should be considered exploratory.
- Simulated vertex removal represents theoretical structural disruption
  rather than an operational service interruption.

The findings are intended to inform targeted planning investigations
rather than prescribe definitive infrastructure or service modifications.

## Future Research

### Multi-Objective Transit Network Optimization Using Machine Learning and Graph Theory

Future research could integrate graph-derived features with
socioeconomic, geographic, and service-frequency data to predict
stop-level passenger demand and investigate potentially underserved
areas.

Predictive modeling, graph simulations, and multi-objective
mathematical optimization could then be combined to evaluate
trade-offs between passenger demand, accessibility, network
resilience, and operational efficiency.

## Reproducing the Analysis

Use Python 3.10 or later and install the required dependencies:

```bash
pip install -r requirements.txt
```

Place the following source files in the `Data/2024/` directory:

- `stops.txt`
- `routes.txt`
- `trips.txt`
- `stop_times.zip`
- `avg_daily_stop_ridership.csv`

Open [Analysis.ipynb](Analysis.ipynb) and execute all cells
sequentially.
