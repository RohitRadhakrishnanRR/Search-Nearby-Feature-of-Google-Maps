# Search Nearby Feature of Google Maps (COL106 Assignment 3)

## Overview
This project implements an efficient data structure to support the **"search nearby"** functionality similar to Google Maps. Instead of scanning all locations linearly (O(n)), the solution preprocesses the dataset into a structured representation that enables **fast spatial queries**.

## Problem Statement
Given a set of points in 2D space, a query point `q`, and a distance `d`, the task is to return all points within **L∞-distance (Chebyshev distance)** `d` from `q`.  
The project requires:
- Building a `PointDatabase` class that preprocesses points in **O(n log n)** time.
- Implementing a `searchNearby(q, d)` method that answers queries in **O(m + log² n)** time, where `m` is the number of points returned.

## Features
- **Efficient Preprocessing**: Constructs a balanced representation of points for fast queries.  
- **Nearby Search**: Returns all points within a given L∞-distance threshold.  
- **Optimized Complexity**: Outperforms brute-force search by leveraging tree-based spatial indexing.  
- **Robust Implementation**: Handles integer coordinates, unique x/y values, and avoids boundary ambiguities.

## Example Usage
```python
from a3 import PointDatabase

# Construct database
pointDbObject = PointDatabase([
    (1,6),(2,4),(3,7),(4,9),(5,1),
    (6,3),(7,8),(8,10),(9,2),(10,5)
])

# Query examples
print(pointDbObject.searchNearby((5,5), 1))       # []
print(pointDbObject.searchNearby((4,8), 2))       # [(3,7), (4,9)]
print(pointDbObject.searchNearby((10,2), 1.5))    # [(9,2)]
