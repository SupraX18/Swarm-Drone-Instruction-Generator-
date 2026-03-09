# Swarm Drone Synthetic Data Generator

This repository contains a Jupyter Notebook (`Data Gen.ipynb`) designed to generate synthetic drone inspection and patrol task data. The generated data simulates security, maintenance, and operational checks for a target facility (**Tata Complex**), varying by geometric distribution and mission urgency.

## Overview

The notebook runs a programmable engine to produce high-quality, structured JSON and CSV outputs containing:
- **Direct Tasks**: e.g., "Patrol Tata Complex for perimeter fencing gaps to verify perimeter security."
- **Thinking Process**: An internal step-by-step reasoning trace analyzing geometry, selecting an operational strategy (Routine, Urgent, Focused), and formatting the output.
- **Decomposed Subtasks**: A set of broken-down waypoints and actions (e.g., "Hover Corner A", "Inspect Wall B") with dependency mapping, specifically tailored for a swarm of drones.

## Features

- **Geometry-Aware Subtask Allocation**: Subdivides the complex into logical sectors (Walls A-D, Corners A-D, Centroid).
- **Dynamic Strategies**:
  - **Routine**: Exhaustive sequential coverage of walls and centroid.
  - **Urgent**: Rapid-response mode focusing on corners and centroid to minimize flight time.
  - **Focused**: Precision-targeting on a specific wall and its adjacent corners.
- **Continuous Generation**: Can track previously generated tasks and pick up where it left off (resume capability).

## Execution Instructions

### Prerequisites
- Python 3.x
- Jupyter Notebook or JupyterLab

### Running the Generator
1. Open `Data Gen.ipynb` in your Jupyter environment.
2. Run all the cells.
3. The script is configured to generate 1,200 unique task entries by default.

### Outputs
Upon execution, the script appends data to two files in the same directory:
1. `verification.txt`: Contains human-readable entries with the API key metadata, input prompt, thinking process, and the final JSON output.
2. `decompositions.csv`: A CSV file containing the data in row format (`task_json`, `thinking`, `subtask_json`) suitable for model training or data analysis.

## Customization

You can modify the constants inside the notebook to tailor the dataset:
- `GENERATE_COUNT`: Change the number of tasks to generate per run.
- `BUILDING`: Change the target building name.
- `START_VERBS`, `MIDDLE_DETAILS`, `SUFFIXES`: Modify the vocabulary pools to generate different types of tasks and scenarios.
