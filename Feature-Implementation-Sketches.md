## Implementation Notes
#### Sketches of how various roadmap things can be accomplished:


### Nx Message Passing Visualization

Getting the per-traversal visualization in Nx is done via something like:

```{python}
pos = nx.spring_layout(pop.graph)

nx.draw_networkx_nodes(pop.graph, pos, node_color='blue', node_size=50)
# returns <matplotlib.collections.PathCollection at 0x10d0ec050>

# draw 12, 20 in different color
nx.draw_networkx_nodes(pop.graph, pos, nodelist=[12, 20], node_color='red', node_size=90)
# returns <matplotlib.collections.PathCollection at 0x10beadf50>

plt.show()
```
