## The Parameters File



```CSV

```


## Generating the Network

```Python
import networkx as nx
from collections import defaultdict
import pandas as pd
```

```Python
def compute_levels(G):
    levels = {}
    for node in nx.topological_sort(G):
        preds = list(G.predecessors(node))
        if preds:
            levels[node] = max(levels[p] for p in preds) + 1
        else:
            levels[node] = 0
    return levels
```

```Python

```

```Python
# Create directed graph
G = nx.DiGraph()

streams_set = set(df['stream']) # ensure not including next streams that are clipped
# Add edges where next_stream is not -1
for _, row in df.iterrows():
    src = row['stream']
    dst = row['next_stream']
    if dst != -1 and dst in streams_set:
        G.add_edge(src, dst)

# Add all streams as nodes in case some are disconnected (e.g., with next_stream = -1)
for stream in df['stream'].unique():
    G.add_node(stream)

# Get topological order
topo_order = list(nx.topological_sort(G))
node_to_index = {node: i for i, node in enumerate(topo_order)}

# Build upstream map
predecessors = {
    node: [node_to_index[p] for p in G.predecessors(node)]
    for node in topo_order
}

levels = compute_levels(G)
```

```Python
rows = []
for node in topo_order:
    idx = node_to_index[node]
    level = levels[node]
    parents = predecessors.get(node, [])
    params = [400000.0,1000.0,0.5,0.05] #A_h, L_i, lambda_1, v_0
    row = {
        "index": idx,
        "node": node,
        "level": level,
        "parents": ";".join(map(str, parents)) if parents else "",
        "params": ";".join(map(str,params)) if params else "",
    }
    rows.append(row)

df_out = pd.DataFrame(rows)
df_out = df_out.astype({"index": "int32", "node": "int32", "level": "int32"})
df_out.to_csv("./routing_cpp/data/node_levels_params_small.csv", index=False)
```


