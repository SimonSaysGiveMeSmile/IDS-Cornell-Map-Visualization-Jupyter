# IDS-Cornell-Virtual-City

IDS Cornell Virtual City map visualization is a Python Jupyter notebook that draws a 2D urban road map (road network graph) for autonomous vehicles from CSV files of straight road segments, curved arcs and intersection nodes, for people working with the IDS Cornell scaled city model of self-driving cars.

![Road System Visualization: the 2D road network plotted with matplotlib, with black straight segments, blue clockwise arcs, green counter-clockwise arcs and red nodes](docs/screenshot.png)

A 2D urban road map for autonomous vehicles, compiled in Jupyter Notebook.

![Photo of the scaled physical city model the map describes: roads, roundabouts, model buildings and toy cars](Scaled%20City%20Map%20Model.jpg)

## What it does

- Reads the road network from three CSV files with pandas
- Draws straight road segments in black, clockwise arcs in blue and counter-clockwise arcs in green
- Marks the nodes (where segments and arcs connect) as red points
- Shows the result as one matplotlib figure, "Road System Visualization", with equal axes and a grid

## Data files

| File | Contents |
|---|---|
| `NewLines.csv` | Straight segments (S1, S2, ...): `direction` (+X, -X, +Y, -Y), `length`, end point `x`, `y` |
| `NewArcs.csv` | Curved arcs (A1, A2, ...): center `x`, `y`, `radius`, `angleStart`, `angleEnd` (radians), `Rotation` (CW or CCW) |
| `Nodes.csv` | Nodes with `X`, `Y` and the segments and arcs that enter and leave them, for example `I(S1;2)`, `O(A1;15)` |
| `Map Visualization.ipynb` | The notebook that loads the CSV files and plots the map |
| `Scaled City Map Model.jpg` | Photo of the physical scaled city model |

## Getting started

Make sure that you have the "standard" Python libraries installed:
1. matplotlib
2. numpy
3. pandas

```
pip install matplotlib numpy pandas jupyter
jupyter notebook "Map Visualization.ipynb"
```

Run the cell. The map should compile with no additional issues.

## Notes

The code is debugged with GPT-4 LLM.
